# Providers

Hub of the Horse transport providers: how Horse chooses what listens on the port, which providers exist, what is built in and what is an external package, and what the defaults are. Horse version: **3.3.16**.

The code uses the term *provider* for the HTTP transport layer (whoever accepts the socket, parses the request, and writes the response). Handlers, routes, and middlewares are the same on any provider: application code does not change when the provider changes.

---

## The two-axis model (+ the Host axis)

Provider selection happens at **compile time**, via defines, in `Horse.pas`. There are three axes:

| Axis | Prefix | Meaning |
|---|---|---|
| A · **Provider** | `HORSE_PROVIDER_*` | HTTP transport library — Indy (Delphi default), `fphttpserver` (FPC default), CrossSocket, mORMot2, ICS, HttpSys, epoll, IOCP, nghttp2 |
| B · **Application type** | `HORSE_APPTYPE_*` | binary shape — Console (default), VCL, Daemon, LCL, HTTPApplication |
| C · **Host-managed** | `HORSE_HOST_*` | the web server owns the socket — Apache, ISAPI, CGI, FastCGI |

Composition rules:

- Axis C **wins**: when a `HORSE_HOST_*` is defined, no provider is used — the hosting web server owns the socket.
- Axes A and B compose freely (within what each provider supports — see the matrix below).
- Impossible combinations are compile-time errors (`{$MESSAGE FATAL}` in `Horse.pas`): `HORSE_PROVIDER_*` × `HORSE_HOST_*`, VCL on FPC, LCL on Delphi, ISAPI on FPC, and `HORSE_NOPROVIDER` combined with anything else.
- `HORSE_NOPROVIDER` selects the abstract provider (`Horse.Provider.Abstract.pas`): the core works without listening on a socket (embedded/testing use).

**Defaults when no define is given:**

- **Delphi**: Indy + Console (`Horse.Provider.Console`).
- **FPC/Lazarus**: `fphttpserver` + HTTPApplication (`Horse.Provider.FPC.HTTPApplication`).

---

## Full catalog

### Built in (in this repository)

| Provider | Unit | Define | Compilers |
|---|---|---|---|
| **Indy — Console** (Delphi default) | `Horse.Provider.Console` | *(none)* | Delphi |
| **Indy — VCL** | `Horse.Provider.VCL` | `HORSE_APPTYPE_VCL` | Delphi |
| **Indy — Daemon** (Windows Service / systemd) | `Horse.Provider.Daemon` | `HORSE_APPTYPE_DAEMON` | Delphi |
| **Indy — Apache** | `Horse.Provider.Apache` | `HORSE_HOST_APACHE` | Delphi |
| **Indy — ISAPI** | `Horse.Provider.ISAPI` | `HORSE_HOST_ISAPI` | Delphi |
| **Indy — CGI** | `Horse.Provider.CGI` | `HORSE_HOST_CGI` | Delphi |
| **fphttpserver — HTTPApplication** (FPC default) | `Horse.Provider.FPC.HTTPApplication` | *(none, FPC)* | FPC |
| **fphttpserver — Daemon** | `Horse.Provider.FPC.Daemon` | `HORSE_APPTYPE_DAEMON` | FPC |
| **fphttpserver — LCL** | `Horse.Provider.FPC.LCL` | `HORSE_APPTYPE_LCL` | FPC |
| **fphttpserver — Apache** | `Horse.Provider.FPC.Apache` | `HORSE_HOST_APACHE` | FPC |
| **fphttpserver — CGI** | `Horse.Provider.FPC.CGI` | `HORSE_HOST_CGI` | FPC |
| **fphttpserver — FastCGI** | `Horse.Provider.FPC.FastCGI` | `HORSE_HOST_FCGI` | FPC |
| **HttpSys** (Windows, kernel-mode) | `Horse.Provider.HttpSys` | `HORSE_PROVIDER_HTTPSYS` | Delphi, FPC |
| **epoll** (Linux, event loop) | `Horse.Provider.Epoll` | `HORSE_PROVIDER_EPOLL` | Delphi, FPC |
| **IOCP** (Windows, completion ports) | `Horse.Provider.IOCP` | `HORSE_PROVIDER_IOCP` | Delphi, FPC |
| **gRPC / HTTP/2 h2c** (native) | `Horse.Provider.Grpc` | `HORSE_GRPC` / manual registration | Delphi |
| Abstract / base | `Horse.Provider.Abstract` | `HORSE_NOPROVIDER` | Delphi, FPC |

