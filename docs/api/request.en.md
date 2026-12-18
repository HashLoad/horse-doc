# THorseRequest

`THorseRequest` is the object that represents the HTTP request inside a handler or middleware. It is created by the framework for each request, lives only for its duration, and is destroyed at the end. It is how the handler reads the body, the parameters, the headers, the cookies, and the services registered for that request.

> **Version:** Horse 3.3.16. Unit: `Horse.Request`.

## Overview

| Member | Effect |
|---|---|
| `Body: string` | Raw request body (UTF-8, cached) |
| `Body<T: class>: T` | Body parsed as an object (e.g. `TJSONObject` with Jhonson) |
| `Body(ABody: TObject; AOwnsBody = True)` | Sets the body (for middlewares) |
| `Session<T: class>: T` | Typed session of the request |
| `Session(ASession: TObject; AOwnsSession = False)` | Sets the session (for middlewares) |
| `Headers: THorseCoreParam` | Headers (case-insensitive) |
| `Query: THorseCoreParam` | Query string parameters |
| `Params: THorseCoreParam` | Route parameters (`:id`) |
| `Cookie: THorseCoreParam` | Request cookies |
| `ContentFields: THorseCoreParam` | Form fields (urlencoded and multipart) |
| `Sessions: THorseSessions` | Request session map |
| `MethodType: TMethodType` | Verb as an enum |
| `Method: string` | Raw verb (`'OPTIONS'`, `'TRACE'`...) |
| `ContentType: string` | Request `Content-Type` |
| `Host: string` | Request host |
| `PathInfo: string` | Decoded path |
| `RawPathInfo: string` | Path without decoding (with `%`-encoding) |
| `RawWebRequest: TWebRequest / TRequest` | Raw provider request |
| `RemoteAddr: string` | Remote address (client or proxy IP) |
| `IsWebSocket: Boolean` | `True` when the request is a WebSocket upgrade |
| `WebSocketKey: string` | `Sec-WebSocket-Key` handshake key |
| `SetWebSocketUpgrade(AValue: Boolean)` | Marks the request as an upgrade (RFC 8441) |
| `MatchedRoute: string` | Route resolved by the router |
| `State: TObjectDictionary<string, TObject>` | Thread-safe state between hooks |
| `Services: THorseRequestContext` | Request DI container |
| `Arena: THorseArenaAllocator` | 64 KB arena for zero-allocation |
| `GetPathSegments: TArray<THorseBufferSlice>` | Path segments (internal infrastructure) |
| `DecodePathParam(AValue: string): string` | Decodes a route parameter |

The narrative guide with usage examples is in [Request and response](../guide/request-response.md).

## Body — `Body`

```pascal
function Body: string; overload; virtual;
function Body<T: class>: T; overload;
function Body(const ABody: TObject; AOwnsBody: Boolean = True): THorseRequest; overload; virtual;
```

- **`Body: string`** returns the raw body, decoded as UTF-8. Reading is **cached and idempotent**: calling `Body` several times does not re-read the stream and always returns the same value.
- **`Body<T>`** returns the body parsed as an object. Parsing is done by the middleware responsible for the format — for JSON, that is [Jhonson](../middlewares/jhonson.md). **Without Jhonson, `Req.Body` is just a string**: `Req.Body<TJSONObject>` does not work without it.
  ```pascal
  Json := Req.Body<TJSONObject>;
  Res.Send('Got: ' + Json.GetValue('name').Value);
  ```
- **`Body(ABody, AOwnsBody)`** is the setter, for middlewares that transform the body before the handler (for example, decrypting the payload in the `preParsing` hook). With `AOwnsBody = True` (the default), the request takes ownership of the object and frees it at the end.

**Body ownership per provider.** In most providers, the body belongs to the request and can be safely read in the handler. In high-performance providers (CrossSocket, mORMot), the body buffer may belong to the provider — read the body inside the handler and do not keep a reference to it after the request ends.

## Session — `Session<T>` and `Sessions`

