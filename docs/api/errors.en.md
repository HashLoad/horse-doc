# Errors and HTTP status

This page is the reference for Horse's error model: how to raise a typed error in the handler, what the framework returns to the client in each case, and how the global error handler fits in. The middleware usage guide — including the Handle Exception middleware — is in [Handle Exception](../middlewares/handle-exception.md) and [Using middlewares](../middlewares/using-middlewares.md).

> **Version:** Horse 3.3.16. Units: `Horse.Exception`, `Horse.Exception.Interrupted`, `Horse.Commons`.

## Overview

| Situation | What the client receives | Does `OnError` fire? |
|---|---|---|
| `raise EHorseException...` | Error JSON with the defined status | No |
| `raise EHorseCallbackInterrupted` | Whatever was already sent (or nothing); chain stopped | No |
| Any other exception, **with** `OnError` | Whatever the `OnError` handler sends | Yes |
| Any other exception, **without** `OnError` | Generic 500, without leaking `E.Message` | — |

## `EHorseException`

```pascal
EHorseException = class(Exception)
  constructor Create; reintroduce; overload;
  constructor Create(const AValue: string); reintroduce; overload;
  class function New: EHorseException;
  ...
end;
```

It is Horse's error exception. When it is raised in a handler or middleware, the framework converts it into an **error JSON response** with the defined status — without going through `OnError`.

### Fluent construction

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

Each setter returns the exception itself, so calls can be chained. Each one also has a **getter** with no argument (`Error: string`, `Status: THTTPStatus`, `&Type: TMessageType`, `Title: string`, `Code: Integer`, `Hint: string`, `&Unit: string`, `Detail: string`).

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

| Method | Effect | Default |
|---|---|---|
| `New` | Creates the exception (equivalent to `Create`) | — |
| `Error(AValue)` | Main error message; also sets `Exception.Message` | `''` |
| `Status(AValue)` | HTTP status of the response | `InternalServerError` (500) |
| `&Type(AValue)` | Message type (`TMessageType`) | `Default` |
| `Title(AValue)` | Short error title | `''` |
| `Code(AValue)` | Application-specific numeric code | `0` |
| `Hint(AValue)` | Hint on how to resolve it | `''` |
| `&Unit(AValue)` | Origin unit/module of the error | `''` |
| `Detail(AValue)` | Additional technical detail | `''` |
| `Custom(AKey, AValue)` | Free extra field in the JSON (generic `<V>` in Delphi; string only in FPC) | — |

`&Type` and `&Unit` use `&` because `type` and `unit` are reserved Pascal words.

### `Create` with a title

```pascal
constructor Create(const AValue: string); overload;
```

`EHorseException.Create('Título do erro')` creates the exception with `Title` already filled. It is a shortcut for `New.Title('...')` — the `Error` (main message) stays empty until set.

### `ToJSON` / `ToJSONObject`

```pascal
function ToJSON: string; virtual;
function ToJSONObject: TJSONObject; virtual;
```

They serialize the exception to the error JSON. Fields only appear when they have a value:

| JSON field | When it appears |
|---|---|
| `type` | When `&Type <> TMessageType.Default` (value: `'Error'`, `'Warning'`, or `'Information'`) |
| `title` | When `Title` is not empty |
| `code` | When `Code <> 0` |
| `error` | **Always** (even when empty) |
| `hint` | When `Hint` is not empty |
| `unit` | When `&Unit` is not empty |
| `detail` | When `Detail` is not empty |
| `Custom` fields | One pair per registered field, at the object root |

Example — `EHorseException.New.Status(THTTPStatus.Unauthorized).Error('Bad token')` produces:

```json
{"error": "Bad token"}
```

with HTTP status 401. And the example with `Title`, `Hint`, and `Code` above produces:

```json
{"title": "Validação falhou", "code": 1001, "error": "O campo \"email\" é obrigatório", "hint": "Informe um e-mail válido"}
```

with HTTP status 422.

### `TMessageType`

```pascal
TMessageType = (Default, Error, Warning, Information);
```

## `EHorseCallbackInterrupted`

```pascal
EHorseCallbackInterrupted = class(Exception) // unit Horse.Exception.Interrupted
```

