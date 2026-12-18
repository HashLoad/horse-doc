---
title: Writing middlewares
type: iniciante
order: 1
---

# Writing middlewares

If you need a middleware only for your own application, a procedure in the project itself solves it. If you are going to publish the middleware for others to use, it is worth following the pattern on this page: provider-neutral, multi-compiler, thread-safe, configurable, and installable via Boss.

> The complete authoring guide — with all details and examples — lives in the Horse repository: [Writing a Middleware (pt-BR)](https://github.com/HashLoad/horse/blob/master/doc/writing-middleware.pt-BR.md). This page is the practical version of it.

## The minimal skeleton

A middleware is a procedure with the signature below. Note the type of `Next`: `TProc` in Delphi, `TNextProc` in Lazarus/FPC.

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
      // before — inspect/change Req, validate, fail fast
      try
        Next();
      finally
        // after — inspect/change Res, clean up state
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
      // before — inspect/change Req, validate, fail fast
      try
        Next();
      finally
        // after — inspect/change Res, clean up state
      end;
    end;

    end.
    ```

The `try / finally` is the canonical form: the `finally` code sees the final status of the response whether the handler finished well, failed, or interrupted the chain. Use it whenever you need both phases (before and after).

To use the middleware, register it before the routes:

```delphi
THorse.Use(MyMiddleware);
```

## Adding configuration

Three patterns, from simplest to most complete. Choose the lightest one that covers your case.

### No configuration — direct procedure

For middlewares without options (a logger, for example), pass the procedure directly:

```delphi
THorse.Use(MyMiddleware);
```

### Configuration record + factory function

For middlewares where most users take the defaults and few want to change something:

```delphi
type
  TMyConfig = record
    Threshold: Integer;
    Verbose: Boolean;
    class function Default: TMyConfig; static;
  end;

function MyMiddleware: THorseCallback; overload; // uses the defaults
function MyMiddleware(const AConfig: TMyConfig): THorseCallback; overload;
```

Usage:

```delphi
THorse.Use(MyMiddleware); // defaults
THorse.Use(MyMiddleware(TMyConfig.Default)); // customized
```

### Static class with a `.New` factory

For middlewares with relevant state (rate-limit buckets, connection pools):

```delphi
type
  TMyMiddleware = class
  public
    class function New: THorseCallback; overload;
    class function New(const AConfig: TMyConfig): THorseCallback; overload;
  end;

THorse.Use(TMyMiddleware.New);
```

The factory returns a `THorseCallback` — the caller passes that value to `THorse.Use(...)`.

**Avoid unit global variables for configuration.** Process-wide state, shared by every consumer of the package, is the cause of most bugs in third-party middlewares (horse-cors, for example, used this pattern — and that is why it was not possible to run two Horse servers with different CORS policies in the same process). Capture the configuration inside the closure, with a record or a class.

## Per-request state vs. shared state

| Type of state | Where it lives | Safe? |
| -------------- | --------- | ------- |
| Parsed body | `Req.Body(AObject)` — Horse owns it and frees it | Yes |
| Value computed for the handler | Field in a record stored in `Req.Body<T>`, or a variable captured in the closure | Yes |
| Counter, cache, registry | `class var` or unit variable | Only with a lock |

To pass a value to the next middleware or to the handler, the cleanest path is to use `Req.Body<T>` when it makes sense semantically, or to write the value into a response header that the next middleware reads.

## Thread safety

Handlers run on different threads depending on the provider:

| Provider | Where handlers run |
| -------- | ---------------------- |
| Indy (Delphi default) | One Indy thread per connection |
| `fphttpserver` (FPC default) | One thread per connection |
| CrossSocket | IO threads (fixed pool) or worker threads |
| mORMot2 | Fixed thread pool of `THttpServer` (default 32) |
| Apache / ISAPI / CGI | Host thread |

On every provider, **a single request runs on a single thread from start to finish** — inside one request you do not need locks. But state shared between requests needs explicit protection (`TCriticalSection`, `TMonitor`, `TThreadList`, etc.). Even an `Inc(Counter)` on a shared variable is not atomic on the hot path.

Practical rule: every `class var` or unit variable your middleware creates needs an explicit guard. For high-frequency counters, prefer atomic operations (`TInterlocked.Increment` in Delphi, `InterlockedIncrement` in FPC).

## Interrupting the chain cleanly

Two ways to end the chain early.

### Answer and exit without calling `Next()`

The clearest for "auth failed" / "rate limit reached":

```delphi
if Req.Headers['X-Api-Key'] <> SECRET then
begin
  Res.Status(THTTPStatus.Unauthorized).Send('bad key');
  Exit; // the chain stops here; the handler does not run
end;
Next();
```

### Raise `EHorseCallbackInterrupted`

The right choice when you are inside a `try / except` in your own code and need to unwind cleanly, or when a helper already prepared the response and only the chain break is missing:

```delphi
uses
  Horse.Exception.Interrupted;

begin
  Res.Status(THTTPStatus.NoContent);
  raise EHorseCallbackInterrupted.Create;
end;
```

**Never catch `EHorseCallbackInterrupted` in a generic `on E: Exception`** — let it rise. The Horse pipeline treats it explicitly as a normal end-of-chain signal. A generic catch turns every short-circuit into an "error" in the log.

## Order dependency

If your middleware depends on another one having run before, document that prominently at the top of the unit:

```delphi
unit Horse.Middleware.MyValidator;

{
  REQUIRES: Horse.Jhonson MUST be registered BEFORE this middleware,
  because we read Req.Body<TJSONObject>, which Jhonson fills in.

  RECOMMENDED order:
    THorse.Use(HandleException); // outermost
    THorse.Use(Logger);
    THorse.Use(Jhonson);
    THorse.Use(MyValidator); // here
    THorse.Use(JWT(SECRET));
}
```

The typical chain among the official middlewares is:

```text
HandleException -> Logger -> CORS -> Jhonson -> JWT -> (your middleware) -> Routes
```

If you swap that order, strange things happen — for example, a `Logger` registered *after* the route may not see the final status; a `Jhonson` registered *after* the JWT makes the JWT not see the parsed body. If your middleware has no order dependency, say so explicitly: "order independent" reassures whoever will use it.

## Provider neutrality — the critical point

This is where most third-party middlewares break. **Avoid these antipatterns:**

### Do not cast `Req.RawWebRequest` to a specific class

```delphi
// DON'T do this — breaks on CrossSocket, FPC, Apache, ISAPI...
LIndyReq := Req.RawWebRequest as TIdHTTPAppRequest;
LIndyReq.PostStream.Position := 0;
```

`Req.RawWebRequest` is `TWebRequest` (Delphi) or `TRequest` (FPC), and the concrete class varies by provider: Indy delivers `TIdHTTPAppRequest`; CrossSocket, `TCrossSocketWebRequest`; Apache, `TApacheRequest`. Any cast ties your middleware to a single provider.

### Do not assume a specific library underneath

```delphi
// DON'T — assumes Indy and its body parsing
LField := Req.RawWebRequest.Files.Items[0].FieldName;
```

Use `Req.ContentFields` — the Horse API, provider-neutral.

### In practice: stay on the `THorseRequest` / `THorseResponse` API

| What you want | Use |
| --------------- | --- |
| HTTP method | `Req.Method` or `Req.MethodType` |
| Path | `Req.PathInfo` |
| Header | `Req.Headers['X-...']` |
| Query string | `Req.Query['name']` |
| Route parameter | `Req.Params['id']` |
| Cookie | `Req.Cookie['session']` |
| Body as string | `Req.Body` |
| Body as a parsed object | `Req.Body<TJSONObject>` (after Jhonson) |
| Client IP | `Req.RawWebRequest.RemoteAddr` (there is no high-level alternative) |

For the response side, `Res.AddHeader` is preferred (Horse keeps its own headers, which the CrossSocket bridge reads).

## Cross-compiler care

### The type of `Next` differs

```delphi
procedure MyMiddleware(Req: THorseRequest; Res: THorseResponse;
  Next: {$IF DEFINED(FPC)}TNextProc{$ELSE}TProc{$ENDIF});
```

Always wrap `Next` with this conditional — `TProc` in Delphi, `TNextProc` in FPC.

### Anonymous procedures

Delphi accepts anonymous procedures everywhere. FPC accepts them since version 3.2 in `{$MODE DELPHI}`, but for compatibility with FPC 3.0 (still common in old Lazarus installations), prefer top-level procedures:

```delphi
procedure MyMiddleware(...); // top-level — works on both
begin
  ...
end;

// On both compilers, pass the procedure name directly:
THorse.Use(MyMiddleware);
```

> In FPC, **do not** use `@` in front of the procedure when passing it to `Use`/`Get`: the `@` becomes an untyped pointer and the compiler cannot resolve the Horse overloads (`Can't determine which overloaded function to call`, verified on FPC 3.2.2). The same applies to the route middleware array (`[MyMiddleware]`, not `[@MyMiddleware]`).

### `string` and codepage

`string` is UTF-16 in Delphi and UTF-8 in FPC. For headers and bodies, Horse normalizes to UTF-8 at the request edge — inside the middleware you usually do not need to think about it. **But** if the middleware does byte-level work (hashes, signatures, payload byte counting), `Length(SomeString)` returns the code-unit count, which differs between platforms. Use `Length(TEncoding.UTF8.GetBytes(SomeString))` when you need the protocol's byte count.

## Testing your middleware

Three layers of tests, each catching a different class of bug:

1. **Unit test** — call the middleware procedure directly, with mocked `THorseRequest` / `THorseResponse`. Fast, but does not catch integration problems.
2. **Integration test** — register a test route with the middleware, bring up a real Horse server on a test port, and fire HTTP requests (`TIdHTTP` or `THTTPClient` in Delphi, `TFPHTTPClient` in FPC). Catches order dependency, threading, and provider-specific bugs.
3. **Provider matrix** — at minimum, run the integration tests on **Indy** (default) and on one of the asynchronous providers — **CrossSocket** (`HORSE_PROVIDER_CROSSSOCKET`) or **mORMot2** (`HORSE_PROVIDER_MORMOT`). If you promise FPC support, run on FPC too, with the default `fphttpserver`.

## Packaging for Boss

### Minimal `boss.json`

```json
{
  "name": "horse-middleware-mything",
  "description": "One-line description of what the middleware does",
  "version": "1.0.0",
  "homepage": "https://github.com/your-org/horse-middleware-mything",
  "license": "MIT",
  "mainsrc": "src/",
  "browsingpath": "src/",
  "dependencies": {
    "github.com/HashLoad/horse": ">=3.1.95"
  }
}
```

Boss v3.0.12 or later only accepts **dotted semver** — `MAJOR.MINOR.PATCH`, no hyphens or pre-release suffixes:

- ✅ `1.0.0`, `1.0.1`, `2.3.4`
- ❌ `1.0.0-beta.1`, `1.0.0-rc1`, `2.3.4-alpha`

For internal pre-release testing, use a separate branch (not a tag).

### Recommended repository layout

```text
horse-middleware-mything/
├── boss.json
├── LICENSE
├── README.md                              <- short: example, installation, link to the wiki
├── src/
│   └── Horse.Middleware.MyThing.pas
└── samples/
    └── tests/
        ├── HorseMyThingTestServer.dpr     <- brings the server up, exits on signal
        └── HorseMyThingTestClient.dpr     <- exit code = number of failures
```

### Publishing

1. Create the release tag on GitHub with the same version as `boss.json` (e.g.: `v1.0.0`) — then Boss resolves the package with `boss install github.com/your-org/horse-middleware-mything`.
2. Open a PR on the Horse repository adding a line to the third-party middlewares table.
3. Announce it on the Telegram channel (`@hashload`) so the community sees it.

## See also

- [Using middlewares](using-middlewares.md) — the consumer side: registration, scopes, order, and short-circuiting.
- [Middlewares](middlewares.md) — the catalog of official and community middlewares.
- [Complete authoring guide (Horse)](https://github.com/HashLoad/horse/blob/master/doc/writing-middleware.pt-BR.md) — the source of this page, with all the details.

--8<-- "includes/abbreviations.md"
