---
title: Octet Stream
type: iniciante
order: 1
---

# Octet Stream

**[Octet Stream](https://github.com/HashLoad/horse-octet-stream)** is the middleware for working with **streams** in your APIs: sending files as a response (`Res.Send<TStream>`) and receiving binary bodies. It is not a static file server — to serve a whole folder, see [Static files](../static-files.md) — it is the way to return (or receive) a stream inside a route.

- **Version:** 1.9.13
- **Repository:** [HashLoad/horse-octet-stream](https://github.com/HashLoad/horse-octet-stream)
- **License:** MIT

## ⚙️ Installation

You can install it easily with [`boss install`](https://github.com/HashLoad/boss):

```sh
boss install horse-octet-stream
```

Or, if you prefer to install it manually, add the folder to your project under _Project > Options > Resource Compiler > Directories and Conditionals > Include file search path_:

```
../horse-octet-stream/src
```

## ✔️ Compatibility

| Delphi | Lazarus |
| ------ | ------- |
| ✔️ | ✔️ |

## 🤙 Minimal example — sending a file

=== "Delphi"

    ```delphi
    uses
      Horse,
      Horse.OctetStream, // This unit is necessary
      System.Classes,
      System.SysUtils;

    begin
      // Necessary to add the middleware to Horse:
      THorse.Use(OctetStream);

      THorse.Get('/stream',
        procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
        var
          LStream: TFileStream;
        begin
          // Now you can send your stream:
          LStream := TFileStream.Create(ExtractFilePath(ParamStr(0)) + 'horse.pdf', fmOpenRead);
          Res.Send<TStream>(LStream);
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
      Horse.OctetStream, // This unit is necessary
      SysUtils,
      Classes;

    procedure GetStream(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    var
      LStream: TFileStream;
    begin
      // Now you can send your stream:
      LStream := TFileStream.Create(ExtractFilePath(ParamStr(0)) + 'horse.pdf', fmOpenRead);
      Res.Send<TStream>(LStream).ContentType('application/pdf');
    end;

    begin
      // Necessary to add the middleware to Horse:
      THorse.Use(OctetStream);

      THorse.Get('/stream', GetStream);

      THorse.Listen(9000);
    end.
    ```

In Lazarus the example adds `.ContentType('application/pdf')` to the send.

## ⚙️ Configuration — `THorseOctetStreamConfig`

The `Horse.OctetStream.Config.pas` file exists in the source, but the README does not mention it. The only option confirmed in the source is the list of content types accepted when **receiving** binary bodies:

| Option | Description | Default |
| ----- | --------- | ------ |
| `THorseOctetStreamConfig.GetInstance.AcceptContentType` | List of `Content-Type` values accepted on upload (POST/PUT/PATCH). Add types with `.Add('...')` | `['application/octet-stream']` (added automatically when the list is empty) |

```delphi
uses
  Horse.OctetStream.Config;

begin
  THorseOctetStreamConfig.GetInstance.AcceptContentType.Add('application/pdf');
end;
```

## How it works

After `Next()`, if the response contains a `TStream`, the middleware sends it as the response body, with `Content-Type: application/octet-stream` (or the type set with `.ContentType(...)`) and the `Content-Disposition: attachment` header. To control the file name and disposition, use `TFileReturn` (source: `Horse.OctetStream.pas`):

```delphi
Res.Send(TFileReturn.Create('report.pdf', LStream, True)); // Inline = True → Content-Disposition: inline; filename="report.pdf"
```

With `Inline = False` (default), the header is `attachment; filename="report.pdf"`.

In the opposite direction — **receiving** a binary body — in `POST`, `PUT`, or `PATCH` requests whose `Content-Type` is in the `AcceptContentType` list, the middleware reads the whole body and makes it available in `Req.Body` as a `TMemoryStream`.

## Order in the chain

Octet Stream does not depend on other middlewares: register it before the routes that send or receive streams. If the route also uses Jhonson, remember that Jhonson only parses JSON bodies — the two do not conflict, because Octet Stream only acts on responses holding a `TStream` and on bodies whose content-type is in its list.

## ⚠️ Warnings

- Repository link: [https://github.com/HashLoad/horse-octet-stream](https://github.com/HashLoad/horse-octet-stream).
- If you have any suggestions, send a **Pull Request**.
- `horse-octet-stream` is free and open source, licensed under the [MIT License](https://github.com/HashLoad/horse-octet-stream/blob/master/LICENSE).

--8<-- "includes/abbreviations.md"
