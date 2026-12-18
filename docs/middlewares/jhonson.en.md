---
title: Jhonson
type: iniciante
order: 1
---

# Jhonson

**[Jhonson](https://github.com/HashLoad/jhonson)** is the middleware that parses the request's JSON body and exposes it typed. Without it, `Req.Body` is just a string; with it, `Req.Body<TJSONObject>` returns the already parsed JSON and `Res.Send<TJSONObject>` sends JSON. It is not a general-purpose JSON parser to use outside Horse — it owns JSON inside the request cycle — and it is a prerequisite for almost everything else: other middlewares (such as Handle Exception and Horse Compression) depend on it and on the order in which it is registered.

- **Version:** 1.2.5
- **Repository:** [HashLoad/jhonson](https://github.com/HashLoad/jhonson) — its own repository; it does **not** live in the Horse core.
- **License:** MIT

## ⚙️ Installation

You can install it easily with [`boss install`](https://github.com/HashLoad/boss):

```sh
boss install jhonson
```

Or, if you prefer to install it manually, add the folder to your project under _Project > Options > Resource Compiler > Directories and Conditionals > Include file search path_:

```
../jhonson/src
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
      Horse.Jhonson, // This unit is necessary
      System.JSON;

    begin
      // Necessary to add the middleware to Horse:
      THorse.Use(Jhonson());

      THorse.Post('/ping',
        procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
        var
          LBody: TJSONObject;
        begin
          // Req.Body gives access to the request content as a string.
          // With the Jhonson middleware, we get the request content as JSON:
          LBody := Req.Body<TJSONObject>;
          Res.Send<TJSONObject>(LBody);
        end);

      THorse.Listen(9000);
    end;
    ```

=== "Lazarus"

    ```pascal
    {$MODE DELPHI}{$H+}

    uses
      {$IFDEF UNIX}{$IFDEF UseCThreads}
      cthreads,
      {$ENDIF}{$ENDIF}
      Horse,
      Horse.Jhonson, // This unit is necessary
      fpjson,
      SysUtils;

    procedure PostPing(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    var
      LBody: TJSONObject;
    begin
      // Req.Body gives access to the request content as a string.
      // With the Jhonson middleware, we get the request content as JSON:
      LBody := Req.Body<TJSONObject>;
      Res.Send<TJSONObject>(LBody);
    end;

    begin
      // Necessary to add the middleware to Horse:
      THorse.Use(Jhonson);

      THorse.Post('/ping', PostPing);

      THorse.Listen(9000);
    end.
    ```

Note the difference between compilers: in Delphi it is `Jhonson()` (a function call); in Lazarus it is `THorse.Use(Jhonson)` without parentheses (a reference to the function).

## ⚙️ Configuration

The only option is the charset, which is optional:

| Option | Description | Default |
| ----- | --------- | ------ |
| `Jhonson(ACharset)` | Charset used to parse the JSON body (e.g. `'UTF-8'`) | Horse's default charset |

```delphi
// You can specify the charset when adding the middleware to Horse:
THorse.Use(Jhonson('UTF-8'));
```

## Order in the chain

Jhonson must be registered **before** any middleware or handler that reads `Req.Body<T>` — usually early in startup, after `HandleException`/`Logger`/`CORS` and before `JWT`. Two ordering rules involve it directly:

- **`Compression` before `Jhonson`** — see [Horse Compression](horse-compression.md).
- **`Jhonson` before `HandleException`** — exception handling depends on Jhonson to serialize the error response; see [Handle Exception](handle-exception.md).

## ⚠️ Warnings

- Repository link: [https://github.com/HashLoad/jhonson](https://github.com/HashLoad/jhonson).
- If you have any suggestions, send a **Pull Request**.
- `Jhonson` is free and open source, licensed under the [MIT License](https://github.com/HashLoad/jhonson/blob/master/LICENSE).

--8<-- "includes/abbreviations.md"
