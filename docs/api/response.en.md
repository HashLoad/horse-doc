# THorseResponse

`THorseResponse` is the object that represents the HTTP response inside a handler or middleware. It accumulates status, headers, cookies, and body — and it is the framework that actually sends everything to the client when the handler finishes (or when the stream ends, in the streaming case).

> **Version:** Horse 3.3.16. Unit: `Horse.Response`.

## Overview

| Member | Effect |
|---|---|
| `Send(AContent: string)` | Sends text |
| `Send(AContent: TBytes)` | Sends bytes |
| `Send(AContent: TStream)` | Sends a stream (takes ownership) |
| `Send<T: class>(AContent: T)` | Sends an object (e.g. `TJSONObject` with Jhonson) |
| `SendStream(ACallback)` | Sends in streaming mode (NDJSON/SSE) |
| `Status(AStatus: Integer)` / `Status(AStatus: THTTPStatus)` | Sets the HTTP status |
| `Status: Integer` | Reads the current status |
| `ContentType(AContentType: string)` | Sets the `Content-Type` |
| `AddHeader(AName, AValue)` | Adds a header |
| `RemoveHeader(AName)` | Removes a header |
| `Cookie(AName, AValue): THorseCookie` | Creates a typed cookie |
| `AddCookie(ACookie)` | Adds a cookie to the response |
| `RedirectTo(ALocation)` / `RedirectTo(ALocation, AStatus)` | Redirects (default 303) |
| `SendFile(AFileName)` / `SendFile(AFileStream, ...)` | Sends a file inline |
| `Download(AFileName)` / `Download(AFileStream, ...)` | Sends a file as an attachment |
| `Render(AFileName)` / `Render(AFileStream, ...)` | Sends a file as `text/html` |
| `Content: TObject` / `Content(AContent: TObject)` | Content slot for middlewares |
| `RawWebResponse` | Raw provider response |
| `UpgradeToWebSocket(AOnConnect)` | Upgrades to WebSocket |
| `Abort` / `Aborted` | Stops the chain without an error |
| `IsStreaming: Boolean` | `True` while streaming |

Almost every method is **fluent** and returns `THorseResponse`, so calls can be chained. The narrative guide with examples is in [Request and response](../guide/request-response.md).

## Sending the body — `Send`

```pascal
function Send(const AContent: string): THorseResponse; overload; virtual;
function Send(const AContent: TBytes): THorseResponse; overload; virtual;
function Send(const AContent: TStream): THorseResponse; overload; virtual;
function Send<T: class>(AContent: T): THorseResponse; overload;
```

| Overload | Effect |
|---|---|
| `Send(string)` | Sends text (UTF-8). The most common form |
| `Send(TBytes)` | Sends raw bytes |
| `Send(TStream)` | Copies the stream content into an internal slot; default `Content-Type` `application/octet-stream`; **takes ownership** of the stream |
| `Send<T>` | When `T` is a `TStream`, behaves like `Send(TStream)`; for other types, it stores the object in the `Content` slot for the responsible middleware (Jhonson serializes `TJSONObject`) |

```pascal
Res.Send('pong');
Res.Send(TEncoding.UTF8.GetBytes('{"ok":true}'));
Res.Send<TJSONObject>(Json);
```

**`Send('')` on Indy sends an empty body.** Without Horse's handling, Indy would answer an empty body with a page it generates itself (`<HTML><BODY><B>200 OK</B></BODY></HTML>`) and overwrite the `Content-Type`. `Send('')` uses an empty stream from the buffer pool, so the client receives status 200 with an empty body and the `Content-Type` you defined. See [Memory buffer pool](../guide/memory-buffer-pool.md).

**Stream ownership.** `Send(TStream)`, `SendFile`, `Download`, and `Render` take ownership of the stream they receive: **do not `Free` it after handing it to the response**. The framework frees it at the end of the request.

## Streaming — `SendStream`

```pascal
function SendStream(const ACallback: THorseStreamProc): THorseResponse; overload;
function SendStream(const ACallback: THorseStreamAnonProc): THorseResponse; overload;
```

