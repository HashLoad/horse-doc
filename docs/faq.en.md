---
title: Frequently asked questions
type: beginner
order: 1
---

# Frequently asked questions

## What is Horse?

**Horse** is a fast, minimalist web framework for building REST APIs, inspired by [Express](https://expressjs.com/) for Node.js and compatible with **Delphi** and **Lazarus**. Its architecture is modular: the application contains only the essential features, plugged together through [middlewares](middlewares/middlewares.md).

## How do I install Horse?

With [Boss](https://github.com/HashLoad/boss), the dependency manager for Delphi and Lazarus:

```sh
boss init
boss install horse
```

See the full step-by-step guide on the [Installation](installation.md) page.

## Which Delphi and Lazarus versions are supported?

The minimum compatible version is **Delphi XE7** — all later versions work. For Lazarus, it is recommended to always use the latest available version, since the IDE is free and upgrading costs nothing.

## Which port does the server listen on by default?

On port **9000**, on all interfaces (`0.0.0.0`). To change it, pass the port to `Listen`:

```delphi
THorse.Listen(8080);
```

You can also pass the host: `THorse.Listen(8080, '127.0.0.1')`.

## How do I know which Horse version I am using?

```delphi
WriteLn(THorse.Version); // e.g.: 3.3.16
```

## How do I work with JSON?

With the official **Jhonson** middleware (`boss install jhonson`). Register it before the routes and read the request body as a JSON object:

```delphi
uses
  Horse,
  Horse.Jhonson,
  System.JSON;

begin
  THorse.Use(Jhonson);

  THorse.Post('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
    var
      LBody: TJSONObject;
    begin
      LBody := Req.Body<TJSONObject>;
      Res.Send<TJSONObject>(LBody);
    end);

  THorse.Listen(9000);
end.
```

Without Jhonson, `Req.Body` returns the body as a string.

## How do I read route parameters and the query string?

Route parameters use `:name` in the path and are read from `Req.Params`:

```delphi
THorse.Get('/users/:id',
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  begin
    Res.Send('User: ' + Req.Params['id']);
  end);
```

`GET /users/42` responds `User: 42`. Path parameters are always strings — convert them with `StrToInt`, `TryStrToInt`, etc.

Query string values (`?name=ana`) are read from `Req.Query`:

```delphi
Res.Send('Hello, ' + Req.Query['name']);
```

## Why do I get 404 or 405?

- **404 Not Found**: no registered path matches the requested URL.
- **405 Method Not Allowed**: the path exists, but not for the method used (for example, `POST` on a route registered only with `GET`). The response includes the `Allow` header with the methods accepted on that path.

## How do I handle errors in routes?

Raise an `EHorseException` to return a JSON error with the status of your choice:

```delphi
raise EHorseException.New
  .Error('User not found')
  .Status(THTTPStatus.NotFound);
```

The client receives a JSON with the error and the 404 status. Any other unhandled exception becomes a generic **500 Internal Server Error** — the original message is not sent to the client. To centralize handling, register a global handler with `THorse.OnError` or use the [Handle Exception](middlewares/handle-exception.md) middleware. See [Using middlewares](middlewares/using-middlewares.md#manipulador-global-de-erros-onerror).

## What is a middleware and how do I use one?

A middleware is a procedure that receives the request, the response and a `Next`, and runs before (or around) the route handler — it serves authentication, logging, CORS, JSON parsing and other cross-cutting concerns. Register it with `THorse.Use(...)` for all routes, with `.Use(...)` on a group, or as an array on the route itself. See [Using middlewares](middlewares/using-middlewares.md) and [Writing middlewares](middlewares/writing-middlewares.md).

## How do I serve static files?

The Horse core sends one file at a time with `Res.SendFile` (display) or `Res.Download` (download). To expose a whole folder — a static website, for example — use a community middleware. See [Static files](static-files.md).

## Can I run Horse as a Windows service, on Apache or on IIS?

Yes. The same route code can be packaged in several ways, changing only the project type and the compiler defines:

| Form               | Define           |
| ------------------ | ---------------- |
| Console (default)  | —                |
| VCL                | `HORSE_VCL`      |
| Windows Service    | `HORSE_DAEMON`   |
| Linux Daemon       | `HORSE_DAEMON`   |
| Apache (module)    | `HORSE_APACHE`   |
| IIS (ISAPI)        | `HORSE_ISAPI`    |
| CGI                | `HORSE_CGI`      |
| FastCGI            | `HORSE_FCGI`     |

## Which HTTP provider does Horse use?

The HTTP transport (what opens the socket and delivers requests to the handlers) is the **provider**. The default depends on the compiler: **Indy** on Delphi and **fphttpserver** on FPC. For high concurrency, the transport can be swapped with a compiler define — for example, `HORSE_PROVIDER_EPOLL` (Linux), `HORSE_PROVIDER_IOCP` (Windows), `HORSE_PROVIDER_HTTPSYS` (Windows, via the system http.sys), `HORSE_PROVIDER_CROSSSOCKET` or `HORSE_PROVIDER_MORMOT`. The handler code does not change: the same handler runs on any provider.

## Is Horse thread-safe?

Each request is processed by a single thread from start to finish — inside a handler or middleware you do not need locks. But state **shared between requests** (counters, caches, global lists) needs explicit protection (`TCriticalSection`, `TMonitor`, etc.), because different requests run on different threads depending on the provider.

## Where do I ask for help or report a bug?

- Community questions and support: Telegram channel [@hashload](https://t.me/hashload).
- Bugs and suggestions for the framework: [Horse repository issues](https://github.com/HashLoad/horse/issues).
- Bugs and suggestions for this documentation: [horse-doc repository issues](https://github.com/HashLoad/horse-doc/issues).

--8<-- "includes/abbreviations.md"
