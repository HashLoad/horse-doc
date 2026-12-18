# THorse

`THorse` é a **fachada** do framework: o ponto de entrada por onde se registram rotas e middlewares, se configuram hooks e se controla o ciclo de vida do servidor. Ela é declarada em `Horse.pas` como `THorse = class(THorseProvider)` e herda toda a superfície de roteamento de `THorseCore`.

> **Versão:** Horse 3.3.16. Units: `Horse` (fachada), `Horse.Core` (roteamento e hooks), `Horse.Provider.Abstract` (ciclo de vida), `Horse.Provider.Console` (provider Indy).
>
> **O que não existe:** não há `THorse.Start` — o ciclo de vida é `Listen` / `StopListen` / `StopListenGraceful` (`Start` só existe em `THorseGrpcProvider`). Também não documentamos `THorse.RawWebserver`: ele é citado na documentação do core, mas não foi localizado no código-fonte.

## Visão geral

```pascal
uses Horse;

begin
  THorse.Use(Jhonson);
  THorse.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse)
    begin
      Res.Send('pong');
    end);
  THorse.Listen(9000);
end;
```

Quase todos os métodos de registro são **fluentes** e retornam `THorse`, permitindo encadear chamadas. `THorse` delega para a **instância default** — para servidores com várias portas no mesmo processo, veja [THorseInstance](instance.md).

## Registro de middlewares — `Use`

Quatro overloads. Um middleware registrado com `Use` é **global**: entra na cadeia de qualquer rota, independentemente da ordem de registro.

```pascal
class function Use(const ACallback: THorseCallback): THorseCore; overload;
class function Use(const APath: string; const ACallback: THorseCallback): THorseCore; overload;
class function Use(const ACallbacks: array of THorseCallback): THorseCore; overload;
class function Use(const APath: string; const ACallbacks: array of THorseCallback): THorseCore; overload;
```

| Overload | Efeito |
|---|---|
| `Use(ACallback)` | Registra um middleware global |
| `Use(APath, ACallback)` | Registra um middleware global só para o caminho `APath` (prefixo) |
| `Use(ACallbacks)` | Registra vários middlewares globais, na ordem do array |
| `Use(APath, ACallbacks)` | Registra vários middlewares globais só para o caminho `APath` |

`THorseCallback` é `reference to procedure(AReq: THorseRequest; ARes: THorseResponse; ANext: TNextProc)` no Delphi. No FPC, é um record com operadores implícitos que aceita procedimentos comuns. Veja [Usando middlewares](../middlewares/using-middlewares.md) para o modelo `Next`, a ordem em cebola e o short-circuit.

## Verbos HTTP

Todos os verbos têm os mesmos overloads: callback completo, `THorseCallbackRequestResponse`, `THorseCallbackRequest` e (só no Delphi) `THorseCallbackResponse`; e uma variante com `array of THorseCallback` de middlewares locais, aplicados só àquela rota.

```pascal
class function Get / Post / Put / Patch / Delete / Head / Query / All
  (const APath: string; const ACallback: ...): THorseCore; overload;
class function Get / Post / Put / Patch / Delete / Head / Query / All
  (const APath: string; const AMiddlewares: array of THorseCallback; const ACallback: ...): THorseCore; overload;
```

| Método | Verbo |
|---|---|
| `Get` | `GET` |
| `Post` | `POST` |
| `Put` | `PUT` |
| `Patch` | `PATCH` (Delphi com `CompilerVersion > 27.0`, ou FPC) |
| `Delete` | `DELETE` (Delphi com `CompilerVersion > 27.0`, ou FPC) |
| `Head` | `HEAD` |
| `Query` | `QUERY` (verbo customizado; `TMethodType.mtQuery`) |
| `All` | Qualquer verbo (`mtAny`) |

```pascal
THorse.Get('/users/:id',
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    Res.Send('User: ' + Req.Params['id']);
  end);

THorse.Get('/admin/dashboard', [AuthMiddleware, LoggerMiddleware],
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    Res.Send('Admin Dashboard');
  end);
```

## Grupos e rotas fluentes — `Group` e `Route`

```pascal
class function Group: IHorseCoreGroup<THorseCore>;
class function Route(const APath: string): IHorseCoreRoute<THorseCore>;
```

- `Group` abre um grupo de rotas com prefixo e middlewares próprios. A referência completa está em [Roteador, grupos e rotas](routing.md).
- `Route('/reports')` abre uma rota fluente: os verbos são chamados sem repetir o caminho.

```pascal
THorse.Group.Prefix('/api/v1')
  .Use(HorseJWT('sua_chave_secreta_aqui'))
  .Get('/clientes', GetClientesHandler)
  .&End;

THorse.Route('/reports')
  .Get([AuthMiddleware, LoggerMiddleware], GetReportsHandler)
  .Post([AuthMiddleware], PostReportHandler);
```

