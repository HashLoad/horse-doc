---
title: Streaming (NDJSON e SSE)
type: guia
order: 1
---

# Streaming (NDJSON e SSE)

O Horse tem suporte nativo a streaming de dados em tempo real, sem dependências externas, em dois formatos principais:

1. **Web Streams (NDJSON)** — transmissão incremental em pedaços (chunks), comum em APIs de IA e streams NDJSON (um objeto JSON por linha, separado por `\n`).
2. **Server-Sent Events (SSE)** — um canal persistente e unidirecional do servidor para o cliente (`text/event-stream`).

O ponto de partida é o método `Res.SendStream`, que recebe um callback com um `IHorseStreamWriter`. A referência normativa do `IHorseStreamWriter` fica em [Streaming (API)](../api/streaming.md).

## NDJSON (Web Stream)

O exemplo abaixo envia 10 objetos JSON, um por linha, com meio segundo de intervalo:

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
                // Verifica se o cliente continua conectado antes de escrever
                if not AWriter.IsConnected then Break;

                LJSON := Format('{"id": %d, "timestamp": "%s"}'#10, [I, FormatDateTime('hh:nn:ss', Now)]);
                AWriter.Write(LJSON);
                Sleep(500); // Simula um atraso assíncrono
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
        // Verifica se o cliente continua conectado antes de escrever
        if not AWriter.IsConnected then Break;

        LJSON := Format('{"id": %d, "timestamp": "%s"}'#10, [I, FormatDateTime('hh:nn:ss', Now)]);
        AWriter.Write(LJSON);
        Sleep(500); // Simula um atraso assíncrono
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

O SSE exige cabeçalhos específicos (`text/event-stream`, `Cache-Control: no-cache` e `Connection: keep-alive`) e o formato de evento `event: <nome>\ndata: <conteúdo>\n\n`:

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

O `IHorseStreamWriter` tem ainda `Write(const ABytes: TBytes)`, `Flush`, `Close` e `IsConnected`. No navegador, um `EventSource` consome o endpoint SSE diretamente: `new EventSource('http://localhost:9000/sse')`.

## Consumindo o stream (cliente Delphi com `THTTPClient`)

Dá para consumir qualquer um desses endpoints de forma incremental com a classe `THTTPClient`, sobrescrevendo um `TStream` para interceptar os pedaços à medida que chegam:

```delphi
uses System.SysUtils, System.Classes, System.Net.HttpClient;

type
  TStreamingReceiveStream = class(TStream)
  private
    FOnChunkReceived: TProc<string>;
  public
    constructor Create(const AOnChunkReceived: TProc<string>);
    function Write(const Buffer; Count: Longint): Longint; override;
    // Read, Seek e SetSize devem ser sobrescritos apenas retornando 0 / vazio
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

// Exemplo de uso:
var
  LClient: THTTPClient;
  LStream: TStreamingReceiveStream;
begin
  LClient := THTTPClient.Create;
  LStream := TStreamingReceiveStream.Create(
    procedure(AChunk: string)
    begin
      Write(AChunk); // Imprime na tela à medida que os pedaços chegam
    end);
  try
    LClient.Get('http://localhost:9000/ndjson', LStream);
  finally
    LStream.Free;
    LClient.Free;
  end;
end.
```

No Lazarus, o mesmo padrão vale com um procedimento nomeado no lugar do método anônimo — o FPC não aceita closures inline nesse ponto.

## Unicast: enviar para um cliente específico

Diferente do WebSocket (que gerencia conexões de forma assíncrona após o handshake), no streaming a conexão HTTP fica ativa **apenas enquanto o callback passado ao `Res.SendStream` estiver executando**. Se o callback sair, o stream é fechado.

Para enviar eventos a um cliente específico a partir de outros processos (um endpoint REST `/notify`, uma thread de fundo), mapeie o ID do cliente para uma **fila de mensagens thread-safe** (`TThreadedQueue<string>`). A thread da requisição SSE aguarda novos itens na fila dentro de um loop, mantendo a conexão aberta sem alto consumo de CPU.

### 1. O gerenciador de filas SSE (`MySSEManager.pas`)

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

### 2. Ligando o gerenciador à rota

```delphi
uses Horse, Horse.Response, System.SysUtils, MySSEManager;

begin
  THorse.Get('/sse',
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
    var
      LClientId: string;
    begin
      LClientId := Req.Query.Items['clientId']; // ex.: /sse?clientId=ClientX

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
                // Aguarda itens na fila por até 1000 ms, para checar a conexão periodicamente
                LQueueResult := LQueue.PopItem(LMsg, 1000);

                if LQueueResult = wrSignaled then
                begin
                  if not AWriter.IsConnected then Break;

                  // Escreve o pacote formatado como SSE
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

Com isso, qualquer outra parte da aplicação envia para o cliente com `TMySSEManager.SendToClient('ClientX', '{"id": 1}')`. No Lazarus, o callback do `SendStream` e o handler da rota são procedimentos nomeados (o FPC aceita procedimento simples nesse overload), e o gerenciador é o mesmo.

> O `TThreadedQueue<string>` do exemplo existe só no Delphi — o FPC 3.2.2 não tem essa classe. No Lazarus, use uma fila própria thread-safe (por exemplo, um `TQueue<string>` protegido por `TCriticalSection`).

## Diretrizes e boas práticas

- **Evite métodos anônimos inline no Lazarus/FPC:** por limitação do compilador, prefira procedimentos e métodos regulares em vez de closures inline nos callbacks de rota e de stream.
- **Detecção de desconexão:** sempre verifique `AWriter.IsConnected` antes de escrever, para liberar recursos imediatamente se o usuário fechar a conexão ou parar o download.
- **Bypass de middlewares:** qualquer middleware global que altere o buffer da resposta dinamicamente (compressão gzip/deflate, logging) é automaticamente ignorado quando `Res.IsStreaming` é `True`, para não bufferizar os chunks nem corromper o stream.
- **Provedores Indy (Console, VCL, Daemon no Delphi):** o Indy escreve um `Content-Length` a menos que a resposta declare `Transfer-Encoding: chunked`, então no Indy todo stream é enviado em chunks, SSE incluído. Clientes `EventSource` e HTTP/1.1 aceitam; clientes HTTP/1.0 não são suportados para streaming.
- **Fix de SSE no Indy (PR #642):** antes da correção, o Indy emitia `Content-Length: 0` em streams SSE, o que quebrava clientes `EventSource`. Desde o PR #642 o provider força `Transfer-Encoding: chunked` e não emite `Content-Length: 0`.

## Veja também

- [Streaming (API)](../api/streaming.md) — a referência do `IHorseStreamWriter` e do `Res.SendStream`.
- [WebSocket](websocket.md) — quando o canal precisa ser bidirecional.
- [Requisição e resposta](request-response.md) — `Res.Send(TStream)` para downloads de arquivo único.
- [Provedores](../providers.md) — o catálogo de provedores e os defines de seleção.

--8<-- "includes/abbreviations.md"
