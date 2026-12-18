# Hooks de ciclo de vida

Os *lifecycle hooks* do Horse são pontos de extensão padronizados e garantidos ao longo do ciclo de vida de uma requisição HTTP — e do próprio servidor. Diferentemente de um middleware comum, um hook executa numa fase arquitetural precisa: você intercepta e manipula dados da requisição ou da resposta sem depender da ordem dos middlewares na cadeia `Next`.

Há dois grupos de hooks:

- **Hooks de requisição** — executam em fases fixas do pipeline de cada requisição (`onRequest`, `preParsing`, `preValidation`, `onSend`, `onResponse`).
- **Hooks de servidor** — executam na partida e na parada do socket (`BeforeListen`, `AfterListen`, `BeforeStop`, `AfterStop`).

Os hooks de requisição são registrados na fachada `THorse` (globais) ou numa instância `THorseInstance` (isolados por porta); os de servidor, da mesma forma. A referência normativa das assinaturas está em [THorseInstance](../api/instance.md) e [THorse](../api/thorse.md).

## O ciclo de vida de uma requisição

Quando uma requisição HTTP chega ao servidor, o pipeline segue esta sequência:

```mermaid
sequenceDiagram
    autonumber
    participant Client as Cliente
    participant Core as Horse Core
    participant Router as Roteador
    Client->>Core: Requisição HTTP
    Note over Core: Fase 1: onRequest
    Core->>Core: Hooks globais onRequest
    Note over Core: Fase 2: preParsing
    Core->>Core: Hooks globais preParsing
    Core->>Router: Resolve a rota
    Note over Router: Fase 3: preValidation
    Router->>Router: Hooks preValidation (antes do endpoint)
    Router->>Router: Middlewares da rota e handler
    Router->>Router: Res.Send(payload)
    Note over Router: Fase 4: onSend
    Router->>Router: Hooks onSend (modificam o payload)
    Router->>Client: Resposta HTTP
    Note over Core: Fase 5: onResponse (garantido em finally)
    Core->>Core: Hooks onResponse (auditoria/limpeza)
```

| Fase | Hook | Quando executa |
|---|---|---|
| 1 | `onRequest` | No início do atendimento, **antes do roteamento** |
| 2 | `preParsing` | Depois de `onRequest`, **antes** de qualquer middleware de parse do corpo (como o Jhonson) |
| 3 | `preValidation` | Depois que a rota é resolvida, **antes** do primeiro middleware da rota ou do handler |
| 4 | `onSend` | Quando `Res.Send` é chamado, antes do payload ser escrito no socket |
| 5 | `onResponse` | Na saída do ciclo de vida, **sempre** — garantido por um `try..finally` |

## 1. onRequest — fase de entrada

O hook `onRequest` executa no início do atendimento da requisição, antes do roteamento e antes de qualquer verificação de rota.

- **Assinatura:** `THorseCallback`
- **Casos de uso:** firewall simples (WAF) ou bloqueio por IP; validação global rápida que não deve pagar o custo de uma consulta ao roteador; injeção de headers no início da requisição.

```delphi
THorse.AddOnRequest(
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  begin
    // Bloqueia requisições sem o header corporativo
    if Req.Headers['X-Corporate-ID'] = '' then
      Res.Send('Unauthorized').Status(THTTPStatus.Unauthorized)
    else
      Next; // Continua para a próxima fase
  end);
```

Se o hook não chamar `Next`, o pipeline para ali: a resposta enviada pelo hook é a resposta final da requisição.

## 2. preParsing — fase do payload cru

O hook `preParsing` executa depois de `onRequest`, mas antes de qualquer middleware de parse do corpo (como o Jhonson) ler ou interpretar `Req.Body`.

- **Assinatura:** `THorseCallback`
- **Casos de uso:** descriptografar o payload recebido para que os middlewares de JSON vejam o JSON limpo; descomprimir formatos de compressão de entrada personalizados.

```delphi
THorse.AddPreParsing(
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  var
    RawEncrypted, DecryptedJSON: string;
  begin
    // Descriptografa o corpo cru antes do parse para JSON
    RawEncrypted := Req.Body;
    DecryptedJSON := MyCryptoHelper.Decrypt(RawEncrypted);
    Req.Body(DecryptedJSON); // Substitui o corpo da requisição
    Next;
  end);
```

## 3. preValidation — fase de regras

O hook `preValidation` executa quando a rota ativa já foi resolvida, mas antes de executar o primeiro middleware da rota ou o handler.

- **Assinatura:** `THorseCallback`
- **Casos de uso:** validação declarativa (como validação de schema de DTO); validação de permissões e tokens de autenticação específicos da rota ativa.

