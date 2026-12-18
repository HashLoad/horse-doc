# Erros e status HTTP

Esta página é a referência do modelo de erros do Horse: como levantar um erro tipado no handler, o que o framework devolve ao cliente em cada caso e como o handler global de erros se encaixa. O guia de uso de middlewares — incluindo o middleware Handle Exception — está em [Handle Exception](../middlewares/handle-exception.md) e [Usando middlewares](../middlewares/using-middlewares.md).

> **Versão:** Horse 3.3.16. Units: `Horse.Exception`, `Horse.Exception.Interrupted`, `Horse.Commons`.

## Visão geral

| Situação | O que o cliente recebe | `OnError` dispara? |
|---|---|---|
| `raise EHorseException...` | JSON de erro com o status definido | Não |
| `raise EHorseCallbackInterrupted` | O que já foi enviado (ou nada); cadeia encerrada | Não |
| Qualquer outra exceção, **com** `OnError` | O que o handler de `OnError` enviar | Sim |
| Qualquer outra exceção, **sem** `OnError` | 500 genérico, sem vazar `E.Message` | — |

## `EHorseException`

```pascal
EHorseException = class(Exception)
  constructor Create; reintroduce; overload;
  constructor Create(const AValue: string); reintroduce; overload;
  class function New: EHorseException;
  ...
end;
```

É a exceção de erro do Horse. Quando ela é levantada em um handler ou middleware, o framework a converte em uma **resposta JSON de erro** com o status definido — sem passar pelo `OnError`.

### Construção fluente

```pascal
class function New: EHorseException;
function Error(const AValue: string): EHorseException; overload;
function Status(const AValue: THTTPStatus): EHorseException; overload;
function &Type(const AValue: TMessageType): EHorseException; overload;
function Title(const AValue: string): EHorseException; overload;
function Code(const AValue: Integer): EHorseException; overload;
function Hint(const AValue: string): EHorseException; overload;
function &Unit(const AValue: string): EHorseException; overload;
function Detail(const AValue: string): EHorseException; overload;
function Custom<V>(const AKey: String; AValue: V): EHorseException; overload; // Delphi
function Custom(const AKey: String; AValue: String): EHorseException; overload; // FPC
```

Cada setter devolve a própria exceção, permitindo encadear. Cada um tem também um **getter** sem argumento (`Error: string`, `Status: THTTPStatus`, `&Type: TMessageType`, `Title: string`, `Code: Integer`, `Hint: string`, `&Unit: string`, `Detail: string`).

```pascal
raise EHorseException.New.Status(THTTPStatus.Unauthorized).Error('Bad token');
```

```pascal
raise EHorseException.New
  .Status(THTTPStatus.UnprocessableEntity)
  .Title('Validação falhou')
  .Error('O campo "email" é obrigatório')
  .Hint('Informe um e-mail válido')
  .Code(1001);
```

| Método | Efeito | Padrão |
|---|---|---|
| `New` | Cria a exceção (equivalente a `Create`) | — |
| `Error(AValue)` | Mensagem principal do erro; também define `Exception.Message` | `''` |
| `Status(AValue)` | Status HTTP da resposta | `InternalServerError` (500) |
| `&Type(AValue)` | Tipo da mensagem (`TMessageType`) | `Default` |
| `Title(AValue)` | Título curto do erro | `''` |
| `Code(AValue)` | Código numérico próprio da aplicação | `0` |
| `Hint(AValue)` | Dica de como resolver | `''` |
| `&Unit(AValue)` | Unidade/módulo de origem do erro | `''` |
| `Detail(AValue)` | Detalhe técnico adicional | `''` |
| `Custom(AKey, AValue)` | Campo extra livre no JSON (no Delphi, genérico `<V>`; no FPC, só string) | — |

`&Type` e `&Unit` usam `&` porque `type` e `unit` são palavras reservadas do Pascal.

### `Create` com título

```pascal
constructor Create(const AValue: string); overload;
```

`EHorseException.Create('Título do erro')` cria a exceção com `Title` já preenchido. É um atalho para `New.Title('...')` — o `Error` (mensagem principal) continua vazio até ser definido.

