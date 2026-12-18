# Compiler support

Horse targets a broad range of Delphi and Free Pascal versions. This page lists what is supported, what is tested, and the per-provider / per-application-type considerations.

**Framework version for this documentation: Horse 3.3.16.** For the two-axis model (provider × application type), see [Providers](../providers.md); for the deployment shapes of each combination, see [Deployment](deployment.md).

## Delphi

| Version | Compiler version | Status |
|---|---|---|
| Delphi 13 Florence | 38.0 | Supported |
| Delphi 12 Athens | 36.0 | **Recommended** |
| Delphi 11 Alexandria | 35.0 | Supported |
| Delphi 10.4 Sydney | 34.0 | Supported |
| Delphi 10.3 Rio | 33.0 | Supported |
| Delphi 10.2 Tokyo | 32.0 | Supported |
| Delphi 10.1 Berlin | 31.0 | Supported |
| Delphi 10 Seattle | 30.0 | Supported |
| Delphi XE8 | 29.0 | Supported |
| Delphi XE7 | 28.0 | **Minimum** |

CI runs on Delphi 11 and 12, against the official `tests/` suite. Anything below 10.4 receives source-compatibility consideration but isn't actively exercised.

> **Verified minimum:** Delphi **XE7** is the minimum supported version — confirmed
> in the core's `README.md` and in `doc/compiler-support.md` (version 3.3.16).
> It is the same figure cited on the home page and in the FAQ of this
> documentation.

## Free Pascal / Lazarus

| Version | Status |
|---|---|
| FPC 3.2.2 + Lazarus 2.2 | **Recommended** |
| FPC 3.2.0 + Lazarus 2.0 | Supported |
| FPC 3.3.1 (trunk) | Supported with `{$MODE DELPHI}{$H+}` |

Every Lazarus program using Horse starts with `{$MODE DELPHI}{$H+}` in the `.lpr`, and handlers are named procedures — the core's `getting-started.md` registers with `@GetPing`, while the README uses `GetPing` without `@`.

## Platform × provider matrix

The platform set depends on which provider is selected and which application type is being built.

### Self-hosted providers × platform

The provider owns the socket. Indy is Delphi-only; `fphttpserver` is FPC-only; CrossSocket and mORMot2 span both; ICS is Delphi-only and Windows-only with ICS V9.x; HttpSys is Windows-only (Delphi + FPC), built into Horse.

| Platform | Indy *(Delphi default)* | `fphttpserver` *(FPC default)* | CrossSocket *(`HORSE_PROVIDER_CROSSSOCKET`)* | mORMot2 *(`HORSE_PROVIDER_MORMOT`)* | ICS *(`HORSE_PROVIDER_ICS`)* | HttpSys *(`HORSE_PROVIDER_HTTPSYS`)* |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Windows x86 / x64 | ✔ | ✔ | ✔ *(IOCP)* | ✔ *(IOCP; also http.sys via `THttpApiServer`)* | ✔ *(OpenSSL 3.x/4.x; TLS 1.3, mTLS)* | ✔ *(http.sys, kernel-mode; built-in)* |
| Linux x64 | ✔ | ✔ | ✔ *(epoll, primary target)* | ✔ *(epoll)* | — *(ICS V9.x does not build for POSIX; needs ICS V10, not yet supported)* | — |
| macOS Intel / ARM64 | ✔ | ✔ | ✔ *(kqueue)* | ✔ | — | — |
| FreeBSD | — | ✔ | ✔ *(kqueue)* | ✔ *(kqueue)* | — | — |
| Android / iOS | — | — | — | — | — | — |

### Host-managed application types × platform

These don't use a self-hosted provider — the host process owns the socket. Coverage depends on what the host runs on.

| Platform | Apache module | ISAPI *(IIS)* | CGI | FastCGI |
|---|:---:|:---:|:---:|:---:|
| Windows x86 / x64 | ✔ | ✔ | ✔ | ✔ |
| Linux x64 | ✔ | — | ✔ | ✔ |
| macOS Intel / ARM64 | — | — | ✔ | — |
| FreeBSD | — | — | ✔ | — |
| Android / iOS | — | — | — | — |

