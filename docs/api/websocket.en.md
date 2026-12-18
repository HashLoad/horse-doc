# WebSocket (API)

Normative reference for the Horse native WebSocket API (RFC 6455). Horse version: **3.3.16**.

Everything on this page lives in `Horse.Core.WebSocket.pas`, except `Res.UpgradeToWebSocket`, which is a method of `THorseResponse` (`Horse.Response.pas`). The narrative guide — how to use it, with a complete chat example — is [WebSocket](../guide/websocket.md). The core sample is `samples/delphi/console_websocket`.

---

## Overview

The upgrade flow is:

1. The client sends an HTTP request with `Upgrade: websocket` and `Sec-WebSocket-Key`.
2. The handler calls `Res.UpgradeToWebSocket(AOnConnect)`.
3. `Res.UpgradeToWebSocket` validates the request and resolves the provider's upgrader from `Req.Services`. If the provider does not support WebSocket, the response is fail-fast (see below).
4. `AOnConnect` receives the `IHorseWebSocketConnection`; the handler registers `OnMessage`, `OnBinary`, `OnDisconnect`, and `OnError` on it.

The connection is full-duplex: the server can send at any time with `SendText`/`SendBinary`, and broadcasting to every connection on a path is done by `THorseWebSocketManager`.

---

## IHorseWebSocketConnection

```pascal
IHorseWebSocketConnection = interface
  procedure SendText(const AText: string);
  procedure SendBinary(const AData: TBytes);
  procedure Ping(const AData: TBytes = nil);
  procedure Close(const AStatus: Word = 1000; const AReason: string = '');
  function IsConnected: Boolean;
  function GetClientIP: string;
  function GetServerPort: Integer;
  function GetPath: string;
  property ClientIP: string read GetClientIP;
  property ServerPort: Integer read GetServerPort;
  property Path: string read GetPath;
  property OnMessage: TOnWebSocketMessage write SetOnMessage;
  property OnBinary: TOnWebSocketBinary write SetOnBinary;
  property OnDisconnect: TOnWebSocketDisconnect write SetOnDisconnect;
  property OnError: TOnWebSocketError write SetOnError;
end;
```

### SendText / SendBinary

```pascal
procedure SendText(const AText: string);
procedure SendBinary(const AData: TBytes);
```

Send a text frame (UTF-8) or a binary frame to the client. They can be called from any thread; sending is queued on the connection's socket. There is no delivery confirmation — use `IsConnected` to check the state before sending in long loops.

### Ping

```pascal
procedure Ping(const AData: TBytes = nil);
```

Sends a Ping frame (opcode `0x9`), with an optional payload. The client must answer with a Pong. Besides manual `Ping`, Horse keeps an **automatic heartbeat: one Ping every 30 seconds**, fixed, with no public parameter to change the interval (the value `30` is passed internally by `Res.UpgradeToWebSocket`).

### Close

```pascal
procedure Close(const AStatus: Word = 1000; const AReason: string = '');
```

Closes the connection with a Close frame. Default: status `1000` (normal closure) and an empty reason. Status codes follow RFC 6455 §7.4 (`1000` normal, `1001` going away, `1006` abnormal closure — the latter is never sent, only observed).

### IsConnected

```pascal
function IsConnected: Boolean;
```

Returns `True` while the underlying socket is open. After `Close` or a client disconnect, it returns `False`.

### ClientIP / ServerPort / Path

```pascal
property ClientIP: string read GetClientIP;
property ServerPort: Integer read GetServerPort;
property Path: string read GetPath;
```

- `ClientIP`: the client's remote IP address.
- `ServerPort`: the local server port that accepted the connection.
- `Path`: the upgrade path (e.g. `/ws`), used as the key in `THorseWebSocketManager`.

### OnMessage / OnBinary / OnDisconnect / OnError

