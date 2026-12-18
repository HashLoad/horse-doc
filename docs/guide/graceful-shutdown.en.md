# Graceful shutdown

Horse's graceful shutdown lets you stop the server in a coordinated way in production environments — Kubernetes, Docker, or behind a load balancer. Instead of closing the physical socket immediately (which would abruptly abort in-flight requests and produce 502/504 errors for users), graceful shutdown suspends listening for new connections and waits for actively processing requests to finish responding safely, within a safety timeout.

## The coordinated shutdown flow

When a graceful shutdown is requested via `StopListenGraceful`, the lifecycle follows this sequence:

1. `THorse.IsShuttingDown` becomes `True`.
2. The physical socket stops listening — new connections are refused.
3. The orchestrator queries readiness (`/health`) and receives **503 Service Unavailable**, removing the instance from rotation.
4. Active requests finish and respond normally (200 OK).
5. When `ActiveRequests` reaches zero — or the timeout is hit — the server deactivates and frees its resources, and the process exits with code 0.

```delphi
// Shut down, waiting up to 5 seconds for active requests to drain.
THorse.StopListenGraceful(5000);
```

Signature:

```delphi
class procedure THorseProviderAbstract.StopListenGraceful(const ATimeoutMS: Integer = 5000); virtual;
procedure THorseInstance.StopListenGraceful(const ATimeoutMS: Integer = 5000);
```

The default is **5000 ms**. If the timeout expires with requests still active, the server shuts down anyway — the timeout is a safety ceiling, not a guarantee that everything will finish. Choose it longer than your slowest acceptable request and shorter than the orchestrator's grace period (Docker, for example, sends `SIGKILL` after the grace period).

## Shutdown telemetry: ActiveRequests and IsShuttingDown

Two public properties exist for monitoring the shutdown and integrating it with cloud-native environments:

| Property | What it returns |
|---|---|
| `THorse.ActiveRequests` | The instantaneous total of requests actively processing in the routing pipeline |
| `THorse.IsShuttingDown` | `True` from the moment graceful shutdown was initiated |

The canonical use is the `/health` endpoint, which combines both: it returns 503 once shutdown has started — so the load balancer removes the instance from rotation — and 200 with the current load while the server is healthy.

```delphi
// Health check endpoint (readiness / liveness)
THorse.Get('/health',
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  begin
    if THorse.IsShuttingDown then
    begin
      // Return 503 so the load balancer removes the instance from rotation
      Res.Status(THTTPStatus.ServiceUnavailable).Send('Shutting down');
    end
    else
    begin
      Res.Send(Format('Healthy. Active requests: %d', [THorse.ActiveRequests]));
    end;
  end);
```

`THorse.ActiveRequests` is also useful for exporting concurrent-load metrics to collectors such as Prometheus; see [Telemetry](telemetry.md).

## Complete example

```delphi
program ConsoleGracefulShutdown;

{$APPTYPE CONSOLE}

uses
  Horse, System.SysUtils, System.Classes, Horse.Commons;

begin
  // Endpoint simulating a slow process (for example, exporting a report)
  THorse.Get('/slow-report',
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
    begin
      TThread.Sleep(2000);
      Res.Send('Report exported successfully!');
    end);

  // Health check endpoint (readiness / liveness)
  THorse.Get('/health',
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
    begin
      if THorse.IsShuttingDown then
      begin
        // Return 503 so the load balancer removes the instance from rotation
        Res.Status(THTTPStatus.ServiceUnavailable).Send('Shutting down');
      end
      else
      begin
        Res.Send(Format('Healthy. Active requests: %d', [THorse.ActiveRequests]));
      end;
    end);

  // Callback for when the server starts
  THorse.OnListen :=
    procedure
    begin
      Writeln('Server running on port ', THorse.Port);
      Writeln('Press ENTER to trigger Graceful Shutdown...');
    end;

  // Start the Horse server
  THorse.Listen(9000);

  // Wait for the console command
  Readln;

  // Trigger graceful shutdown, waiting up to 5 seconds for the drain
  Writeln('Shutting down gracefully (waiting for completions)...');
  THorse.StopListenGraceful(5000);
  Writeln('Server stopped successfully!');
end.
```

To test it: with the server up, fire `GET /slow-report` and, before the 2 seconds elapse, press ENTER in the console. The report response still arrives with a 200 — the server waits for the drain instead of cutting the connection. The matching sample is in `samples/delphi/console_graceful_shutdown` (Delphi) and `samples/lazarus/console_graceful_shutdown` (Lazarus).

## Providers that implement it

The graceful shutdown protocol and the drain loop are natively implemented in these providers:

| Provider | Unit |
|---|---|
| Console (Indy, Delphi) | `Horse.Provider.Console` |
| VCL (Indy, Delphi) | `Horse.Provider.VCL` |
| Daemon (Indy, Delphi) | `Horse.Provider.Daemon` |
| FPC LCL | `Horse.Provider.FPC.LCL` |
| FPC Daemon | `Horse.Provider.FPC.Daemon` |
| FPC HTTPApplication | `Horse.Provider.FPC.HTTPApplication` |
| IOCP (Windows) | `Horse.Provider.IOCP` |
| HttpSys (Windows) | `Horse.Provider.HttpSys` |

> **Warning: the epoll provider does NOT implement graceful shutdown.**
> `Horse.Provider.Epoll` does not override `StopListenGraceful`, so it inherits
> the abstract base class implementation, which **discards `ATimeoutMS`** and calls
> `StopListen` directly. Calling `StopListenGraceful` under epoll is an abrupt
> stop, not a drain — in-flight requests are cut off. External providers are
> responsible for their own override: a provider that merely inherits the base
> silently ignores the timeout.

`THorseInstance.StopListenGraceful` delegates to the instance provider's `StopListenGraceful`, so the same warning applies to individual instances; see [Multiple instances](multi-instance.md).

## StopListen vs StopListenGraceful

| | `StopListen` | `StopListenGraceful(ATimeoutMS)` |
|---|---|---|
| New connections | Refused immediately | Refused immediately |
| In-flight requests | Aborted | Waited for, until they finish, within the timeout |
| When to use it | Immediate stop, tests, shutdown with no active clients | Production, rolling-update deploys, supervised shutdown |

## Hooking it up to the system's stop signal

`StopListenGraceful` is only the mechanism — what triggers it is your deployment shape's shutdown hook: `SetConsoleCtrlHandler` in a Windows console, a `SIGTERM`/`SIGINT` handler in a Linux daemon, `TService.OnStop` in a Windows Service. The per-supervisor signal table and the code for each hook are in [Deployment](deployment.md). To signal the start of shutdown to the load balancer, combine it with the `BeforeStop`/`AfterStop` hooks; see [Lifecycle hooks](lifecycle-hooks.md).

## See also

- [Deployment](deployment.md) — the shutdown signal table per supervisor and the 7 deployment shapes
- [Lifecycle hooks](lifecycle-hooks.md) — `BeforeStop`/`AfterStop` and `Req.State` between hooks
- [Telemetry](telemetry.md) — `ActiveRequests` as a load metric
- [Providers](../providers.md) — the full provider catalog

--8<-- "includes/abbreviations.md"
