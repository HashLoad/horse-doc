# Deployment

The same Horse code, seven deployment shapes. This page is the cheatsheet: the 4-step pattern that applies to all shapes, the minimal code for each shape, the shutdown signal table, and the most common problems. For the full model (provider × application type) and the deep dives of each provider, see [Providers](../providers.md); for HTTPS, see [HTTPS and TLS](ssl-tls.md).

## The four-step pattern

Every deployment shape follows the same four steps:

1. **Define exactly one transport** in Project Options → Conditional Defines — or none, to use the default (Indy on Delphi, `fphttpserver` on FPC). The transport defines are `HORSE_PROVIDER_*` (see [below](#compile-defines)); the two provider defines are mutually exclusive — `Horse.pas` rejects the combination at compile time.
2. **Pick the project type** for the desired shape.
3. **Call `THorse.Listen(port)`** from the right lifecycle hook for that shape.
4. **Call `THorse.StopListen`** (or `StopListenGraceful`) from the shutdown hook, so the provider drains active requests.

Runtime behavior is driven by `IsConsole`:

- **`IsConsole = True`** (console binary, `{$APPTYPE CONSOLE}`) → `Listen` blocks the calling thread; the shutdown hook unblocks it via `StopListen`.
- **`IsConsole = False`** (VCL / LCL / TService) → `Listen` starts the IO threads and returns immediately; the calling thread is free for the GUI message loop or the service-control loop.

## The 7 deployment shapes

| Shape | `{$APPTYPE CONSOLE}` | Project type | `Listen` from | `StopListen` from |
|---|:---:|---|---|---|
| Console (Delphi) | ✔ | Console Application | `begin … end.` | `SetConsoleCtrlHandler` |
| VCL (Delphi) | ❌ | VCL Forms Application | `FormCreate` | `FormClose` |
| Linux daemon (Delphi) | ✔ | Console (Linux64 target) | `begin … end.` | POSIX `signal(SIGTERM, …)` |
| Windows Service (Delphi) | ❌ | Service Application | `ServiceStart` (worker thread) | `ServiceStop` |
| Linux daemon (FPC) | ✔ | Console (FPC) | `begin … end.` | `fpSignal(SIGTERM, …)` |
| LCL desktop (FPC) | ❌ | Lazarus Application | `FormCreate` | `FormClose` |
| FPC HTTPApplication | ✔ | Console (FPC) | `begin … end.` | `fpSignal(SIGTERM, …)` |

Most teams ship the same Horse code as a **Linux daemon** in production and as a **Console** or **Windows Service** binary in development. The Conditional Defines stay the same — only the project target changes (Win64 / Linux64). Build twice, once per OS.

## Minimal code per shape

### Console (Delphi) — `SetConsoleCtrlHandler` for stop

```delphi
{$APPTYPE CONSOLE}
function CtrlHandler(dwCtrlType: DWORD): BOOL; stdcall;
begin
  if dwCtrlType in [CTRL_C_EVENT, CTRL_BREAK_EVENT, CTRL_CLOSE_EVENT, CTRL_SHUTDOWN_EVENT] then
  begin
    THorse.StopListen;
    Result := True;
  end
  else
    Result := False;
end;
begin
  SetConsoleCtrlHandler(@CtrlHandler, True);
  THorse.Listen(9000);
end.
```

Install the handler **before** `Listen`: without it, the process exits at the end of `begin…end.` or ignores Ctrl-C without draining requests.

### VCL (Delphi) — `FormCreate` / `FormClose`

```delphi
procedure TfrmMain.FormCreate(Sender: TObject);
begin
  THorse.Listen(9000);
end;

procedure TfrmMain.FormClose(Sender: TObject; var Action: TCloseAction);
begin
  THorse.StopListen;
end;
```

### Linux daemon (Delphi) — POSIX signal + systemd

```delphi
{$APPTYPE CONSOLE}
{$IFDEF LINUX}
procedure HandleSignal(ASignal: Integer); cdecl;
begin
  THorse.StopListen;
end;
{$ENDIF}
begin
  {$IFDEF LINUX}
  signal(SIGTERM, @HandleSignal);
  signal(SIGINT, @HandleSignal);
  {$ENDIF}
  THorse.Listen(9000);
end.
```

systemd unit (`/etc/systemd/system/myhorse.service`):

```ini
[Unit]
After=network.target
[Service]
Type=simple
ExecStart=/opt/myhorse/MyDaemon
Restart=on-failure
[Install]
WantedBy=multi-user.target
```

After installing the unit: `systemctl daemon-reload && systemctl enable --now myhorse`.

### Windows Service (Delphi) — TService

```delphi
procedure TMyHorseService.ServiceStart(Sender: TService; var Started: Boolean);
begin
  FListenerThread := TThread.CreateAnonymousThread(
    procedure
    begin
      THorse.Listen(9000);
    end);
  FListenerThread.FreeOnTerminate := False;
  FListenerThread.Start;
  Started := True;
end;

procedure TMyHorseService.ServiceStop(Sender: TService; var Stopped: Boolean);
begin
  THorse.StopListen;
  FListenerThread.WaitFor;
  FreeAndNil(FListenerThread);
  Stopped := True;
end;
```

`Listen` must run on a worker thread: called directly on the SCM thread, it would block `ServiceStart` and leave the service stuck in the "Starting" state.

Install and operate via the standard SCM verbs:

```bat
MyHorseServer.exe /install
sc start MyHorseService
sc stop  MyHorseService
MyHorseServer.exe /uninstall
```

A simpler alternative, without writing a TService: build the Console binary above and wrap it with [NSSM](https://nssm.cc/) — `nssm install MyHorseService C:\path\to\Console.exe`. NSSM sends `Ctrl+Break` on stop, which the Console shape's `CtrlHandler` catches.

### Linux daemon (FPC) — `fpSignal` + systemd

```delphi
{$MODE DELPHI}{$H+}
{$APPTYPE CONSOLE}
{$IFDEF UNIX}
procedure HandleSignal(ASignal: cint); cdecl;
begin
  THorse.StopListen;
end;
{$ENDIF}
begin
  {$IFDEF UNIX}
  fpSignal(SIGTERM, @HandleSignal);
  fpSignal(SIGINT, @HandleSignal);
  {$ENDIF}
  THorse.Listen(9000);
end.
```

The systemd unit is identical to the Delphi Linux daemon above.

### LCL (FPC / Lazarus) — `FormCreate` / `FormClose`

```delphi
procedure TfrmMain.FormCreate(Sender: TObject);
begin
  THorse.Listen(9000);
end;

procedure TfrmMain.FormClose(Sender: TObject; var CloseAction: TCloseAction);
begin
  THorse.StopListen;
end;
```

### FPC HTTPApplication — FPC console-shaped binary

The same code as the FPC Linux daemon: `THorse.Listen` owns the loop; don't call `fphttpapp.Application.Run`. If a library expects a `TFPHTTPApplication` to exist, instantiate it but leave its `Run` alone.

## Stop-signal mapping

The shutdown signal differs by OS and supervisor. All cases end in the same place: `THorse.StopListen` → the provider's active-request drain → `Listen` returns → the process exits cleanly.

| Supervisor | Signal sent | How your code catches it |
|---|---|---|
| Terminal (Ctrl-C) | `SIGINT` / `CTRL_C_EVENT` | `SetConsoleCtrlHandler` (Windows) / `signal` / `fpSignal` (POSIX) |
| systemd | `SIGTERM` | POSIX `signal` / `fpSignal` handler |
| Windows SCM | `SERVICE_CONTROL_STOP` | `TService.OnStop` event |
| NSSM | `Ctrl+Break` (via console) | `SetConsoleCtrlHandler` catching `CTRL_BREAK_EVENT` |
| VCL / LCL window close | `WM_CLOSE` | `TForm.OnClose` event |
| Docker `docker stop` | `SIGTERM` (then `SIGKILL` after the grace period) | POSIX `signal` / `fpSignal` handler — the handler must return in under 10 s |

To wait for active requests to finish instead of cutting them off, swap `StopListen` for `StopListenGraceful(ATimeoutMS)` in the shutdown hook — see [Graceful shutdown](graceful-shutdown.md). Note: the epoll provider does not implement graceful shutdown.

## Compile defines

Horse selects the provider and application type through Conditional Defines, on three axes (see the full model in [Providers](../providers.md)):

| Axis | New defines | Legacy aliases |
|---|---|---|
| Transport (`HORSE_PROVIDER_*`) | `HORSE_PROVIDER_CROSSSOCKET`, `HORSE_PROVIDER_MORMOT`, `HORSE_PROVIDER_ICS`, `HORSE_PROVIDER_HTTPSYS`, `HORSE_PROVIDER_EPOLL`, `HORSE_PROVIDER_IOCP`, `HORSE_GRPC` | `HORSE_CROSSSOCKET` |
| Application type (`HORSE_APPTYPE_*`) | `HORSE_APPTYPE_VCL`, `HORSE_APPTYPE_DAEMON`, `HORSE_APPTYPE_LCL` | `HORSE_VCL`, `HORSE_DAEMON`, `HORSE_LCL` |
| Host (`HORSE_HOST_*`) | `HORSE_HOST_APACHE`, `HORSE_HOST_ISAPI`, `HORSE_HOST_CGI`, `HORSE_HOST_FCGI` | `HORSE_APACHE`, `HORSE_ISAPI`, `HORSE_CGI`, `HORSE_FCGI` |

With no define at all, the default is the Console provider with Indy (Delphi) or `Horse.Provider.FPC.HTTPApplication` with `fphttpserver` (FPC). The Host axis wins and dispenses with the provider: in an Apache module, ISAPI, CGI or FastCGI, the host server owns the socket — Horse only receives the request via WebBroker.

> **Built-in vs external package.** Indy, `fphttpserver`, HttpSys, epoll and IOCP
> are built-in (they live in the core's `src/`). CrossSocket, mORMot2, ICS and
> nghttp2 are external packages, in separate repositories, with manual
> installation — see [Compiler support](compiler-support.md).

## TLS per operating system

What to ship alongside the binary depends on the chosen TLS provider:

| TLS provider | Linux | Windows |
|---|---|---|
| CrossSocket / mORMot2 (OpenSSL) | Install the system `libssl`/`libcrypto` (`apt install libssl3`, `dnf install openssl-libs`, `apk add openssl`) or ship the `.so` files next to the binary with `LD_LIBRARY_PATH` in the systemd unit | Ship the OpenSSL DLLs next to the `.exe` (`libssl-3-x64.dll`, `libcrypto-3-x64.dll` for OpenSSL 3.x) — never into `C:\Windows\System32` |
| ICS (Delphi, Windows) | Not supported (ICS V9.x does not build for POSIX) | With the ICS V9.7 defaults, the OpenSSL DLLs are embedded as resources in the executable and extracted to `C:\ProgramData\ICS-OpenSSL\` on first use — no separate DLL is needed in that configuration |
| Indy (Delphi default) | OpenSSL DLLs/`.so` files alongside the binary | OpenSSL DLLs alongside the `.exe` |

Rules that apply to all of them: pin **one** OpenSSL version family across all environments (1.1.x and 3.x cannot coexist in the same process); and, in a Windows Service deployment, the DLLs must be in the same folder as the service `.exe` — the SCM does **not** inherit the user's `PATH`. The per-provider TLS configuration details are in [HTTPS and TLS](ssl-tls.md) and in [Providers](../providers.md).

## Common gotchas

| Symptom | Cause | Fix |
|---|---|---|
| Process exits immediately after start | Console binary with no signal handler reaches `end.` after `Listen` returns | Add the `CtrlHandler` / `signal` setup *before* `Listen` |
| VCL form freezes on startup | `{$APPTYPE CONSOLE}` accidentally left in the `.dpr` | Remove that directive; VCL/LCL apps must have `IsConsole = False` |
| Windows service hangs in "Starting" state | `ServiceStart` blocks because `Listen` was called directly on the SCM thread | Wrap `Listen` in `TThread.CreateAnonymousThread` (see the TService snippet) |
| systemd reports "main process exited, code=killed, status=15/TERM" | Process didn't catch `SIGTERM` — systemd had to escalate | Install the POSIX signal handler so the binary exits cleanly with code 0 |
| `Address already in use` after restart | Previous process held the socket and was force-killed (no clean drain) | Always call `StopListen`; for Docker, set `--stop-grace-period=30s` |
| In-progress requests lost on shutdown | `Listen` returned immediately after `StopListen` without waiting for the active-request counter | Use `StopListenGraceful` (see [Graceful shutdown](graceful-shutdown.md)) |
| ~60% HTTP 500 under load on Indy (`EWebBrokerException: "Maximum number of concurrent connections exceeded"`) | WebBroker's module pool capped `MaxConnections` at 32 | **Fixed by default** — the Indy providers now raise the ceiling to `DEFAULT_MAX_CONNECTIONS` (1024) when `THorse.MaxConnections` is unset. Set `THorse.MaxConnections := N` to go higher (Indy only) |
| Connections refused / dropped under bursts on Indy | Indy's `ListenQueue` defaulted to 15 | **Fixed by default** — Indy providers now use `DEFAULT_LISTEN_QUEUE` (511) when `THorse.ListenQueue` is unset; raise the OS `somaxconn` to match for very high concurrency |
| `EOSError: failed to load libssl` on Linux | No OpenSSL package installed, or the minimal container only has `libc` | Install `libssl3` / `libssl1.1` (Linux) or copy the DLLs next to the binary (Windows) |
| HTTPS works in dev, fails in prod with "wrong version number" | Dev box has OpenSSL 3.x; prod box has 1.1.x (or vice versa) | Pin one version family across all environments |

## See also

- [Providers](../providers.md) — the two-axis model and the full catalog
- [HTTPS and TLS](ssl-tls.md) — `THorse.IOHandleSSL` and the recommended reverse proxy
- [Graceful shutdown](graceful-shutdown.md) — `StopListenGraceful`, `ActiveRequests` and the `/health` endpoint returning 503
- [Compiler support](compiler-support.md) — Delphi/FPC versions and the platform × provider matrix

--8<-- "includes/abbreviations.md"