HttpSys, epoll, and IOCP have their own pages: [HttpSys](providers/httpsys.md), [epoll](providers/epoll.md), [IOCP](providers/iocp.md). The gRPC provider is in [gRPC](api/grpc.md).

### External packages (not in this repository)

These providers live in separate repositories and must be installed (Boss) before defining the corresponding `HORSE_PROVIDER_*`. They have no page of their own in this documentation.

| Provider | Package | Define | Compilers |
|---|---|---|---|
| **CrossSocket** | `freitasjca/horse-provider-crosssocket` | `HORSE_PROVIDER_CROSSSOCKET` | Delphi, FPC |
| **mORMot2** | `freitasjca/horse-provider-mormot` | `HORSE_PROVIDER_MORMOT` | Delphi, FPC |
| **ICS** (OverbyteICS V9.x) | `freitasjca/horse-provider-ics` | `HORSE_PROVIDER_ICS` | Delphi, Windows |
| **nghttp2** (HTTP/2 + gRPC, `libnghttp2` ≥ 1.59 at runtime) | `freitasjca/horse-provider-nghttp2` | `HORSE_PROVIDER_NGHTTP2` | Delphi, FPC |

Notes:

- **ICS is Delphi/Windows only** (ICS V9.x); selecting `HORSE_PROVIDER_ICS` under FPC is a compile-time error (`FATAL`). ICS V10 is not supported at the moment.
- CrossSocket and mORMot2 ship cross-product units per application type (e.g. `Horse.Provider.CrossSocket.VCL`, `Horse.Provider.Mormot.FPC.LCL`); see the matrix below.
- The native gRPC provider (`Horse.Provider.Grpc`) does not depend on nghttp2; nghttp2 is an alternative external provider for HTTP/2 + gRPC.

---

## Defines: new names and legacy aliases

The new defines use three explicit namespaces. The legacy aliases keep working — `Horse.pas` translates them to the new ones at the top of the file.

| New define | Legacy alias | Meaning |
|---|---|---|
| `HORSE_PROVIDER_CROSSSOCKET` | `HORSE_CROSSSOCKET` | CrossSocket |
| `HORSE_PROVIDER_MORMOT` | — | mORMot2 |
| `HORSE_PROVIDER_ICS` | — | ICS |
| `HORSE_PROVIDER_HTTPSYS` | — | HttpSys |
| `HORSE_PROVIDER_EPOLL` | — | epoll |
| `HORSE_PROVIDER_IOCP` | — | IOCP |
| `HORSE_PROVIDER_NGHTTP2` | `HORSE_NGHTTP2` | nghttp2 |
| `HORSE_APPTYPE_VCL` | `HORSE_VCL` | VCL |
| `HORSE_APPTYPE_DAEMON` | `HORSE_DAEMON` | Daemon |
| `HORSE_APPTYPE_LCL` | `HORSE_LCL` | LCL |
| `HORSE_HOST_APACHE` | `HORSE_APACHE` | Apache |
| `HORSE_HOST_ISAPI` | `HORSE_ISAPI` | ISAPI |
| `HORSE_HOST_CGI` | `HORSE_CGI` | CGI |
| `HORSE_HOST_FCGI` | `HORSE_FCGI` | FastCGI |
| `HORSE_GRPC` | — | gRPC (manual registration via `THorseGrpcProvider`) |

Example — a common combination: async Console with CrossSocket: define `HORSE_PROVIDER_CROSSSOCKET`. VCL with CrossSocket: `HORSE_PROVIDER_CROSSSOCKET` + `HORSE_APPTYPE_VCL`. Linux daemon with mORMot2 on FPC: `HORSE_PROVIDER_MORMOT` + `HORSE_APPTYPE_DAEMON`.

---

## Compatibility matrix

Provider × Application type. ✔ = supported and expressible with the current defines. ❌ = architecturally impossible. n/a = meaningless combination.

|  | Console (D) | VCL (D) | Daemon (D) | Daemon (FPC) | LCL (FPC) | HTTPApplication (FPC) | Apache | ISAPI | CGI | FCGI |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Indy** *(Delphi default)* | ✔ | ✔ | ✔ | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| **fphttpserver** *(FPC default)* | n/a | n/a | n/a | ✔ | ✔ | ✔ | n/a | n/a | n/a | n/a |
| **CrossSocket** | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ | ❌ | ❌ |
| **mORMot2** | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ | ❌ | ❌ |
| **ICS** *(Delphi, Windows, ICS V9.x)* | ✔ | ✔ | ✔ | n/a | n/a | n/a | ❌ | ❌ | ❌ | ❌ |
| **HttpSys** *(Windows, built-in)* | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ | ❌ | ❌ |
| **epoll** *(Linux, built-in)* | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ | ❌ | ❌ |
| **IOCP** *(Windows, built-in)* | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ | ❌ | ❌ |
| *Host-managed* (Apache/ISAPI/CGI/FCGI) | n/a | n/a | n/a | n/a | n/a | n/a | ✔ | ✔ | ✔ | ✔ |

