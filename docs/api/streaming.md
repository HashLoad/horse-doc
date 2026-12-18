# Streaming (API)

Referência normativa da API de streaming do Horse (`Res.SendStream` + `IHorseStreamWriter`). Versão do Horse: **3.3.16**.

Tudo nesta página vive em `Horse.Response.pas`. O guia narrativo — NDJSON e SSE, com exemplos completos — está em [Streaming](../guide/streaming.md). O sample do core é `samples/delphi/console_streaming`.

---

## Visão geral

Streaming é a resposta escrita em pedaços ao longo do tempo, sem fechar a conexão: o handler recebe um `IHorseStreamWriter`, escreve com `Write` e o provider empurra cada pedaço para o cliente. Dois usos canônicos: **NDJSON** (`Content-Type: application/x-ndjson`) e **SSE — Server-Sent Events** (`Content-Type: text/event-stream`).

Regras que valem para qualquer provider:

- O corpo é enviado com `Transfer-Encoding: chunked` **somente em HTTP/1.1**. HTTP/2 e HTTP/3 enquadram o corpo por conta própria e proíbem `Transfer-Encoding` (RFC 9113 §8.2.2, RFC 9114 §4.2); nesses protocolos o writer não adiciona o cabeçalho.
- Enquanto `Res.IsStreaming` é `True`, middlewares de compressão e de log são bypassados.
- O callback de streaming executa na thread do request; ele pode bloquear (ex.: `Sleep` entre eventos) sem travar outros requests — mas deve verificar `IsConnected` e parar quando o cliente desconectar.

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

Escreve um pedaço no stream. A overload de `string` codifica o texto como **UTF-8** antes de enviar. Cada `Write` corresponde a um chunk no fio (HTTP/1.1); não há buffering de aplicação entre `Write` e o socket além do flush do provider.

### Flush

```pascal
procedure Flush;
```

Força o envio imediato de tudo que foi escrito até aqui. Em SSE e NDJSON, chame `Flush` após cada evento quando a latência importar (o `Write` por si só já empurra o chunk na maioria dos providers, mas `Flush` é a garantia explícita).

### Close

```pascal
procedure Close;
```

Fecha o stream do lado do servidor. Após `Close`, novos `Write` são ignorados. O stream também é fechado automaticamente quando o callback de `SendStream` retorna.

### IsConnected

```pascal
function IsConnected: Boolean;
```

Retorna `False` quando o cliente desconectou. Todo loop de streaming deve verificá-lo e encerrar quando ficar `False` — caso contrário o handler escreveria indefinidamente para um socket morto.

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
// No FPC, THorseStreamAnonProc é `procedure` comum, não `reference to`.

function SendStream(const ACallback: THorseStreamProc): THorseResponse; overload;
function SendStream(const ACallback: THorseStreamAnonProc): THorseResponse; overload;
```

Métodos de `THorseResponse`. Iniciam o streaming e invocam o callback com o writer. As duas overloads diferem apenas no tipo do callback: método de objeto (`THorseStreamProc`) ou procedimento anônimo (`THorseStreamAnonProc`).

- `SendStream` retorna o próprio `THorseResponse` (fluente), mas o envio só termina quando o callback retorna ou o cliente desconecta — o handler não deve escrever mais nada na resposta depois de chamar `SendStream`.
- Defina `ContentType` e cabeçalhos (`Cache-Control: no-cache`, `Connection: keep-alive` para SSE) **antes** de chamar `SendStream`.
- `SendStream` pode ser chamado uma única vez por request.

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
// No FPC, é `function` comum, não `reference to`.

class procedure THorseResponse.RegisterStreamWriterFactory(const AFactory: THorseStreamWriterFactory);
```

Registra a factory que cria o `IHorseStreamWriter` para o provider ativo. **É um ponto de extensão do provider, não da aplicação**: cada provider registra sua factory na inicialização.

Quem registra:

| Provider | Factory |
|---|---|
| Indy / fphttpserver (defaults) | `DefaultWebBrokerStreamWriterFactory`, registrada na inicialização de `Horse.Response.pas` |
| epoll | `EpollStreamWriterFactory` |
| IOCP | `IocpStreamWriterFactory` |
| HttpSys | `HttpSysStreamWriterFactory` |
| CrossSocket / mORMot2 / ICS / nghttp2 (externos) | registrada por cada pacote |

### Erro sem factory

Se nenhuma factory estiver registrada quando `SendStream` for chamado, ele levanta:

```text
Exception: Nenhum provedor de streaming registrado.
```

A mensagem é exata. Na prática, isso só acontece com um provider híbrido ou customizado que não registrou sua factory — os providers built-in sempre registram a sua.

---

## Notas por provider

- **Indy**: todo stream é chunked (`Transfer-Encoding: chunked`, sem `Content-Length`). O fix de SSE no Indy (PR #642) garante que o cabeçalho `Transfer-Encoding: chunked` seja emitido e que nenhum `Content-Length: 0` seja enviado.
- **epoll / IOCP / HttpSys**: cada um tem seu writer próprio, com escrita direta no socket/completion port/fila http.sys; o comportamento visível (chunked em HTTP/1.1, `IsConnected`) é o mesmo.
- **Host-managed (Apache/ISAPI/CGI/FCGI)**: o streaming usa a factory WebBroker default; em CGI, o processo termina ao fim do request, então streams longos não fazem sentido nesse host.

---

--8<-- "includes/abbreviations.md"
