# THorseInstance

Normative reference for `THorseInstance`: an isolated instance of the Horse core, with its own router, middlewares, hooks, and listening port. Horse version: **3.3.16**.

`THorseInstance` lives in `Horse.Instance.pas`. The `THorse` facade delegates to a default instance; everything `THorse` offers as a `class` method exists here as an instance method. Use `THorseInstance` when you need **more than one server in the same process** (for example, a public API and an admin panel on different ports). The narrative guide is [Multiple instances](../guide/multi-instance.md).

---

## Creation and lifecycle

```pascal
constructor Create; virtual;
destructor Destroy; override;

procedure Listen(const APort: Integer = 9000; const AHost: string = '0.0.0.0';
  const ACallbackListen: TProc = nil; const ACallbackStopListen: TProc = nil); overload;
procedure Listen(const APort: Integer; const ACallbackListen: TProc;
  const ACallbackStopListen: TProc = nil); overload;
procedure Listen(const AHost: string; const ACallbackListen: TProc = nil;
  const ACallbackStopListen: TProc = nil); overload;
procedure Listen(const ACallbackListen: TProc; const ACallbackStopListen: TProc = nil); overload;
procedure StopListen;
procedure StopListenGraceful(const ATimeoutMS: Integer = 5000);

property Host: string read FHost write FHost;
property Port: Integer read FPort write FPort;
property Running: Boolean read FRunning write FRunning;
property ErrorHandler: THorseOnError read FOnError;
```

### Listen

```pascal
procedure Listen(const APort: Integer = 9000; const AHost: string = '0.0.0.0';
  const ACallbackListen: TProc = nil; const ACallbackStopListen: TProc = nil); overload;
```

Starts listening on the given port and host. Defaults: port `9000`, host `0.0.0.0` (all interfaces). The other three overloads are conveniences: port only, host only, or callbacks only. `ACallbackListen` runs when the listener comes up; `ACallbackStopListen` runs when it stops.

**Blocking:** in a console program, `Listen` blocks the calling thread while the server is up, because the RTL global `IsConsole` (`System.IsConsole`) is `True`. To bring up two instances in the same process without creating threads manually, set `IsConsole := False` before calling `Listen` — the listener starts in the background and `Listen` returns immediately. In GUI applications (VCL/LCL) and services (Daemon), `IsConsole` is already `False` and `Listen` never blocks. `IsConsole` is an RTL variable, not a Horse member.

```pascal
var
  FPublicApi, FAdminPanel: THorseInstance;
begin
  IsConsole := False;

  FPublicApi := THorseInstance.Create;
  FPublicApi.Get('/ping', PingHandler);
  FPublicApi.Listen(9001);

  FAdminPanel := THorseInstance.Create;
  FAdminPanel.Get('/ping', AdminPingHandler);
  FAdminPanel.Listen(9002);

  Readln;
  FPublicApi.StopListen;
  FAdminPanel.StopListen;
end;
```

### StopListen / StopListenGraceful

```pascal
procedure StopListen;
procedure StopListenGraceful(const ATimeoutMS: Integer = 5000);
```

- `StopListen` stops the listener immediately.
- `StopListenGraceful(ATimeoutMS)` marks the instance as shutting down (`IsShuttingDown = True`, visible via `GetIsShuttingDown`), waits for active requests up to `ATimeoutMS` milliseconds (default `5000`), then stops the listener. The actual implementation depends on the provider: the **epoll provider does not implement** graceful shutdown — it inherits the base behavior, which ignores the timeout and calls `StopListen` directly. See [Graceful shutdown](../guide/graceful-shutdown.md).

### Host / Port / Running

```pascal
property Host: string read FHost write FHost;
property Port: Integer read FPort write FPort;
property Running: Boolean read FRunning write FRunning;
```

`Host` and `Port` can be set before `Listen` (or passed to it); `Running` reports whether the instance is listening. `Host`/`Port` reflect the values configured on the instance, not necessarily the effective port once the provider resolves the binding.

### ErrorHandler

```pascal
property ErrorHandler: THorseOnError read FOnError;
```