### `ToJSON` / `ToJSONObject`

```pascal
function ToJSON: string; virtual;
function ToJSONObject: TJSONObject; virtual;
```

Serializam a exceção para o JSON de erro. Os campos só entram quando têm valor:

| Campo JSON | Quando aparece |
|---|---|
| `type` | Quando `&Type <> TMessageType.Default` (valor: `'Error'`, `'Warning'` ou `'Information'`) |
| `title` | Quando `Title` não está vazio |
| `code` | Quando `Code <> 0` |
| `error` | **Sempre** (mesmo vazio) |
| `hint` | Quando `Hint` não está vazio |
| `unit` | Quando `&Unit` não está vazio |
| `detail` | Quando `Detail` não está vazio |
| campos de `Custom` | Um par por campo registrado, na raiz do objeto |

Exemplo — `EHorseException.New.Status(THTTPStatus.Unauthorized).Error('Bad token')` produz:

```json
{"error": "Bad token"}
```

com status HTTP 401. E o exemplo com `Title`, `Hint` e `Code` acima produz:

```json
{"title": "Validação falhou", "code": 1001, "error": "O campo \"email\" é obrigatório", "hint": "Informe um e-mail válido"}
```

com status HTTP 422.

### `TMessageType`

```pascal
TMessageType = (Default, Error, Warning, Information);
```

## `EHorseCallbackInterrupted`

```pascal
EHorseCallbackInterrupted = class(Exception) // unit Horse.Exception.Interrupted
```

É a **exceção de controle** do Horse: levantá-la encerra a cadeia de middlewares/handlers **silenciosamente**, sem transformar nada em resposta de erro e **sem disparar o `OnError`**. O que o cliente recebe é o que já foi enviado até aquele ponto — ou nada, se nada foi enviado.

```pascal
Res.Status(THTTPStatus.NoContent);
raise EHorseCallbackInterrupted.Create;
```

Casos típicos:

- **O próprio framework a usa** para os fail-fast: `Res.UpgradeToWebSocket` sem upgrade válido responde 400/501 e levanta `EHorseCallbackInterrupted` para encerrar a cadeia.
- **Middlewares** a usam quando já enviaram a resposta (por exemplo, um 401 de autenticação) e não querem que o handler execute.

Não use `EHorseCallbackInterrupted` para erros de negócio — para isso existe `EHorseException`. A diferença é o que o cliente vê: `EHorseException` produz um JSON de erro com status; `EHorseCallbackInterrupted` não produz nada por si só.

## O que o framework devolve

### `EHorseException` → JSON de erro

