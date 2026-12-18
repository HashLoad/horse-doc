# Streaming (API)

Normative reference for the Horse streaming API (`Res.SendStream` + `IHorseStreamWriter`). Horse version: **3.3.16**.

Everything on this page lives in `Horse.Response.pas`. The narrative guide — NDJSON and SSE, with complete examples — is [Streaming](../guide/streaming.md). The core sample is `samples/delphi/console_streaming`.

---

## Overview

Streaming is a response written in pieces over time, without closing the connection: the handler receives an `IHorseStreamWriter`, writes with `Write`, and the provider pushes each piece to the client. Two canonical uses: **NDJSON** (`Content-Type: application/x-ndjson`) and **SSE — Server-Sent Events** (`Content-Type: text/event-stream`).

Rules that hold for every provider:

- The body is sent with `Transfer-Encoding: chunked` **only on HTTP/1.1**. HTTP/2 and HTTP/3 frame the body themselves and forbid `Transfer-Encoding` (RFC 9113 §8.2.2, RFC 9114 §4.2); on those protocols the writer does not add the header.
- While `Res.IsStreaming` is `True`, compression and logging middlewares are bypassed.
- The streaming callback runs on the request thread; it may block (e.g. `Sleep` between events) without stalling other requests — but it must check `IsConnected` and stop when the client disconnects.

---

## IHorseStreamWriter

```pascal
IHorseStreamWriter = interface
  procedure Write(const AText: string); overload;
  procedure Write(const ABytes: TBytes); overload;
  procedure Flush;
  procedure Close;
  function IsConnected: Boolean;
end;
```

### Write

```pascal
procedure Write(const AText: string); overload;
procedure Write(const ABytes: TBytes); overload;
```

Writes a piece to the stream. The `string` overload encodes the text as **UTF-8** before sending. Each `Write` maps to one chunk on the wire (HTTP/1.1); there is no application-level buffering between `Write` and the socket beyond the provider flush.

### Flush

```pascal
procedure Flush;
```

Forces immediate delivery of everything written so far. In SSE and NDJSON, call `Flush` after each event when latency matters (`Write` alone already pushes the chunk on most providers, but `Flush` is the explicit guarantee).

### Close

```pascal
procedure Close;
```

Closes the stream on the server side. After `Close`, further `Write` calls are ignored. The stream is also closed automatically when the `SendStream` callback returns.

### IsConnected

```pascal
function IsConnected: Boolean;
```

Returns `False` when the client has disconnected. Every streaming loop must check it and stop when it becomes `False` — otherwise the handler would write forever to a dead socket.

```pascal
Res.SendStream(
  procedure(const AWriter: IHorseStreamWriter)
  var
    I: Integer;
  begin
    for I := 1 to 10 do
    begin
      if not AWriter.IsConnected then
        Break;
      AWriter.Write(Format('{"id": %d}'#10, [I]));
      AWriter.Flush;
      Sleep(500);
    end;
  end);
```

---

## Res.SendStream

```pascal
THorseStreamProc = procedure(const AWriter: IHorseStreamWriter) of object;
THorseStreamAnonProc = reference to procedure(const AWriter: IHorseStreamWriter);
// On FPC, THorseStreamAnonProc is a plain `procedure`, not `reference to`.

function SendStream(const ACallback: THorseStreamProc): THorseResponse; overload;
function SendStream(const ACallback: THorseStreamAnonProc): THorseResponse; overload;
```

`THorseResponse` methods. They start streaming and invoke the callback with the writer. The two overloads differ only in the callback type: object method (`THorseStreamProc`) or anonymous procedure (`THorseStreamAnonProc`).

- `SendStream` returns the `THorseResponse` itself (fluent), but sending only ends when the callback returns or the client disconnects — the handler must not write anything else to the response after calling `SendStream`.
- Set `ContentType` and headers (`Cache-Control: no-cache`, `Connection: keep-alive` for SSE) **before** calling `SendStream`.
- `SendStream` can be called only once per request.

```pascal
THorse.Get('/sse', procedure(Req: THorseRequest; Res: THorseResponse)
begin
  Res.ContentType('text/event-stream; charset=utf-8');
  Res.AddHeader('Cache-Control', 'no-cache');
  Res.AddHeader('Connection', 'keep-alive');
  Res.SendStream(
    procedure(const AWriter: IHorseStreamWriter)
    begin
      AWriter.Write('event: message'#10'data: {"count":1}'#10#10);
    end);
end);
```

## RegisterStreamWriterFactory

```pascal
THorseStreamWriterFactory = reference to function(const AResponse: THorseResponse): IHorseStreamWriter;
// On FPC, it is a plain `function`, not `reference to`.

class procedure THorseResponse.RegisterStreamWriterFactory(const AFactory: THorseStreamWriterFactory);
```

Registers the factory that creates the `IHorseStreamWriter` for the active provider. **This is a provider extension point, not an application one**: each provider registers its factory at initialization.

Who registers:

| Provider | Factory |
|---|---|
| Indy / fphttpserver (defaults) | `DefaultWebBrokerStreamWriterFactory`, registered in the initialization of `Horse.Response.pas` |
| epoll | `EpollStreamWriterFactory` |
| IOCP | `IocpStreamWriterFactory` |
| HttpSys | `HttpSysStreamWriterFactory` |
| CrossSocket / mORMot2 / ICS / nghttp2 (external) | registered by each package |

### Error without a factory

If no factory is registered when `SendStream` is called, it raises:

```text
Exception: Nenhum provedor de streaming registrado.
```

The message is exact (in Portuguese, as in the source). In practice this only happens with a hybrid or custom provider that did not register its factory — built-in providers always register theirs.

---

## Per-provider notes

- **Indy**: every stream is chunked (`Transfer-Encoding: chunked`, no `Content-Length`). The Indy SSE fix (PR #642) guarantees the `Transfer-Encoding: chunked` header is emitted and no `Content-Length: 0` is sent.
- **epoll / IOCP / HttpSys**: each has its own writer, writing directly to the socket / completion port / http.sys queue; the visible behavior (chunked on HTTP/1.1, `IsConnected`) is the same.
- **Host-managed (Apache/ISAPI/CGI/FCGI)**: streaming uses the default WebBroker factory; on CGI the process ends when the request ends, so long-lived streams make no sense on that host.

---

--8<-- "includes/abbreviations.md"
