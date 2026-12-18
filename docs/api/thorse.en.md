# THorse

`THorse` is the framework **facade**: the entry point where routes and middlewares are registered, hooks are configured, and the server lifecycle is controlled. It is declared in `Horse.pas` as `THorse = class(THorseProvider)` and inherits its whole routing surface from `THorseCore`.

> **Version:** Horse 3.3.16. Units: `Horse` (facade), `Horse.Core` (routing and hooks), `Horse.Provider.Abstract` (lifecycle), `Horse.Provider.Console` (Indy provider).
>
> **What does not exist:** there is no `THorse.Start` — the lifecycle is `Listen` / `StopListen` / `StopListenGraceful` (`Start` only exists on `THorseGrpcProvider`). We also do not document `THorse.RawWebserver`: it is mentioned in the core documentation, but it was not found in the source code.

## Overview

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

Almost every registration method is **fluent** and returns `THorse`, so calls can be chained. `THorse` delegates to the **default instance** — for servers with several ports in the same process, see [THorseInstance](instance.md).

## Registering middlewares — `Use`

Four overloads. A middleware registered with `Use` is **global**: it enters the chain of any route, regardless of registration order.

```pascal
class function Use(const ACallback: THorseCallback): THorseCore; overload;
class function Use(const APath: string; const ACallback: THorseCallback): THorseCore; overload;
class function Use(const ACallbacks: array of THorseCallback): THorseCore; overload;
class function Use(const APath: string; const ACallbacks: array of THorseCallback): THorseCore; overload;
```

| Overload | Effect |
|---|---|
| `Use(ACallback)` | Registers one global middleware |
| `Use(APath, ACallback)` | Registers a global middleware only for the `APath` prefix |
| `Use(ACallbacks)` | Registers several global middlewares, in array order |
| `Use(APath, ACallbacks)` | Registers several global middlewares only for the `APath` prefix |

`THorseCallback` is `reference to procedure(AReq: THorseRequest; ARes: THorseResponse; ANext: TNextProc)` in Delphi. In FPC, it is a record with implicit operators that accepts plain procedures. See [Using middlewares](../middlewares/using-middlewares.md) for the `Next` model, the onion order, and short-circuiting.

## HTTP verbs

All verbs share the same overloads: full callback, `THorseCallbackRequestResponse`, `THorseCallbackRequest`, and (Delphi only) `THorseCallbackResponse`; plus a variant with an `array of THorseCallback` of local middlewares, applied only to that route.

```pascal
class function Get / Post / Put / Patch / Delete / Head / Query / All
  (const APath: string; const ACallback: ...): THorseCore; overload;
class function Get / Post / Put / Patch / Delete / Head / Query / All
  (const APath: string; const AMiddlewares: array of THorseCallback; const ACallback: ...): THorseCore; overload;
```

| Method | Verb |
|---|---|
| `Get` | `GET` |
| `Post` | `POST` |
| `Put` | `PUT` |
| `Patch` | `PATCH` (Delphi with `CompilerVersion > 27.0`, or FPC) |
| `Delete` | `DELETE` (Delphi with `CompilerVersion > 27.0`, or FPC) |
| `Head` | `HEAD` |
| `Query` | `QUERY` (custom verb; `TMethodType.mtQuery`) |
| `All` | Any verb (`mtAny`) |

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

## Groups and fluent routes — `Group` and `Route`

```pascal
class function Group: IHorseCoreGroup<THorseCore>;
class function Route(const APath: string): IHorseCoreRoute<THorseCore>;
```

- `Group` opens a group of routes with its own prefix and middlewares. The full reference is in [Router, groups and routes](routing.md).
- `Route('/reports')` opens a fluent route: verbs are called without repeating the path.

```pascal
THorse.Group.Prefix('/api/v1')
  .Use(HorseJWT('your_secret_key_here'))
  .Get('/clientes', GetClientesHandler)
  .&End;

THorse.Route('/reports')
  .Get([AuthMiddleware, LoggerMiddleware], GetReportsHandler)
  .Post([AuthMiddleware], PostReportHandler);
```

## `AddCallback` / `AddCallbacks`

They register callbacks on the **current route** — that is, on the last route registered by a verb, `Group`, or `Route`. This is the mechanism route middlewares use internally; for direct use, prefer the verb overloads with `array of THorseCallback` or `Route`.

```pascal
class function AddCallback(const ACallback: THorseCallback): THorseCore;
class function AddCallbacks(const ACallbacks: ...): THorseCore;
```

In Delphi, `AddCallbacks` takes `TArray<THorseCallback>`; in FPC, `TList<THorseCallback>`.

## Configuration properties

### `Version`

```pascal
class function Version: string;
```

Returns the framework version (`HORSE_VERSION`), for example `'3.3.16'`.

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

Controls whether route matching is case-sensitive. **Default: `False` since version 3.3.0** — `/Users` and `/users` resolve to the same route. Set it before registering routes:

```pascal
THorse.CaseSensitive := True;
THorse.Get('/Users', ...); // only matches /Users, not /users
```

### `UseRadixRouter`

```pascal
class procedure UseRadixRouter;
```

Switches the default router (`THorseRouterTree`, linear) to the radix router (`THorseRadixRouter`). **It must be called before registering any route** — routes already registered do not migrate routers. See [Router, groups and routes](routing.md).

### `Routes`

```pascal
class property Routes: IHorseRouter;
```

The active router. Routes are registered and executed through it internally. Direct use is rare; the public registration API is the verbs, `Group`, and `Route`.

## Request hooks

Hooks are callbacks that observe the lifecycle of **each request**. All are `static` and apply to the default instance. The narrative reference is in [Lifecycle hooks](../guide/lifecycle-hooks.md).