(Server-side targets only — for HTTP **client** code, Delphi's HTTP libraries support broader mobile platforms.)

## Per-provider notes

### Indy — Delphi default

- Works on every Delphi version listed above. **Not available on FPC** — FPC builds use `fphttpserver` instead.
- Provider units: `Horse.Provider.Console` / `Horse.Provider.VCL` / `Horse.Provider.Daemon`.
- OpenSSL DLLs (`libeay32.dll` / `ssleay32.dll` or `libssl-1_1-x64.dll` / `libcrypto-1_1-x64.dll`) must accompany the binary for HTTPS.

### `fphttpserver` — FPC default

- Works on every FPC version listed above. **Not available on Delphi** — Delphi builds use Indy instead.
- Provider units: `Horse.Provider.FPC.Daemon` / `Horse.Provider.FPC.HTTPApplication` / `Horse.Provider.FPC.LCL`.
- SSL via OpenSSL, through FPC's standard HTTP SSL handlers — no Indy dependency.

> **Correct unit names.** `Horse.Provider.FPCHTTPApp` and `Horse.Provider.Lazarus`
> **do not exist**. The correct names are `Horse.Provider.FPC.HTTPApplication`
> and `Horse.Provider.FPC.LCL`.

### CrossSocket — optional, cross-compiler

- Requires **Delphi 10.2 Tokyo or later** (the `Delphi-Cross-Socket` library uses inline `var` and `System.Net` types not present in earlier versions).
- Requires **FPC 3.2.0 or later** for FPC builds.
- Tested platforms: Windows x64, Linux x64, macOS ARM64.
- Replaces Indy (Delphi) and `fphttpserver` (FPC) with a single async transport for both compilers.
- **Manual installation** (not via Boss): clone [`winddriver/Delphi-Cross-Socket`](https://github.com/winddriver/Delphi-Cross-Socket) (upstream) and add its search paths. Upstream does **not** bundle CnPack — also clone [`cnpack/cnvcl`](https://github.com/cnpack/cnvcl) and add `Source/Common` + `Source/Crypto` to the search path (Delphi-Cross-Socket's `Utils.Hash.pas` requires `CnMD5`, `CnSHA1`, `CnSHA2`, `CnSM3`, and `CnPemUtils` plus their transitive deps).
- Supported alternative, in a single clone: the [`freitasjca/Delphi-Cross-Socket v1.0.3`](https://github.com/freitasjca/Delphi-Cross-Socket/releases/tag/v1.0.3) release, which bundles CnPack and ships two `Net.CrossSslSocket.*` mTLS patches pre-applied. Use it when `SSLVerifyPeer = True` or when you prefer one-dependency convenience. Trade-off: the fork lags upstream's commit history between syncs.
- See [`horse-provider-crosssocket`](https://github.com/freitasjca/horse-provider-crosssocket#readme) for the full three-path install runbook and the current per-version test matrix.

### mORMot2 — optional, cross-compiler

- Compatible with **Delphi 7 through 12.3 Athens** — the broadest compiler range of any provider thanks to mORMot's own long-standing legacy support. Horse-side adapter units carry `{$IF CompilerVersion >= 32.0}` guards (Delphi 10.2+) on a small number of `Int64`/`Integer` boundaries; XE7+ otherwise.
- Requires **FPC 3.2.0 or later** for FPC builds.
- Tested platforms: Windows x86 / x64, Linux x64, macOS ARM64.
- Replaces Indy (Delphi) and `fphttpserver` (FPC) with [mORMot2](https://github.com/synopse/mORMot2)'s `THttpServer` (IOCP / epoll) — pure Pascal, no compiled C library dependencies for standard HTTP. On Windows, swap `THttpServer` for `THttpApiServer` to get **kernel-mode http.sys HTTP** with zero code change.
- mORMot2 is **not** available via `boss install` — clone [synopse/mORMot2](https://github.com/synopse/mORMot2) directly and add the search-path entries documented in [`horse-provider-mormot`](https://github.com/freitasjca/horse-provider-mormot#readme).
- On Delphi the build also requires the **precompiled `.obj` blobs** from `mormot2static.7z` (latest mORMot2 release) extracted into `mORMot2\static\delphi\`. Without these the linker fails with `E1026 File not found: '..\..\static\delphi\zlibdeflate.obj'`. The FPC variants use `.o` files under `mORMot2\static\<target>` configured via the project's `-Fl` paths.
- See [`horse-provider-mormot`](https://github.com/freitasjca/horse-provider-mormot#readme) for the current per-version test matrix and configuration record (`THorseMormotConfig`).

### ICS — optional, Delphi, Windows

- Requires **Delphi 2009 or later** (OverbyteICS's minimum) — recommended **10.4 Sydney+** to match the rest of the stack. **Delphi on Windows only.** ICS V9.x refuses to compile for POSIX: `OverbyteIcsTypes.pas` stops any POSIX build with "ICS V9 does nbt build for Posix, use ICS V10". Linux needs ICS V10 (in beta), which the provider does not support yet. A **Lazarus/FPC** port is **not viable** — ICS compiles out OpenSSL under FPC.
- Replaces Indy with [OverbyteICS](https://wiki.overbyte.eu/wiki/index.php/ICS_Download)'s `THttpServer` / `TSslHttpServer`. Distinctive value: **modern OpenSSL 3.x / 4.x** (TLS 1.3, SNI, mTLS); with ICS V9.7 defaults (`OpenSSL_Resource_Files`) the OpenSSL DLLs are embedded as resources and extracted on first use.
- **Manual installation** (not Boss): install OverbyteICS following the **official ICS instructions** — download/clone ICS (v9.x) and add its `Source/` folder to your search path; then add `horse-provider-ics/src`.
- v1 limitations: uploads must send `Content-Length` (chunked request bodies are rejected by ICS); keep-alive is disabled. See the provider README's *Known limitations*.
- See [`horse-provider-ics`](https://github.com/freitasjca/horse-provider-ics#readme) for setup, the A–K test suite, and the ICS-specific notes.

### HttpSys — optional, Windows-only, built-in

- **Built into Horse** — the `Horse.Provider.HttpSys` unit ships with the framework; **no external library, no Boss dependency**. Just add `HORSE_PROVIDER_HTTPSYS` to your project's Conditional Defines.
- **Windows only**, on **both Delphi and FPC/Lazarus** — it binds `httpapi.dll`, the Windows **http.sys** kernel-mode HTTP stack (the same stack IIS rides). Selecting it on a non-Windows target is a compile error.
- No DLLs to ship — http.sys is part of the OS. Two **machine-level** prerequisites apply because http.sys is global: a **URL reservation** (`netsh http add urlacl …`) for non-`localhost` hosts or privileged ports, and an **`netsh http add sslcert …`** binding for HTTPS (certificate lives in the Windows store, not a `.pem`).
- **Mutually exclusive** with CrossSocket / mORMot2 / ICS.

## Host-managed application types

Apache / ISAPI / CGI / FastCGI **do not use a self-hosted provider** — none of Indy, `fphttpserver`, CrossSocket, mORMot2, ICS, or HttpSys is involved. The host process (Apache httpd, IIS, the web server) owns the socket and hands the request to Horse via `Web.HTTPApp` (Delphi) or `fpFCGI` / `fpHTTP` (FPC) subclasses.

- **Apache module** — Delphi (`Web.HTTPD24Impl`, `Web.ApacheApp`). Build the `.so` / `.dll` matching the Apache architecture.
- **ISAPI extension** — Delphi only (`Web.Win.ISAPIApp`). Windows + IIS. Match the architecture of the IIS application pool (32-bit pool → Win32 build).
- **CGI** — Delphi (`Web.CGIApp`) and FPC. Cross-platform; one process per request.
- **FastCGI** — FPC (`fpFCGI`). Persistent process; talks to the web server via Unix socket or TCP. Delphi FCGI requires a third-party library and is not part of the shipped Horse providers.

## Compiler-version guards in the source

Horse uses a few defensive guards. If you're contributing patches:

- `{$IF DEFINED(FPC)}` — branch FPC-only code (different RTL, different generics syntax).
- `{$IF CompilerVersion >= 32.0}` — Delphi 10.2 Tokyo introduced `Int64` return types on `TWebRequest.GetIntegerVariable` / `TWebResponse.SetIntegerVariable`. Anything that overrides those needs the guard.
- `{$IF CompilerVersion >= 33.0}` — Delphi 10.3 Rio introduced inline `var`. Horse core avoids inline `var` so it remains compilable on XE7.

For every change, **test‑compile** against both **Delphi** (e.g., `dcc32`, `dcc64`) and **FPC** (`fpc`). Anonymous procedures, generics, and Web/HTTPApp types are the most common cross-compiler trip points.

## Reporting a version-specific bug

When opening an issue:

1. Include the **exact Delphi / FPC version** and the **target platform** (Win64, Linux64, …).
2. Include the **provider define(s)** active in your project.
3. State whether the bug is reproducible on the matching provider sample under `samples/`.

The triage is usually quick once the platform and provider are pinned.

## See also

- [Deployment](deployment.md) — the deployment shapes per application type
- [Providers](../providers.md) — the two-axis model: which provider × application-type combinations exist and which units each one `uses`

--8<-- "includes/abbreviations.md"