```pascal
function Session<T: class>: T; overload;
function Session(const ASession: TObject; AOwnsSession: Boolean = False): THorseRequest; overload; virtual;
function Sessions: THorseSessions; virtual;
```

- **`Session<T>`** returns the typed session registered for the request, or `nil` when there is none. It is the mechanism middlewares use to pass data to the handler — the most common case is [horse-jwt](../middlewares/horse-jwt.md), which registers the claims:
  ```pascal
  LClaims := Req.Session<TJWTClaims>;
  ```
- **`Session(ASession, AOwnsSession)`** registers the session. Note the different default from `Body`: here `AOwnsSession` is `False` by default — the request does **not** take ownership unless you ask for it.
- **`Sessions`** returns the request session map (`THorseSessions`), for when more than one session is registered.

If two middlewares use `Session` with different types, the last registration may hide the previous one — in that case, prefer `Req.Services` (see below).

## Parameters, headers, and cookies

All of them return `THorseCoreParam` — a string-to-string map with access through `Items[]` (the default operator), `TryGetValue`, `ContainsKey`, and `Field`. The `THorseCoreParam` reference is in [Parameters, cookies and sessions](params.md).

```pascal
function Headers: THorseCoreParam; virtual;
function Query: THorseCoreParam; virtual;
function Params: THorseCoreParam; virtual;
function Cookie: THorseCoreParam; virtual;
function ContentFields: THorseCoreParam; virtual;
```

| Member | Content | Example |
|---|---|---|
| `Headers` | HTTP headers, **case-insensitive** | `Req.Headers['X-Api-Key']` |
| `Query` | Query string parameters (`?name=...`) | `Req.Query['name']` |
| `Params` | Route parameters (`:id`) | `Req.Params['id']` |
| `Cookie` | Cookies sent by the client | `Req.Cookie['sid']` |
| `ContentFields` | Urlencoded and multipart form fields | `Req.ContentFields.Field('file').AsStream` |

```pascal
THorse.Get('/users/:id',
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    Res.Send('User: ' + Req.Params['id']);
  end);

THorse.Get('/search',
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    Res.Send('Looking for ' + Req.Query['name'] + ' in ' + Req.Query['category']);
  end);
```

- **A missing parameter returns `''`.** `Req.Params['id']` on a route without `:id` raises no exception — it returns an empty string. Use `TryGetValue` or `ContainsKey` when absence must be distinguished from an empty value.
- **Multipart upload.** The file field is reached through `Field('file').AsStream`. **Do not `Free` the stream**: it belongs to `THorseRequest`, which manages it.
  ```pascal
  Stream := Req.ContentFields.Field('file').AsStream;
  Stream.SaveToFile('uploaded.bin');
  ```

## Method, content type, host, and path

```pascal
function MethodType: TMethodType; virtual;
function Method: string; virtual;
function ContentType: string; virtual;
function Host: string; virtual;
function PathInfo: string; virtual;
function RawPathInfo: string; virtual;
```

- **`MethodType`** returns the verb as an enum (`TMethodType = (mtAny, mtGet, mtPut, mtPost, mtHead, mtDelete, mtPatch, mtQuery)`). Unmapped verbs fall back to `mtAny`.
- **`Method`** returns the raw verb as a string (`'OPTIONS'`, `'TRACE'`...), even when there is no matching enum value. Use `Method` when you need the literal verb, and `MethodType` when you need to compare against the enum.
- **`ContentType`** returns the request `Content-Type`.
- **`Host`** returns the request host.
- **`PathInfo`** returns the already decoded path (`/usuários` from `/usu%C3%A1rios`).
- **`RawPathInfo`** returns the path **without decoding**, with the `%`-encoding intact. Use it when you need the path exactly as it arrived (logs, signatures, manual routing).

## Raw request and remote address

```pascal
function RawWebRequest: TWebRequest / TRequest; virtual;
function RemoteAddr: string; virtual;
```

