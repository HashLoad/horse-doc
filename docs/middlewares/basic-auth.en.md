---
title: Basic Auth
type: iniciante
order: 1
---

# Horse Basic Auth

**[Horse Basic Auth](https://github.com/HashLoad/horse-basic-auth)** is Horse's **Basic** authentication middleware: it reads the username and password from the `Authorization` header and calls your validation callback. It does not store users or compare passwords on its own — validation (database, file, external service) is the callback you write. For tokens instead of username/password, see [Horse JWT](horse-jwt.md).

- **Version:** 1.2.6
- **Repository:** [HashLoad/horse-basic-auth](https://github.com/HashLoad/horse-basic-auth)
- **License:** MIT

## ⚙️ Installation

You can install it easily with [`boss install`](https://github.com/HashLoad/boss):

```sh
boss install horse-basic-auth
```

Or, if you prefer to install it manually, add the folder to your project under _Project > Options > Resource Compiler > Directories and Conditionals > Include file search path_:

```
../horse-basic-auth/src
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
      Horse.BasicAuthentication, // This unit is necessary
      System.SysUtils;

    begin
      // Necessary to add the middleware to Horse:
      THorse.Use(HorseBasicAuthentication(
        function(const AUsername, APassword: string): Boolean
        begin
          // Here inside you can access your database and validate if username and password are valid
          Result := AUsername.Equals('user') and APassword.Equals('password');
        end));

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
      Horse.BasicAuthentication, // This unit is necessary
      SysUtils;

    procedure GetPing(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      Res.Send('Pong');
    end;

    function DoLogin(const AUsername, APassword: string): Boolean;
    begin
      // Here inside you can access your database and validate if username and password are valid
      Result := AUsername.Equals('user') and APassword.Equals('password');
    end;

    begin
      // Necessary to add the middleware to Horse:
      THorse.Use(HorseBasicAuthentication(DoLogin));

      THorse.Get('/ping', GetPing);
      THorse.Listen(9000);
    end.
    ```

The example above uses a fixed username and password (`user`/`password`) only to demonstrate the callback — in production, validate against your database or identity provider, and never leave fixed credentials in the code.

## ⚙️ Configuration — `THorseBasicAuthenticationConfig`

Configuration is fluent, via `THorseBasicAuthenticationConfig.New`, passed as the second argument of `HorseBasicAuthentication`:

| Option | Description | Default |
| ----- | --------- | ------ |
| `.Header('X-My-Header-Authorization')` | Header where the credentials are read | `Authorization` |
| `.SkipRoutes(['/ping'])` | Routes ignored by authentication | No route skipped |

```delphi
// The default header for receiving credentials is "Authorization".
// You can change it if needed:
THorse.Use(HorseBasicAuthentication(MyCallbackValidation, THorseBasicAuthenticationConfig.New.Header('X-My-Header-Authorization')));

// You can also skip routes:
THorse.Use(HorseBasicAuthentication(MyCallbackValidation, THorseBasicAuthenticationConfig.New.SkipRoutes(['/ping'])));
```

## 📌 Status codes

This middleware can return the following status codes:

- [401](https://httpstatuses.com/401) — Unauthorized: missing credential, invalid authentication type, or invalid username/password;
- [500](https://httpstatuses.com/500) — Internal Server Error: error decoding the credentials' Base64.

## Order in the chain

Basic Auth is an authentication middleware: register it **after** `Jhonson` and close to the handler, as in the typical composition — `HandleException → Logger → CORS → Jhonson → JWT/Basic Auth`. To protect only some routes, register it with `AddCallback` instead of global `Use`; see [Using middlewares](using-middlewares.md).

## ⚠️ Warnings

- Basic Auth sends credentials in Base64 — which is **not** encryption. Always use it with HTTPS; see [HTTPS and TLS](../guide/ssl-tls.md).
- Repository link: [https://github.com/HashLoad/horse-basic-auth](https://github.com/HashLoad/horse-basic-auth).
- If you have any suggestions, send a **Pull Request**.
- `Horse Basic Auth` is free and open source, licensed under the [MIT License](https://github.com/HashLoad/horse-basic-auth/blob/master/LICENSE).

--8<-- "includes/abbreviations.md"