Notes on the matrix:

- **epoll and IOCP do not appear in the core's `doc/providers.md` matrix** — the rows were added here from the selection in `Horse.pas`: the three built-in transport providers (HttpSys, epoll, IOCP) are selected directly by their define, with no cross-product units per application type. The application-type define does not change the transport on these providers.
- **❌**: Apache/ISAPI/CGI/FCGI own the socket; an async self-hosted transport cannot coexist with them. `Horse.pas` enforces this at compile time.
- **n/a**: Indy does not run on FPC; `fphttpserver` does not run on Delphi; host-managed types do not use a self-hosted provider; self-hosted types do not run under a host's lifecycle.
- CrossSocket and mORMot2 have cross-product units per application type (e.g. `Horse.Provider.CrossSocket.VCL`, `Horse.Provider.Mormot.FPC.Daemon`); that is why every self-hosted cell is ✔.

---

## THorseCrossSocketConfig and ListenWithConfig

Shared provider configuration, in `Horse.Provider.Config.pas`. It is the contract of `ListenWithConfig`:

```pascal
class procedure THorseProviderAbstract.ListenWithConfig(
  const APort: Integer; const AConfig: THorseCrossSocketConfig); virtual;
```

```pascal
THorseCrossSocketConfig = record
  IoThreads: Integer;
  KeepAliveTimeout: Integer;
  ReadTimeout: Integer;
  DrainTimeoutMs: Integer;
  MaxHeaderSize: Integer;
  MaxBodySize: Int64;
  MaxConnections: Integer;
  Compressible: Boolean;
  MinCompressSize: Int64;
  SSLEnabled: Boolean;
  SSLCertFile: string;
  SSLKeyFile: string;
  SSLKeyPassword: string;
  SSLCACertFile: string;
  SSLVerifyPeer: Boolean;
  SSLCipherList: string;
  SSLCipherSuitesTLS13: string;
  SSLMinVersion: THorseTlsMinVersion;
  class function Default: THorseCrossSocketConfig; static;
end;

THorseTlsMinVersion = (htvDefault, htvTLS12, htvTLS13);
```

Defaults of `THorseCrossSocketConfig.Default` — **validated at runtime with FPC 3.2.2** during this rewrite:

| Field | Default | Note |
|---|---|---|
| `IoThreads` | `0` | 0 = the library picks (CPU count) |
| `KeepAliveTimeout` | `30` (s) | reserved on built-in providers |
| `ReadTimeout` | `20` (s) | reserved on built-in providers |
| `DrainTimeoutMs` | `5000` (ms) | drain time on shutdown |
| `MaxHeaderSize` | `8192` (8 KB) | same as the nginx default |
| `MaxBodySize` | `4194304` (4 MB) | |
| `MaxConnections` | `10000` | reserved on built-in providers |
| `Compressible` | `False` | |
| `MinCompressSize` | `512` (bytes) | only compresses above this size |
| `SSLEnabled` | `False` | |
| `SSLCertFile` / `SSLKeyFile` / `SSLKeyPassword` / `SSLCACertFile` | `''` | |
| `SSLVerifyPeer` | `False` | |
| `SSLCipherList` | `''` | TLS ≤ 1.2 ciphers |
| `SSLCipherSuitesTLS13` | `''` | TLS 1.3 cipher suites, exact names |
| `SSLMinVersion` | `htvDefault` | |

Usage:

```pascal
var
  LConfig: THorseCrossSocketConfig;
begin
  LConfig := THorseCrossSocketConfig.Default;
  LConfig.MaxBodySize := 16 * 1024 * 1024; // 16 MB
  THorse.ListenWithConfig(9000, LConfig);
end;
```

### TLS in ListenWithConfig (fail-fast rejection)

**Built-in providers reject non-default TLS values in `ListenWithConfig` before opening the listener**: if `SSLEnabled` is `True` or any `SSL*` field is set, the provider raises instead of serving weaker HTTP. This is a documented compatibility change in the core: TLS on built-in providers only exists on Indy (via `THorse.IOHandleSSL`, below) — the other providers serve plain HTTP and expect TLS termination at the reverse proxy. See [HTTPS and TLS](guide/ssl-tls.md).

---

## THorse.IOHandleSSL (Indy, Delphi)