- **`RawWebRequest`** returns the underlying provider request object (`TWebRequest` in Delphi, `TRequest` in FPC). Avoid using it: it couples the code to the provider and breaks the neutrality middlewares must keep. Almost everything you need is in `Req` — use `RawWebRequest` only when there is no alternative.
- **`RemoteAddr`** returns the remote address of the connection. **Behind a reverse proxy, it is the proxy IP**, not the client IP — read the `X-Forwarded-For` header in that case. See [HTTPS and TLS](../guide/ssl-tls.md).

## WebSocket

```pascal
function IsWebSocket: Boolean; virtual;
function WebSocketKey: string; virtual;
procedure SetWebSocketUpgrade(const AValue: Boolean); virtual;
```

- **`IsWebSocket`** tells whether the request is a WebSocket upgrade (headers `Upgrade: websocket` + `Connection: Upgrade` present).
- **`WebSocketKey`** returns the `Sec-WebSocket-Key` handshake key, used to compute the response `Sec-WebSocket-Accept`.
- **`SetWebSocketUpgrade`** marks the request as an upgrade for the **HTTP/2 extended CONNECT (RFC 8441)**, where the classic upgrade headers are absent. It is a low-level mechanism; in normal use, `Res.UpgradeToWebSocket` already checks `IsWebSocket` for you.

The usage guide is in [WebSocket](../guide/websocket.md) and the type reference in [WebSocket (API)](websocket.md).

## Resolved route — `MatchedRoute`

```pascal
property MatchedRoute: string;
```

The route the router resolved for this request (for example, `/users/:id` — the pattern, not the concrete path `/users/42`). It is filled in **after routing**, so it is only available from the `preValidation` hook onward, and in the handler. It is useful for logs and metrics with controlled cardinality: recording `MatchedRoute` instead of `PathInfo` avoids one series per user ID.

## State between hooks — `State`

```pascal
property State: TObjectDictionary<string, TObject>;
```

A thread-safe dictionary for passing state between the lifecycle hooks (`onRequest`, `preParsing`, `preValidation`, `onSend`, `onResponse`) and the handler, within the same request. The dictionary owns the values (`doOwnsValues`): added objects are freed at the end of the request.

```pascal
// in the onRequest hook
Req.State.Add('request_start', TObject(...)); // value owned by the dictionary

// in the onResponse hook or in the handler
LStart := Req.State['request_start'];
```

## Dependency injection — `Services`

```pascal
property Services: THorseRequestContext;
```

The request DI container, with a lifecycle tied to it: whatever is registered here is disposed automatically at the end of the request. The full reference is in [Dependency injection](../guide/dependency-injection.md).

```pascal
Req.Services.Add(TMyService, TMyService.Create);
LService := TMyService(Req.Services.Resolve(TMyService));
```

## Arena — `Arena`

```pascal
property Arena: THorseArenaAllocator;
```

A 64 KB arena for short-lived allocations inside the request (zero-allocation infrastructure of the router and the providers). It is an internal detail: normal use — handlers and middlewares — never needs to touch it. See [Internals and advanced topics](internals.md).

## Infrastructure members

These members exist for the router and the providers; they are not part of typical handler and middleware use.

| Member | Effect |
|---|---|
| `GetPathSegments: TArray<THorseBufferSlice>` | Path segments, as slices of the buffer (zero-allocation) |
| `DecodePathParam(const AValue: string): string` | Decodes a route parameter (`%`-decoding) |
| `Populate(AMethod, AMethodType, APath, AContentType, ARemoteAddr)` | Fills the request from provider data |
| `PopulateCookiesFromHeader(ACookieHeader)` | Parses the `Cookie` header into `Cookie` |
| `SetBodyString(AValue)` / `SetCSRawWebRequest(...)` | Internal setters used by the providers |
| `Clear` | Clears the request for reuse |

## Next steps

- [THorseResponse](response.md) — what the handler returns.
- [Request and response](../guide/request-response.md) — the narrative guide with examples.
- [Parameters, cookies and sessions](params.md) — the `THorseCoreParam` and `THorseCookie` reference.
- [Errors and HTTP status](errors.md) — how to raise `EHorseException` in the handler.

--8<-- "includes/abbreviations.md"
