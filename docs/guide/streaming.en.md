---
title: Streaming (NDJSON and SSE)
type: guide
order: 1
---

# Streaming (NDJSON and SSE)

Horse has native support for real-time data streaming, with no external dependencies, in two main formats:

1. **Web Streams (NDJSON)** — incremental chunked delivery, common in AI APIs and NDJSON streams (one JSON object per line, separated by `\n`).
2. **Server-Sent Events (SSE)** — a persistent, one-way channel from the server to the client (`text/event-stream`).

The starting point is the `Res.SendStream` method, which takes a callback receiving an `IHorseStreamWriter`. The normative reference for `IHorseStreamWriter` is in [Streaming (API)](../api/streaming.md).

## NDJSON (Web Stream)

The example below sends 10 JSON objects, one per line, half a second apart:

=== "Delphi"

    ```delphi
    uses Horse, Horse.Response, System.SysUtils;

    begin
      THorse.Get('/ndjson',
        procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
        begin
          Res.ContentType('application/x-ndjson; charset=utf-8');
          Res.SendStream(
            procedure(const AWriter: IHorseStreamWriter)
            var
              I: Integer;
              LJSON: string;
            begin
              for I := 1 to 10 do
              begin
                // Check if the client is still connected before writing
                if not AWriter.IsConnected then Break;

                LJSON := Format('{"id": %d, "timestamp": "%s"}'#10, [I, FormatDateTime('hh:nn:ss', Now)]);
                AWriter.Write(LJSON);
                Sleep(500); // Simulate an asynchronous delay
              end;
            end);
        end);

      THorse.Listen(9000);
    end.
    ```

=== "Lazarus"

    ```delphi
    {$MODE DELPHI}{$H+}

    uses SysUtils, Horse, Horse.Response;

    procedure WriteNDJSON(const AWriter: IHorseStreamWriter);
    var
      I: Integer;
      LJSON: string;
    begin
      for I := 1 to 10 do
      begin
        // Check if the client is still connected before writing
        if not AWriter.IsConnected then Break;

        LJSON := Format('{"id": %d, "timestamp": "%s"}'#10, [I, FormatDateTime('hh:nn:ss', Now)]);
        AWriter.Write(LJSON);
        Sleep(500); // Simulate an asynchronous delay
      end;
    end;

    procedure HandleNDJSON(Req: THorseRequest; Res: THorseResponse);
    begin
      Res.ContentType('application/x-ndjson; charset=utf-8');
      Res.SendStream(WriteNDJSON);
    end;

    begin
      THorse.Get('/ndjson', HandleNDJSON);
      THorse.Listen(9000);
    end.
    ```

## SSE (Server-Sent Events)

SSE requires specific headers (`text/event-stream`, `Cache-Control: no-cache` and `Connection: keep-alive`) and the event format `event: <name>\ndata: <content>\n\n`:

=== "Delphi"

    ```delphi
    uses Horse, Horse.Response, System.SysUtils;

    begin
      THorse.Get('/sse',
        procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
        begin
          Res.ContentType('text/event-stream; charset=utf-8');
          Res.AddHeader('Cache-Control', 'no-cache');
          Res.AddHeader('Connection', 'keep-alive');

          Res.SendStream(
            procedure(const AWriter: IHorseStreamWriter)
            var
              I: Integer;
              LPayload: string;
            begin
              for I := 1 to 10 do
              begin
                if not AWriter.IsConnected then Break;

                LPayload := Format('event: message'#10'data: {"id": %d, "count": %d}'#10#10, [I, I]);
                AWriter.Write(LPayload);
                Sleep(1000);
              end;
            end);
        end);

      THorse.Listen(9000);
    end.
    ```

=== "Lazarus"

    ```delphi
    {$MODE DELPHI}{$H+}

    uses SysUtils, Horse, Horse.Response;

    procedure WriteSSE(const AWriter: IHorseStreamWriter);
    var
      I: Integer;
      LPayload: string;
    begin
      for I := 1 to 10 do
      begin
        if not AWriter.IsConnected then Break;

        LPayload := Format('event: message'#10'data: {"id": %d, "count": %d}'#10#10, [I, I]);
        AWriter.Write(LPayload);
        Sleep(1000);
      end;
    end;

    procedure HandleSSE(Req: THorseRequest; Res: THorseResponse);
    begin
      Res.ContentType('text/event-stream; charset=utf-8');
      Res.AddHeader('Cache-Control', 'no-cache');
      Res.AddHeader('Connection', 'keep-alive');
      Res.SendStream(WriteSSE);
    end;

    begin
      THorse.Get('/sse', HandleSSE);
      THorse.Listen(9000);
    end.
    ```