```pascal
class procedure AddOnRequest(const ACallback: THorseCallback); static;
class procedure AddPreParsing(const ACallback: THorseCallback); static;
class procedure AddPreValidation(const ACallback: THorseCallback); static;
class procedure AddOnResponse(const ACallback: THorseCallback); static;
class procedure AddOnSend(const ACallback: THorseOnSendString); overload; static;
class procedure AddOnSend(const ACallback: THorseOnSendBytes); overload; static;
class procedure ResetHooks; static;
```

| Hook | When it runs |
|---|---|
| `AddOnRequest` | At the start of the request, before routing |
| `AddPreParsing` | Before body parsing (allows transforming `Req.Body`) |
| `AddPreValidation` | After routing, with `Req.MatchedRoute` already filled |
| `AddOnSend` (string / bytes) | Before sending, with the content in `var AContent` (allows transforming the response) |
| `AddOnResponse` | At the end of the request, guaranteed in `finally` (even on exception) |

Send-hook callback types:

```pascal
THorseOnSendString = reference to procedure(const ARequest: THorseRequest; const AResponse: THorseResponse; var AContent: string);
THorseOnSendBytes  = reference to procedure(const ARequest: THorseRequest; const AResponse: THorseResponse; var AContent: TBytes);
```

`ResetHooks` removes all registered request hooks. In FPC, the callbacks are plain `procedure`s, not `reference to`.

## Telemetry — `AddOnTelemetry`

```pascal
class procedure AddOnTelemetry(const ACallback: THorseOnTelemetry); static;
```

```pascal
THorseOnTelemetry = reference to procedure(const ARequest: THorseRequest; const AResponse: THorseResponse; const AExecutionTimeMS: Double);
```

Called at the end of each request with the execution time in milliseconds. It is a lightweight hook (zero-allocation), per instance, designed to feed your own metrics without a middleware. See [Telemetry](../guide/telemetry.md).

## Global error handling — `OnError`

```pascal
class procedure OnError(const ACallback: THorseOnError); static;
```

```pascal
THorseOnError = procedure(const ARequest: THorseRequest; const AResponse: THorseResponse; const AException: Exception);
```

Registers the global error handler. The full behavior — what triggers `OnError`, what does not (`EHorseException` and `EHorseCallbackInterrupted`), and what happens with no handler — is in [Errors and HTTP status](errors.md).

## Server hooks

Callbacks for the **server** lifecycle (not the request). They come in two forms: anonymous procedure and object method.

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

> The signature uses `const AInstance: THorseInstance` — it is the signature from the code (`Horse.Instance.pas`). The core documentation shows `procedure(APort: Integer)`, which **does not compile** against this signature. See [Lifecycle hooks](../guide/lifecycle-hooks.md).

## Runtime state

```pascal
class property ActiveRequests: Integer;
class property IsShuttingDown: Boolean;
```

| Property | Effect |
|---|---|
| `ActiveRequests` | Number of requests currently being processed |
| `IsShuttingDown` | `True` after `StopListenGraceful` is called (use it to answer 503 on `/health`) |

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

## Lifecycle — `Listen`, `StopListen`, `StopListenGraceful`

`THorse` inherits these methods from `THorseProviderAbstract`. The full lifecycle — `Listen` overloads, `StopListenGraceful(ATimeoutMS = 5000)`, and the providers that implement it — is in [THorseInstance](instance.md) and [Graceful shutdown](../guide/graceful-shutdown.md).

```pascal
class procedure Listen; virtual; abstract;
class procedure StopListen; virtual;
class procedure StopListenGraceful(const ATimeoutMS: Integer = 5000); virtual;
```

Also inherited from the abstract provider: the `OnListen` / `OnStopListen` properties (of type `TProc`, called when the server starts and stops) and `ListenWithConfig(APort, AConfig)` (for external providers with `THorseCrossSocketConfig`).

## Indy/Console provider properties

These properties belong to the Console provider (Indy) and only exist when it is the active provider. Defaults from `Horse.Constants`:

| Property | Default | Effect |
|---|---|---|
| `Host: string` | `'0.0.0.0'` | Listen interface |
| `Port: Integer` | `9000` | Listen port |
| `MaxConnections: Integer` | `1024` | Maximum simultaneous connections |
| `ListenQueue: Integer` | `511` | Listen queue size |
| `ReadTimeout: Integer` | `0` (no timeout) | Socket read timeout, in ms |
| `KeepConnectionAlive: Boolean` | — | Keeps the connection alive (keep-alive) |
| `IOHandleSSL: IHorseProviderIOHandleSSL` | — | TLS configuration (see [HTTPS and TLS](../guide/ssl-tls.md)) |
| `IsRunning: Boolean` | — | `True` while the server is listening |

```pascal
THorse.Listen(9000);                                  // port, default host '0.0.0.0'
THorse.Listen(9000, '127.0.0.1');                     // port + host
THorse.Listen(9000, procedure begin WriteLn('up'); end); // with callback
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

Registers a startup class that configures the instance (routes, middlewares) in `Configure`. It is the way to organize the bootstrap outside the `.dpr`:

```pascal
THorse.UseStartup(LStartup).Listen(9000);
```

See the full example in [THorseInstance](instance.md).

## Next steps

- [THorseRequest](request.md) — everything the handler can read from the request.
- [THorseResponse](response.md) — everything the handler can return.
- [Router, groups and routes](routing.md) — groups, fluent routes, and the two routers.
- [THorseInstance](instance.md) — multiple instances and the full lifecycle.
- [Errors and HTTP status](errors.md) — `OnError` and exception behavior.

--8<-- "includes/abbreviations.md"
