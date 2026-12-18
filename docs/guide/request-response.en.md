---
title: Request and response
type: guide
order: 1
---

# Request and response

Every route callback receives two objects: `Req: THorseRequest` (what the client sent) and `Res: THorseResponse` (what you return). This page is a usage guide — the complete method-by-method reference is in [THorseRequest](../api/request.md) and [THorseResponse](../api/response.md).

```delphi
THorse.Get('/users/:id',
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    Res.Send('User: ' + Req.Params['id']);
  end);
```

## Reading the request body

### Raw body

`Req.Body` returns the body as a string, decoded as UTF-8. Reading is idempotent: repeated reads return the same cached string.

```delphi
THorse.Post('/echo',
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    Res.Send('You sent: ' + Req.Body);
  end);
```

### Typed body (JSON with Jhonson)

Without a JSON middleware, `Req.Body` is just a string. Register [Jhonson](../middlewares/jhonson.md) once at startup and read the body already parsed with `Req.Body<T>`:

```delphi
uses Horse, Horse.Jhonson, System.JSON;

begin
  THorse.Use(Jhonson);

  THorse.Post('/items',
    procedure(Req: THorseRequest; Res: THorseResponse)
    var
      Json: TJSONObject;
    begin
      Json := Req.Body<TJSONObject>;
      Res.Send('Got: ' + Json.GetValue('name').Value);
    end);

  THorse.Listen(9000);
end.
```

Jhonson also owns serialisation on the way out: `Res.Send<TJSONObject>(Json)` sends the object as JSON and frees it afterwards.

> In Lazarus, `TJSONObject` is the one from `fpjson`, not from `System.JSON`: use `Json.Find('name').AsString` instead of `Json.GetValue('name').Value`.

## Parameters, query, headers and cookies

`Params`, `Query`, `Headers` and `Cookie` all return the same type, `THorseCoreParam` — a dictionary-like accessor:

```delphi
THorse.Get('/search/:type',
  procedure(Req: THorseRequest; Res: THorseResponse)
  var
    Limit: Integer;
  begin
    if not TryStrToInt(Req.Query['limit'], Limit) then
      Limit := 10;

    Res.Send(Format('Searching %s, limit %d, by %s',
      [Req.Params['type'], Limit, Req.Headers['X-User']]));
  end);
```

| Accessor | What it returns |
| --- | --- |
| `Req.Params['id']` | Route parameter (`/users/:id`) |
| `Req.Query['name']` | Query string (`/search?name=Horse`) |
| `Req.Headers['X-User']` | Request header (case-insensitive lookup) |
| `Req.Cookie['session']` | Cookie sent in the `Cookie:` header |

Rules that apply to all of them:

- The `Items['key']` indexer returns `''` when the key does not exist.
- `TryGetValue('key', Value)` returns `False` when the key is absent — use it to tell "absent" apart from "empty".
- Query and form values arrive already decoded (URL-decoding). Do not decode them again in your handler: `?v=100%25` returns `100%` on the first and on later reads.
- Cookie values containing `=` (base64, JWT) are preserved in full — the parser splits on the first `=` only.

Other useful accessors: `Req.Method` (the raw verb, such as `'GET'` or `'OPTIONS'`), `Req.MethodType` (the enum form), `Req.PathInfo` (the decoded path), `Req.Host`, `Req.ContentType` and `Req.RemoteAddr`.

## File uploads (`ContentFields`)

`multipart/form-data` and `application/x-www-form-urlencoded` requests populate `Req.ContentFields`. Text fields are read with `Field('name').AsString`; files with `Field('file').AsStream`:

```delphi
THorse.Post('/upload',
  procedure(Req: THorseRequest; Res: THorseResponse)
  var
    Stream: TStream;
  begin
    Stream := Req.ContentFields.Field('file').AsStream;
    Stream.SaveToFile('uploaded.bin');
    Res.Send('Saved ' + IntToStr(Stream.Size) + ' bytes');
    // Do not Free the stream: THorseRequest manages its ownership.
  end);
```

**Do not free the stream.** On the Indy path, `THorseRequest` owns it; on the CrossSocket path, the stream is a non-owning reference into the socket buffer. If you need the content after the request ends, copy it into a `TMemoryStream` of your own.

> In Lazarus, `TStream.SaveToFile` does not exist in FPC: copy the content manually with a `TFileStream` and `CopyFrom(Stream, Stream.Size)`.

## Per-request session and services

`Req.Session<T>` stores an object attached to the request — this is how middlewares such as [horse-jwt](../middlewares/horse-jwt.md) hand the token payload to the handler:

```delphi
LClaims := Req.Session<TJWTClaims>;
```

`Req.Services` is the request's dependency-injection container: register services with `Add` (a direct instance) or `AddFactory` (lazy creation) and resolve them with `Resolve`. The lifecycle is tied to the request and disposal is automatic. See [Dependency injection](dependency-injection.md).

## Sending the response

`Res` is fluent: almost every method returns the `THorseResponse` itself, so you can chain calls.

### Text and status

```delphi
Res.ContentType('text/plain').Send('hello');
```

The default status is `200`. Change it with `Res.Status`, by number or with the `THTTPStatus` enum (unit `Horse.Commons`):

```delphi
Res.Status(THTTPStatus.BadRequest)
   .ContentType('application/json')
   .Send('{"error":"missing field"}');
```

`Res.Status` with no argument reads the current status (`Res.Status: Integer`).

### JSON

With Jhonson registered, send objects directly:

