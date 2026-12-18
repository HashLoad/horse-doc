---
title: WebSocket
type: guide
order: 1
---

# WebSocket

Horse has native WebSocket support (RFC 6455), built into the framework core with no external dependencies: connection upgrade, thread-safe session management and broadcast. The normative reference for the types (`IHorseWebSocketConnection`, `THorseWebSocketManager`, exceptions) is in [WebSocket (API)](../api/websocket.md) — this page covers usage.

## How it works

Unlike approaches that require a separate server or port, Horse uses the **port sharing** model: the upgrade handshake happens on the same TCP socket and the application's main HTTP port, which makes firewalls and load balancers easy to manage.

## Basic usage

WebSocket is enabled by calling `Res.UpgradeToWebSocket` on the `THorseResponse`, inside a route. The connection callback receives the `IHorseWebSocketConnection`, where you register the events:

=== "Delphi"

    ```delphi
    uses
      Horse,
      Horse.Core.WebSocket;

    begin
      THorse.Get('/ws',
        procedure(Req: THorseRequest; Res: THorseResponse)
        begin
          Res.UpgradeToWebSocket(
            procedure(const AConn: IHorseWebSocketConnection)
            begin
              // Connection established
              Writeln('Connected: ', AConn.ClientIP);

              // Text message received
              AConn.OnMessage :=
                procedure(const AConnection: IHorseWebSocketConnection; const AText: string)
                begin
                  Writeln('Message: ', AText);
                  // Echo back to the client
                  AConnection.SendText('Echo: ' + AText);
                end;

              // Binary message received
              AConn.OnBinary :=
                procedure(const AConnection: IHorseWebSocketConnection; const AData: TBytes)
                begin
                  AConnection.SendBinary(AData);
                end;

              // Disconnection
              AConn.OnDisconnect :=
                procedure(const AConnection: IHorseWebSocketConnection)
                begin
                  Writeln('Disconnected: ', AConnection.ClientIP);
                end;

              // Error
              AConn.OnError :=
                procedure(const AConnection: IHorseWebSocketConnection; const AException: Exception)
                begin
                  Writeln('Error: ', AException.Message);
                end;
            end);
        end);

      THorse.Listen(9000);
    end.
    ```

=== "Lazarus"

    ```delphi
    {$MODE DELPHI}{$H+}

    uses
      SysUtils,
      Horse,
      Horse.Core.WebSocket;

    procedure OnWebSocketMessage(const AConnection: IHorseWebSocketConnection; const AText: string);
    begin
      Writeln('Message: ', AText);
      // Echo back to the client
      AConnection.SendText('Echo: ' + AText);
    end;

    procedure OnWebSocketBinary(const AConnection: IHorseWebSocketConnection; const AData: TBytes);
    begin
      AConnection.SendBinary(AData);
    end;

    procedure OnWebSocketDisconnect(const AConnection: IHorseWebSocketConnection);
    begin
      Writeln('Disconnected: ', AConnection.ClientIP);
    end;

    procedure OnWebSocketError(const AConnection: IHorseWebSocketConnection; const AException: Exception);
    begin
      Writeln('Error: ', AException.Message);
    end;

    procedure OnWebSocketConnect(const AConn: IHorseWebSocketConnection);
    begin
      Writeln('Connected: ', AConn.ClientIP);
      AConn.SetOnMessage(OnWebSocketMessage);
      AConn.SetOnBinary(OnWebSocketBinary);
      AConn.SetOnDisconnect(OnWebSocketDisconnect);
      AConn.SetOnError(OnWebSocketError);
    end;

    procedure HandleGetWS(Req: THorseRequest; Res: THorseResponse);
    begin
      Res.UpgradeToWebSocket(OnWebSocketConnect);
    end;

    begin
      THorse.Get('/ws', HandleGetWS);
      THorse.Listen(9000);
    end.
    ```

### Sending to the client

| Method | Use |
| --- | --- |
| `SendText(AText: string)` | Sends a text message |
| `SendBinary(AData: TBytes)` | Sends binary data |
| `Ping(AData: TBytes = nil)` | Sends a Ping frame (Pong is answered automatically) |
| `Close(AStatus: Word = 1000; AReason: string = '')` | Closes the connection (default: normal closure, code 1000) |
| `IsConnected: Boolean` | Tells whether the connection is still open |

`SendText` and `SendBinary` are thread-safe: writing to the socket is protected internally, so several threads can call `Send` at the same time without corrupting bytes.

## Broadcast: sending to everyone

`THorseWebSocketManager` is a global, thread-safe class that manages the active connections of each route. To send a message to all clients connected to a route:

```delphi
// Sends to everyone on the /ws route
THorseWebSocketManager.Broadcast('/ws', 'Hello everyone!');
```

### Broadcast excluding the sender

In chat applications, it is common not to echo the message back to the client that sent it:

```delphi
AConn.OnMessage :=
  procedure(const AConnection: IHorseWebSocketConnection; const AText: string)
  begin
    // Sends to everyone on the route except the sender (AConnection)
    THorseWebSocketManager.Broadcast('/ws', AText, AConnection);
  end;
```

