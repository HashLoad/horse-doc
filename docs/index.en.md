---
title: Welcome
type: basic
order: 1
---

# Horse

![Horse](assets/horse.png){: style="display:block;margin-left:auto;margin-right:auto;width:30%;"}

**[Horse](https://github.com/HashLoad/horse)** is a fast, minimalist web framework for building REST APIs in **Delphi** and **Lazarus**, inspired by **Express** for Node.js. Its modular architecture, built on principles such as SOLID, lets your API contain only the features essential to how it works — everything else arrives through [middlewares](middlewares/middlewares.md), installed on demand.

**Current version:** 3.3.16 · **IDEs:** Delphi and Lazarus · **Application types:** Console, Apache, ISAPI, CGI, FastCGI, Daemon (Windows Service / systemd) and VCL · **Platforms:** Windows and Linux

## First Steps

The simplest way to meet Horse is to install it and run your first server. In a few minutes you have a route responding:

```delphi
uses Horse;

begin
  THorse.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse)
    begin
      Res.Send('pong');
    end);

  THorse.Listen(9000);
end.
```

Start here:

- [Installation](installation.md) — install Horse with Boss or manually.
- [Hello world!](hello-world.md) — your first server, in Delphi and Lazarus.
- [Basic routing](basic-routing.md) — declare routes with `THorse.Get`, `Post`, `Put` and `Delete`.

## What Horse offers

- **Expressive routing** — route parameters (`/users/:id`), query strings, groups with a prefix and per-route middlewares. See [Routing](routing.md).
- **Fluent request and response** — JSON bodies with Jhonson, multipart uploads, typed cookies and standardised errors with `EHorseException`. See [Request and response](guide/request-response.md).
- **Real-time features** — native [WebSocket](guide/websocket.md) (RFC 6455) and [streaming](guide/streaming.md) with NDJSON and SSE, with no external dependencies.
- **Several transport providers** — Indy (the Delphi default), fphttpserver (the Lazarus default), epoll, IOCP and HttpSys, plus CrossSocket, mORMot2 and ICS as external packages. See [Providers](providers.md).
- **A middleware ecosystem** — JSON, JWT, CORS, compression, logging, caching and more, maintained by HashLoad or by the community.

## HashLoad

[HashLoad](https://github.com/HashLoad) is an open-source community on GitHub, maintainer of projects such as Horse and Boss. Its main goal is to foster and encourage open-source projects that the Delphi and Lazarus community lacks.

## Official middlewares

For a more organised and modular ecosystem, the official [middlewares](middlewares/middlewares.md) live in separate repositories:

| Middleware | Delphi | Lazarus | Description |
| --- | --- | --- | --- |
| [horse/json](https://github.com/HashLoad/jhonson) | ✔️ | ✔️ | Adds **JSON** compatibility |
| [horse/basic-auth](https://github.com/HashLoad/horse-basic-auth) | ✔️ | ✔️ | Enables **Basic Auth** authentication |
| [horse/cors](https://github.com/HashLoad/horse-cors) | ✔️ | ✔️ | Enables **CORS** |
| [horse/stream](https://github.com/HashLoad/horse-octet-stream) | ✔️ | ✔️ | Enables **file streaming** |
| [horse/jwt](https://github.com/HashLoad/horse-jwt) | ✔️ | ✔️ | Enables **JWT** authentication |
| [horse/exception](https://github.com/HashLoad/handle-exception) | ✔️ | ✔️ | Enables **exception handling** |
| [horse/logger](https://github.com/HashLoad/horse-logger) | ✔️ | ✔️ | Enables **logging** to console or file |
| [horse/compression](https://github.com/HashLoad/horse-compression) | ✔️ | ✔️ | Enables **content compression** |
| [horse/logger-provider-console](https://github.com/HashLoad/horse-logger-provider-console) | ✔️ | ✔️ | Log provider for the **console** |
| [horse/logger-provider-logfile](https://github.com/HashLoad/horse-logger-provider-logfile) | ✔️ | ✔️ | Log provider for **files** |
| [horse/response-cache](https://github.com/HashLoad/response-cache) | ? | ? | Enables **HTTP response caching** |
| [horse/wizard](https://github.com/HashLoad/horse-wizard) | ✔️ | ❌ | Project and controller creation wizard for the IDE |

The compatibility of `horse/response-cache` with Delphi and Lazarus has not been confirmed yet — the repository has little documentation and the middleware's own page is still being researched.

## Third-party middlewares

This is a list of middlewares created by the Horse community. If you created a middleware too and want it to appear in the list below, please send us a `pull request`!

| Middleware | Delphi | Lazarus |
| --- | --- | --- |
| [bittencourtthulio/etag](https://github.com/bittencourtthulio/Horse-ETag) | ✔️ | ✔️ |
| [bittencourtthulio/paginate](https://github.com/bittencourtthulio/Horse-Paginate) | ✔️ | ✔️ |
| [bittencourtthulio/cachecontrol](https://github.com/bittencourtthulio/horse-cachecontrol) | ✔️ | ❌ |
| [gabrielbaltazar/gbswagger](https://github.com/gabrielbaltazar/gbswagger) | ✔️ | ❌ |
| [willhubner/socketIO](https://github.com/WillHubner/Horse-SocketIO) | ✔️ | ❌ |
| [dliocode/ratelimit](https://github.com/dliocode/horse-ratelimit) | ✔️ | ❌ |
| [dliocode/slowdown](https://github.com/dliocode/horse-slowdown) | ✔️ | ❌ |
| [giorgiobazzo/upload](https://github.com/giorgiobazzo/horse-upload) | ✔️ | ❌ |
| [dliocode/query](https://github.com/dliocode/horse-query) | ✔️ | ❌ |
| [CarlosHe/healthcheck](https://github.com/CarlosHe/horse-healthcheck) | ✔️ | ❌ |
| [CarlosHe/staticfiles](https://github.com/CarlosHe/horse-staticfiles) | ✔️ | ❌ |
| [CachopaWeb/horse-server-static](https://github.com/CachopaWeb/horse-server-static) | ✔️ | ❌ |
| [arvanus/horse-exception-logger](https://github.com/arvanus/horse-exception-logger) | ✔️ | ✔️ |
| [claudneysessa/Horse-CSResponsePagination](https://github.com/claudneysessa/Horse-CSResponsePagination) | ✔️ | ❌ |
| [claudneysessa/Horse-XSuperObjects](https://github.com/claudneysessa/Horse-XSuperObjects) | ✔️ | ❌ |
| [andre-djsystem/horse-bearer-auth](https://github.com/andre-djsystem/horse-bearer-auth) | ✔️ | ✔️ |
| [andre-djsystem/horse-manipulate-request](https://github.com/andre-djsystem/horse-manipulate-request) | ✔️ | ✔️ |
| [andre-djsystem/horse-manipulate-response](https://github.com/andre-djsystem/horse-manipulate-response) | ✔️ | ✔️ |
| [antoniojmsjr/Horse-IPGeoLocation](https://github.com/antoniojmsjr/Horse-IPGeoLocation) | ✔️ | ❌ |
| [marcelojaloto/SwagDoc](https://github.com/marcelojaloto/SwagDoc) | ✔️ | ❌ |

[SwagDoc](middlewares/swagdoc.md) is the only community middleware with its own page in this documentation — it generates your API's OpenAPI/Swagger documentation. The full list, with the support notice, is in the [middleware catalog](middlewares/middlewares.md).

## Compatibility

If you are interested in using Horse with Delphi, the minimum version compatible with Horse is **Delphi XE7**. All later versions are compatible with the Horse framework.

If you are interested in using Horse with Lazarus, we always recommend using the latest available version, since it is a free IDE and updating it costs nothing. The recommended version is **Lazarus 2.2 with FPC 3.2.2**.

--8<-- "includes/abbreviations.md"