```delphi
uses System.JSON;

var Json := TJSONObject.Create;
Json.AddPair('ok', TJSONBool.Create(True));
Res.Send<TJSONObject>(Json);   // Jhonson serialises and frees
```

### Redirect

```delphi
Res.RedirectTo('/login');
```

By default `RedirectTo` answers **303 See Other** with the `Location` header. To choose another status, pass it as a second argument: `Res.RedirectTo('/new', THTTPStatus.MovedPermanently)` (301).

### Files

```delphi
// Shown in the browser (Content-Disposition: inline)
Res.SendFile('public/manual.pdf');

// Forces the download (Content-Disposition: attachment)
Res.Download('reports/2026-05.pdf');

// Serves ready-made HTML (SendFile with Content-Type text/html)
Res.Render('public/index.html');
```

`SendFile` and `Download` also accept a stream (`Res.Download(LStream, 'export.csv', 'text/csv')`) and an explicit `Content-Type` as a second parameter. Horse takes ownership of the stream and frees it after copying the content. The full guide is in [Static files](../static-files.md).

### Headers

```delphi
Res.AddHeader('X-Rate-Limit-Remaining', '47').Send('ok');
Res.RemoveHeader('X-Obsolete');
```

## Typed cookies

`Res.Cookie(name, value)` adds an RFC 6265 cookie and returns a `THorseCookie` for fluent attribute setting. Each cookie becomes its own `Set-Cookie` header — you can set several in one response:

```delphi
uses Horse.Core.Cookie;   // for TSameSite (ssStrict / ssLax / ssNone)

Res.Cookie('sid', SessionId)
   .Path('/')
   .HttpOnly(True)
   .Secure(True)
   .SameSite(ssLax)
   .MaxAge(3600);

Res.Cookie('theme', 'dark');   // a second cookie → a second Set-Cookie line
```

| Attribute | Method |
| --- | --- |
| `Path` / `Domain` | `.Path('/')`, `.Domain('example.com')` |
| `Expires` (UTC) | `.Expires(EncodeDate(2030, 1, 1))` |
| `Max-Age` (seconds) | `.MaxAge(3600)` |
| `Secure` / `HttpOnly` | `.Secure(True)`, `.HttpOnly(True)` |
| `SameSite` | `.SameSite(ssStrict \| ssLax \| ssNone)` |

**Validation:** the name must be a token and neither name nor value may contain control characters, CR/LF or `;` — invalid input raises `EHorseException`. Validation applies only to the typed API; the legacy `Res.AddHeader('Set-Cookie', ...)` path is unchanged (but holds only **one** cookie, since it goes through the header map).

**Provider notes:** on **Indy** (Delphi), `Max-Age` is not representable (`TWebResponse.Cookies` does not have it) — use `.Expires()`; `HttpOnly` requires Delphi 10.2+ and `SameSite` requires Delphi 11+. CrossSocket and mORMot emit every attribute.

## Errors with `EHorseException`

Raising `EHorseException` inside a callback short-circuits the response and the framework converts it into a JSON error response:

```delphi
uses Horse.Exception;

THorse.Get('/secret',
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    if Req.Headers['X-Auth'] <> 'secret' then
      raise EHorseException.New.Status(THTTPStatus.Unauthorized).Error('Bad token');
    Res.Send('welcome');
  end);
```

The API is fluent: `EHorseException.New.Error('...').Status(...).Title(...).Code(...).Hint(...).Unit(...).Detail(...).Custom(...)`. Any other uncaught exception becomes a **500** with a generic body (the original message does not leak to the client when no `OnError` is registered). To intercept exceptions globally, register the [Handle Exception](../middlewares/handle-exception.md) middleware or `THorse.OnError` — see [Errors and HTTP status](../api/errors.md).

## Provider notes

Most application code never needs to think about the transport. The exceptions:

- **Body ownership on CrossSocket:** `Req.Body<TStream>` returns a non-owning reference into the receive buffer. Never `Free` it. If you need the stream after the request returns, copy it into a `TMemoryStream` you own. This does not apply to Indy — Indy gives you its own owned stream.
- **Body ownership on mORMot2:** the provider does not produce a `TStream` body at all — the body arrives buffered as a string, owned by mORMot. `Req.Body: string` is decoded once at request entry and cached, so repeated reads are cheap. Use `Req.Body: string` (text) or `Req.RawWebRequest.Content` (raw bytes) instead of `Req.Body<TStream>`.
- **Concurrency:** Indy runs one thread per connection; CrossSocket dispatches to an IO thread pool; mORMot2 dispatches to its own fixed pool. In every case your handler runs to completion on a single thread, so per-request state is safe. Shared state needs explicit locking (`TCriticalSection`, `TMonitor`).
- **`Req.RawWebRequest` and `Res.RawWebResponse`:** give access to the provider's underlying object (on Indy, `TIdHTTPRequestInfo`; elsewhere, an adapter). Middlewares that need them keep working across every provider — but prefer the `Req`/`Res` API whenever it covers your case.

## See also

- [THorseRequest](../api/request.md) and [THorseResponse](../api/response.md) — the complete reference.
- [Routing](../routing.md) — how to declare the routes that produce these callbacks.
- [Static files](../static-files.md) — `SendFile`, `Download` and `Render` in detail.
- [Dependency injection](dependency-injection.md) — `Req.Services` in detail.
- [Errors and HTTP status](../api/errors.md) — `EHorseException` and `OnError`.

--8<-- "includes/abbreviations.md"
