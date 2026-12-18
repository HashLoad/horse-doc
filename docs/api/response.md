# THorseResponse

`THorseResponse` é o objeto que representa a resposta HTTP dentro de um handler ou middleware. Ele acumula status, cabeçalhos, cookies e corpo — e é o framework que efetivamente envia tudo ao cliente quando o handler termina (ou quando o stream termina, no caso de streaming).

> **Versão:** Horse 3.3.16. Unit: `Horse.Response`.

## Visão geral

| Membro | Efeito |
|---|---|
| `Send(AContent: string)` | Envia texto |
| `Send(AContent: TBytes)` | Envia bytes |
| `Send(AContent: TStream)` | Envia um stream (assume a posse) |
| `Send<T: class>(AContent: T)` | Envia um objeto (ex.: `TJSONObject` com Jhonson) |
| `SendStream(ACallback)` | Envia em streaming (NDJSON/SSE) |
| `Status(AStatus: Integer)` / `Status(AStatus: THTTPStatus)` | Define o status HTTP |
| `Status: Integer` | Lê o status atual |
| `ContentType(AContentType: string)` | Define o `Content-Type` |
| `AddHeader(AName, AValue)` | Adiciona um cabeçalho |
| `RemoveHeader(AName)` | Remove um cabeçalho |
| `Cookie(AName, AValue): THorseCookie` | Cria um cookie tipado |
| `AddCookie(ACookie)` | Adiciona um cookie à resposta |
| `RedirectTo(ALocation)` / `RedirectTo(ALocation, AStatus)` | Redireciona (padrão 303) |
| `SendFile(AFileName)` / `SendFile(AFileStream, ...)` | Envia um arquivo inline |
| `Download(AFileName)` / `Download(AFileStream, ...)` | Envia um arquivo como anexo |
| `Render(AFileName)` / `Render(AFileStream, ...)` | Envia um arquivo como `text/html` |
| `Content: TObject` / `Content(AContent: TObject)` | Slot de conteúdo para middlewares |
| `RawWebResponse` | Resposta crua do provider |
| `UpgradeToWebSocket(AOnConnect)` | Faz o upgrade para WebSocket |
| `Abort` / `Aborted` | Interrompe a cadeia sem erro |
| `IsStreaming: Boolean` | `True` durante o streaming |

Quase todos os métodos são **fluentes** e retornam `THorseResponse`, permitindo encadear chamadas. O guia narrativo com exemplos está em [Requisição e resposta](../guide/request-response.md).

## Enviando o corpo — `Send`

```pascal
function Send(const AContent: string): THorseResponse; overload; virtual;
function Send(const AContent: TBytes): THorseResponse; overload; virtual;
function Send(const AContent: TStream): THorseResponse; overload; virtual;
function Send<T: class>(AContent: T): THorseResponse; overload;
```

| Overload | Efeito |
|---|---|
| `Send(string)` | Envia texto (UTF-8). É a forma mais comum |
| `Send(TBytes)` | Envia bytes crus |
| `Send(TStream)` | Copia o conteúdo do stream para um slot interno; `Content-Type` padrão `application/octet-stream`; **assume a posse** do stream |
| `Send<T>` | Se `T` é um `TStream`, comporta-se como `Send(TStream)`; para os demais tipos, guarda o objeto no slot `Content` para o middleware responsável (o Jhonson serializa `TJSONObject`) |

```pascal
Res.Send('pong');
Res.Send(TEncoding.UTF8.GetBytes('{"ok":true}'));
Res.Send<TJSONObject>(Json);
```

**`Send('')` no Indy envia um corpo vazio.** Sem o tratamento do Horse, o Indy responderia a um corpo vazio com uma página HTML gerada por ele (`<HTML><BODY><B>200 OK</B></BODY></HTML>`) e sobrescreveria o `Content-Type`. O `Send('')` usa um stream vazio do pool de buffers, então o cliente recebe status 200 com corpo vazio e o `Content-Type` que você definiu. Veja [Pool de buffers de memória](../guide/memory-buffer-pool.md).

**Posse dos streams.** `Send(TStream)`, `SendFile`, `Download` e `Render` assumem a posse do stream que recebem: **não dê `Free` nele depois de entregar à resposta**. Quem libera é o framework, ao fim do request.

## Streaming — `SendStream`

```pascal
function SendStream(const ACallback: THorseStreamProc): THorseResponse; overload;
function SendStream(const ACallback: THorseStreamAnonProc): THorseResponse; overload;
```

