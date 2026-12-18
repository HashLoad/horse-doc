# WebSocket (API)

Referência normativa da API WebSocket nativa do Horse (RFC 6455). Versão do Horse: **3.3.16**.

Tudo nesta página vive em `Horse.Core.WebSocket.pas`, exceto `Res.UpgradeToWebSocket`, que é um método de `THorseResponse` (`Horse.Response.pas`). O guia narrativo — como usar, com exemplo completo de chat — está em [WebSocket](../guide/websocket.md). O sample do core é `samples/delphi/console_websocket`.

---

## Visão geral

O fluxo de upgrade é:

1. O cliente envia um request HTTP com `Upgrade: websocket` e `Sec-WebSocket-Key`.
2. O handler chama `Res.UpgradeToWebSocket(AOnConnect)`.
3. `Res.UpgradeToWebSocket` valida o request e resolve o upgrader do provider em `Req.Services`. Se o provider não suporta WebSocket, a resposta é fail-fast (veja abaixo).
4. `AOnConnect` recebe a `IHorseWebSocketConnection`; nela o handler registra `OnMessage`, `OnBinary`, `OnDisconnect` e `OnError`.

A conexão é full-duplex: o servidor pode enviar a qualquer momento com `SendText`/`SendBinary`, e o broadcast para todas as conexões de um path é feito por `THorseWebSocketManager`.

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

Enviam um frame de texto (UTF-8) ou binário para o cliente. Podem ser chamados de qualquer thread; o envio é enfileirado no socket da conexão. Não há confirmação de entrega — use `IsConnected` para verificar o estado antes de enviar em loops longos.

### Ping

```pascal
procedure Ping(const AData: TBytes = nil);
```

Envia um frame Ping (opcode `0x9`), com payload opcional. O cliente deve responder com Pong. Além do `Ping` manual, o Horse mantém um **heartbeat automático: um Ping a cada 30 segundos**, fixo, sem parâmetro público para alterar o intervalo (o valor `30` é passado internamente por `Res.UpgradeToWebSocket`).

### Close

```pascal
procedure Close(const AStatus: Word = 1000; const AReason: string = '');
```

Fecha a conexão com um frame Close. Default: status `1000` (fechamento normal) e motivo vazio. Códigos de status seguem a RFC 6455 §7.4 (`1000` normal, `1001` going away, `1006` fechamento anormal — este último nunca é enviado, apenas observado).

### IsConnected

```pascal
function IsConnected: Boolean;
```

Retorna `True` enquanto o socket subjacente estiver aberto. Após `Close` ou desconexão do cliente, retorna `False`.

### ClientIP / ServerPort / Path

```pascal
property ClientIP: string read GetClientIP;
property ServerPort: Integer read GetServerPort;
property Path: string read GetPath;
```

- `ClientIP`: endereço IP remoto do cliente.
- `ServerPort`: porta local do servidor que aceitou a conexão.
- `Path`: o path do upgrade (ex.: `/ws`), usado como chave no `THorseWebSocketManager`.

### OnMessage / OnBinary / OnDisconnect / OnError

```pascal
property OnMessage: TOnWebSocketMessage write SetOnMessage;
property OnBinary: TOnWebSocketBinary write SetOnBinary;
property OnDisconnect: TOnWebSocketDisconnect write SetOnDisconnect;
property OnError: TOnWebSocketError write SetOnError;
```

São propriedades **somente de escrita** (não há getter público). Os tipos dos callbacks:

```pascal
TOnWebSocketConnect    = reference to procedure(const AConnection: IHorseWebSocketConnection);
TOnWebSocketMessage    = reference to procedure(const AConnection: IHorseWebSocketConnection; const AMessage: string);
TOnWebSocketBinary     = reference to procedure(const AConnection: IHorseWebSocketConnection; const AData: TBytes);
TOnWebSocketDisconnect = reference to procedure(const AConnection: IHorseWebSocketConnection);
TOnWebSocketError      = reference to procedure(const AConnection: IHorseWebSocketConnection; const AException: Exception);
// No FPC são `procedure` comuns, não `reference to`.
```

- `OnMessage`: dispara para cada frame de texto completo recebido.
- `OnBinary`: dispara para cada frame binário completo recebido.
- `OnDisconnect`: dispara quando a conexão é encerrada (por qualquer lado).
- `OnError`: dispara quando ocorre um erro de protocolo ou de socket na conexão.

Os callbacks de mensagem executam na thread que processa o socket; não bloqueie o callback com trabalho longo — despache para outra thread ou enfileire.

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

Enum dos opcodes de frame (RFC 6455 §5.2): texto (`0x1`), binário (`0x2`), Close (`0x8`), Ping (`0x9`), Pong (`0xA`). É um tipo interno do parser e do construtor de frames; handlers normalmente não precisam dele — a distinção texto/binário já chega separada em `OnMessage`/`OnBinary`.

---

## THorseWebSocketUpgrader

