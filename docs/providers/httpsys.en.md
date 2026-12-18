# HttpSys Provider (Windows)

Reference for the HttpSys provider: a kernel-mode transport over the Windows HTTP stack (`http.sys`), built into the Horse core. Horse version: **3.3.16**.

| | |
|---|---|
| Unit | `Horse.Provider.HttpSys` |
| Define | `HORSE_PROVIDER_HTTPSYS` |
| Platform | Windows only (7 / Server 2008 or later) |
| Status | Built in — no external packages |
| Sample | `samples/delphi/httpsys/HttpSys.dpr` |

```delphi
program MyServer;

{$APPTYPE CONSOLE}
{$DEFINE HORSE_PROVIDER_HTTPSYS}

uses
  Horse;

begin
  THorse.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse)
    begin
      Res.Send('pong');
    end);

  // Starts the HttpSys listener on port 9095
  THorse.Listen(9095);
end.
```

---

## Architecture

HttpSys uses the Windows kernel-mode HTTP protocol stack (`http.sys`, via `httpapi.dll`). Because HTTP parsing, queue management, and request dispatching happen in Ring 0 (the kernel), context-switching overhead is drastically reduced.

- **Kernel-mode parsing**: sockets and HTTP protocol processing are managed directly by the kernel, freeing up user-space CPU.
- **Port sharing by prefix**: multiple applications can share the same port (e.g. 80/443) by registering distinct URL prefixes (e.g. `http://+:80/app1/` and `http://+:80/app2/`). The provider registers the prefix `http://+:<port>/`.
- **Static thread pool**: a pre-allocated pool of persistent worker threads serves requests with no thread-creation overhead on hot paths.
- **Auto-reset events**: optimized synchronization with no CPU busy-waiting.
- **Performance (core doc)**: around **~12,000 req/s** with very low latencies.

---

## Administrative privileges and URL reservation

Because HttpSys registers URL prefixes directly with the Windows kernel, running the application on ports like 80, 443, or other custom ports requires either:

1. **Running the application as Administrator** (elevated prompt); or
2. **Reserving the URL namespace** for non-administrative users, once, in an elevated PowerShell prompt:

```powershell
netsh http add urlacl url=http://+:9095/ user=Todos
# On English Windows systems, use "Everyone" instead of "Todos"
netsh http add urlacl url=http://+:9095/ user=Everyone
```

To remove the reservation:

```powershell
netsh http delete urlacl url=http://+:9095/
```

The related command `netsh http add sslcert` binds a certificate to a prefix in `http.sys` — but it **does not enable HTTPS in the Horse provider**: the provider registers only an `http://` prefix and serves HTTP only (see below).

---

## Defaults and public API

```pascal
THorseProviderHttpSys = class(THorseProviderAbstract)
  class property Host: string read GetHost write SetHost;
  class property Port: Integer read GetPort write SetPort;
  class procedure Listen; overload; override;
  class procedure Listen(const APort: Integer; const AHost: string = 'localhost';
    const ACallbackListen: TProc = nil; const ACallbackStopListen: TProc = nil); reintroduce; overload; static;
  class procedure Listen(const APort: Integer; const ACallbackListen: TProc;
    const ACallbackStopListen: TProc = nil); reintroduce; overload; static;
  class procedure Listen(const AHost: string; const ACallbackListen: TProc = nil;
    const ACallbackStopListen: TProc = nil); reintroduce; overload; static;
  class procedure Listen(const ACallbackListen: TProc; const ACallbackStopListen: TProc = nil); reintroduce; overload; static;
  class procedure ListenWithConfig(const APort: Integer; const AConfig: THorseCrossSocketConfig); override;
  class function GetActivePort: Integer; override;
  class procedure StopListen; override;
  class procedure StopListenGraceful(const ATimeoutMS: Integer = 5000); override;
  class function IsRunning: Boolean;
  class property ServerSessionId: HTTP_SERVER_SESSION_ID read FServerSessionId;
  class property UrlGroupId: HTTP_URL_GROUP_ID read FUrlGroupId;
  class property ReqQueue: THandle read FReqQueue;
end;
```

Defaults:

| Property | Default |
|---|---|
| `Port` | `9000` |
| `Host` | `'0.0.0.0'` |

Note that the `Listen(APort, AHost, ...)` overload defaults `AHost` to `'localhost'` — pass the host explicitly when you want to listen on all interfaces. `StopListenGraceful(ATimeoutMS = 5000)` **is implemented** on this provider. `ServerSessionId`, `UrlGroupId`, and `ReqQueue` expose the internal `http.sys` handles (diagnostics/interop — not application API).

---

## HttpSys does NOT offer HTTPS

The HttpSys provider serves **HTTP only**. It registers an `http://+:<port>/` prefix with `http.sys` and configures no TLS: there is no `THorse.IOHandleSSL` and no TLS fields on this provider, and non-default TLS values in `THorseCrossSocketConfig` are rejected in `ListenWithConfig`.

For HTTPS with HttpSys, terminate TLS at a reverse proxy (Nginx/Caddy) in front of the Horse executable — the same pattern recommended for epoll and IOCP. The point is reinforced in [HTTPS and TLS](../guide/ssl-tls.md): `netsh http add sslcert` does not change this on the Horse side.

## Compatibility

| Feature | Support | Note |
|---|---|---|
| Platform | Windows | 7 / Server 2008 or later |
| Compilers | Delphi and Lazarus | |
| Lifecycle types | Console, VCL, Daemon | self-hosted |
| Keep-alive | ✔ | managed by `http.sys` |
| WebSocket | ✘ | fail-fast 501 on `Res.UpgradeToWebSocket`; see [WebSocket (API)](../api/websocket.md) |
| Streaming | ✔ | own factory (`HttpSysStreamWriterFactory`); see [Streaming (API)](../api/streaming.md) |
| HTTPS | ✘ | HTTP only; use a reverse proxy |

---

--8<-- "includes/abbreviations.md"