There is also a binary overload: `Broadcast('/ws', AData)` and `Broadcast('/ws', AData, AIgnore)`. To list the connections of a route, use `THorseWebSocketManager.GetConnections('/ws')`.

## Unicast: sending to a specific client

### 1. Direct reply in `OnMessage`

The `OnMessage` callback already hands you the reference of the connection that triggered the event — reply only to it with `SendText` or `SendBinary`:

```delphi
AConn.OnMessage :=
  procedure(const AConnection: IHorseWebSocketConnection; const AText: string)
  begin
    // Responds exclusively to the sender
    AConnection.SendText('Received: ' + AText);
  end;
```

### 2. Notification from another context

When you need to send to a specific client from elsewhere in the application (a REST endpoint `/notify`, a background thread), keep the connections in your own thread-safe manager — for example, a `clientId → connection` dictionary protected by a `TCriticalSection`. Identify the client in the upgrade query string (`/ws?clientId=ClientX`):

```delphi
THorse.Get('/ws',
  procedure(Req: THorseRequest; Res: THorseResponse)
  var
    LClientId: string;
  begin
    LClientId := Req.Query.Items['clientId']; // e.g. /ws?clientId=ClientX

    if LClientId.IsEmpty then
    begin
      Res.Send('clientId is required').Status(400);
      Exit;
    end;

    Res.UpgradeToWebSocket(
      procedure(const AConn: IHorseWebSocketConnection)
      begin
        // Register the client and its connection
        TMyWSManager.RegisterClient(LClientId, AConn);

        AConn.OnDisconnect :=
          procedure(const AConnection: IHorseWebSocketConnection)
          begin
            // Remove the client from the list on disconnect
            TMyWSManager.UnregisterClient(LClientId);
          end;
      end);
  end);
```

The manager itself is a class with a `TDictionary<string, IHorseWebSocketConnection>` and a `TCriticalSection`, with `RegisterClient`, `UnregisterClient` and `SendToClient(AClientId, AMessage)` — the latter checks `LConn.IsConnected` before calling `SendText`. The core sample `samples/delphi/console_websocket` ships a complete chat using this pattern.

## Heartbeat (keep-alive)

To keep idle connections from being closed by proxies, firewalls or load balancers, Horse starts a background monitor that sends `Ping` frames to the client every **30 seconds**. If the client does not answer with `Pong` or the connection drops, it is closed locally, freeing memory.

The 30-second interval is **fixed**: there is no public parameter to change it — the upgrade always uses this value.

## Compatible providers and fail-fast

WebSocket works on the physical-socket providers controlled by the application:

| Provider | WebSocket |
| --- | --- |
| Indy (Console, VCL, Daemon) | ✔️ |
| IOCP (Windows) | ✔️ |
| epoll (Linux) | ✔️ |
| FPC Daemon and FPC LCL (`fphttpserver`) | ✔️ |
| FPC Console (`fphttpserver`, the Lazarus default) | ❌ (501) |
| HttpSys | ❌ |
| Apache / ISAPI / CGI / FastCGI | ❌ |

> Watch out on FPC: in Lazarus, WebSocket works in the Daemon and LCL application types, but **not** in Console (`Horse.Provider.FPC.HTTPApplication`, the default), which does not register the WebSocket upgrader — the handshake there falls into fail-fast with **501 Not Implemented**. The official sample `samples/lazarus/console_websocket` is affected too. If your Lazarus app is a console app and needs WebSocket, use Daemon or LCL, or another compatible provider.

On unsupported providers, Horse applies a **fail-fast** policy: when a handshake is attempted, the API detects the absence of the upgrade mechanism, sets the HTTP status to **501 Not Implemented** (no upgrader) or **400 Bad Request** (a request without the WebSocket headers) and halts the chain immediately with `EHorseCallbackInterrupted` — no silent failures or resource leaks. The reason: on HttpSys, the kernel-mode driver (`http.sys`) prevents hijacking the raw TCP socket; on Apache/ISAPI/CGI/FCGI, the external server manages the connection lifecycle and does not allow keeping them open on Horse's execution thread.

## Best practices

- **Do not retain `THorseRequest` or `THorseResponse` inside WebSocket closures.** The HTTP request lifecycle ends the moment `UpgradeToWebSocket` performs the upgrade. From then on, use only the `IHorseWebSocketConnection`.
- **Handle exceptions inside the events** (`OnMessage`, `OnBinary`, etc.). An unhandled error in these callbacks can abruptly terminate the corresponding client socket.
- **Check `IsConnected` before sending** from external threads — the connection may have been closed between registration and sending.
- **Use `Req.IsWebSocket`** to know whether the request is a WebSocket handshake before calling the upgrade, when the same route must accept both cases.

## See also

- [WebSocket (API)](../api/websocket.md) — the reference for the types and exceptions.
- [Request and response](request-response.md) — `Req.IsWebSocket` and `Req.WebSocketKey`.
- [Providers](../providers.md) — the provider catalog and the selection defines.

--8<-- "includes/abbreviations.md"