It is Horse's **control exception**: raising it stops the middleware/handler chain **silently**, without turning anything into an error response and **without firing `OnError`**. What the client receives is whatever was already sent up to that point — or nothing, if nothing was sent.

```pascal
Res.Status(THTTPStatus.NoContent);
raise EHorseCallbackInterrupted.Create;
```

Typical cases:

- **The framework itself uses it** for fail-fasts: `Res.UpgradeToWebSocket` without a valid upgrade answers 400/501 and raises `EHorseCallbackInterrupted` to stop the chain.
- **Middlewares** use it when they already sent the response (for example, an authentication 401) and do not want the handler to run.

Do not use `EHorseCallbackInterrupted` for business errors — that is what `EHorseException` is for. The difference is what the client sees: `EHorseException` produces an error JSON with a status; `EHorseCallbackInterrupted` produces nothing by itself.

## What the framework returns

### `EHorseException` → error JSON

The exception becomes the JSON response described in [`ToJSON`](#tojson-tojsonobject), with the status from `Status(...)`. `OnError` is **not** called.

### Any other exception → generic 500

Any exception that is neither `EHorseException` nor `EHorseCallbackInterrupted` is treated as an internal error:

- **With no `OnError` registered:** the client receives a **generic 500**. Since PR #631, the exception message (`E.Message`) **does not leak** to the client — the response includes no internal details.
- **With `OnError` registered:** the global handler receives the exception and decides what to answer (see below).

### `EHorseCallbackInterrupted` → silence

It stops the chain with no error response and no `OnError`, as described above.

## `THorse.OnError` — the global error handler

```pascal
class procedure OnError(const ACallback: THorseOnError); static;
```

```pascal
THorseOnError = procedure(const ARequest: THorseRequest; const AResponse: THorseResponse; const AException: Exception);
```

```pascal
procedure MyGlobalErrorHandler(const ARequest: THorseRequest; const AResponse: THorseResponse; const AException: Exception);
begin
  // log AException, decide the status, and send the response
  AResponse.Status(THTTPStatus.InternalServerError).Send('{"error":"internal error"}');
end;

THorse.OnError(MyGlobalErrorHandler);
```

`OnError` rules:

- **It only fires for "plain" exceptions.** `EHorseException` and `EHorseCallbackInterrupted` do **not** trigger `OnError` — they already have their own handling.
- **It is fail-safe.** If the `OnError` handler itself raises an exception, the framework does not loop: the handler failure is contained and the client receives the generic 500.
- **It is global per instance.** On the `THorse` facade, it applies to the default instance; on `THorseInstance`, it applies to that instance. See [THorseInstance](instance.md).
- **It is not a substitute for `EHorseException`.** Use `EHorseException` for expected errors (validation, unauthorized, not found) and leave `OnError` for the unexpected: logging, alerting, and returning a safe 500.

The anchor for this topic in the middleware guide is [Global error handler (`OnError`)](../middlewares/using-middlewares.md#manipulador-global-de-erros-onerror).

## `THTTPStatus`

The HTTP status enum (`Horse.Commons.pas`, `{$SCOPEDENUMS ON}`), from 100 to 599. Values are always used qualified (`THTTPStatus.NotFound`).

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

It includes the classic **`Imateapot = 418`** (the "I'm a teapot" from RFC 2324) and uncommon codes such as `ConnectionClosedWithoutResponse = 444`, `ClientClosedRequest = 499`, and `NetworkConnectTimeoutError = 599`.

```pascal
THTTPStatusHelper = record helper for THTTPStatus
  function ToInteger: Integer;
end;
```

`THTTPStatus.NotFound.ToInteger` returns `404`. The helper has **only** `ToInteger` — there is no `ToString` on `THTTPStatusHelper` in the source code.

## Next steps

- [Handle Exception](../middlewares/handle-exception.md) — the middleware that converts exceptions into error JSON in the pipeline.
- [Using middlewares](../middlewares/using-middlewares.md#manipulador-global-de-erros-onerror) — `OnError` in the context of the middleware chain.
- [THorseResponse](response.md) — `Status`, `Send`, and `Abort` in the handler.
- [THorse](thorse.md) — `THorse.OnError` on the facade.

--8<-- "includes/abbreviations.md"
