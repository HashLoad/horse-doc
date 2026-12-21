---
title: Middlewares in Horse
type: iniciante
order: 1
---

# Middlewares in Horse

A middleware is a procedure that runs before — or around — the route handler, receiving the request, the response, and a `Next`. It is where the cross-cutting logic of an API lives: authentication, logging, CORS, JSON body parsing, compression, error handling. Horse splits middlewares into two groups: the **official** ones, maintained by [HashLoad](https://github.com/HashLoad) in their own repositories, and the **community** ones, maintained by third parties. If you have never used a middleware, start with [Using middlewares](using-middlewares.md); if you want to build your own, read [Writing middlewares](writing-middlewares.md).

## A typical composition

In practice, a Horse server combines several middlewares into a chain. A typical composition, from outermost to innermost, is:

```text
HandleException → Logger → CORS → Jhonson → JWT → Routes
```

```delphi
THorse
  .Use(HandleException) // 1. outermost — exceptions become clean responses
  .Use(Logger)          // 2. log every request
  .Use(CORS)            // 3. CORS headers
  .Use(Jhonson)         // 4. parse the JSON body
  .Use(JWT(SECRET));    // 5. authentication, close to the handler

THorse.Get('/users', ListUsers);
```

## Order matters

Registration order is execution order — the first one registered is the outermost layer of the onion (see [Using middlewares](using-middlewares.md)). Two ordering rules are mandatory among the official middlewares:

- **`Compression` before `Jhonson`**: compression needs to wrap the already serialized body; registered after it, it compresses nothing.
- **`Jhonson` before `HandleException`**: `HandleException` depends on Jhonson to serialize the error response as JSON (it is the prerequisite stated in the `handle-exception` README, and Boss installs it together with it).

> **Note:** the typical composition above registers `HandleException` as the outermost layer, while the `handle-exception` README asks for `Jhonson` before it. Both orders circulate in the documentation and in the READMEs; when in doubt, follow the `handle-exception` README (Jhonson first) and see the discussion in the batch `NOTES.md`.

## 🧬 Official middlewares

Each official middleware lives in its own repository, with its own version. The Horse version used as a reference on these pages is **3.3.16**.

| Middleware | Repository | Version | Delphi | Lazarus | Description |
| --- | --- | --- | --- | --- | --- |
| [Jhonson](jhonson.md) | [HashLoad/jhonson](https://github.com/HashLoad/jhonson) | 1.2.5 | ✔️ | ✔️ | JSON body parsing (`Req.Body<T>`) |
| [Horse JWT](horse-jwt.md) | [HashLoad/horse-jwt](https://github.com/HashLoad/horse-jwt) | 2.0.23 | ✔️ | ✔️ | **JWT** authentication |
| [Horse CORS](horse-cors.md) | [HashLoad/horse-cors](https://github.com/HashLoad/horse-cors) | 1.0.9 | ✔️ | ✔️ | Enables **CORS** |
| [Octet Stream](octet-stream.md) | [HashLoad/horse-octet-stream](https://github.com/HashLoad/horse-octet-stream) | 1.9.13 | ✔️ | ✔️ | Sending and receiving **streams** (files) |
| [Horse Basic Auth](basic-auth.md) | [HashLoad/horse-basic-auth](https://github.com/HashLoad/horse-basic-auth) | 1.2.6 | ✔️ | ✔️ | **Basic** authentication (username/password) |
| [Horse Compression](horse-compression.md) | [HashLoad/horse-compression](https://github.com/HashLoad/horse-compression) | 1.1.15 | ✔️ | ✔️ | **DEFLATE/GZIP** response compression |
| [Handle Exception](handle-exception.md) | [HashLoad/handle-exception](https://github.com/HashLoad/handle-exception) | 0.2.1 | ✔️ | ✔️ | Exception handling with a JSON response |
| [Horse Logger](horse-logger/how-to-use.md) | [HashLoad/horse-logger](https://github.com/HashLoad/horse-logger) | 2.0.11 | ✔️ | ✔️ | Access logging (manager + providers) |
| [Horse Logger — Console](horse-logger/providers/console.md) | [HashLoad/horse-logger-provider-console](https://github.com/HashLoad/horse-logger-provider-console) | 1.0.11 | ✔️ | ✔️ | Log provider for the **console** |
| [Horse Logger — File](horse-logger/providers/file.md) | [HashLoad/horse-logger-provider-logfile](https://github.com/HashLoad/horse-logger-provider-logfile) | 1.0.15 | ✔️ | ✔️ | Log provider for **files** |
| [Response Cache](response-cache.md) | [HashLoad/response-cache](https://github.com/HashLoad/response-cache) | 1.0.0 | ? | ? | HTTP response caching |
| [Horse Wizard](horse-wizard.md) | [HashLoad/horse-wizard](https://github.com/HashLoad/horse-wizard) | 1.0.0 | ✔️ | ❌ | Project and controller wizard in the Delphi IDE |

## 🌱 Community middlewares

These middlewares are created and maintained by the Horse community. If you created a middleware and want it to appear in this list, send a `pull request` to [horse-doc](https://github.com/HashLoad/horse-doc).

| Middleware | Delphi | Lazarus |
| --- | --- | --- |
| [bittencourtthulio/etag](https://github.com/bittencourtthulio/Horse-ETag) | ✔️ | ✔️ |
| [bittencourtthulio/paginate](https://github.com/bittencourtthulio/Horse-Paginate) | ✔️ | ✔️ |
| [bittencourtthulio/cachecontrol](https://github.com/bittencourtthulio/horse-cachecontrol) | ✔️ | ❌ |
| [gabrielbaltazar/gbswagger](https://github.com/gabrielbaltazar/gbswagger) | ✔️ | ❌ |
| [WillHubner/socketIO](https://github.com/WillHubner/Horse-SocketIO) | ✔️ | ❌ |
| [dliocode/ratelimit](https://github.com/dliocode/horse-ratelimit) | ✔️ | ❌ |
| [dliocode/slowdown](https://github.com/dliocode/horse-slowdown) | ✔️ | ❌ |
| [giorgiobazzo/upload](https://github.com/giorgiobazzo/horse-upload) | ✔️ | ❌ |
| [dliocode/query](https://github.com/dliocode/horse-query) | ✔️ | ❌ |
| [CarlosHe/healthcheck](https://github.com/CarlosHe/horse-healthcheck) | ✔️ | ❌ |
| [CarlosHe/staticfiles](https://github.com/CarlosHe/horse-staticfiles) | ✔️ | ❌ |
| [CachopaWeb/horse-server-static](https://github.com/CachopaWeb/horse-server-static) | ✔️ | ✔️ |
| [arvanus/horse-exception-logger](https://github.com/arvanus/horse-exception-logger) | ✔️ | ✔️ |
| [claudneysessa/Horse-CSResponsePagination](https://github.com/claudneysessa/Horse-CSResponsePagination) | ✔️ | ❌ |
| [claudneysessa/Horse-XSuperObjects](https://github.com/claudneysessa/Horse-XSuperObjects) | ✔️ | ❌ |
| [andre-djsystem/horse-bearer-auth](https://github.com/andre-djsystem/horse-bearer-auth) | ✔️ | ✔️ |
| [andre-djsystem/horse-manipulate-request](https://github.com/andre-djsystem/horse-manipulate-request) | ✔️ | ✔️ |
| [andre-djsystem/horse-manipulate-response](https://github.com/andre-djsystem/horse-manipulate-response) | ✔️ | ✔️ |
| [antoniojmsjr/Horse-IPGeoLocation](https://github.com/antoniojmsjr/Horse-IPGeoLocation) | ✔️ | ❌ |
| [antoniojmsjr/Horse-XMLDoc](https://github.com/antoniojmsjr/Horse-XMLDoc) | ✔️ | ❌ |
| [isaquepinheiro/horse-jsonbr](https://github.com/HashLoad/JSONBr) | ✔️ | ❌ |
| [IagooCesaar/Horse-JsonInterceptor](https://github.com/IagooCesaar/Horse-JsonInterceptor) | ✔️ | ❌ |
| [dliocode/horse-datalogger](https://github.com/dliocode/horse-datalogger) | ✔️ | ❌ |
| [weslleycapelari/horse-documentation](https://github.com/weslleycapelari/horse-documentation) | ✔️ | ❌ |
| [weslleycapelari/horse-validator](https://github.com/weslleycapelari/horse-validator) | ✔️ | ❌ |
| [regyssilveira/horse-rate-limit](https://github.com/regyssilveira/horse-rate-limit) | ✔️ | ✔️ |
| [regyssilveira/horse-compression-v2](https://github.com/regyssilveira/horse-compression-v2) | ✔️ | ✔️ |
| [regyssilveira/horse-static](https://github.com/regyssilveira/horse-static) | ✔️ | ✔️ |
| [regyssilveira/horse-dto](https://github.com/regyssilveira/horse-dto) | ✔️ | ✔️ |
| [regyssilveira/horse-rbac](https://github.com/regyssilveira/horse-rbac) | ✔️ | ✔️ |
| [regyssilveira/horse-schema-validation](https://github.com/regyssilveira/horse-schema-validation) | ✔️ | ✔️ |
| [regyssilveira/horse-multipart](https://github.com/regyssilveira/horse-multipart) | ✔️ | ✔️ |
| [regyssilveira/horse-helmet](https://github.com/regyssilveira/horse-helmet) | ✔️ | ✔️ |
| [regyssilveira/horse-ssl-redirect](https://github.com/regyssilveira/horse-ssl-redirect) | ✔️ | ✔️ |
| [regyssilveira/horse-crud](https://github.com/regyssilveira/horse-crud) | ✔️ | ✔️ |
| [regyssilveira/horse-request-id](https://github.com/regyssilveira/horse-request-id) | ✔️ | ✔️ |
| [regyssilveira/horse-sanitize](https://github.com/regyssilveira/horse-sanitize) | ✔️ | ✔️ |
| [usofm/horse-neon](https://github.com/usofm/horse-neon) | ✔️ | ❌ |
| [marcelojaloto/SwagDoc](https://github.com/marcelojaloto/SwagDoc) | ✔️ | ❌ |

**SwagDoc** is the only community middleware with its own page in this documentation: [SwagDoc](swagdoc.md) — it generates the API's OpenAPI/Swagger document and publishes the documentation UI. **gbswagger** is the predecessor of SwagDoc: if you use gbswagger, see the [gbswagger → SwagDoc migration guide](https://github.com/marcelojaloto/SwagDoc/blob/master/Migration-gbswagger-to-SwagDoc.pt-BR.md).

## 📊 Telemetry

These middlewares are focused on application observability, metrics, and tracing:

| Middleware | Delphi | Lazarus |
| --- | --- | --- |
| [marcobreveglieri/horse-prometheus-metrics](https://github.com/marcobreveglieri/horse-prometheus-metrics) | ✔️ | ❌ |
| [regyssilveira/horse-opentelemetry](https://github.com/regyssilveira/horse-opentelemetry) | ✔️ | ✔️ |
| [regyssilveira/horse-prometheus](https://github.com/regyssilveira/horse-prometheus) | ✔️ | ✔️ |

## ⚠️ Warnings

- **HashLoad does not support** the middlewares offered by the community. Questions and issues should be handled directly in each project's repository.
- The versions in the official table were re-checked on 2026-12-21 and are still the latest releases; check the current version in each middleware's repository before installing. Response Cache's Delphi/Lazarus compatibility has not been confirmed yet — its README does not carry that information.
- If you have any suggestions, send a **Pull Request**.

--8<-- "includes/abbreviations.md"
