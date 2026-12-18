# epoll Provider (Linux)

Reference for the epoll provider: a native Linux asynchronous transport, built into the Horse core. Horse version: **3.3.16**.

| | |
|---|---|
| Unit | `Horse.Provider.Epoll` |
| Define | `HORSE_PROVIDER_EPOLL` |
| Platform | Linux only |
| Status | Built in — no external packages |
| Sample | `samples/delphi/epoll/EpollConsole.dpr` |

```delphi
program MyServer;

{$DEFINE HORSE_PROVIDER_EPOLL}

uses
  Horse;

begin
  THorse.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse)
    begin
      Res.Send('pong');
    end);

  THorse.Listen(9095);
end.
```

---

## Architecture

epoll is an asynchronous, non-blocking event loop on the Linux kernel's `epoll` API (`epoll_wait`). A fixed pool of IO/worker threads multiplexes thousands of active TCP sockets, without the cost of one thread per connection.

- **Thread-local buffer pool (`threadvar`)**: each worker takes buffers from a local pool; there is no global lock contention on memory allocations.
- **Zero-allocation parser**: HTTP headers are parsed and mapped by byte offsets directly on the socket buffer, without allocating temporary strings on the heap.
- **Vectorized writes (`writev`)**: header and payload are grouped into a single system call.
- **Zero-copy transfer (`sendfile`)**: file streams (`TFileStream`) go from the OS page cache straight to the socket, with no user-space copies.
- **Active keep-alive**: idle connections are released by an automatic **5-second** timeout.
- **Slowloris protection**: monitors and drops slow, incomplete request streams.
- **Automatic `RLIMIT_NOFILE` elevation**: at startup, the provider tries to raise the file descriptor limit to **65535** to support many simultaneous clients.
- **Performance (core doc benchmark)**: up to **~29,209 req/s** with zero errors, under a load of 1,000 concurrent keep-alive connections.

The provider uses only libc and kernel APIs — no external dependencies or DLLs.

---

## Defaults and public API

```pascal
THorseProviderEpoll = class(THorseProviderAbstract)
  class property Host: string read GetHost write SetHost;
  class property Port: Integer read GetPort write SetPort;
  class property PipelineMode: TEpollPipelineMode read FPipelineMode write SetPipelineMode;
  class property PipelineWorkerThreads: Integer read FPipelineWorkerThreads write SetPipelineWorkerThreads;
  class property PipelineQueueCapacity: Integer read FPipelineQueueCapacity write SetPipelineQueueCapacity;
  class procedure Listen; overload; override;
  class procedure Listen(const APort: Integer; const AHost: string = '0.0.0.0';
    const ACallbackListen: TProc = nil; const ACallbackStopListen: TProc = nil); reintroduce; overload; static;
  class procedure Listen(const APort: Integer; const ACallbackListen: TProc;
    const ACallbackStopListen: TProc = nil); reintroduce; overload; static;
  class procedure Listen(const AHost: string; const ACallbackListen: TProc = nil;
    const ACallbackStopListen: TProc = nil); reintroduce; overload; static;
  class procedure Listen(const ACallbackListen: TProc; const ACallbackStopListen: TProc = nil); reintroduce; overload; static;
  class procedure ListenWithConfig(const APort: Integer; const AConfig: THorseCrossSocketConfig); override;
  class function GetActivePort: Integer; override;
  class procedure StopListen; override;
  class function IsRunning: Boolean;
end;
```

Defaults (validated in the code and, for port/host, at runtime with FPC 3.2.2):

| Property | Default |
|---|---|
| `Port` | `9095` |
| `Host` | `'0.0.0.0'` |
| `PipelineMode` | `epmBoundedPool` |
| `PipelineWorkerThreads` | `0` (= automatic — see below) |
| `PipelineQueueCapacity` | `2048` |

## Pipeline: modes and tuning (Delphi only)

```pascal
TEpollPipelineMode = (
  epmBoundedPool,   // default
  epmInline
);
```

- **`epmBoundedPool` (default)**: parsed requests go to a bounded queue consumed by a worker pool. This is the mode that absorbs spikes without growing unboundedly.
- **`epmInline`**: the request runs on the IO thread itself, without going through the queue. Lower latency under low/medium load; under heavy load, handler work can delay the IO loop.

```pascal
THorseProviderEpoll.PipelineWorkerThreads := 32;
THorseProviderEpoll.PipelineQueueCapacity := 1024;
THorseProviderEpoll.PipelineMode := epmInline;
```

- `PipelineWorkerThreads`: number of pool workers. `0` (default) means automatic: `ProcessorCount * 8`.
- `PipelineQueueCapacity`: pool queue capacity (default `2048`).
- Set them **before** `Listen`.

> **Delphi only.** `TEpollPipelineMode`, `PipelineMode`, `PipelineWorkerThreads`, and `PipelineQueueCapacity` are declared under `{$IFNDEF FPC}` and **do not exist on FPC** (validated by compiling with FPC 3.2.2: `identifier idents no member "PipelineMode"`). On FPC, the provider uses a fixed task pool (`ProcessorCount * 8` workers, 2048-task queue) with no public tuning.

---

## System tuning (Linux)

The provider raises `RLIMIT_NOFILE` automatically at startup, but the operating system limits also need to be adequate for thousands of connections. Check and adjust them manually when needed:

```bash
# Check the shell's current descriptor limit
ulimit -n

# Temporarily raise it to 65535
ulimit -n 65535
```

For extreme loads, tune the kernel parameters in `/etc/sysctl.conf`:

```ini
# Raise the maximum queued-connections backlog
net.core.somaxconn = 65535
net.ipv4.tcp_max_syn_backlog = 65535

# Reuse TIME_WAIT sockets quickly
net.ipv4.tcp_tw_reuse = 1

# Raise the ephemeral outbound port range
net.ipv4.ip_local_port_range = 1024 65535

# Raise the global maximum of open file descriptors
fs.file-max = 2097152
```

Apply with `sysctl -p`.

---

## Limitations

- **Linux only.** Defining `HORSE_PROVIDER_EPOLL` outside Linux is a compile-time error.
- **`StopListenGraceful` is not implemented.** The provider does not override `StopListenGraceful`: it inherits the base behavior (`THorseProviderAbstract`), which sets `IsShuttingDown`, ignores the timeout, and calls `StopListen` directly. There is no timeout-based draining of active requests on this provider. See [Graceful shutdown](../guide/graceful-shutdown.md).
- **No TLS.** epoll serves plain HTTP; for HTTPS, use a reverse proxy (Nginx/Caddy) or the CrossSocket/ICS providers. See [HTTPS and TLS](../guide/ssl-tls.md) and [Providers](../providers.md).
- **No SSL via `ListenWithConfig`**: non-default TLS values in `THorseCrossSocketConfig` are rejected before opening the listener (see [Providers](../providers.md)).

---

--8<-- "includes/abbreviations.md"