The instance error handler. It is a **read-only** property; use the `OnError` method (below) to set it. Without a handler, exceptions follow the default behavior described in [Errors and HTTP status](errors.md). `ErrorHandler` returns `nil` when no handler was registered.

---

## The same THorseCore surface

`THorseInstance` offers, as instance methods, the whole routing and middleware surface of `THorseCore` (documented in [THorse](thorse.md) and [Router, groups and routes](routing.md)). Methods return the instance itself (fluent). Signatures are identical to the facade's, except for the receiver:

**Verbs** — `Get`, `Post`, `Put`, `Patch`, `Delete`, `Head`, `Query`, `All`, each with overloads for a full callback (`THorseCallback`), request-only callback (`THorseCallbackRequest`), response-only callback (`THorseCallbackResponse`), request+response callback (`THorseCallbackRequestResponse`), and with local middlewares (`array of THorseCallback` + final callback):

```pascal
function Get(const APath: string; const ACallback: THorseCallback): THorseInstance; overload;
function Get(const APath: string; const ACallback: THorseCallbackRequestResponse): THorseInstance; overload;
function Get(const APath: string; const ACallback: THorseCallbackRequest): THorseInstance; overload;
function Get(const APath: string; const ACallback: THorseCallbackResponse): THorseInstance; overload;
function Get(const APath: string; const AMiddlewares: array of THorseCallback;
  const ACallback: THorseCallback): THorseInstance; overload;
// ...same for Post, Put, Patch, Delete, Head and All
```

**Global middleware and composition:**

```pascal
function Use(const ACallback: THorseCallback): THorseInstance; overload;
function Use(const APath: string; const ACallback: THorseCallback): THorseInstance; overload;
function Use(const ACallbacks: array of THorseCallback): THorseInstance; overload;
function Use(const APath: string; const ACallbacks: array of THorseCallback): THorseInstance; overload;
function Group: IHorseCoreGroup<THorseInstance>;
function Route(const APath: string): IHorseCoreRoute<THorseInstance>; overload;
function AddCallback(const ACallback: THorseCallback): THorseInstance; overload;
function AddCallbacks(const ACallbacks: TList<THorseCallback>): THorseInstance; overload;
function AddCallbacks(const ACallbacks: TArray<THorseCallback>): THorseInstance; overload;
```

**Request hooks and telemetry** (same semantics as the global `THorse` hooks, but scoped to this instance):

```pascal
procedure AddOnRequest(const ACallback: THorseCallback);
procedure AddPreParsing(const ACallback: THorseCallback);
procedure AddPreValidation(const ACallback: THorseCallback);
procedure AddOnSend(const ACallback: THorseOnSendString); overload;
procedure AddOnSend(const ACallback: THorseOnSendBytes); overload;
procedure AddOnResponse(const ACallback: THorseCallback);
procedure AddOnTelemetry(const ACallback: THorseOnTelemetry);
procedure ResetHooks;
```

**Error and state:**

```pascal
procedure OnError(const ACallback: THorseOnError);
function HasOnError: Boolean;
procedure ExecuteOnError(const ARequest: THorseRequest; const AResponse: THorseResponse; const AException: Exception);
function GetActiveRequests: Integer;
function GetIsShuttingDown: Boolean;
procedure SetIsShuttingDown(const AValue: Boolean);
```

`OnError` sets the instance error handler (what `ErrorHandler` exposes for reading). `GetActiveRequests` returns the number of requests currently executing on this instance. `GetIsShuttingDown`/`SetIsShuttingDown` read and set the shutdown flag.

---

## IHorseStartup and UseStartup

```pascal
IHorseStartup = interface
  ['{8A9C128B-0B8A-4217-BA0E-A8FA98642289}']
  procedure Configure(const AInstance: THorseInstance);
end;

function UseStartup(const AStartup: IHorseStartup): THorseInstance;
```

`IHorseStartup` is the structured bootstrapping point (in the style of ASP.NET Core `Startup`): a class that receives the instance in `Configure` and registers routes, middlewares, and hooks on it. `UseStartup` calls `Configure` immediately and returns the instance (fluent), so `.Listen(9000)` can be chained.

