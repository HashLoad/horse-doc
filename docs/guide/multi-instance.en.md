# Multiple instances

Horse's multi-instance architecture lets you instantiate, configure and run multiple independent servers concurrently within the same application process. Each `THorseInstance` has its own route table, its own middleware pipeline and its own hooks — isolated from the global state of the `THorse` facade.

The classic case is separating the public API from the admin panel (or from metrics) by port: the public API listens on 9001, admin/metrics on 9002, in the same process, with different routes and middlewares — without needing two executables.

## Basic usage

To run multiple servers concurrently without managing threads manually, disable the console-blocking loop with `IsConsole := False` and control shutdown with a `Readln`:

```delphi
program MultiInstanceConsole;

{$APPTYPE CONSOLE}

uses
  System.SysUtils,
  System.Classes,
  Horse;

var
  FPublicApi: THorseInstance;
  FAdminPanel: THorseInstance;

begin
  // Disable the console-blocking loop so the Listen() methods return immediately
  IsConsole := False;

  // 1. Configure the first instance (Public API)
  FPublicApi := THorseInstance.Create;
  FPublicApi.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TNextProc)
    begin
      Res.Send('Pong from Public API');
    end);

  // 2. Configure the second instance (Admin Panel)
  FAdminPanel := THorseInstance.Create;
  FAdminPanel.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TNextProc)
    begin
      Res.Send('Pong from Admin Panel');
    end);

  // 3. Start listening (both return control immediately)
  FPublicApi.Listen(9001);
  FAdminPanel.Listen(9002);

  Writeln('Servers are listening on ports 9001 and 9002.');
  Writeln('Press [ENTER] to exit...');
  Readln;

  // 4. Shutdown and free the instances
  FPublicApi.StopListen;
  FAdminPanel.StopListen;

  FPublicApi.Free;
  FAdminPanel.Free;
end.
```

`GET /ping` on port 9001 returns "Pong from Public API"; on 9002, "Pong from Admin Panel". The same route, two isolated servers. The matching sample is in `samples/delphi/console_multi_instance` (Delphi) and `samples/lazarus/console_multi_instance` (Lazarus).

## What is isolated per instance

Each `THorseInstance` carries its own:

- **Router** — routes, groups and route middlewares registered on the instance.
- **Global middleware pipeline** — the instance's `Use` does not affect the others.
- **Request hooks** — `AddOnRequest`, `AddPreParsing`, `AddPreValidation`, `AddOnSend`, `AddOnResponse` per instance.
- **Server hooks** — `AddOnBeforeListen`, `AddOnAfterListen`, `AddOnBeforeStop`, `AddOnAfterStop` per instance.
- **Telemetry hook** — `AddOnTelemetry` per instance.
- **Counters** — `ActiveRequests` and `IsShuttingDown` per instance.