## `AddCallback` / `AddCallbacks`

Registram callbacks na **rota corrente** — isto é, na última rota registrada por um verbo, `Group` ou `Route`. É o mecanismo que os middlewares por rota usam internamente; no uso direto, prefira os overloads de verbos com `array of THorseCallback` ou `Route`.

```pascal
class function AddCallback(const ACallback: THorseCallback): THorseCore;
class function AddCallbacks(const ACallbacks: ...): THorseCore;
```

No Delphi, `AddCallbacks` recebe `TArray<THorseCallback>`; no FPC, `TList<THorseCallback>`.

## Propriedades de configuração

### `Version`

```pascal
class function Version: string;
```

Retorna a versão do framework (`HORSE_VERSION`), por exemplo `'3.3.16'`.

```pascal
THorse.Get('/version',
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    Res.Send(THorse.Version);
  end);
```

### `CaseSensitive`

```pascal
class property CaseSensitive: Boolean;
```

Controla se o matching de rotas diferencia maiúsculas de minúsculas. **Padrão: `False` desde a versão 3.3.0** — `/Users` e `/users` resolvem para a mesma rota. Defina antes de registrar as rotas:

```pascal
THorse.CaseSensitive := True;
THorse.Get('/Users', ...); // só casa com /Users, não com /users
```

### `UseRadixRouter`

```pascal
class procedure UseRadixRouter;
```

Troca o roteador padrão (`THorseRouterTree`, linear) pelo roteador radix (`THorseRadixRouter`). **Deve ser chamado antes de registrar qualquer rota** — rotas já registradas não migram de roteador. Veja [Roteador, grupos e rotas](routing.md).

### `Routes`

```pascal
class property Routes: IHorseRouter;
```

O roteador ativo. É por ele que as rotas são registradas e executadas internamente. Uso direto é raro; a API pública de registro são os verbos, `Group` e `Route`.

## Hooks de request

Hooks são callbacks que observam o ciclo de vida de **cada request**. Todos são `static` e valem para a instância default. A referência narrativa está em [Hooks de ciclo de vida](../guide/lifecycle-hooks.md).

```pascal
class procedure AddOnRequest(const ACallback: THorseCallback); static;
class procedure AddPreParsing(const ACallback: THorseCallback); static;
class procedure AddPreValidation(const ACallback: THorseCallback); static;
class procedure AddOnResponse(const ACallback: THorseCallback); static;
class procedure AddOnSend(const ACallback: THorseOnSendString); overload; static;
class procedure AddOnSend(const ACallback: THorseOnSendBytes); overload; static;
class procedure ResetHooks; static;
```

| Hook | Quando executa |
|---|---|
| `AddOnRequest` | No início do request, antes do roteamento |
| `AddPreParsing` | Antes do parsing do corpo (permite transformar `Req.Body`) |
| `AddPreValidation` | Depois do roteamento, com `Req.MatchedRoute` já preenchido |
| `AddOnSend` (string / bytes) | Antes do envio, com o conteúdo em `var AContent` (permite transformar a resposta) |
| `AddOnResponse` | Ao fim do request, garantido em `finally` (mesmo com exceção) |

Tipos dos callbacks de envio:

```pascal
THorseOnSendString = reference to procedure(const ARequest: THorseRequest; const AResponse: THorseResponse; var AContent: string);
THorseOnSendBytes  = reference to procedure(const ARequest: THorseRequest; const AResponse: THorseResponse; var AContent: TBytes);
```

`ResetHooks` remove todos os hooks de request registrados. No FPC, os callbacks são `procedure` comuns, não `reference to`.

## Telemetria — `AddOnTelemetry`

```pascal
class procedure AddOnTelemetry(const ACallback: THorseOnTelemetry); static;
```

```pascal
THorseOnTelemetry = reference to procedure(const ARequest: THorseRequest; const AResponse: THorseResponse; const AExecutionTimeMS: Double);
```

Chamado ao fim de cada request com o tempo de execução em milissegundos. É um hook leve (zero-allocation), por instância, pensado para alimentar métricas próprias sem middleware. Veja [Telemetria](../guide/telemetry.md).

## Tratamento global de erros — `OnError`

```pascal
class procedure OnError(const ACallback: THorseOnError); static;
```

```pascal
THorseOnError = procedure(const ARequest: THorseRequest; const AResponse: THorseResponse; const AException: Exception);
```

Registra o handler global de erros. O comportamento completo — o que dispara o `OnError`, o que não dispara (`EHorseException` e `EHorseCallbackInterrupted`) e o que acontece sem handler — está em [Erros e status HTTP](errors.md).