Sends the response in parts, through an `IHorseStreamWriter` (`Write` string/`TBytes`, `Flush`, `Close`, `IsConnected`). It is the NDJSON and SSE mechanism. The usage guide is in [Streaming (NDJSON and SSE)](../guide/streaming.md) and the writer reference in [Streaming (API)](streaming.md).

```pascal
Res.ContentType('application/x-ndjson; charset=utf-8');
Res.SendStream(
  procedure(const AWriter: IHorseStreamWriter)
  begin
    AWriter.Write(LJSON);
  end);
```

- **With no factory registered, `SendStream` raises an exception** (`'Nenhum provedor de streaming registrado.'`): streaming depends on a factory registered by the provider.
- **While `IsStreaming` is `True`, compression and logging middlewares are bypassed** — the stream content does not go through them.
- **Chunked only on HTTP/1.1.** On HTTP/2 and HTTP/3 there is no `Transfer-Encoding`; Indy always sends streams chunked.

## Status — `Status`

```pascal
function Status(const AStatus: Integer): THorseResponse; overload; virtual;
function Status(const AStatus: THTTPStatus): THorseResponse; overload; virtual;
function Status: Integer; overload; virtual;
```

- `Status(404)` or `Status(THTTPStatus.NotFound)` set the status and return the response for chaining. Prefer `THTTPStatus` — the code reads better and the compiler checks the value. The full list is in [Errors and HTTP status](errors.md).
- `Status` with no argument returns the current status as an `Integer`. **The default is 200** (`THTTPStatus.OK`).

```pascal
Res.Status(THTTPStatus.BadRequest).ContentType('application/json')
  .Send('{"error":"missing field"}');
```

## Content-Type — `ContentType`

```pascal
function ContentType(const AContentType: string): THorseResponse; virtual;
```

Sets the response `Content-Type`. When the content is a JSON object sent through Jhonson, the middleware sets the type; when you send a string or bytes, set it explicitly — the `Send(TStream)` default is `application/octet-stream`.

## Headers — `AddHeader` / `RemoveHeader`

```pascal
function AddHeader(const AName, AValue: string): THorseResponse; virtual;
function RemoveHeader(const AName: string): THorseResponse; virtual;
```

- `AddHeader` adds (or replaces) a response header.
- `RemoveHeader` removes a previously added header — useful for middlewares that need to undo a header set by another middleware or by the framework.

```pascal
Res.AddHeader('Cache-Control', 'no-cache');
Res.AddHeader('Connection', 'keep-alive');
Res.RemoveHeader('X-Powered-By');
```

## Cookies — `Cookie` / `AddCookie`

```pascal
function Cookie(const AName, AValue: string): THorseCookie;
function AddCookie(const ACookie: THorseCookie): THorseResponse;
procedure FlushCookiesToWebResponse;
```

`Cookie('sid', SessionId)` creates a fluent `THorseCookie`; `AddCookie` adds it to the response. The full reference for the typed cookie (RFC 6265 validation, `Expires` in UTC, per-provider limitations) is in [Parameters, cookies and sessions](params.md).

```pascal
Res.Cookie('sid', SessionId).Path('/').HttpOnly(True).Secure(True).SameSite(ssLax).MaxAge(3600);
```

`FlushCookiesToWebResponse` writes the cookies into the provider's raw response — it is called internally by the framework; there is no need to call it in the handler.

## Redirect — `RedirectTo`

```pascal
function RedirectTo(const ALocation: string): THorseResponse; overload; virtual;
function RedirectTo(const ALocation: string; const AStatus: THTTPStatus): THorseResponse; overload; virtual;
```

- `RedirectTo('/login')` redirects with the default status **`303 SeeOther`**.
- The second overload lets you choose the status (for example, `301 MovedPermanently` or `302 Found`).

```pascal
Res.RedirectTo('/login');
Res.RedirectTo('/novo-caminho', THTTPStatus.MovedPermanently);
```

## Files — `SendFile`, `Download`, `Render`