Envia a resposta em partes, através de um `IHorseStreamWriter` (`Write` string/`TBytes`, `Flush`, `Close`, `IsConnected`). É o mecanismo de NDJSON e SSE. O guia de uso está em [Streaming (NDJSON e SSE)](../guide/streaming.md) e a referência do writer em [Streaming (API)](streaming.md).

```pascal
Res.ContentType('application/x-ndjson; charset=utf-8');
Res.SendStream(
  procedure(const AWriter: IHorseStreamWriter)
  begin
    AWriter.Write(LJSON);
  end);
```

- **Sem factory registrada, `SendStream` levanta exceção** (`'Nenhum provedor de streaming registrado.'`): o streaming depende de uma factory registrada pelo provider.
- **Enquanto `IsStreaming` é `True`, middlewares de compressão e log são bypassados** — o conteúdo do stream não passa por eles.
- **Chunked só em HTTP/1.1.** Em HTTP/2 e HTTP/3 não há `Transfer-Encoding`; o Indy sempre envia streams em chunked.

## Status — `Status`

```pascal
function Status(const AStatus: Integer): THorseResponse; overload; virtual;
function Status(const AStatus: THTTPStatus): THorseResponse; overload; virtual;
function Status: Integer; overload; virtual;
```

- `Status(404)` ou `Status(THTTPStatus.NotFound)` definem o status e retornam a resposta para encadear. Prefira `THTTPStatus` — o código fica legível e o compilador confere o valor. A lista completa está em [Erros e status HTTP](errors.md).
- `Status` sem argumento devolve o status atual como `Integer`. **O padrão é 200** (`THTTPStatus.OK`).

```pascal
Res.Status(THTTPStatus.BadRequest).ContentType('application/json')
  .Send('{"error":"missing field"}');
```

## Content-Type — `ContentType`

```pascal
function ContentType(const AContentType: string): THorseResponse; virtual;
```

Define o `Content-Type` da resposta. Quando o conteúdo é um objeto JSON enviado via Jhonson, o middleware define o tipo; quando você envia string ou bytes, defina-o explicitamente — o padrão do `Send(TStream)` é `application/octet-stream`.

## Cabeçalhos — `AddHeader` / `RemoveHeader`

```pascal
function AddHeader(const AName, AValue: string): THorseResponse; virtual;
function RemoveHeader(const AName: string): THorseResponse; virtual;
```

- `AddHeader` adiciona (ou substitui) um cabeçalho de resposta.
- `RemoveHeader` remove um cabeçalho previamente adicionado — útil para middlewares que precisam desfazer um cabeçalho definido por outro middleware ou pelo framework.

```pascal
Res.AddHeader('Cache-Control', 'no-cache');
Res.AddHeader('Connection', 'keep-alive');
Res.RemoveHeader('X-Powered-By');
```

## Cookies — `Cookie` / `AddCookie`

```pascal
function Cookie(const AName, AValue: string): THorseCookie;
function AddCookie(const ACookie: THorseCookie): THorseResponse;
procedure FlushCookiesToWebResponse;
```

`Cookie('sid', SessionId)` cria um `THorseCookie` fluente; `AddCookie` o adiciona à resposta. A referência completa do cookie tipado (validação RFC 6265, `Expires` em UTC, limitações por provider) está em [Parâmetros, cookies e sessões](params.md).

```pascal
Res.Cookie('sid', SessionId).Path('/').HttpOnly(True).Secure(True).SameSite(ssLax).MaxAge(3600);
```

`FlushCookiesToWebResponse` grava os cookies na resposta crua do provider — é chamado internamente pelo framework; não é preciso chamá-lo no handler.

## Redirecionamento — `RedirectTo`

```pascal
function RedirectTo(const ALocation: string): THorseResponse; overload; virtual;
function RedirectTo(const ALocation: string; const AStatus: THTTPStatus): THorseResponse; overload; virtual;
```

- `RedirectTo('/login')` redireciona com o status padrão **`303 SeeOther`**.
- A segunda sobrecarga permite escolher o status (por exemplo, `301 MovedPermanently` ou `302 Found`).

```pascal
Res.RedirectTo('/login');
Res.RedirectTo('/novo-caminho', THTTPStatus.MovedPermanently);
```

## Arquivos — `SendFile`, `Download`, `Render`

```pascal
function SendFile(const AFileName: string; const AContentType: string = ''): THorseResponse; overload; virtual;
function SendFile(const AFileStream: TStream; const AFileName: string = ''; const AContentType: string = ''): THorseResponse; overload; virtual;
function Download(const AFileName: string; const AContentType: string = ''): THorseResponse; overload; virtual;
function Download(const AFileStream: TStream; const AFileName: string; const AContentType: string = ''): THorseResponse; overload; virtual;
function Render(const AFileName: string): THorseResponse; overload; virtual;
function Render(const AFileStream: TStream; const AFileName: string): THorseResponse; overload; virtual;
```

