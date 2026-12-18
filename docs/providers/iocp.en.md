# IOCP Provider (Windows)

Reference for the IOCP provider: a native Windows asynchronous transport, built into the Horse core. Horse version: **3.3.16**.

| | |
|---|---|
| Unit | `Horse.Provider.IOCP` |
| Define | `HORSE_PROVIDER_IOCP` |
| Platform | Windows only (Vista / Server 2008 or later) |
| Status | Built in — no external dependencies |
| Sample | `samples/delphi/iocp/IocpConsole.dpr` |

```delphi
program MyServer;

{$DEFINE HORSE_PROVIDER_IOCP}

uses
  Horse;

begin
  THorse.UseRadixRouter;

  THorse.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse)
    begin
      Res.Send('pong');
    end);

  THorse.Listen(9000);
end.
```

---

## Architecture

IOCP uses Windows **I/O Completion Ports** and the Winsock2 API (`AcceptEx` / `GetAcceptExSockaddrs`) to accept and serve connections without blocking threads.

- **Asynchronous accepts (`AcceptEx`)**: instead of blocking a thread waiting for connections (like Indy), the provider schedules several concurrent asynchronous accepts via the kernel extension `AcceptEx`. Bursts of connection attempts are absorbed immediately.
- **Asynchronous event loop**: a pool of worker threads (`THorseIocpWorker`, one `TThread` per core — see below) monitors the Completion Port via `GetQueuedCompletionStatus`. Threads sleep with no traffic and wake when packets arrive.
- **Dispatch to the Windows thread pool**: once the full HTTP header is received and parsed by the zero-allocation scanner, the IO thread delegates execution of the middleware chain and the handler to the Windows thread pool (`QueueUserWorkItem`). User code (which may run blocking database queries or heavy work) does not block the IOCP network loop.
- **Zero external dependencies**: the provider binds directly to the Windows kernel APIs and Winsock (`ws2_32.dll`); there are no third-party DLLs to ship.
- **Keep-alive**: connection reuse managed natively.

### Worker pool — what the code does

The code creates **one worker per core** (`LCPUCount := CPUCount; for I := 1 to LCPUCount do ... THorseIocpWorker.Create(...)`). The core's `doc/iocp.md` states the pool is "typically scaled to `CPUCount * 2`" — that statement **does not match the code** (`Horse.Provider.IOCP.pas`, `OpenListenResources`): the effective number of workers is `CPUCount`, one per core. The worker count is not publicly configurable.

Likewise, execution dispatch uses the **Windows thread pool via `QueueUserWorkItem`**; the core doc mentions `TThread.Queue` at this point, but the code calls `QueueUserWorkItem(@IocpWorkItemCallback, ...)`. The practical effect is the same (the handler does not run on the IO thread), but the mechanism is the Windows one, not the RTL's.

---

## Defaults and public API

```pascal
THorseProviderIOCP = class(THorseProviderAbstract)
  class property Host: string read GetHost write SetHost;
  class property Port: Integer read GetPort write SetPort;
  class procedure Listen; overload; override;
  class procedure Listen(const APort: Integer; const AHost: string = '0.0.0.0';
    const ACallbackListen: Horse.Proc.TProc = nil; const ACallbackStopListen: Horse.Proc.TProc = nil); reintroduce; overload; static;
  class procedure Listen(const APort: Integer; const ACallbackListen: Horse.Proc.TProc;
    const ACallbackStopListen: Horse.Proc.TProc = nil); reintroduce; overload; static;
  class procedure Listen(const AHost: string; const ACallbackListen: Horse.Proc.TProc = nil;
    const ACallbackStopListen: Horse.Proc.TProc = nil); reintroduce; overload; static;
  class procedure Listen(const ACallbackListen: Horse.Proc.TProc; const ACallbackStopListen: Horse.Proc.TProc = nil); reintroduce; overload; static;
  class procedure ListenWithConfig(const APort: Integer; const AConfig: THorseCrossSocketConfig); override;
  class function GetActivePort: Integer; override;
  class procedure StopListen; override;
  class procedure StopListenGraceful(const ATimeoutMS: Integer = 5000); override;
  class function IsRunning: Boolean;
end;
```

Defaults:

| Property | Default |
|---|---|
| `Port` | `9000` |
| `Host` | `'0.0.0.0'` |

`StopListenGraceful(ATimeoutMS = 5000)` **is implemented** on this provider: it sets `IsShuttingDown`, waits for active requests to drain (polling every 10 ms, up to the timeout), then stops the listener. See [Graceful shutdown](../guide/graceful-shutdown.md).

---

## Compatibility

| Feature | Support | Note |
|---|---|---|
| Platform | Windows | Vista / Server 2008 or later |
| Compilers | Delphi and Lazarus | |
| Lifecycle types | Console, VCL, Daemon | self-hosted |
| Keep-alive | ✔ | managed natively |
| Radix Router | ✔ | combine with `THorse.UseRadixRouter` before the routes |
| WebSocket | ✔ | see [WebSocket (API)](../api/websocket.md) |
| Streaming | ✔ | own factory (`IocpStreamWriterFactory`); see [Streaming (API)](../api/streaming.md) |
| SSL/TLS | ✘ | see below |

## No SSL/TLS

The IOCP provider **does not offer SSL/TLS**. For TLS termination on Windows, place a reverse proxy (IIS, Nginx, or Caddy) in front of the Horse executable, or use the ICS/CrossSocket providers. See [HTTPS and TLS](../guide/ssl-tls.md) and [Providers](../providers.md). Non-default TLS values in `THorseCrossSocketConfig` are rejected in `ListenWithConfig` before opening the listener.

---

--8<-- "includes/abbreviations.md"