```pascal
// Horse.Provider.Console.pas — Indy provider only (Delphi)
class property IOHandleSSL: IHorseProviderIOHandleSSL read GetIOHandleSSL write SetIOHandleSSL;
```

Fluent TLS configuration for Indy, in `Horse.Provider.IOHandleSSL.Contract.pas`. Each method has a getter and a fluent setter:

```pascal
IHorseProviderIOHandleSSL = interface
  function Active: Boolean; overload;
  function Active(const AValue: Boolean): IHorseProviderIOHandleSSL; overload;
  function CertFile: string; overload;
  function CertFile(const AValue: string): IHorseProviderIOHandleSSL; overload;
  function RootCertFile: string; overload;
  function RootCertFile(const AValue: string): IHorseProviderIOHandleSSL; overload;
  function KeyFile: string; overload;
  function KeyFile(const AValue: string): IHorseProviderIOHandleSSL; overload;
  function Method: TIdSSLVersion; overload;
  function Method(const AValue: TIdSSLVersion): IHorseProviderIOHandleSSL; overload;
  function SSLVersions: TIdSSLVersions; overload;
  function SSLVersions(const AValue: TIdSSLVersions): IHorseProviderIOHandleSSL; overload;
  function DHParamsFile: string; overload;
  function DHParamsFile(const AValue: string): IHorseProviderIOHandleSSL; overload;
  function CipherList: string; overload;
  function CipherList(const AValue: string): IHorseProviderIOHandleSSL; overload;
  function OnGetPassword: TPasswordEvent; overload;
  function OnGetPassword(const AValue: TPasswordEvent): IHorseProviderIOHandleSSL; overload;
end;
```

**Default: TLS 1.2** — `Method = sslvTLSv1_2` and `SSLVersions = [sslvTLSv1_2]` (Indy used to inherit TLS 1.0). Rules:

- `Method` and `SSLVersions` configure the same IOHandler: **the last setter called wins**.
- `sslvSSLv23` **is not TLS 1.3** — it is OpenSSL's "automatic negotiation" mode.
- The stock `IdSSLOpenSSL` tops out at TLS 1.2.

```pascal
THorse.IOHandleSSL
  .CertFile('server.crt')
  .KeyFile('server.key')
  .SSLVersions([sslvTLSv1_2]);
THorse.Listen(9000);
```

`THorse.IOHandleSSL` only exists on the Indy provider (Delphi). There is no equivalent on the epoll, IOCP, HttpSys, or `fphttpserver` providers — for HTTPS on those, use a reverse proxy (Nginx/Caddy) or the CrossSocket/ICS providers. The full guide is [HTTPS and TLS](guide/ssl-tls.md).

---

## Indy defaults (Console/VCL/Daemon)

Class properties of the Indy provider (`Horse.Provider.Abstract.pas` and `Horse.Provider.Console.pas`). Set them **before** `Listen`; a value you set wins over the default.

| Property | Default | Note |
|---|---|---|
| `THorse.MaxConnections` | `1024` | WebBroker module-pool ceiling (WebBroker's default is 32; 1024 avoids HTTP 500 under keep-alive + concurrency) |
| `THorse.ListenQueue` | `511` | listen backlog (the OS clamps it to `net.core.somaxconn` / `SOMAXCONN`) |
| `THorse.ReadTimeout` | `0` (ms) | 0 = no timeout (blocks indefinitely); e.g. `10000` = 10 s |
| `THorse.KeepConnectionAlive` | — | controls keep-alive on Indy |
| `THorse.Host` | `'0.0.0.0'` | |
| `THorse.Port` | `9000` | |

```pascal
THorse.MaxConnections := 4096;   // optional — overrides the 1024 default
THorse.ListenQueue    := 1024;   // optional — overrides the 511 default
THorse.ReadTimeout    := 10000;  // optional — 10 seconds per read
THorse.Listen(9000);
```

These settings apply **only to the self-hosted Indy providers** (Console/Daemon/VCL). Other providers have their own mechanisms (or none).

### TCP_NODELAY

Every self-hosted provider disables Nagle's algorithm (`TCP_NODELAY`) on each accepted connection — on Indy, via `AContext.Binding.UseNagle := False` in `OnConnect`. Without it, on Linux loopback the small request/response ping-pong collides with the kernel's ~40 ms delayed-ACK timer and throughput gets stuck at ~44 ms/request. The `fphttpserver` family and host-managed types are **not** changed: `fphttpserver` exposes no clean per-connection hook, and on host-managed types the front web server owns the Nagle policy.

---

--8<-- "includes/abbreviations.md"
