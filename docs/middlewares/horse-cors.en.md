---
title: Horse CORS
type: iniciante
order: 1
---

# Horse CORS

**[Horse CORS](https://github.com/HashLoad/horse-cors)** is Horse's **CORS** middleware: it adds the `Access-Control-*` headers to responses, so the browser allows a front-end on another origin to consume your API. It is not a security mechanism — CORS does not protect the API against direct requests (curl, Postman, another server): it only tells the browser which cross origins are allowed.

- **Version:** 1.0.9
- **Repository:** [HashLoad/horse-cors](https://github.com/HashLoad/horse-cors)
- **License:** MIT

## ❓ What is CORS?

Cross-Origin Resource Sharing (CORS) is an HTTP-header based mechanism that allows a server to indicate any origins (domain, scheme, or port) other than its own from which a browser should permit loading resources. CORS also relies on a mechanism by which browsers make a "preflight" request to the server hosting the cross-origin resource, in order to check whether the server will permit the actual request. In that preflight, the browser sends headers that indicate the HTTP method and headers that will be used in the actual request.

An example of a cross-origin request: front-end JavaScript code served from `https://domain-a.com` uses XMLHttpRequest to make a request to `https://domain-b.com/data.json`.

For security reasons, browsers restrict cross-origin HTTP requests initiated from scripts. For example, XMLHttpRequest and the Fetch API follow the same-origin policy. This means that a web application using those APIs can only request resources from the same origin the application was loaded from, unless the response from other origins includes the correct CORS headers.

The CORS mechanism supports secure cross-origin requests and data transfers between browsers and servers. Modern browsers use CORS in APIs such as XMLHttpRequest or Fetch to mitigate the risks of cross-origin HTTP requests.

Learn more about CORS at: [https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS).

## ⚙️ Installation

You can install it easily with [`boss install`](https://github.com/HashLoad/boss):

```sh
boss install horse-cors
```

Or, if you prefer to install it manually, add the folder to your project under _Project > Options > Resource Compiler > Directories and Conditionals > Include file search path_:

```
../horse-cors/src
```

## ✔️ Compatibility

| Delphi | Lazarus |
| ------ | ------- |
| ✔️ | ✔️ |

## 🤙 Minimal example

=== "Delphi"

    ```delphi
    uses
      Horse,
      Horse.CORS, // This unit is necessary
      System.SysUtils;

    begin
      // Necessary to add the middleware to Horse:
      THorse.Use(CORS);

      THorse.Get('/ping',
        procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
        begin
          Res.Send('pong');
        end);

      THorse.Listen(9000);
    end.
    ```

=== "Lazarus"

    ```pascal
    {$MODE DELPHI}{$H+}

    uses
      {$IFDEF UNIX}{$IFDEF UseCThreads}
      cthreads,
      {$ENDIF}{$ENDIF}
      Horse,
      Horse.CORS, // This unit is necessary
      SysUtils;

    procedure GetPing(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      Res.Send('Pong');
    end;

    begin
      // Necessary to add the middleware to Horse:
      THorse.Use(CORS);

      THorse.Get('/ping', GetPing);

      THorse.Listen(9000);
    end.
    ```

## ⚙️ Configuration — the `HorseCORS` singleton

Configuration is fluent and done on the global `HorseCORS` object, **before** `THorse.Use(CORS)`:

```delphi
HorseCORS
  .AllowedOrigin('*')
  .AllowedCredentials(True)
  .AllowedHeaders('*')
  .AllowedMethods('*')
  .ExposedHeaders('*');

THorse.Use(CORS);
```

| Option | Description | Default |
| ----- | --------- | ------ |
| `AllowedOrigin('*')` | Allowed origin (`'*'` accepts any origin; a list separated by comma, semicolon, or space restricts origins — an origin outside the list gets `'null'`) | `'*'` |
| `AllowedCredentials(True)` | Allows credentials to be sent (cookies, `Authorization` header) | `True` (`'true'`) |
| `AllowedHeaders('*')` | Headers the client may send | `'*'` |
| `AllowedMethods('*')` | Allowed HTTP methods | `'*'` |
| `ExposedHeaders('*')` | Response headers the client-side JavaScript may read | `'*'` |

The defaults above are the initial values defined in the source (`Horse.CORS.pas`, `initialization` section) — the README has no defaults table. With no configuration at all, the middleware already answers with CORS open to any origin.

> **Attention:** the configuration lives in unit-level global variables (`Horse.CORS.pas`). It is not possible to run two Horse servers with different CORS policies in the same process — the last configuration applied applies to all of them. See [Writing middlewares](writing-middlewares.md).

> **Note:** the middleware's README example shows `.AllowedCredentials('true')` with a string; in the current source the parameter is a `Boolean` (`.AllowedCredentials(True)`). The examples on this page follow the source.

## How it works

For each request, the middleware adds the five `Access-Control-*` headers to the response. If the request origin is not in the `AllowedOrigin` list, the answered origin is `'null'` — the browser then blocks reading the response. `OPTIONS` requests (the browser's preflight) are answered directly with `204 No Content`, without reaching the handler.

## Order in the chain

CORS is an edge middleware: register it early, right after `HandleException`/`Logger` and before `Jhonson`/`JWT`, as in the typical composition — `HandleException → Logger → CORS → Jhonson → JWT`. That way, even error and authentication responses already carry the CORS headers, and the `OPTIONS` preflight is answered before any validation.

## ⚠️ Warnings

- Repository link: [https://github.com/HashLoad/horse-cors](https://github.com/HashLoad/horse-cors).
- If you have any suggestions, send a **Pull Request**.
- `Horse CORS` is free and open source, licensed under the [MIT License](https://github.com/HashLoad/horse-cors/blob/master/LICENSE).

--8<-- "includes/abbreviations.md"
