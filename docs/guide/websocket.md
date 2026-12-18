---
title: WebSocket
type: guia
order: 1
---

# WebSocket

O Horse tem suporte nativo a WebSocket (RFC 6455), integrado ao núcleo do framework e sem dependências externas: upgrade de conexão, gerenciamento de sessões thread-safe e broadcast. A referência normativa dos tipos (`IHorseWebSocketConnection`, `THorseWebSocketManager`, exceções) fica em [WebSocket (API)](../api/websocket.md) — aqui está o uso.

## Como funciona

Diferente de abordagens que exigem um servidor ou uma porta à parte, o Horse usa o modelo de **port sharing**: o handshake de upgrade acontece no mesmo socket TCP e na mesma porta HTTP principal da aplicação, o que facilita firewalls e balanceadores de carga.

## Uso básico

O WebSocket é ativado chamando `Res.UpgradeToWebSocket` no `THorseResponse`, dentro de uma rota. O callback de conexão recebe a `IHorseWebSocketConnection`, onde você registra os eventos:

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
              // Conexão estabelecida
              Writeln('Connected: ', AConn.ClientIP);

              // Mensagem de texto recebida
              AConn.OnMessage :=
                procedure(const AConnection: IHorseWebSocketConnection; const AText: string)
                begin
                  Writeln('Message: ', AText);
                  // Eco de volta para o cliente
                  AConnection.SendText('Echo: ' + AText);
                end;

              // Mensagem binária recebida
              AConn.OnBinary :=
                procedure(const AConnection: IHorseWebSocketConnection; const AData: TBytes)
                begin
                  AConnection.SendBinary(AData);
                end;

              // Desconexão
              AConn.OnDisconnect :=
                procedure(const AConnection: IHorseWebSocketConnection)
                begin
                  Writeln('Disconnected: ', AConnection.ClientIP);
                end;

              // Erro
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
      // Eco de volta para o cliente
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

### Enviando para o cliente

| Método | Uso |
| --- | --- |
| `SendText(AText: string)` | Envia uma mensagem de texto |
| `SendBinary(AData: TBytes)` | Envia dados binários |
| `Ping(AData: TBytes = nil)` | Envia um frame Ping (o Pong é respondido automaticamente) |
| `Close(AStatus: Word = 1000; AReason: string = '')` | Fecha a conexão (padrão: fechamento normal, código 1000) |
| `IsConnected: Boolean` | Informa se a conexão ainda está aberta |

`SendText` e `SendBinary` são thread-safe: a escrita no socket é protegida internamente, então várias threads podem chamar `Send` ao mesmo tempo sem corromper os bytes.

## Broadcast: enviar para todos

O `THorseWebSocketManager` é uma classe global e thread-safe que gerencia as conexões ativas de cada rota. Para enviar uma mensagem a todos os clientes conectados numa rota:

```delphi
// Envia para todos na rota /ws
THorseWebSocketManager.Broadcast('/ws', 'Hello everyone!');
```

### Broadcast excluindo o remetente

Em aplicações de chat, é comum não devolver a mensagem para o cliente que a enviou:

```delphi
AConn.OnMessage :=
  procedure(const AConnection: IHorseWebSocketConnection; const AText: string)
  begin
    // Envia para todos na rota, exceto o remetente (AConnection)
    THorseWebSocketManager.Broadcast('/ws', AText, AConnection);
  end;
```

Há também a sobrecarga binária: `Broadcast('/ws', AData)` e `Broadcast('/ws', AData, AIgnore)`. Para listar as conexões de uma rota, use `THorseWebSocketManager.GetConnections('/ws')`.

## Unicast: enviar para um cliente específico

### 1. Resposta direta no `OnMessage`

O callback `OnMessage` já entrega a referência da conexão que disparou o evento — responda só a ela com `SendText` ou `SendBinary`:

```delphi
AConn.OnMessage :=
  procedure(const AConnection: IHorseWebSocketConnection; const AText: string)
  begin
    // Responde exclusivamente ao remetente
    AConnection.SendText('Received: ' + AText);
  end;
```

### 2. Notificação a partir de outro contexto

Quando é preciso enviar para um cliente específico a partir de outro lugar da aplicação (um endpoint REST `/notify`, uma thread de fundo), guarde as conexões num gerenciador próprio, thread-safe — por exemplo, um dicionário `clientId → conexão` protegido por `TCriticalSection`. Identifique o cliente na query string do upgrade (`/ws?clientId=ClientX`):

