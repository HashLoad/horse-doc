---
title: Horse Compression
type: iniciante
order: 1
---

# Horse Compression

**[Horse Compression](https://github.com/HashLoad/horse-compression)** is the middleware that compresses the response content before sending it to the client. It does not pick the algorithm on its own: compression only happens if the client sends the `Accept-Encoding` header with `deflate` or `gzip`. The savings are large on bulky JSON responses — and the cost is a bit more CPU per request.

- **Version:** 1.1.15
- **Repository:** [HashLoad/horse-compression](https://github.com/HashLoad/horse-compression)
- **License:** MIT

## ⚙️ Installation

You can install it easily with [`boss install`](https://github.com/HashLoad/boss):

```sh
boss install horse-compression
```

Or, if you prefer to install it manually, add the folder to your project under _Project > Options > Resource Compiler > Directories and Conditionals > Include file search path_:

```
../horse-compression/src
```

## ✔️ Compatibility

| Delphi | Lazarus |
| ------ | ------- |
| ✔️ | ✔️ |

## ☑️ Compression types

Currently, the middleware is prepared to compress data using DEFLATE and GZIP.

| Type | Delphi | Lazarus |
| ---- | ------ | ------- |
| DEFLATE | ✔️ | ✔️ |
| GZIP | ✔️ | ❌ |

> **Note:** the table above is the one from the middleware's README. In the current source (`Horse.Compression.pas`, `master` branch) there is already a GZIP implementation for FPC (GZIP header + raw deflate + CRC32, per RFC 1952) — the README may be outdated. Until the maintainers confirm it, consider GZIP on Lazarus as unsupported.

## 🤙 Minimal example

=== "Delphi"

    ```delphi
    uses
      Horse,
      Horse.Jhonson,
      Horse.Compression, // This unit is necessary
      System.JSON;

    begin
      THorse
        .Use(Compression()) // It must come before Jhonson
        .Use(Jhonson);

      THorse.Get('/ping',
        procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
        var
          I: Integer;
          LPong: TJSONArray;
        begin
          LPong := TJSONArray.Create;
          for I := 0 to 1000 do
            LPong.Add(TJSONObject.Create(TJSONPair.Create('ping', 'pong')));
          Res.Send(LPong);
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
      Horse.Jhonson,
      Horse.Compression, // This unit is necessary
      fpjson,
      SysUtils;

    procedure GetPing(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    var
      I: Integer;
      LPong: TJSONArray;
      LJson: TJSONObject;
    begin
      LPong := TJSONArray.Create;
      for I := 0 to 1000 do
      begin
        LJson := TJSONObject.Create;
        LJson.Add('ping', 'pong');
        LPong.Add(LJson);
      end;
      Res.Send<TJSONArray>(LPong);
    end;

    begin
      THorse
        .Use(Compression()) // It must come before Jhonson
        .Use(Jhonson);

      THorse.Get('/ping', GetPing);

      THorse.Listen(9000);
    end.
    ```

## ⚙️ Configuration — the compression threshold

The only option is the threshold in bytes:

| Option | Description | Default |
| ----- | --------- | ------ |
| `Compression(threshold)` | Minimum response size (in bytes) to compress | `1024` |

```delphi
// You can set the compression threshold:
THorse.Use(Compression(1024));
```

By default, responses of **1024 bytes or less are not compressed** — compressing small responses is not worth the CPU cost and can even make them larger.

## 🚀 Statistics

Using the middleware, the response was approximately 67 times smaller. The data was collected with the project available in the [samples (delphi)](https://github.com/HashLoad/horse-compression/tree/master/samples/delphi) folder.

| Property | Without the middleware | With the middleware |
| -------- | ---------------------- | ------------------- |
| Time (ms) | 108 | 126 |
| Size (bytes) | 15,770 | 236 |

## Order in the chain — mandatory

`Compression` **must be registered before `Jhonson`**:

```delphi
THorse
  .Use(Compression()) // before
  .Use(Jhonson);
```

If the order is reversed, compression does not happen — the middleware acts on the response after `Next()`, and it needs to wrap Jhonson to compress the already serialized body. See [Using middlewares](using-middlewares.md) and [Middlewares in Horse](middlewares.md).

## ⚠️ Warnings

- Repository link: [https://github.com/HashLoad/horse-compression](https://github.com/HashLoad/horse-compression).
- If you have any suggestions, send a **Pull Request**.
- `Horse Compression` is free and open source, licensed under the [MIT License](https://github.com/HashLoad/horse-compression/blob/master/LICENSE).

--8<-- "includes/abbreviations.md"