| Método | Efeito |
|---|---|
| `SendFile` | Envia o arquivo inline (o navegador tenta exibir) |
| `Download` | Envia o arquivo como anexo (`Content-Disposition: attachment` — o navegador baixa) |
| `Render` | Igual a `SendFile`, com `Content-Type: text/html` |

```pascal
Res.Download('reports/2026-05.pdf');
Res.SendFile('public/index.html', 'text/html');
Res.Render('templates/home.html');
```

- **`AContentType` vazio** significa "descobrir pela extensão" (via `THorseMimeTypes.GetFileType`).
- **As sobrecargas com `TStream` assumem a posse do stream** — não dê `Free` nele depois.
- O guia de arquivos estáticos está em [Arquivos estáticos](../static-files.md).

## Slot de conteúdo — `Content`

```pascal
function Content: TObject; overload; virtual;
function Content(const AContent: TObject): THorseResponse; overload; virtual;
```

Slot genérico onde middlewares guardam o objeto a ser enviado — é assim que o Jhonson recebe o `TJSONObject` de `Res.Send<TJSONObject>` e o serializa. No uso direto de handlers, prefira `Send`; `Content` é infraestrutura de middleware.

## Resposta crua — `RawWebResponse`

```pascal
function RawWebResponse: TWebResponse / TResponse; virtual;
```

Devolve o objeto de resposta do provider subjacente (`TWebResponse` no Delphi, `TResponse` no FPC). Vale a mesma regra de `Req.RawWebRequest`: evite — ele acopla o código ao provider. Use só quando a API pública de `Res` não cobrir o caso.

## WebSocket — `UpgradeToWebSocket`

```pascal
function UpgradeToWebSocket(const AOnConnect: TOnWebSocketConnect): IHorseWebSocketConnection;
```

Faz o upgrade da conexão para WebSocket e devolve a conexão (`IHorseWebSocketConnection`). O comportamento de falha é rápido e silencioso:

- Se a requisição **não** for um upgrade WebSocket (`Req.IsWebSocket = False`), responde **400** e levanta `EHorseCallbackInterrupted`.
- Se **nenhum upgrader** estiver registrado (o provider não suporta WebSocket), responde **501** e levanta `EHorseCallbackInterrupted`.

O guia de uso está em [WebSocket](../guide/websocket.md) e a referência dos tipos em [WebSocket (API)](websocket.md).

## Interrupção — `Abort` / `Aborted`

```pascal
function Abort: THorseResponse; virtual;
property Aborted: Boolean;
```

`Abort` interrompe o processamento da cadeia **sem erro**: os próximos middlewares e o handler não executam, e nenhuma exceção é levantada. `Aborted` indica se a resposta já foi abortada. É a forma limpa de encerrar um request dentro de um middleware que já enviou a resposta — diferente de `EHorseCallbackInterrupted`, que é a exceção de controle para o mesmo fim (veja [Erros e status HTTP](errors.md)).

```pascal
if not Autorizado then
begin
  Res.Status(THTTPStatus.Unauthorized).Send('unauthorized');
  Res.Abort;
  Exit;
end;
Next;
```

## Streaming em andamento — `IsStreaming`

```pascal
property IsStreaming: Boolean;
```

`True` enquanto a resposta está em streaming (após `SendStream`). Middlewares de compressão e log consultam essa propriedade para se bypassarem.

## Demais propriedades

| Propriedade | Efeito |
|---|---|
| `CustomHeaders` | Cabeçalhos personalizados da resposta |
| `RepeatHeaders` | Cabeçalhos que podem se repetir |
| `Cookies` | Lista de cookies da resposta |
| `BodyText` | Corpo de texto acumulado |
| `ContentStream` | Stream de conteúdo da resposta |
| `CSContentType` | `Content-Type` interno |
| `BodyBytes` | Corpo como bytes |

São propriedades de inspeção e infraestrutura — no uso normal, o handler trabalha com os métodos fluentes acima.

## Próximos passos

- [THorseRequest](request.md) — o que o handler pode ler do request.
- [Requisição e resposta](../guide/request-response.md) — o guia narrativo com exemplos.
- [Erros e status HTTP](errors.md) — como levantar `EHorseException` e o que o framework devolve.
- [Arquivos estáticos](../static-files.md) — `SendFile`, `Download` e `Render` em contexto.

--8<-- "includes/abbreviations.md"