**The canonical signature is `Configure(const AInstance: THorseInstance)`.** The core's older documentation showed the server hooks as `procedure(APort: Integer)`; that signature does not exist in the code, and the corresponding example does not compile.

```pascal
type
  THorseStartup = class(TInterfacedObject, IHorseStartup)
  public
    procedure Configure(const AInstance: THorseInstance);
  end;

procedure THorseStartup.Configure(const AInstance: THorseInstance);
begin
  AInstance.AddOnBeforeListen(
    procedure(const AInst: THorseInstance)
    begin
      Writeln('Server will start on port: ' + AInst.Port.ToString);
    end);

  AInstance.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse)
    begin
      Res.Send('pong');
    end);
end;

var
  LStartup: IHorseStartup;
begin
  LStartup := THorseStartup.Create;
  THorse.UseStartup(LStartup).Listen(9000);
end;
```

The same call exists on the facade: `THorse.UseStartup(const AStartup: IHorseStartup): THorse`. The core sample is `samples/delphi/console_use_startup/ConsoleUseStartup.dpr`.

---

## Server (lifecycle) hooks

```pascal
THorseServerLifecycleProc = reference to procedure(const AInstance: THorseInstance);   // Delphi
THorseServerLifecycleProc = procedure(const AInstance: THorseInstance);                 // FPC
THorseServerLifecycleMethod = procedure(const AInstance: THorseInstance) of object;

function AddOnBeforeListen(const ACallback: THorseServerLifecycleProc): THorseInstance; overload;
function AddOnAfterListen(const ACallback: THorseServerLifecycleProc): THorseInstance; overload;
function AddOnBeforeStop(const ACallback: THorseServerLifecycleProc): THorseInstance; overload;
function AddOnAfterStop(const ACallback: THorseServerLifecycleProc): THorseInstance; overload;

function AddOnBeforeListen(const ACallback: THorseServerLifecycleMethod): THorseInstance; overload;
function AddOnAfterListen(const ACallback: THorseServerLifecycleMethod): THorseInstance; overload;
function AddOnBeforeStop(const ACallback: THorseServerLifecycleMethod): THorseInstance; overload;
function AddOnAfterStop(const ACallback: THorseServerLifecycleMethod): THorseInstance; overload;
```

The four hooks receive **the instance** (`const AInstance: THorseInstance`), not the port. The callback can read `AInstance.Port`, `AInstance.Host`, and `AInstance.Running`. Each hook has two overloads: one for an anonymous/standalone procedure (`THorseServerLifecycleProc`) and one for an object method (`THorseServerLifecycleMethod`).

> **Doc vs. code divergence.** The core's `doc/lifecycle-hooks.md` defines these hooks as `reference to procedure(APort: Integer)`. The code (`Horse.Instance.pas`) defines `reference to procedure(const AInstance: THorseInstance)`. The code is the source of truth: the doc's example with `APort.ToString` does not compile. The same divergence affects the global `THorse.AddOnBeforeListen` hooks.

The manual triggers also exist as public methods (used by the provider and by tests):

```pascal
procedure TriggerBeforeListen;
procedure TriggerAfterListen;
procedure TriggerBeforeStop;
procedure TriggerAfterStop;
```

Under FPC/Lazarus, the procedure overload and the method overload can be ambiguous for a standalone procedure passed with `@`; in that case, qualify with an explicit cast: `AddOnBeforeListen(THorseServerLifecycleProc(@MyHook))`. Route handlers on FPC use the three-parameter form (`procedure(Req; Res; Next: TNextProc)`) without `@`, as in the `samples/lazarus/console_multi_instance` sample.

---

## Resolution by port

```pascal
function GetHorseInstanceByPort(const APort: Integer): THorseCoreBase;
```

A global function (in `Horse.Core.Base.pas`) that resolves the instance registered for a port. Returns `nil` when there is no instance on that port. Providers use it internally (for example, to add the instance's active requests when draining), and it can be used to locate an instance created elsewhere in the process. The return type is `THorseCoreBase`; cast to `THorseInstance` when instance members are needed.

---

--8<-- "includes/abbreviations.md"