`IHorseStreamWriter` also has `Write(const ABytes: TBytes)`, `Flush`, `Close` and `IsConnected`. In the browser, an `EventSource` consumes the SSE endpoint directly: `new EventSource('http://localhost:9000/sse')`.

## Consuming the stream (Delphi client with `THTTPClient`)

You can consume any of these endpoints incrementally with the `THTTPClient` class, by overriding a `TStream` to intercept chunks as they arrive:

```delphi
uses System.SysUtils, System.Classes, System.Net.HttpClient;

type
  TStreamingReceiveStream = class(TStream)
  private
    FOnChunkReceived: TProc<string>;
  public
    constructor Create(const AOnChunkReceived: TProc<string>);
    function Write(const Buffer; Count: Longint): Longint; override;
    // Read, Seek, and SetSize should be overridden simply returning 0 / empty
  end;

constructor TStreamingReceiveStream.Create(const AOnChunkReceived: TProc<string>);
begin
  inherited Create;
  FOnChunkReceived := AOnChunkReceived;
end;

function TStreamingReceiveStream.Write(const Buffer; Count: Longint): Longint;
var
  LText: string;
  LBytes: TBytes;
begin
  Result := Count;
  if Count <= 0 then Exit;
  SetLength(LBytes, Count);
  Move(Buffer, LBytes[0], Count);
  LText := TEncoding.UTF8.GetString(LBytes);
  if Assigned(FOnChunkReceived) then
    FOnChunkReceived(LText);
end;

// Example usage:
var
  LClient: THTTPClient;
  LStream: TStreamingReceiveStream;
begin
  LClient := THTTPClient.Create;
  LStream := TStreamingReceiveStream.Create(
    procedure(AChunk: string)
    begin
      Write(AChunk); // Print to screen as chunks are received in real-time
    end);
  try
    LClient.Get('http://localhost:9000/ndjson', LStream);
  finally
    LStream.Free;
    LClient.Free;
  end;
end.
```

In Lazarus, the same pattern works with a named procedure instead of the anonymous method — FPC does not accept inline closures at this point.

## Unicast: sending to a specific client

Unlike WebSockets (which manage connections asynchronously after the handshake), in streaming the HTTP connection stays active **only as long as the callback passed to `Res.SendStream` is executing**. If the callback exits, the stream is closed.

To send events to a specific client from other processes (a REST endpoint `/notify`, a background thread), map the client ID to a **thread-safe message queue** (`TThreadedQueue<string>`). The SSE request thread then waits for new items in the queue inside a loop, keeping the HTTP connection open efficiently without high CPU consumption.

### 1. Creating the SSE queue manager (`MySSEManager.pas`)

```delphi
unit MySSEManager;

interface

uses
  System.SysUtils, System.Generics.Collections, System.SyncObjs;

type
  TSSEQueue = TThreadedQueue<string>;

  TMySSEManager = class
  private
    class var FSync: TCriticalSection;
    class var FClients: TDictionary<string, TSSEQueue>;
    class constructor Create;
    class destructor Destroy;
  public
    class procedure RegisterClient(const AClientId: string; const AQueue: TSSEQueue);
    class procedure UnregisterClient(const AClientId: string);
    class function SendToClient(const AClientId: string; const AMessage: string): Boolean;
  end;

implementation

class constructor TMySSEManager.Create;
begin
  FSync := TCriticalSection.Create;
  FClients := TDictionary<string, TSSEQueue>.Create;
end;

class destructor TMySSEManager.Destroy;
begin
  FClients.Free;
  FSync.Free;
end;

class procedure TMySSEManager.RegisterClient(const AClientId: string; const AQueue: TSSEQueue);
begin
  FSync.Enter;
  try
    FClients.AddOrSetValue(AClientId, AQueue);
  finally
    FSync.Leave;
  end;
end;

class procedure TMySSEManager.UnregisterClient(const AClientId: string);
begin
  FSync.Enter;
  try
    FClients.Remove(AClientId);
  finally
    FSync.Leave;
  end;
end;

class function TMySSEManager.SendToClient(const AClientId: string; const AMessage: string): Boolean;
var
  LQueue: TSSEQueue;
begin
  Result := False;
  FSync.Enter;
  try
    if FClients.TryGetValue(AClientId, LQueue) then
    begin
      LQueue.PushItem(AMessage);
      Result := True;
    end;
  finally
    FSync.Leave;
  end;
end;

end.
```

