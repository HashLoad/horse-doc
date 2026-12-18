---
title: Static files
type: starter
order: 1
---

# Static files

**Horse** has no built-in middleware for serving a whole folder of static files — there is no direct equivalent of Express's `express.static` in the framework core. What the core offers are response methods for sending **one file at a time** from a route. To serve a whole folder (a static website, for example), use one of the community middlewares listed at the end of this page.

## Sending a file with `Res.SendFile`

The `Res.SendFile(AFileName)` method opens the file, detects the `Content-Type` from its extension and sends it to the client with `Content-Disposition: inline` (the browser displays the file when it knows how). If the file does not exist, an exception is raised — handle it with [Handle Exception](middlewares/handle-exception.md) or with the [global error handler](middlewares/using-middlewares.md#manipulador-global-de-erros-onerror).

## Usage examples

=== "Delphi"

    ```delphi
    uses
      Horse;

    begin
      // GET /manual -> returns the manual.pdf file
      THorse.Get('/manual',
        procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
        begin
          Res.SendFile('public/manual.pdf');
        end);

      THorse.Listen(9000);
    end.
    ```

=== "Lazarus"

    ```pascal
    {$MODE DELPHI}{$H+}

    uses
      Horse;

    procedure GetManual(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      Res.SendFile('public/manual.pdf');
    end;

    begin
      // GET /manual -> returns the manual.pdf file
      THorse.Get('/manual', GetManual);

      THorse.Listen(9000);
    end.
    ```

If you want to set the `Content-Type` manually instead of letting Horse detect it from the extension, pass it as the second parameter:

```delphi
Res.SendFile('public/relatorio.csv', 'text/csv');
```

## Forcing the download with `Res.Download`

`Res.Download(AFileName)` works like `SendFile`, but sends the file with `Content-Disposition: attachment` — the browser downloads the file instead of trying to display it:

```delphi
THorse.Get('/relatorio',
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  begin
    Res.Download('public/relatorio.pdf');
  end);
```

## Serving HTML with `Res.Render`

To return a ready-made `.html` file, use `Res.Render(AFileName)`, which is a `SendFile` with a fixed `Content-Type` of `text/html`:

```delphi
THorse.Get('/',
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  begin
    Res.Render('public/index.html');
  end);
```

## Serving a file from a stream

When the file is not on disk — it was generated in memory, came from a database or another service — send it as a stream with `Res.Send(AStream)`. Horse takes ownership of the stream (frees it after copying the content) and uses `application/octet-stream` as the default `Content-Type`, unless you set another one with `Res.ContentType`:

```delphi
THorse.Get('/exportar',
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  var
    LStream: TMemoryStream;
  begin
    LStream := TMemoryStream.Create;
    // ... fill the stream ...
    Res.Send(LStream).ContentType('text/csv');
  end);
```

The official [horse-octet-stream](https://github.com/HashLoad/horse-octet-stream) middleware (`boss install horse-octet-stream`) exists precisely for this case — see the [Middlewares](middlewares/middlewares.md) page. With it registered (`THorse.Use(OctetStream)`), the same example can use `Res.Send<TStream>(LStream)`.

## Serving a whole folder (static website)

To expose every file in a folder — a static website with `index.html`, CSS, JavaScript and images — use a community middleware. **HashLoad** does not support these middlewares; check each repository for details.

### horse-server-static (CachopaWeb)

Serves the files of the given folder at the server root. When the URL ends with `/` or points to a folder, it looks for an `index.*` file inside it. If the file does not exist, it raises an exception (`File not found`) instead of passing the request along — so register it **after** your API routes, or combine it with error handling.

#### Installation

```sh
boss install github.com/cachopaweb/horse-server-static
```

#### Usage example

```delphi
uses
  Horse,
  Horse.ServerStatic;

begin
  THorse.Use(ServerStatic('public'));

  THorse.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
    begin
      Res.Send('pong');
    end);

  THorse.Listen(9000);
end.
```

With the `public/` folder next to the executable, `http://localhost:9000/index.html`, `http://localhost:9000/css/style.css` and `http://localhost:9000/imagem.jpg` start responding with the corresponding files. Requests without an extension in the path (such as `/ping`) continue normally to the routes.

### horse-staticfiles (CarlosHe)

Maps a URL prefix to a folder on disk and serves the corresponding file. When the path is a folder (or empty), it looks for one of the default files given — for example, `index.html`.

#### Installation

```sh
boss install github.com/CarlosHe/horse-staticfiles
```

#### Usage example

> Watch the prefix: the middleware uses the full URL path (without the leading slash) to build the file path — mounting on a prefix does **not** strip the prefix. With `THorse.Use('/static', HorseStaticFile('.\static', ...))`, the URL `/static/app.js` would be looked up at `.\static\static\app.js`. Mount at the root, as below, or point the root folder to `.` if you want to keep the `/static` prefix.

```delphi
uses
  Horse,
  Horse.StaticFiles;

begin
  THorse.Use(HorseStaticFile('.\static', ['index.html']));
  THorse.Listen;
end.
```

With the `static/` folder next to the executable, `http://localhost:9000/index.html` and `http://localhost:9000/app.js` start responding with the corresponding files.

## Compatibility

| Option | Delphi | Lazarus |
| --- | --- | --- |
| `Res.SendFile` / `Res.Download` / `Res.Render` | ✔️ | ✔️ |
| `Res.Send(TStream)` + horse-octet-stream | ✔️ | ✔️ |
| horse-server-static | ✔️ | ❌ |
| horse-staticfiles | ✔️ | ❌ |

## Warnings

- Never build the file path directly from a URL parameter without validating it: a path such as `../../senhas.txt` can leak files outside the public folder. Validate the path (for example, with `ExpandFileName` and checking that the result stays inside the allowed folder) before calling `SendFile` or `Download`.
- Large files are read into memory while being sent; for heavy downloads, prefer sending via stream.
- Links to the repositories: [horse-server-static](https://github.com/CachopaWeb/horse-server-static) and [horse-staticfiles](https://github.com/CarlosHe/horse-staticfiles).
- If you have any suggestions, send a **Pull Request**.

## See also

- [Request and response](guide/request-response.md) — `Res.SendFile`, `Download` and `Render` in the general response context.
- [Octet Stream](middlewares/octet-stream.md) — the official middleware for sending streams.
- [Middlewares](middlewares/middlewares.md) — the full catalog, with the support notice for community middlewares.

--8<-- "includes/abbreviations.md"