A exceção vira a resposta JSON descrita em [`ToJSON`](#tojson-tojsonobject), com o status de `Status(...)`. O `OnError` **não** é chamado.

### Outra exceção → 500 genérico

Qualquer exceção que não seja `EHorseException` nem `EHorseCallbackInterrupted` é tratada como erro interno:

- **Sem `OnError` registrado:** o cliente recebe um **500 genérico**. Desde o PR #631, a mensagem da exceção (`E.Message`) **não vaza** para o cliente — a resposta não inclui detalhes internos.
- **Com `OnError` registrado:** o handler global recebe a exceção e decide o que responder (veja abaixo).

### `EHorseCallbackInterrupted` → silêncio

Encerra a cadeia sem resposta de erro e sem `OnError`, como descrito acima.

## `THorse.OnError` — o handler global de erros

```pascal
class procedure OnError(const ACallback: THorseOnError); static;
```

```pascal
THorseOnError = procedure(const ARequest: THorseRequest; const AResponse: THorseResponse; const AException: Exception);
```

```pascal
procedure MyGlobalErrorHandler(const ARequest: THorseRequest; const AResponse: THorseResponse; const AException: Exception);
begin
  // logar AException, decidir o status e enviar a resposta
  AResponse.Status(THTTPStatus.InternalServerError).Send('{"error":"internal error"}');
end;

THorse.OnError(MyGlobalErrorHandler);
```

Regras do `OnError`:

- **Só dispara para exceções "comuns".** `EHorseException` e `EHorseCallbackInterrupted` **não** disparam o `OnError` — elas já têm tratamento próprio.
- **É fail-safe.** Se o próprio handler de `OnError` levantar uma exceção, o framework não entra em loop: a falha do handler é contida e o cliente recebe o 500 genérico.
- **É global por instância.** Na fachada `THorse`, vale para a instância default; em `THorseInstance`, vale para aquela instância. Veja [THorseInstance](instance.md).
- **Não é substituto do `EHorseException`.** Use `EHorseException` para erros esperados (validação, não autorizado, não encontrado) e deixe o `OnError` para o inesperado: logar, alertar e devolver um 500 seguro.

A âncora do assunto no guia de middlewares é [Manipulador global de erros (`OnError`)](../middlewares/using-middlewares.md#manipulador-global-de-erros-onerror).

## `THTTPStatus`

O enum de status HTTP (`Horse.Commons.pas`, `{$SCOPEDENUMS ON}`), de 100 a 599. Os valores são sempre usados qualificados (`THTTPStatus.NotFound`).

```pascal
THTTPStatus = (
  Continue = 100, SwitchingProtocols = 101, Processing = 102,
  OK = 200, Created = 201, Accepted = 202, NonAuthoritativeInformation = 203,
  NoContent = 204, ResetContent = 205, PartialContent = 206,
  MultiStatus = 207, AlreadyReported = 208, IMUsed = 226,
  MultipleChoices = 300, MovedPermanently = 301, Found = 302, SeeOther = 303,
  NotModified = 304, UseProxy = 305, TemporaryRedirect = 307, PermanentRedirect = 308,
  BadRequest = 400, Unauthorized = 401, PaymentRequired = 402, Forbidden = 403,
  NotFound = 404, MethodNotAllowed = 405, NotAcceptable = 406,
  ProxyAuthenticationRequired = 407, RequestTimeout = 408, Conflict = 409,
  Gone = 410, LengthRequired = 411, PreconditionFailed = 412, PayloadTooLarge = 413,
  RequestURITooLong = 414, UnsupportedMediaType = 415,
  RequestedRangeNotSatisfiable = 416, ExpectationFailed = 417,
  Imateapot = 418, MisdirectedRequest = 421, UnprocessableEntity = 422,
  Locked = 423, FailedDependency = 424, UpgradeRequired = 426,
  PreconditionRequired = 428, TooManyRequests = 429,
  RequestHeaderFieldsTooLarge = 431, ConnectionClosedWithoutResponse = 444,
  UnavailableForLegalReasons = 451, ClientClosedRequest = 499,
  InternalServerError = 500, NotImplemented = 501, BadGateway = 502,
  ServiceUnavailable = 503, GatewayTimeout = 504, HTTPVersionNotSupported = 505,
  VariantAlsoNegotiates = 506, InsufficientStorage = 507, LoopDetected = 508,
  NotExtended = 510, NetworkAuthenticationRequired = 511,
  NetworkConnectTimeoutError = 599);
```

Inclui o clássico **`Imateapot = 418`** (o "I'm a teapot" da RFC 2324) e códigos pouco comuns como `ConnectionClosedWithoutResponse = 444`, `ClientClosedRequest = 499` e `NetworkConnectTimeoutError = 599`.

```pascal
THTTPStatusHelper = record helper for THTTPStatus
  function ToInteger: Integer;
end;
```

`THTTPStatus.NotFound.ToInteger` devolve `404`. O helper tem **só** `ToInteger` — não há `ToString` em `THTTPStatusHelper` no código-fonte.

## Próximos passos

- [Handle Exception](../middlewares/handle-exception.md) — o middleware que converte exceções em JSON de erro no pipeline.
- [Usando middlewares](../middlewares/using-middlewares.md#manipulador-global-de-erros-onerror) — o `OnError` no contexto da cadeia de middlewares.
- [THorseResponse](response.md) — `Status`, `Send` e `Abort` no handler.
- [THorse](thorse.md) — `THorse.OnError` na fachada.

--8<-- "includes/abbreviations.md"
