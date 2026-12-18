# HTTPS and TLS

This guide shows how to serve a Horse API over HTTPS, when to configure TLS directly in the application, and when to leave that job to a reverse proxy.

> **Version:** Horse 3.3.16. The TLS policy described here applies to the built-in Indy providers (Console, Daemon, and VCL) on Delphi.

## What each provider offers

Not every Horse provider does TLS. Before choosing how to enable HTTPS, check what your transport supports:

| Provider | HTTPS |
|---|---|
| Indy (Console, Daemon, VCL — Delphi default) | Yes, via `THorse.IOHandleSSL` (OpenSSL) |
| HttpSys (Windows, built-in) | **No** — HTTP only |
| IOCP (Windows, built-in) | **No** — no TLS; use a reverse proxy or ICS/CrossSocket |
| epoll (Linux, built-in) | **No** — no TLS; use a reverse proxy |
| fphttpserver (FPC default) | **No** — no TLS; use a reverse proxy |

If your provider does not offer HTTPS, binding a certificate in the operating system does not change that: TLS termination has to happen somewhere else — in practice, in a reverse proxy in front of Horse (see [Reverse proxy](#reverse-proxy-nginx-or-caddy)).

## HTTPS on Indy: `THorse.IOHandleSSL`

The default provider (Indy) manages TLS with the OpenSSL library, through the `THorse.IOHandleSSL` property, of type `IHorseProviderIOHandleSSL` (unit `Horse.Provider.IOHandleSSL.Contract`).

Prerequisites:

- A certificate (for example, `server.crt`) and a private key (for example, `server.key`) in PEM format.
- OpenSSL binaries compatible with Indy's `IdSSLOpenSSL` adapter, in the same folder as the application or on the system `Path`, in the correct architecture (32 or 64 bit).

```pascal
uses
  Horse,
  IdSSLOpenSSL; // Indy unit with the OpenSSL adapter

begin
  THorse.IOHandleSSL
    .CertFile('caminho/para/o/certificado.crt')
    .KeyFile('caminho/para/a/chave.key')
    .SSLVersions([sslvTLSv1_2]);

  THorse.Listen(9000);
end;
```

### The `IHorseProviderIOHandleSSL` interface

All methods are fluent (they return the interface itself) and have a read overload — `CertFile` with no argument returns the current value, `CertFile('...')` sets it and returns the interface for chaining:

| Method | Effect |
|---|---|
| `Active: Boolean` / `Active(const AValue: Boolean)` | Enables or disables the SSL handler |
| `CertFile` / `CertFile(const AValue: string)` | Certificate file (PEM) |
| `RootCertFile` / `RootCertFile(const AValue: string)` | Root certificate file (trust chain) |
| `KeyFile` / `KeyFile(const AValue: string)` | Private key file (PEM) |
| `Method` / `Method(const AValue: TIdSSLVersion)` | Single SSL/TLS version (see below) |
| `SSLVersions` / `SSLVersions(const AValue: TIdSSLVersions)` | Set of allowed versions |
| `DHParamsFile` / `DHParamsFile(const AValue: string)` | Diffie-Hellman parameters file |
| `CipherList` / `CipherList(const AValue: string)` | Cipher list (TLS up to 1.2) |
| `OnGetPassword` / `OnGetPassword(const AValue: TPasswordEvent)` | Event fired when the private key asks for a password |

### Default version: TLS 1.2 only

New handlers accept **only TLS 1.2 by default** — previously they inherited Indy's default, which accepted TLS 1.0. Applications relying on implicit TLS 1.0 must migrate their clients; explicit legacy configurations remain accepted for compatibility, but enabling TLS 1.0/1.1 is discouraged.

### `Method` vs. `SSLVersions`: the last setter wins

`Method(...)` and `SSLVersions(...)` are two views of the **same** policy — not independent settings. The last setter called wins, using the installed Indy's own normalization. For example:

```pascal
THorse.IOHandleSSL
  .SSLVersions([sslvTLSv1])   // would be TLS 1.0...
  .Method(sslvTLSv1_2);       // ...but this setter wins: TLS 1.2 applies
```

`SSLVersions` is an **unordered** allow-list, not a preference or retry list: with several allowed versions, Indy/OpenSSL negotiates the highest version supported by both sides. Horse does not try each element in enum order.

### `sslvSSLv23` is not TLS 1.3

`sslvSSLv23` is Indy's historical negotiation selector — **not** TLS 1.3. It keeps Indy's legacy semantics, including permission for obsolete SSL versions. Always prefer an explicit version set, such as `[sslvTLSv1_2]`.

### Stock adapter limit: TLS 1.2 at most

The `IdSSLOpenSSL` adapter shipped with Indy supports **at most TLS 1.2** and requires compatible OpenSSL binaries. This policy does **not** add TLS 1.3 or upgrade OpenSSL. If you need TLS 1.3, use a TLS-capable external provider (ICS, CrossSocket) or a reverse proxy.

## HttpSys does not offer HTTPS

The built-in HttpSys provider (Windows, kernel mode) serves **HTTP only**. It does not offer HTTPS today, and binding a certificate with `netsh http add sslcert` does not change that capability in Horse. To serve HTTPS with HttpSys, use TLS termination in a reverse proxy or a provider with documented HTTPS support.

## Reverse proxy: Nginx or Caddy

In corporate and high-concurrency environments, the recommended practice is to put a **reverse proxy** (Nginx, Caddy, or Apache) in front of the Horse server and let it own TLS.

```
[ Client ]  --- ( HTTPS / port 443 ) --->  [ Nginx / Caddy ]  --- ( HTTP / port 9000 ) --->  [ Horse API ]
```

Advantages:

1. **Security and isolation.** The proxy intercepts public traffic and forwards clean traffic (usually over local HTTP) to the Horse executable.
2. **Automatic renewal.** Modern edge servers such as Caddy manage and renew valid Let's Encrypt certificates without stopping or recompiling the Delphi application.
3. **Performance.** The Delphi executable spends no CPU on the TLS *handshake*.

Minimal Nginx example (Horse keeps listening on HTTP port 9000, with no TLS configuration in code):

```nginx
server {
    listen 443 ssl;
    server_name api.exemplo.com;

    ssl_certificate     /etc/letsencrypt/live/api.exemplo.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.exemplo.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:9000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Details worth attention when using a reverse proxy:

- **Horse sees the proxy IP, not the client IP.** If the application needs the real IP (logs, rate limiting), read the `X-Forwarded-For` header — otherwise `Req.RemoteAddr` returns the proxy address. See [THorseRequest](../api/request.md).
- **The application stays on plain HTTP internally.** There is nothing to configure in `THorse.IOHandleSSL` in this design — and that is exactly the point: TLS terminates at the proxy.
- **Redirect HTTP to HTTPS at the proxy**, so no client reaches the API over plain HTTP unnoticed.

## Decision summary

| Scenario | Recommended |
|---|---|
| Local development or a quick HTTPS test | `THorse.IOHandleSSL` with a self-signed certificate |
| Production on Windows/Linux with a single server | Reverse proxy (Nginx/Caddy) + Horse on local HTTP |
| Production and the team requires TLS 1.3 | Reverse proxy or a TLS-capable external provider |
| HttpSys, IOCP, or epoll provider | Reverse proxy (these providers do no TLS) |

## Next steps

- [Security and authentication](security-auth.md) — never transmit tokens or credentials over plain HTTP.
- [Providers](../providers.md) — capability matrix per provider.
- [Deployment](deployment.md) — ways to publish the application, including systemd and Windows services.

--8<-- "includes/abbreviations.md"