```pascal
property OnMessage: TOnWebSocketMessage write SetOnMessage;
property OnBinary: TOnWebSocketBinary write SetOnBinary;
property OnDisconnect: TOnWebSocketDisconnect write SetOnDisconnect;
property OnError: TOnWebSocketError write SetOnError;
```

These are **write-only** properties (there is no public getter). The callback types:

```pascal
TOnWebSocketConnect    = reference to procedure(const AConnection: IHorseWebSocketConnection);
TOnWebSocketMessage    = reference to procedure(const AConnection: IHorseWebSocketConnection; const AMessage: string);
TOnWebSocketBinary     = reference to procedure(const AConnection: IHorseWebSocketConnection; const AData: TBytes);
TOnWebSocketDisconnect = reference to procedure(const AConnection: IHorseWebSocketConnection);
TOnWebSocketError      = reference to procedure(const AConnection: IHorseWebSocketConnection; const AException: Exception);
// On FPC these are plain `procedure` types, not `reference to`.
```

- `OnMessage`: fires for each complete text frame received.
- `OnBinary`: fires for each complete binary frame received.
- `OnDisconnect`: fires when the connection ends (from either side).
- `OnError`: fires on a protocol or socket error on the connection.

Message callbacks run on the thread that processes the socket; do not block the callback with long work — dispatch to another thread or queue it.

```pascal
Res.UpgradeToWebSocket(
  procedure(const AConn: IHorseWebSocketConnection)
  begin
    AConn.OnMessage :=
      procedure(const AConnection: IHorseWebSocketConnection; const AText: string)
      begin
        AConnection.SendText('Echo: ' + AText);
      end;
    AConn.OnDisconnect :=
      procedure(const AConnection: IHorseWebSocketConnection)
      begin
        Writeln('Client disconnected: ' + AConnection.ClientIP);
      end;
  end);
```

---

## TWebSocketMessageType

```pascal
TWebSocketMessageType = (wsmtText, wsmtBinary, wsmtClose, wsmtPing, wsmtPong);
```

The frame opcode enum (RFC 6455 §5.2): text (`0x1`), binary (`0x2`), Close (`0x8`), Ping (`0x9`), Pong (`0xA`). It is an internal type of the parser and frame builder; handlers normally do not need it — the text/binary distinction already arrives split into `OnMessage`/`OnBinary`.

---

## THorseWebSocketUpgrader

```pascal
THorseWebSocketUpgrader = class
  property OnConnect: TOnWebSocketConnect read FOnConnect write FOnConnect;
  function Upgrade(const APath: string; const AHeartbeatInterval: Integer = 0): IHorseWebSocketConnection; virtual; abstract;
end;
```

Abstract base class for each provider's upgrader. `Upgrade` performs the handshake and returns the connection; `AHeartbeatInterval` is the heartbeat interval in seconds (`0` = no automatic heartbeat — but `Res.UpgradeToWebSocket` always passes `30`).

The upgrader is registered by the provider in `Req.Services` as `THorseWebSocketUpgrader`. **Do not create or register an upgrader manually**: the active provider supplies it. If no upgrader is registered, `Res.UpgradeToWebSocket` answers `501` (see below).

---

## THorseWebSocketManager

```pascal
THorseWebSocketManager = class
  class procedure RegisterConnection(const APath: string; const AConnection: IHorseWebSocketConnection); static;
  class procedure UnregisterConnection(const APath: string; const AConnection: IHorseWebSocketConnection); static;
  class procedure Broadcast(const APath: string; const AMessage: string); overload; static;
  class procedure Broadcast(const APath: string; const AMessage: string; const AIgnore: IHorseWebSocketConnection); overload; static;
  class procedure Broadcast(const APath: string; const AData: TBytes); overload; static;
  class procedure Broadcast(const APath: string; const AData: TBytes; const AIgnore: IHorseWebSocketConnection); overload; static;
  class function GetConnections(const APath: string): TArray<IHorseWebSocketConnection>; static;
end;
```

Global, thread-safe registry of connections by path.