```delphi
THorse.AddPreValidation(
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  begin
    // Validação de token específica da rota resolvida
    if not IsTokenValidForRoute(Req.MatchedRoute, Req.Headers['Authorization']) then
      Res.Send('Forbidden').Status(THTTPStatus.Forbidden)
    else
      Next;
  end);
```

`Req.MatchedRoute` contém a rota resolvida (por exemplo, `/users/:id`), o que permite aplicar regras por rota sem repetir a lógica em cada handler. Veja também [THorseRequest](../api/request.md).

## 4. onSend — fase de envio

O hook `onSend` intercepta chamadas a `Res.Send(string)` e `Res.Send(TBytes)` imediatamente antes de o payload ser escrito fisicamente no socket. Ele permite modificar o corpo da resposta "em trânsito".

- **Assinaturas:**
  - `THorseOnSendString = reference to procedure(const ARequest: THorseRequest; const AResponse: THorseResponse; var AContent: string);`
  - `THorseOnSendBytes = reference to procedure(const ARequest: THorseRequest; const AResponse: THorseResponse; var AContent: TBytes);`
- **Casos de uso:** criptografar automaticamente as respostas; anexar assinaturas digitais ou marcas d'água ao payload antes do envio.

```delphi
// Intercepta Res.Send(string)
THorse.AddOnSend(
  procedure(const Req: THorseRequest; const Res: THorseResponse; var AContent: string)
  begin
    // Criptografa a resposta JSON antes de enviar ao cliente
    AContent := MyCryptoHelper.Encrypt(AContent);
  end);

// Intercepta Res.Send(TBytes)
THorse.AddOnSend(
  procedure(const Req: THorseRequest; const Res: THorseResponse; var AContent: TBytes)
  begin
    AContent := MyCryptoHelper.EncryptBytes(AContent);
  end);
```

`onSend` não recebe `Next`: ele é um filtro sobre o conteúdo, não uma etapa da cadeia de middlewares. Os dois overloads são independentes — registre o de string, o de bytes, ou ambos, conforme o que suas rotas enviam.

## 5. onResponse — fase de saída (garantida)

O hook `onResponse` executa na saída do ciclo de vida da requisição. Ele é envolvido por um bloco `try..finally` na camada de transporte do provedor, o que garante que **sempre executa**, independentemente de exceções no handler (como *access violations* ou erros de banco de dados).

- **Assinatura:** `THorseCallback`
- **Casos de uso:** auditoria de requisições (registrar o status HTTP final); coleta de métricas de performance (telemetria); limpeza de recursos do escopo da requisição (liberar conexões ou transações alocadas para a thread atual).

```delphi
THorse.AddOnResponse(
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  begin
    try
      // Sempre libera a conexão aberta para esta thread
      ReleaseConnectionForCurrentThread;
    finally
      Next;
    end;
  end);
```

Como `onResponse` sempre executa, é o lugar certo para a limpeza que não pode ser esquecida — diferente de um middleware comum, que pode ser pulado se a cadeia for interrompida antes dele. Para medir latência de cada requisição, prefira o hook nativo de telemetria; veja [Telemetria](telemetry.md).

## Passando estado entre hooks: Req.State

Todos os hooks executam no contexto da thread que atende a requisição ativa. Para passar estado de um hook para outro (ou para o handler), use o dicionário `Req.State`, seguro para uso entre os hooks da mesma requisição:

```delphi
type
  TRequestTrace = class
    RequestId: string;
  end;

// No onRequest: cria o estado
THorse.AddOnRequest(
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  var
    LTrace: TRequestTrace;
  begin
    LTrace := TRequestTrace.Create;
    LTrace.RequestId := TGUID.NewGuid.ToString;
    Req.State.Add('trace', LTrace);
    Next;
  end);

// No onResponse: lê o estado
THorse.AddOnResponse(
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  var
    LTrace: TRequestTrace;
  begin
    try
      LTrace := TRequestTrace(Req.State['trace']);
      Writeln(Format('[%s] %s %s -> %d',
        [LTrace.RequestId, Req.Method, Req.PathInfo, Res.Status]));
    finally
      Next;
    end;
  end);
```

`Req.State` é um `TObjectDictionary<string, TObject>` atrelado à requisição. A referência completa está em [THorseRequest](../api/request.md).

## Hooks de servidor: BeforeListen, AfterListen, BeforeStop, AfterStop

Os hooks de servidor interceptam a partida e a parada do socket HTTP físico. São registrados globalmente na fachada `THorse` ou localmente numa `THorseInstance`.

| Hook | Fase | Uso típico |
|---|---|---|
| `BeforeListen` | Imediatamente antes de o listener iniciar | Validar a configuração de host, iniciar pools de banco de dados, pré-aquecer caches |
| `AfterListen` | Imediatamente depois de o servidor começar a escutar | Registrar o sucesso da partida, anunciar a porta a serviços de descoberta |
| `BeforeStop` | Imediatamente antes de o listener fechar | Iniciar a sequência de desligamento, sinalizar ao balanceador para remover o nó |
| `AfterStop` | Imediatamente depois de o servidor parar | Limpar pools globais, liberar memória ou travas de IPC |