## Hooks de servidor

Callbacks do ciclo de vida do **servidor** (não do request). Existem em duas formas: procedimento anônimo e método de objeto.

```pascal
class function AddOnBeforeListen / AddOnAfterListen / AddOnBeforeStop / AddOnAfterStop
  (const ACallback: THorseServerLifecycleProc): THorse; overload;
class function AddOnBeforeListen / AddOnAfterListen / AddOnBeforeStop / AddOnAfterStop
  (const ACallback: THorseServerLifecycleMethod): THorse; overload;
```

```pascal
THorseServerLifecycleProc   = reference to procedure(const AInstance: THorseInstance); // Delphi
THorseServerLifecycleMethod = procedure(const AInstance: THorseInstance) of object;
```

> A assinatura usa `const AInstance: THorseInstance` — é a assinatura do código (`Horse.Instance.pas`). A documentação do core mostra `procedure(APort: Integer)`, que **não compila** contra essa assinatura. Veja [Hooks de ciclo de vida](../guide/lifecycle-hooks.md).

## Estado em tempo de execução

```pascal
class property ActiveRequests: Integer;
class property IsShuttingDown: Boolean;
```

| Propriedade | Efeito |
|---|---|
| `ActiveRequests` | Quantidade de requests em processamento no momento |
| `IsShuttingDown` | `True` depois que `StopListenGraceful` é chamado (use para responder 503 no `/health`) |

```pascal
THorse.Get('/health',
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    if THorse.IsShuttingDown then
      Res.Status(THTTPStatus.ServiceUnavailable).Send('shutting down')
    else
      Res.Send('ok');
  end);
```

## Ciclo de vida — `Listen`, `StopListen`, `StopListenGraceful`

`THorse` herda esses métodos de `THorseProviderAbstract`. O ciclo de vida completo — overloads de `Listen`, `StopListenGraceful(ATimeoutMS = 5000)` e os providers que o implementam — está em [THorseInstance](instance.md) e [Desligamento gracioso](../guide/graceful-shutdown.md).

```pascal
class procedure Listen; virtual; abstract;
class procedure StopListen; virtual;
class procedure StopListenGraceful(const ATimeoutMS: Integer = 5000); virtual;
```

Também herdadas do provider abstrato: as propriedades `OnListen` / `OnStopListen` (do tipo `TProc`, chamadas ao subir e ao parar o servidor) e `ListenWithConfig(APort, AConfig)` (para providers externos com `THorseCrossSocketConfig`).

## Propriedades do provider Indy/Console

Estas propriedades pertencem ao provider Console (Indy) e só existem quando ele é o provider ativo. Valores padrão de `Horse.Constants`:

| Propriedade | Padrão | Efeito |
|---|---|---|
| `Host: string` | `'0.0.0.0'` | Interface de escuta |
| `Port: Integer` | `9000` | Porta de escuta |
| `MaxConnections: Integer` | `1024` | Máximo de conexões simultâneas |
| `ListenQueue: Integer` | `511` | Tamanho da fila de escuta |
| `ReadTimeout: Integer` | `0` (sem timeout) | Timeout de leitura do socket, em ms |
| `KeepConnectionAlive: Boolean` | — | Mantém a conexão viva (keep-alive) |
| `IOHandleSSL: IHorseProviderIOHandleSSL` | — | Configuração de TLS (ver [HTTPS e TLS](../guide/ssl-tls.md)) |
| `IsRunning: Boolean` | — | `True` enquanto o servidor está ouvindo |

```pascal
THorse.Listen(9000);                                  // porta, host padrão '0.0.0.0'
THorse.Listen(9000, '127.0.0.1');                     // porta + host
THorse.Listen(9000, procedure begin WriteLn('up'); end); // com callback
```

## `UseStartup`

```pascal
class function UseStartup(const AStartup: IHorseStartup): THorse;
```

```pascal
IHorseStartup = interface
  procedure Configure(const AInstance: THorseInstance);
end;
```

Registra uma classe de inicialização que configura a instância (rotas, middlewares) em `Configure`. É a forma de organizar o bootstrap fora do `.dpr`:

```pascal
THorse.UseStartup(LStartup).Listen(9000);
```

Veja o exemplo completo em [THorseInstance](instance.md).

## Próximos passos

- [THorseRequest](request.md) — tudo que o handler pode ler do request.
- [THorseResponse](response.md) — tudo que o handler pode devolver.
- [Roteador, grupos e rotas](routing.md) — grupos, rotas fluentes e os dois roteadores.
- [THorseInstance](instance.md) — múltiplas instâncias e o ciclo de vida completo.
- [Erros e status HTTP](errors.md) — `OnError` e o comportamento de exceções.

--8<-- "includes/abbreviations.md"