- `RegisterConnection` / `UnregisterConnection`: the provider registers the connection on upgrade and removes it on disconnect. Handlers normally never need to call them.
- `Broadcast(APath, AMessage)` / `Broadcast(APath, AData)`: sends text or bytes to **all** connections registered on the path.
- `Broadcast(APath, AMessage, AIgnore)` / `Broadcast(APath, AData, AIgnore)`: same, except the `AIgnore` connection (the pattern for echoing to everyone but the sender).
- `GetConnections(APath)`: returns a snapshot of the path's connections as `TArray<IHorseWebSocketConnection>`.

```pascal
// Echo to everyone except the sender:
THorseWebSocketManager.Broadcast('/ws', AText, AConnection);

// Notify everyone:
THorseWebSocketManager.Broadcast('/ws', 'Hello everyone!');
```

---

## THorseWebSocketHandshake.CalculateAcceptKey

```pascal
class function THorseWebSocketHandshake.CalculateAcceptKey(const AClientKey: string): string; static;
```

Computes the `Sec-WebSocket-Accept` header value for the handshake (RFC 6455 §1.3): `Base64(SHA1(AClientKey + '258EAFA5-E914-47DA-95CA-C5AB0DC85B11'))`. It is used internally by the upgrader; it can be used by handshake tests. RFC 6455 test vector:

```text
CalculateAcceptKey('dGhlIHNhbXBsZSBub25jZQ==') = 's3pPLMBiTxaQ9kYGzzhZRbK+xOo='
```

---

## Exceptions

```pascal
EHorseWebSocketException = class(Exception);
EHorseWebSocketProtocolError = class(EHorseWebSocketException);
EHorseWebSocketNotSupported = class(EHorseWebSocketException);
```

- `EHorseWebSocketException`: base class of all WebSocket errors.
- `EHorseWebSocketProtocolError`: protocol violation (invalid frame, reserved opcode, bad fragmentation, payload over the limit).
- `EHorseWebSocketNotSupported`: the active provider does not support WebSocket.

Connection errors reach the handler via `OnError`; there is no need (and no benefit) to handle these exceptions in the route handler.

---

## Res.UpgradeToWebSocket and fail-fast

```pascal
function UpgradeToWebSocket(const AOnConnect: TOnWebSocketConnect): IHorseWebSocketConnection;
```

A `THorseResponse` method. It performs the upgrade and returns the connection. It is **fail-fast**:

| Condition | Response | Behavior |
|---|---|---|
| `Req.IsWebSocket` is `False` (request without `Upgrade: websocket`) | `400 Bad Request` with body `Request is not a WebSocket upgrade request.` | raises `EHorseCallbackInterrupted` (ends the chain without triggering `OnError`) |
| No upgrader registered in `Req.Services` (provider without WebSocket support) | `501 Not Implemented` with body `WebSockets are not supported by the active provider.` | raises `EHorseCallbackInterrupted` |

`Req.IsWebSocket` checks the request's `Upgrade: websocket` and `Connection: upgrade` headers. The upgrader is resolved from `Req.Services` as `THorseWebSocketUpgrader`.

### Per-provider compatibility

| Provider | WebSocket |
|---|---|
| Indy (Console/VCL/Daemon) | ✔ |
| IOCP | ✔ |
| epoll | ✔ |
| fphttpserver (FPC) | ✔ |
| HttpSys | ✘ fail-fast 501 |
| Apache / ISAPI / CGI / FCGI (host-managed) | ✘ fail-fast 501 |

On host-managed types, the socket belongs to the hosting web server, and Horse cannot take over the upgrade.

### Upgrade over HTTP/2 (RFC 8441)

`Req.SetWebSocketUpgrade(AValue: Boolean)` marks the request as an extended upgrade (`Extended CONNECT`, RFC 8441). It is used by the gRPC provider's HTTP/2 infrastructure; handlers do not call it.

---

--8<-- "includes/abbreviations.md"
