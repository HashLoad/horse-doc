---
title: Escrevendo middlewares
type: iniciante
order: 1
---

# Escrevendo middlewares

Se você precisa de um middleware só para a sua aplicação, um procedimento no próprio projeto resolve. Se vai publicar o middleware para outros usarem, vale seguir o padrão desta página: neutro a provedor, multi-compilador, thread-safe, configurável e instalável pelo Boss.

> O guia completo de autoria — com todos os detalhes e exemplos — vive no repositório do Horse: [Writing a Middleware (pt-BR)](https://github.com/HashLoad/horse/blob/master/doc/writing-middleware.pt-BR.md). Esta página é a versão prática dele.

## O esqueleto mínimo

Um middleware é um procedimento com a assinatura abaixo. Note o tipo do `Next`: `TProc` no Delphi, `TNextProc` no Lazarus/FPC.

=== "Delphi"

    ```delphi
    unit Horse.Middleware.MyThing;

    interface

    uses
      System.SysUtils,
      Horse;

    procedure MyMiddleware(
      Req: THorseRequest;
      Res: THorseResponse;
      Next: TProc);

    implementation

    procedure MyMiddleware(Req: THorseRequest; Res: THorseResponse; Next: TProc);
    begin
      // antes — inspecionar/mudar Req, validar, falhar rápido
      try
        Next();
      finally
        // depois — inspecionar/mudar Res, limpar estado
      end;
    end;

    end.
    ```

=== "Lazarus"

    ```pascal
    unit Horse.Middleware.MyThing;

    {$MODE DELPHI}{$H+}

    interface

    uses
      SysUtils,
      Horse;

    procedure MyMiddleware(
      Req: THorseRequest;
      Res: THorseResponse;
      Next: TNextProc);

    implementation

    procedure MyMiddleware(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      // antes — inspecionar/mudar Req, validar, falhar rápido
      try
        Next();
      finally
        // depois — inspecionar/mudar Res, limpar estado
      end;
    end;

    end.
    ```

O `try / finally` é a forma canônica: o código do `finally` vê o status final da resposta quer o handler tenha terminado bem, falhado ou interrompido a cadeia. Use-o sempre que precisar das duas fases (antes e depois).

Para usar o middleware, registre-o antes das rotas:

```delphi
THorse.Use(MyMiddleware);
```

## Adicionando configuração

Três padrões, do mais simples ao mais completo. Escolha o mais leve que atende ao seu caso.

### Sem configuração — procedimento direto

Para middlewares sem opções (um logger, por exemplo), passe o procedimento direto:

```delphi
THorse.Use(MyMiddleware);
```

### Registro de configuração + função fábrica

Para middlewares em que a maioria usa os padrões e poucos querem mudar algo:

```delphi
type
  TMyConfig = record
    Threshold: Integer;
    Verbose: Boolean;
    class function Default: TMyConfig; static;
  end;

function MyMiddleware: THorseCallback; overload; // usa os padrões
function MyMiddleware(const AConfig: TMyConfig): THorseCallback; overload;
```

Uso:

```delphi
THorse.Use(MyMiddleware); // padrões
THorse.Use(MyMiddleware(TMyConfig.Default)); // personalizado
```

### Classe estática com fábrica `.New`

Para middlewares com estado relevante (buckets de rate limit, pools de conexão):

```delphi
type
  TMyMiddleware = class
  public
    class function New: THorseCallback; overload;
    class function New(const AConfig: TMyConfig): THorseCallback; overload;
  end;

THorse.Use(TMyMiddleware.New);
```

A fábrica devolve um `THorseCallback` — o chamador passa esse valor para o `THorse.Use(...)`.

**Evite variáveis globais de unidade para configuração.** Estado por processo, compartilhado por todos os consumidores do pacote, é a causa da maioria dos bugs em middlewares de terceiros (o `horse-cors`, por exemplo, já usou esse padrão — e por isso não dava para rodar dois servidores Horse com políticas de CORS diferentes no mesmo processo). Capture a configuração dentro do closure, com um record ou uma classe.

## Estado por requisição vs. estado compartilhado

| Tipo de estado | Onde vive | Seguro? |
| -------------- | --------- | ------- |
| Corpo parseado | `Req.Body(AObject)` — o Horse é dono e libera | Sim |
| Valor calculado para o handler | Campo em um record guardado em `Req.Body<T>`, ou variável capturada no closure | Sim |
| Contador, cache, registro | `class var` ou variável de unidade | Só com lock |

Para passar um valor ao próximo middleware ou ao handler, o caminho mais limpo é usar `Req.Body<T>` quando fizer sentido semântico, ou escrever o valor em um header de resposta que o próximo middleware lê.

## Thread safety

Os handlers rodam em threads diferentes conforme o provedor:

| Provedor | Onde os handlers rodam |
| -------- | ---------------------- |
| Indy (padrão Delphi) | Uma thread Indy por conexão |
| `fphttpserver` (padrão FPC) | Uma thread por conexão |
| CrossSocket | Threads de IO (pool fixo) ou worker threads |
| mORMot2 | Pool fixo de threads do `THttpServer` (padrão 32) |
| Apache / ISAPI / CGI | Thread do host |

Em todos os provedores, **uma única requisição roda numa única thread do início ao fim** — dentro de uma requisição você não precisa de locks. Mas o estado compartilhado entre requisições precisa de proteção explícita (`TCriticalSection`, `TMonitor`, `TThreadList` etc.). Até um `Inc(Contador)` em variável compartilhada não é atômico no caminho quente.

Regra prática: toda `class var` ou variável de unidade que o seu middleware criar precisa de guarda explícita. Para contadores de alta frequência, prefira operações atômicas (`TInterlocked.Increment` no Delphi, `InterlockedIncrement` no FPC).

## Interrompendo a cadeia de forma limpa

Duas formas de encerrar a cadeia mais cedo.

### Responder e sair sem chamar `Next()`

A mais clara para "auth falhou" / "rate limit atingido":

```delphi
if Req.Headers['X-Api-Key'] <> SECRET then
begin
  Res.Status(THTTPStatus.Unauthorized).Send('bad key');
  Exit; // a cadeia para aqui; o handler não roda
end;
Next();
```

### Lançar `EHorseCallbackInterrupted`

A escolha certa quando você está dentro de um `try / except` no seu código e precisa desenrolar de forma limpa, ou quando um helper já preparou a resposta e só falta quebrar a cadeia:

```delphi
uses
  Horse.Exception.Interrupted;

begin
  Res.Status(THTTPStatus.NoContent);
  raise EHorseCallbackInterrupted.Create;
end;
```

**Nunca capture `EHorseCallbackInterrupted` em um `on E: Exception` genérico** — deixe-a subir. O pipeline do Horse a trata explicitamente como sinal normal de fim de cadeia. Um catch genérico transforma todo curto-circuito em um "erro" no log.

## Dependência de ordem

Se o seu middleware depende de outro ter rodado antes, documente isso em destaque no topo da unit:

```delphi
unit Horse.Middleware.MyValidator;

{
  REQUER: Horse.Jhonson DEVE ser registrado ANTES deste middleware,
  porque lemos Req.Body<TJSONObject>, que o Jhonson preenche.

  Ordem RECOMENDADA:
    THorse.Use(HandleException); // mais externo
    THorse.Use(Logger);
    THorse.Use(Jhonson);
    THorse.Use(MyValidator); // aqui
    THorse.Use(JWT(SECRET));
}
```

A cadeia típica entre os middlewares oficiais é:

```text
HandleException -> Logger -> CORS -> Jhonson -> JWT -> (seu middleware) -> Rotas
```

Se você trocar essa ordem, coisas estranhas acontecem — por exemplo, um `Logger` registrado *depois* da rota pode não ver o status final; um `Jhonson` registrado *depois* do JWT faz o JWT não ver o corpo parseado. Se o seu middleware não tem dependência de ordem, diga isso explicitamente: "independente de ordem" tranquiliza quem vai usar.

## Neutralidade a provedor — o ponto crítico

É aqui que a maioria dos middlewares de terceiros quebra. **Evite estes antipadrões:**

### Não faça cast de `Req.RawWebRequest` para uma classe específica

```delphi
// NÃO faça isso — quebra no CrossSocket, no FPC, no Apache, no ISAPI...
LIndyReq := Req.RawWebRequest as TIdHTTPAppRequest;
LIndyReq.PostStream.Position := 0;
```

`Req.RawWebRequest` é `TWebRequest` (Delphi) ou `TRequest` (FPC), e a classe concreta varia por provedor: Indy entrega `TIdHTTPAppRequest`; CrossSocket, `TCrossSocketWebRequest`; Apache, `TApacheRequest`. Qualquer cast amarra o seu middleware a um provedor só.

### Não assuma uma biblioteca específica por baixo

```delphi
// NÃO — assume Indy e o parse de corpo dele
LField := Req.RawWebRequest.Files.Items[0].FieldName;
```

Use `Req.ContentFields` — API do Horse, neutra a provedor.

### Na prática: fique na API `THorseRequest` / `THorseResponse`

| O que você quer | Use |
| --------------- | --- |
| Método HTTP | `Req.Method` ou `Req.MethodType` |
| Caminho | `Req.PathInfo` |
| Header | `Req.Headers['X-...']` |
| Query string | `Req.Query['nome']` |
| Parâmetro de rota | `Req.Params['id']` |
| Cookie | `Req.Cookie['sessao']` |
| Corpo como string | `Req.Body` |
| Corpo como objeto parseado | `Req.Body<TJSONObject>` (depois do Jhonson) |
| IP do cliente | `Req.RawWebRequest.RemoteAddr` (não há alternativa de alto nível) |

Para o lado da resposta, `Res.AddHeader` é o preferido (o Horse mantém os headers próprios, que a ponte do CrossSocket lê).

## Cuidados entre compiladores

### O tipo do `Next` difere

```delphi
procedure MyMiddleware(Req: THorseRequest; Res: THorseResponse;
  Next: {$IF DEFINED(FPC)}TNextProc{$ELSE}TProc{$ENDIF});
```

Sempre envolva o `Next` com esse condicional — `TProc` no Delphi, `TNextProc` no FPC.

### Procedimentos anônimos

O Delphi aceita procedimentos anônimos em todo lugar. O FPC aceita desde a versão 3.2 em `{$MODE DELPHI}`, mas para compatibilidade com o FPC 3.0 (ainda comum em instalações antigas do Lazarus), prefira procedimentos de nível superior:

```delphi
procedure MyMiddleware(...); // nível superior — funciona nos dois
begin
  ...
end;

// Nos dois compiladores, passe o nome do procedimento direto:
THorse.Use(MyMiddleware);
```

> No FPC, **não** use `@` na frente do procedimento ao passá-lo para `Use`/`Get`: o `@` vira um ponteiro sem tipo e o compilador não consegue resolver as sobrecargas do Horse (`Can't determine which overloaded function to call`, verificado no FPC 3.2.2). O mesmo vale para o array de middlewares da rota (`[MyMiddleware]`, não `[@MyMiddleware]`).

### `string` e codepage

`string` é UTF-16 no Delphi e UTF-8 no FPC. Para headers e corpos, o Horse normaliza para UTF-8 na borda da requisição — dentro do middleware você geralmente não precisa pensar nisso. **Mas** se o middleware faz trabalho em nível de byte (hashes, assinaturas, contagem de bytes do payload), `Length(AlgumaString)` retorna a contagem de unidades de código, que difere entre as plataformas. Use `Length(TEncoding.UTF8.GetBytes(AlgumaString))` quando precisar da contagem de bytes do protocolo.

## Testando o seu middleware

Três camadas de teste, cada uma pegando uma classe diferente de bug:

1. **Teste unitário** — chame o procedimento do middleware direto, com `THorseRequest` / `THorseResponse` simulados. Rápido, mas não pega problemas de integração.
2. **Teste de integração** — registre uma rota de teste com o middleware, suba um servidor Horse de verdade numa porta de teste e dispare requisições HTTP (`TIdHTTP` ou `THTTPClient` no Delphi, `TFPHTTPClient` no FPC). Pega dependência de ordem, threading e bugs específicos de provedor.
3. **Matriz de provedores** — no mínimo, rode os testes de integração no **Indy** (padrão) e em um dos provedores assíncronos — **CrossSocket** (`HORSE_PROVIDER_CROSSSOCKET`) ou **mORMot2** (`HORSE_PROVIDER_MORMOT`). Se você promete suporte a FPC, rode no FPC também, com o padrão `fphttpserver`.

## Empacotando para o Boss

### `boss.json` mínimo

```json
{
  "name": "horse-middleware-mything",
  "description": "Descrição em uma linha do que o middleware faz",
  "version": "1.0.0",
  "homepage": "https://github.com/sua-org/horse-middleware-mything",
  "license": "MIT",
  "mainsrc": "src/",
  "browsingpath": "src/",
  "dependencies": {
    "github.com/HashLoad/horse": ">=3.1.95"
  }
}
```

O Boss v3.0.12 ou superior só aceita **semver pontuado** — `MAJOR.MINOR.PATCH`, sem hífens nem sufixos de pré-lançamento:

- ✅ `1.0.0`, `1.0.1`, `2.3.4`
- ❌ `1.0.0-beta.1`, `1.0.0-rc1`, `2.3.4-alpha`

Para pré-lançamentos de teste interno, use uma branch separada (não uma tag).

### Layout recomendado do repositório

```text
horse-middleware-mything/
├── boss.json
├── LICENSE
├── README.md                              <- curto: exemplo, instalação, link para a wiki
├── src/
│   └── Horse.Middleware.MyThing.pas
└── samples/
    └── tests/
        ├── HorseMyThingTestServer.dpr     <- sobe o servidor, sai por sinal
        └── HorseMyThingTestClient.dpr     <- código de saída = nº de falhas
```

### Publicando

1. Crie a tag do release no GitHub com a mesma versão do `boss.json` (ex.: `v1.0.0`) — aí o Boss resolve o pacote com `boss install github.com/sua-org/horse-middleware-mything`.
2. Abra um PR no repositório do Horse adicionando uma linha na tabela de middlewares de terceiros.
3. Anuncie no canal do Telegram (`@hashload`) para a comunidade ver.

## Veja também

- [Usando middlewares](using-middlewares.md) — o lado do consumidor: registro, escopos, ordem e curto-circuito.
- [Middlewares](middlewares.md) — o catálogo de middlewares oficiais e da comunidade.
- [Guia completo de autoria (Horse)](https://github.com/HashLoad/horse/blob/master/doc/writing-middleware.pt-BR.md) — a fonte desta página, com todos os detalhes.

--8<-- "includes/abbreviations.md"