```delphi
THorse.Get('/ws',
  procedure(Req: THorseRequest; Res: THorseResponse)
  var
    LClientId: string;
  begin
    LClientId := Req.Query.Items['clientId']; // ex.: /ws?clientId=ClientX

    if LClientId.IsEmpty then
    begin
      Res.Send('clientId is required').Status(400);
      Exit;
    end;

    Res.UpgradeToWebSocket(
      procedure(const AConn: IHorseWebSocketConnection)
      begin
        // Registra o cliente e a sua conexão
        TMyWSManager.RegisterClient(LClientId, AConn);

        AConn.OnDisconnect :=
          procedure(const AConnection: IHorseWebSocketConnection)
          begin
            // Remove o cliente da lista ao desconectar
            TMyWSManager.UnregisterClient(LClientId);
          end;
      end);
  end);
```

O gerenciador em si é uma classe com um `TDictionary<string, IHorseWebSocketConnection>` e um `TCriticalSection`, com `RegisterClient`, `UnregisterClient` e `SendToClient(AClientId, AMessage)` — este último verifica `LConn.IsConnected` antes de chamar `SendText`. O sample `samples/delphi/console_websocket` do core traz um chat completo com esse padrão.

## Heartbeat (keep-alive)

Para evitar que conexões ociosas sejam fechadas por proxies, firewalls ou balanceadores, o Horse inicia um monitoramento em segundo plano que envia frames `Ping` ao cliente a cada **30 segundos**. Se o cliente não responder com `Pong` ou a conexão cair, ela é fechada localmente, liberando a memória.

O intervalo de 30 segundos é **fixo**: não há parâmetro público para alterá-lo — o upgrade sempre usa esse valor.

## Provedores compatíveis e fail-fast

O WebSocket funciona nos provedores baseados em socket físico controlados pela aplicação:

| Provedor | WebSocket |
| --- | --- |
| Indy (Console, VCL, Daemon) | ✔️ |
| IOCP (Windows) | ✔️ |
| epoll (Linux) | ✔️ |
| FPC Daemon e FPC LCL (`fphttpserver`) | ✔️ |
| FPC Console (`fphttpserver`, o padrão no Lazarus) | ❌ (501) |
| HttpSys | ❌ |
| Apache / ISAPI / CGI / FastCGI | ❌ |

> Atenção ao FPC: no Lazarus, o WebSocket funciona nos application types Daemon e LCL, mas **não** no Console (`Horse.Provider.FPC.HTTPApplication`, o padrão), que não registra o upgrader de WebSocket — o handshake ali cai no fail-fast com **501 Not Implemented**. O sample oficial `samples/lazarus/console_websocket` também é afetado. Se o seu app Lazarus é console e precisa de WebSocket, use o Daemon ou o LCL, ou outro provedor compatível.

Nos provedores sem suporte, o Horse aplica uma política de **fail-fast**: ao tentar o handshake, a API detecta a ausência do mecanismo de upgrade, define o status HTTP como **501 Not Implemented** (sem upgrader) ou **400 Bad Request** (requisição sem os cabeçalhos de WebSocket) e interrompe a cadeia imediatamente com `EHorseCallbackInterrupted` — sem falhas silenciosas nem vazamento de recursos. O motivo: no HttpSys, o driver em modo kernel (`http.sys`) impede o sequestro do socket TCP; no Apache/ISAPI/CGI/FCGI, o servidor externo gerencia o ciclo de vida das conexões e não permite mantê-las abertas na thread do Horse.

## Boas práticas

- **Não retenha `THorseRequest` ou `THorseResponse` dentro dos closures do WebSocket.** O ciclo de vida da requisição HTTP termina no momento em que o `UpgradeToWebSocket` faz o upgrade. Daí em diante, use apenas a `IHorseWebSocketConnection`.
- **Trate exceções dentro dos eventos** (`OnMessage`, `OnBinary` etc.). Um erro não tratado nesses callbacks pode encerrar abruptamente o socket do cliente correspondente.
- **Verifique `IsConnected` antes de enviar** a partir de threads externas — a conexão pode ter sido fechada entre o registro e o envio.
- **Use `Req.IsWebSocket`** para saber se a requisição é um handshake de WebSocket antes de chamar o upgrade, quando a mesma rota precisar aceitar os dois casos.

## Veja também

- [WebSocket (API)](../api/websocket.md) — a referência dos tipos e das exceções.
- [Requisição e resposta](request-response.md) — `Req.IsWebSocket` e `Req.WebSocketKey`.
- [Provedores](../providers.md) — o catálogo de provedores e os defines de seleção.

--8<-- "includes/abbreviations.md"