```pascal
THorseWebSocketUpgrader = class
  property OnConnect: TOnWebSocketConnect read FOnConnect write FOnConnect;
  function Upgrade(const APath: string; const AHeartbeatInterval: Integer = 0): IHorseWebSocketConnection; virtual; abstract;
end;
```

Classe base abstrata do upgrader de cada provider. `Upgrade` executa o handshake e retorna a conexão; `AHeartbeatInterval` é o intervalo do heartbeat em segundos (`0` = sem heartbeat automático — mas `Res.UpgradeToWebSocket` sempre passa `30`).

O upgrader é registrado pelo provider em `Req.Services` como `THorseWebSocketUpgrader`. **Não crie nem registre um upgrader manualmente**: o provider ativo é quem o fornece. Se nenhum upgrader estiver registrado, `Res.UpgradeToWebSocket` responde `501` (veja abaixo).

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

Registro global de conexões por path, thread-safe.

- `RegisterConnection` / `UnregisterConnection`: o provider registra a conexão no upgrade e a remove na desconexão. Handlers normalmente não precisam chamá-los.
- `Broadcast(APath, AMessage)` / `Broadcast(APath, AData)`: envia texto ou bytes para **todas** as conexões registradas no path.
- `Broadcast(APath, AMessage, AIgnore)` / `Broadcast(APath, AData, AIgnore)`: igual, exceto a conexão `AIgnore` (o padrão para ecoar para todos menos o remetente).
- `GetConnections(APath)`: retorna um snapshot das conexões do path como `TArray<IHorseWebSocketConnection>`.

```pascal
// Ecoar para todos, menos quem enviou:
THorseWebSocketManager.Broadcast('/ws', AText, AConnection);

// Avisar todos:
THorseWebSocketManager.Broadcast('/ws', 'Hello everyone!');
```

---

## THorseWebSocketHandshake.CalculateAcceptKey

```pascal
class function THorseWebSocketHandshake.CalculateAcceptKey(const AClientKey: string): string; static;
```

Calcula o valor do cabeçalho `Sec-WebSocket-Accept` do handshake (RFC 6455 §1.3): `Base64(SHA1(AClientKey + '258EAFA5-E914-47DA-95CA-C5AB0DC85B11'))`. É usado internamente pelo upgrader; pode ser usado por testes de handshake. Vetor de teste da RFC 6455:

```text
CalculateAcceptKey('dGhlIHNhbXBsZSBub25jZQ==') = 's3pPLMBiTxaQ9kYGzzhZRbK+xOo='
```

---

## Exceções

```pascal
EHorseWebSocketException = class(Exception);
EHorseWebSocketProtocolError = class(EHorseWebSocketException);
EHorseWebSocketNotSupported = class(EHorseWebSocketException);
```

- `EHorseWebSocketException`: base de todos os erros de WebSocket.
- `EHorseWebSocketProtocolError`: violação de protocolo (frame inválido, opcode reservado, fragmentação incorreta, payload acima do limite).
- `EHorseWebSocketNotSupported`: o provider ativo não suporta WebSocket.

Erros de conexão chegam ao handler via `OnError`; não é preciso (nem útil) tratar essas exceções no handler da rota.

---

## Res.UpgradeToWebSocket e o fail-fast

```pascal
function UpgradeToWebSocket(const AOnConnect: TOnWebSocketConnect): IHorseWebSocketConnection;
```

Método de `THorseResponse`. Executa o upgrade e retorna a conexão. É **fail-fast**:

| Condição | Resposta | Comportamento |
|---|---|---|
| `Req.IsWebSocket` é `False` (request sem `Upgrade: websocket`) | `400 Bad Request` com o corpo `Request is not a WebSocket upgrade request.` | levanta `EHorseCallbackInterrupted` (encerra a cadeia sem disparar `OnError`) |
| Nenhum upgrader registrado em `Req.Services` (provider sem suporte a WebSocket) | `501 Not Implemented` com o corpo `WebSockets are not supported by the active provider.` | levanta `EHorseCallbackInterrupted` |

`Req.IsWebSocket` verifica os cabeçalhos `Upgrade: websocket` e `Connection: upgrade` do request. O upgrader é resolvido em `Req.Services` por `THorseWebSocketUpgrader`.

### Compatibilidade por provider

| Provider | WebSocket |
|---|---|
| Indy (Console/VCL/Daemon) | ✔ |
| IOCP | ✔ |
| epoll | ✔ |
| fphttpserver (FPC) | ✔ |
| HttpSys | ✘ fail-fast 501 |
| Apache / ISAPI / CGI / FCGI (host-managed) | ✘ fail-fast 501 |

Nos host-managed, o socket pertence ao servidor web hospedeiro, e o Horse não pode assumir o upgrade.

### Upgrade em HTTP/2 (RFC 8441)

`Req.SetWebSocketUpgrade(AValue: Boolean)` marca o request como upgrade estendido (`Extended CONNECT`, RFC 8441). É usado pela infra de HTTP/2 do provider gRPC; não é chamado por handlers.

---

--8<-- "includes/abbreviations.md"