```pascal
function SendFile(const AFileName: string; const AContentType: string = ''): THorseResponse; overload; virtual;
function SendFile(const AFileStream: TStream; const AFileName: string = ''; const AContentType: string = ''): THorseResponse; overload; virtual;
function Download(const AFileName: string; const AContentType: string = ''): THorseResponse; overload; virtual;
function Download(const AFileStream: TStream; const AFileName: string; const AContentType: string = ''): THorseResponse; overload; virtual;
function Render(const AFileName: string): THorseResponse; overload; virtual;
function Render(const AFileStream: TStream; const AFileName: string): THorseResponse; overload; virtual;
```

| Method | Effect |
|---|---|
| `SendFile` | Sends the file inline (the browser tries to display it) |
| `Download` | Sends the file as an attachment (`Content-Disposition: attachment` — the browser downloads it) |
| `Render` | Same as `SendFile`, with `Content-Type: text/html` |

```pascal
Res.Download('reports/2026-05.pdf');
Res.SendFile('public/index.html', 'text/html');
Res.Render('templates/home.html');
```

- **An empty `AContentType`** means "discover it from the extension" (via `THorseMimeTypes.GetFileType`).
- **The `TStream` overloads take ownership of the stream** — do not `Free` it afterwards.
- The static files guide is in [Static files](../static-files.md).

## Content slot — `Content`

```pascal
function Content: TObject; overload; virtual;
function Content(const AContent: TObject): THorseResponse; overload; virtual;
```

A generic slot where middlewares store the object to be sent — this is how Jhonson receives the `TJSONObject` from `Res.Send<TJSONObject>` and serializes it. In direct handler use, prefer `Send`; `Content` is middleware infrastructure.

## Raw response — `RawWebResponse`

```pascal
function RawWebResponse: TWebResponse / TResponse; virtual;
```

Returns the underlying provider response object (`TWebResponse` in Delphi, `TResponse` in FPC). The same rule as `Req.RawWebRequest` applies: avoid it — it couples the code to the provider. Use it only when the public `Res` API does not cover the case.

## WebSocket — `UpgradeToWebSocket`

```pascal
function UpgradeToWebSocket(const AOnConnect: TOnWebSocketConnect): IHorseWebSocketConnection;
```

Upgrades the connection to WebSocket and returns the connection (`IHorseWebSocketConnection`). Failure behavior is fast and silent:

- When the request is **not** a WebSocket upgrade (`Req.IsWebSocket = False`), it answers **400** and raises `EHorseCallbackInterrupted`.
- When **no upgrader** is registered (the provider does not support WebSocket), it answers **501** and raises `EHorseCallbackInterrupted`.

The usage guide is in [WebSocket](../guide/websocket.md) and the type reference in [WebSocket (API)](websocket.md).

## Interruption — `Abort` / `Aborted`

```pascal
function Abort: THorseResponse; virtual;
property Aborted: Boolean;
```

`Abort` stops the chain **without an error**: the next middlewares and the handler do not run, and no exception is raised. `Aborted` tells whether the response has already been aborted. It is the clean way to end a request inside a middleware that already sent the response — different from `EHorseCallbackInterrupted`, which is the control exception for the same purpose (see [Errors and HTTP status](errors.md)).

```pascal
if not Autorizado then
begin
  Res.Status(THTTPStatus.Unauthorized).Send('unauthorized');
  Res.Abort;
  Exit;
end;
Next;
```

## Streaming in progress — `IsStreaming`

```pascal
property IsStreaming: Boolean;
```

`True` while the response is streaming (after `SendStream`). Compression and logging middlewares check this property to bypass themselves.

## Other properties

| Property | Effect |
|---|---|
| `CustomHeaders` | Custom response headers |
| `RepeatHeaders` | Headers that may repeat |
| `Cookies` | Response cookie list |
| `BodyText` | Accumulated text body |
| `ContentStream` | Response content stream |
| `CSContentType` | Internal `Content-Type` |
| `BodyBytes` | Body as bytes |

These are inspection and infrastructure properties — in normal use, the handler works with the fluent methods above.

## Next steps

- [THorseRequest](request.md) — what the handler can read from the request.
- [Request and response](../guide/request-response.md) — the narrative guide with examples.
- [Errors and HTTP status](errors.md) — how to raise `EHorseException` and what the framework returns.
- [Static files](../static-files.md) — `SendFile`, `Download`, and `Render` in context.

--8<-- "includes/abbreviations.md"