### 2. Binding the manager to the Horse route

```delphi
uses Horse, Horse.Response, System.SysUtils, MySSEManager;

begin
  THorse.Get('/sse',
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
    var
      LClientId: string;
    begin
      LClientId := Req.Query.Items['clientId']; // e.g. /sse?clientId=ClientX

      if LClientId.IsEmpty then
      begin
        Res.Send('clientId is required').Status(400);
        Exit;
      end;

      Res.ContentType('text/event-stream; charset=utf-8');
      Res.AddHeader('Cache-Control', 'no-cache');
      Res.AddHeader('Connection', 'keep-alive');

      Res.SendStream(
        procedure(const AWriter: IHorseStreamWriter)
        var
          LQueue: TSSEQueue;
          LMsg: string;
          LQueueResult: TWaitResult;
        begin
          LQueue := TSSEQueue.Create(100);
          try
            TMySSEManager.RegisterClient(LClientId, LQueue);
            try
              while AWriter.IsConnected do
              begin
                // Wait for items in the queue up to 1000ms to allow checking connectivity periodically
                LQueueResult := LQueue.PopItem(LMsg, 1000);

                if LQueueResult = wrSignaled then
                begin
                  if not AWriter.IsConnected then Break;

                  // Write the packet formatted as SSE
                  AWriter.Write('event: message'#10'data: ' + LMsg + #10#10);
                end;
              end;
            finally
              TMySSEManager.UnregisterClient(LClientId);
            end;
          finally
            LQueue.Free;
          end;
        end);
    end);
```

With that, any other part of the application sends to the client with `TMySSEManager.SendToClient('ClientX', '{"id": 1}')`. In Lazarus, the `SendStream` callback and the route handler are named procedures (FPC accepts a plain procedure in this overload), and the manager is the same.

> `TThreadedQueue<string>` in the example exists only in Delphi — FPC 3.2.2 does not have this class. In Lazarus, use your own thread-safe queue (for example, a `TQueue<string>` protected by a `TCriticalSection`).

## Guidelines and best practices

- **Avoid inline anonymous methods in Lazarus/FPC:** due to compiler limitations, prefer regular procedures and methods instead of inline closures for route and stream callbacks.
- **Disconnect detection:** always check `AWriter.IsConnected` before writing, to free resources immediately if the user closes the connection or stops the download.
- **Middleware bypass:** any global middleware that alters the HTTP response buffer dynamically (gzip/deflate compression, logging) is automatically bypassed when `Res.IsStreaming` is `True`, to prevent chunk buffering and stream corruption.
- **Indy providers (Console, VCL, Daemon on Delphi):** Indy writes a `Content-Length` unless the response declares a chunked `Transfer-Encoding`, so on Indy every stream is sent chunked, SSE included. `EventSource` and HTTP/1.1 clients accept it; HTTP/1.0 clients are not supported for streaming.
- **SSE fix on Indy (PR #642):** before the fix, Indy emitted `Content-Length: 0` on SSE streams, which broke `EventSource` clients. Since PR #642 the provider forces `Transfer-Encoding: chunked` and does not emit `Content-Length: 0`.

## See also

- [Streaming (API)](../api/streaming.md) — the reference for `IHorseStreamWriter` and `Res.SendStream`.
- [WebSocket](websocket.md) — when the channel needs to be bidirectional.
- [Request and response](request-response.md) — `Res.Send(TStream)` for single-file downloads.
- [Providers](../providers.md) — the provider catalog and the selection defines.

--8<-- "includes/abbreviations.md"