### Assinatura correta (a do código)

```delphi
// Delphi
THorseServerLifecycleProc = reference to procedure(const AInstance: THorseInstance);
THorseServerLifecycleMethod = procedure(const AInstance: THorseInstance) of object;

// FPC/Lazarus
THorseServerLifecycleProc = procedure(const AInstance: THorseInstance);
THorseServerLifecycleMethod = procedure(const AInstance: THorseInstance) of object;
```

O callback recebe a **instância do servidor** (`THorseInstance`), de onde se obtêm `Port`, `Host` e `Running`. Exemplo:

```delphi
THorse.AddOnBeforeListen(
  procedure(const AInstance: THorseInstance)
  begin
    if Assigned(AInstance) then
      Writeln('Server is starting up on port ' + AInstance.Port.ToString);
  end);

THorse.AddOnAfterListen(
  procedure(const AInstance: THorseInstance)
  begin
    Writeln('Server physical socket is listening. Accepting connections...');
  end);

THorse.AddOnBeforeStop(
  procedure(const AInstance: THorseInstance)
  begin
    if Assigned(AInstance) then
      Writeln('Initiating shutdown sequence for port ' + AInstance.Port.ToString);
  end);

THorse.AddOnAfterStop(
  procedure(const AInstance: THorseInstance)
  begin
    Writeln('Physical server has stopped. Socket released.');
  end);
```

> **Atenção — divergência entre a documentação do core e o código.**
> A `doc/lifecycle-hooks.md` do core documenta estes hooks como
> `THorseServerLifecycleProc = reference to procedure(APort: Integer)`, com exemplos
> que usam `APort.ToString`. **Essa assinatura não existe no código e o exemplo da
> doc do core não compila.** A assinatura real, em `src/Horse.Instance.pas`, recebe
> `const AInstance: THorseInstance` — é ela que esta página documenta. O sample
> `samples/delphi/console_lifecycle_hooks` do core também usa a assinatura antiga.
> Mantenedores: corrigir a `doc/lifecycle-hooks.md` e o sample, ou reverter a
> assinatura no código para a documentada.

Há ainda um detalhe de implementação a conhecer: os gatilhos globais (`THorseProviderAbstract.TriggerGlobal*`) invocam os callbacks com `nil`, enquanto os gatilhos de uma instância passam a própria instância (`Self`). Por isso o exemplo acima testa `Assigned(AInstance)` antes de ler `AInstance.Port`. Se você precisa da porta com certeza, registre o hook na instância (`LInstance.AddOnBeforeListen(...)`) em vez de na fachada — veja [Múltiplas instâncias](multi-instance.md).

### Método de objeto (em vez de procedimento anônimo)

Cada hook de servidor tem um overload que aceita um método de objeto, útil para classes que gerenciam o ciclo de vida do servidor:

```delphi
type
  TServerLifecycle = class
    procedure OnBeforeListen(const AInstance: THorseInstance);
  end;

var
  LLifecycle: TServerLifecycle;
begin
  LLifecycle := TServerLifecycle.Create;
  THorse.AddOnBeforeListen(LLifecycle.OnBeforeListen);
end;
```

No FPC/Lazarus, onde não há procedimentos anônimos, os hooks de servidor são procedimentos comuns (ou métodos de objeto) com a mesma assinatura — `procedure(const AInstance: THorseInstance)`.

## Removendo hooks

`THorseCore.ResetHooks` remove todos os hooks de requisição registrados (útil em testes, para isolar o estado global entre casos). Os hooks de servidor não têm um reset equivalente documentado — registre-os uma única vez na inicialização da aplicação.

## Exemplo completo

O sample `samples/delphi/console_lifecycle_hooks` (Delphi) e `samples/lazarus/console_lifecycle_hooks` (Lazarus) mostram os cinco hooks de requisição e os quatro de servidor executando em tempo real, com uma rota `/ping` para dispará-los. Note que o sample Delphi, na versão 3.3.16, ainda usa a assinatura antiga `procedure(APort: Integer)` nos hooks de servidor — use a assinatura desta página (`const AInstance: THorseInstance`) no seu código.

## Veja também

- [Múltiplas instâncias](multi-instance.md) — hooks de servidor por instância, isolados por porta
- [Desligamento gracioso](graceful-shutdown.md) — `StopListenGraceful` e os hooks `BeforeStop`/`AfterStop` na prática
- [Telemetria](telemetry.md) — o hook nativo `AddOnTelemetry` para medir latência
- [THorse](../api/thorse.md) e [THorseInstance](../api/instance.md) — referência normativa dos métodos de registro

--8<-- "includes/abbreviations.md"