In other words: an instance is a complete Horse server. Only the `THorse` facade remains global — see [below](#the-thorse-facade-and-the-default-instance).

## Sockets, blocking and threads

Horse's physical transport providers (Indy, IOCP, HttpSys, epoll) are internally multithreaded: when you call `Listen()`, the server spawns background thread pools to accept connections and handle requests asynchronously. The calling thread only blocks inside `Listen()` when `IsConsole := True`. Behavior depends on the application type:

| Application type | `IsConsole` | `Listen` behavior |
|---|---|---|
| Console | `True` (default) | Blocks the calling thread; the shutdown hook unblocks it via `StopListen` |
| Console with `IsConsole := False` | `False` | Starts the IO threads and returns immediately |
| VCL, LCL, Windows Service, Linux daemon | `False` (naturally) | Returns immediately; never blocks the UI or control thread |

There are three ways to control execution:

**A. Non-console applications (VCL, LCL, Windows Services, Linux daemons).** `IsConsole` is naturally `False`. Calling `Listen` sequentially on the main thread never blocks:

```delphi
FInstance1.Listen(9001); // Returns control immediately
FInstance2.Listen(9002); // Returns control immediately
```

**B. Console application (disabling the block).** As in the basic example: `IsConsole := False` at program startup; both `Listen` calls return immediately and the program waits with `Readln`.

**C. Hybrid thread approach (keeping the console block).** If you want to keep `IsConsole := True` and let the console block naturally, start the secondary instances in background threads and run the last instance on the main thread:

```delphi
// Start Instance 1 in a background thread
TThread.CreateAnonymousThread(
  procedure
  begin
    FPublicApi.Listen(9001);
  end).Start;

// Start Instance 2 on the Main Thread (blocks execution and keeps the console open)
FAdminPanel.Listen(9002);
```

## How port-based resolution works

When an HTTP request arrives at the physical provider (Indy, IOCP, Http.sys, epoll), the framework extracts the destination port from the request header and resolves the execution context:

1. It calls the global `GetHorseInstanceByPort(LPort)` function to look for an active `THorseInstance` registered on that port.
2. If it finds an instance, it executes the middleware and routing pipeline registered **specifically** for that instance.
3. If no instance is registered on the port, execution falls back to the static `THorseCore` global routes (the `THorse` facade).

```delphi
LCore := GetHorseInstanceByPort(LPort);
if LCore <> nil then
  LCore.GetRoutes.Execute(LRequest, LResponse)
```

You rarely need to call `GetHorseInstanceByPort` directly — it is the internal mechanism that makes port-based routing work. It matters when you write infrastructure code that needs to discover which instance serves a port.

## Compatibility matrix: provider × multi-port

The multi-instance architecture is compatible with all official routers and transport providers, but the physical behavior varies by transport:

| Category | Providers | Listens on distinct physical ports concurrently? | Behavior |
|---|---|---|---|
| High performance / async | CrossSocket, mORMot2, HttpSys | ✔️ Yes | Each `THorseInstance` spawns and manages its own isolated OS-level socket |
| Classic / monolithic | Indy (Console/VCL/Daemon), fphttpserver (LCL/Daemon/HTTPApplication) | ✔️ Yes | A global shared listener manages multiple network bindings transparently for all registered logical instances |
| Hosted / managed | IIS (ISAPI), Apache (module), CGI / FastCGI | Not applicable | The external host server (IIS/Apache) owns the physical sockets and ports, forwarding requests to `THorseWebModule`, which routes them logically to the corresponding instance |

Both routers (the default linear one and Radix, enabled by `UseRadixRouter`) are transport-agnostic: each `THorseInstance` manages its own isolated route tree in memory.

## The THorse facade and the default instance

All existing code relying on the static facade keeps compiling and working unchanged. Under the hood, all class-level operations on `THorse` (`THorse.Get`, `THorse.Use`, `THorse.Listen`) are automatically forwarded to a global, thread-safe default instance of `THorseInstance`.

That means the one-line "Hello World" program is already, internally, a default instance — and you can mix both styles: use `THorse` for the main server and `THorseInstance` for secondary servers (such as metrics) in the same process. But do not mix both styles on the same port: the facade and an explicit instance on the same port compete for the same binding.

## Per-instance shutdown

Each instance is stopped individually: `StopListen` for an immediate stop or `StopListenGraceful(ATimeoutMS)` to drain active requests — see [Graceful shutdown](graceful-shutdown.md). The epoll provider warning applies here too: instances under epoll do not implement graceful shutdown. After stopping, free the instance with `Free`.

## See also

- [Graceful shutdown](graceful-shutdown.md) — `StopListenGraceful` per instance
- [Lifecycle hooks](lifecycle-hooks.md) — per-instance server and request hooks
- [Telemetry](telemetry.md) — metrics on a separate port, with a dedicated instance
- [THorseInstance](../api/instance.md) — normative reference for the class
- [Providers](../providers.md) — the provider catalog and the two-axis model

--8<-- "includes/abbreviations.md"
