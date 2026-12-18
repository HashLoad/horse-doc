# THorseRequest

`THorseRequest` é o objeto que representa a requisição HTTP dentro de um handler ou middleware. Ele é criado pelo framework para cada request, vive só durante ele e é destruído no fim. É por ele que o handler lê o corpo, os parâmetros, os cabeçalhos, os cookies e os serviços registrados para aquele request.

> **Versão:** Horse 3.3.16. Unit: `Horse.Request`.

## Visão geral

| Membro | Efeito |
|---|---|
| `Body: string` | Corpo cru da requisição (UTF-8, cacheado) |
| `Body<T: class>: T` | Corpo parseado como objeto (ex.: `TJSONObject` com Jhonson) |
| `Body(ABody: TObject; AOwnsBody = True)` | Define o corpo (para middlewares) |
| `Session<T: class>: T` | Sessão tipada do request |
| `Session(ASession: TObject; AOwnsSession = False)` | Define a sessão (para middlewares) |
| `Headers: THorseCoreParam` | Cabeçalhos (case-insensitive) |
| `Query: THorseCoreParam` | Parâmetros da query string |
| `Params: THorseCoreParam` | Parâmetros de rota (`:id`) |
| `Cookie: THorseCoreParam` | Cookies da requisição |
| `ContentFields: THorseCoreParam` | Campos de formulário (urlencoded e multipart) |
| `Sessions: THorseSessions` | Mapa de sessões do request |
| `MethodType: TMethodType` | Verbo como enum |
| `Method: string` | Verbo cru (`'OPTIONS'`, `'TRACE'`...) |
| `ContentType: string` | `Content-Type` da requisição |
| `Host: string` | Host da requisição |
| `PathInfo: string` | Caminho decodificado |
| `RawPathInfo: string` | Caminho sem decode (com `%`-encoding) |
| `RawWebRequest: TWebRequest / TRequest` | Request cru do provider |
| `RemoteAddr: string` | Endereço remoto (IP do cliente ou do proxy) |
| `IsWebSocket: Boolean` | `True` se a requisição é um upgrade WebSocket |
| `WebSocketKey: string` | Chave `Sec-WebSocket-Key` do handshake |
| `SetWebSocketUpgrade(AValue: Boolean)` | Marca a requisição como upgrade (RFC 8441) |
| `MatchedRoute: string` | Rota resolvida pelo roteador |
| `State: TObjectDictionary<string, TObject>` | Estado thread-safe entre hooks |
| `Services: THorseRequestContext` | Contêiner de DI do request |
| `Arena: THorseArenaAllocator` | Arena de 64 KB para zero-allocation |
| `GetPathSegments: TArray<THorseBufferSlice>` | Segmentos do caminho (infra interna) |
| `DecodePathParam(AValue: string): string` | Decodifica um parâmetro de rota |

O guia narrativo com exemplos de uso está em [Requisição e resposta](../guide/request-response.md).

## Corpo — `Body`

```pascal
function Body: string; overload; virtual;
function Body<T: class>: T; overload;
function Body(const ABody: TObject; AOwnsBody: Boolean = True): THorseRequest; overload; virtual;
```

- **`Body: string`** devolve o corpo cru, decodificado como UTF-8. A leitura é **cacheada e idempotente**: chamar `Body` várias vezes não relê o stream e sempre devolve o mesmo valor.
- **`Body<T>`** devolve o corpo parseado como objeto. O parse é feito pelo middleware responsável pelo formato — para JSON, é o [Jhonson](../middlewares/jhonson.md). **Sem o Jhonson, `Req.Body` é só string**: `Req.Body<TJSONObject>` não funciona sem ele.
  ```pascal
  Json := Req.Body<TJSONObject>;
  Res.Send('Got: ' + Json.GetValue('name').Value);
  ```
- **`Body(ABody, AOwnsBody)`** é o setter, para middlewares que transformam o corpo antes do handler (por exemplo, descriptografar o payload no hook `preParsing`). Com `AOwnsBody = True` (padrão), o request assume a posse do objeto e o libera no fim.

**Posse do corpo por provider.** Na maioria dos providers, o corpo pertence ao request e pode ser lido com segurança no handler. Em providers de alta performance (CrossSocket, mORMot), o buffer do corpo pode pertencer ao provider — leia o corpo dentro do handler e não guarde referência a ele depois do fim do request.

## Sessão — `Session<T>` e `Sessions`

```pascal
function Session<T: class>: T; overload;
function Session(const ASession: TObject; AOwnsSession: Boolean = False): THorseRequest; overload; virtual;
function Sessions: THorseSessions; virtual;
```

- **`Session<T>`** devolve a sessão tipada registrada para o request, ou `nil` se não houver. É o mecanismo que middlewares usam para passar dados ao handler — o caso mais comum é o [horse-jwt](../middlewares/horse-jwt.md), que registra as claims:
  ```pascal
  LClaims := Req.Session<TJWTClaims>;
  ```
- **`Session(ASession, AOwnsSession)`** registra a sessão. Note o padrão diferente do `Body`: aqui `AOwnsSession` é `False` por padrão — o request **não** assume a posse, a menos que você peça.
- **`Sessions`** devolve o mapa de sessões (`THorseSessions`) do request, para quando há mais de uma sessão registrada.

Se dois middlewares usam `Session` com tipos diferentes, o último registro pode esconder o anterior — nesse caso, prefira `Req.Services` (veja abaixo).

## Parâmetros, cabeçalhos e cookies

Todos devolvem `THorseCoreParam` — um mapa string→string com acesso por `Items[]` (o operador padrão), `TryGetValue`, `ContainsKey` e `Field`. A referência de `THorseCoreParam` está em [Parâmetros, cookies e sessões](params.md).

```pascal
function Headers: THorseCoreParam; virtual;
function Query: THorseCoreParam; virtual;
function Params: THorseCoreParam; virtual;
function Cookie: THorseCoreParam; virtual;
function ContentFields: THorseCoreParam; virtual;
```

| Membro | Conteúdo | Exemplo |
|---|---|---|
| `Headers` | Cabeçalhos HTTP, **case-insensitive** | `Req.Headers['X-Api-Key']` |
| `Query` | Parâmetros da query string (`?name=...`) | `Req.Query['name']` |
| `Params` | Parâmetros de rota (`:id`) | `Req.Params['id']` |
| `Cookie` | Cookies enviados pelo cliente | `Req.Cookie['sid']` |
| `ContentFields` | Campos de formulário urlencoded e multipart | `Req.ContentFields.Field('file').AsStream` |

```pascal
THorse.Get('/users/:id',
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    Res.Send('User: ' + Req.Params['id']);
  end);

THorse.Get('/search',
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    Res.Send('Looking for ' + Req.Query['name'] + ' in ' + Req.Query['category']);
  end);
```

- **Parâmetro ausente devolve `''`.** `Req.Params['id']` de uma rota sem `:id` não levanta exceção — devolve string vazia. Use `TryGetValue` ou `ContainsKey` quando a ausência precisa ser distinguida de valor vazio.
- **Upload multipart.** O campo de arquivo é acessado por `Field('file').AsStream`. **Não dê `Free` no stream**: ele pertence ao `THorseRequest`, que o gerencia.
  ```pascal
  Stream := Req.ContentFields.Field('file').AsStream;
  Stream.SaveToFile('uploaded.bin');
  ```

## Método, tipo de conteúdo, host e caminho

```pascal
function MethodType: TMethodType; virtual;
function Method: string; virtual;
function ContentType: string; virtual;
function Host: string; virtual;
function PathInfo: string; virtual;
function RawPathInfo: string; virtual;
```

- **`MethodType`** devolve o verbo como enum (`TMethodType = (mtAny, mtGet, mtPut, mtPost, mtHead, mtDelete, mtPatch, mtQuery)`). Verbos não mapeados caem em `mtAny`.
- **`Method`** devolve o verbo cru como string (`'OPTIONS'`, `'TRACE'`...), mesmo quando não há enum correspondente. Use `Method` quando precisar do verbo literal, e `MethodType` quando precisar comparar com o enum.
- **`ContentType`** devolve o `Content-Type` da requisição.
- **`Host`** devolve o host da requisição.
- **`PathInfo`** devolve o caminho já decodificado (`/usuários` a partir de `/usu%C3%A1rios`).
- **`RawPathInfo`** devolve o caminho **sem decode**, com o `%`-encoding intacto. Use-o quando precisar do caminho exatamente como chegou (logs, assinaturas, roteamento manual).

## Request cru e endereço remoto

```pascal
function RawWebRequest: TWebRequest / TRequest; virtual;
function RemoteAddr: string; virtual;
```

- **`RawWebRequest`** devolve o objeto de request do provider subjacente (`TWebRequest` no Delphi, `TRequest` no FPC). Evite usá-lo: ele acopla o código ao provider e quebra a neutralidade que os middlewares devem manter. Quase tudo que se precisa está em `Req` — use `RawWebRequest` só quando não houver alternativa.
- **`RemoteAddr`** devolve o endereço remoto da conexão. **Atrás de um proxy reverso, é o IP do proxy**, não o do cliente — leia o cabeçalho `X-Forwarded-For` nesse caso. Veja [HTTPS e TLS](../guide/ssl-tls.md).

## WebSocket

```pascal
function IsWebSocket: Boolean; virtual;
function WebSocketKey: string; virtual;
procedure SetWebSocketUpgrade(const AValue: Boolean); virtual;
```

- **`IsWebSocket`** indica se a requisição é um upgrade para WebSocket (cabeçalhos `Upgrade: websocket` + `Connection: Upgrade` presentes).
- **`WebSocketKey`** devolve a chave `Sec-WebSocket-Key` do handshake, usada para calcular o `Sec-WebSocket-Accept` da resposta.
- **`SetWebSocketUpgrade`** marca a requisição como upgrade no caso do **extended CONNECT do HTTP/2 (RFC 8441)**, onde não há os cabeçalhos clássicos de upgrade. É um mecanismo de baixo nível; no uso normal, `Res.UpgradeToWebSocket` já verifica `IsWebSocket` por você.

O guia de uso está em [WebSocket](../guide/websocket.md) e a referência dos tipos em [WebSocket (API)](websocket.md).

## Rota resolvida — `MatchedRoute`

```pascal
property MatchedRoute: string;
```

A rota que o roteador resolveu para este request (por exemplo, `/users/:id` — o padrão, não o caminho concreto `/users/42`). É preenchida **depois do roteamento**, por isso só está disponível no hook `preValidation` em diante, e no handler. É útil para logs e métricas com cardinalidade controlada: registrar `MatchedRoute` em vez de `PathInfo` evita uma série por ID de usuário.

## Estado entre hooks — `State`

```pascal
property State: TObjectDictionary<string, TObject>;
```

Dicionário thread-safe para passar estado entre os hooks do ciclo de vida (`onRequest`, `preParsing`, `preValidation`, `onSend`, `onResponse`) e o handler, dentro do mesmo request. O dicionário é o dono dos valores (`doOwnsValues`): objetos adicionados são liberados no fim do request.

```pascal
// no hook onRequest
Req.State.Add('request_start', TObject(...)); // valor com posse do dicionário

// no hook onResponse ou no handler
LStart := Req.State['request_start'];
```

## Injeção de dependência — `Services`

```pascal
property Services: THorseRequestContext;
```

O contêiner de DI do request, com ciclo de vida atrelado a ele: o que é registrado aqui é descartado automaticamente no fim do request. A referência completa está em [Injeção de dependência](../guide/dependency-injection.md).

```pascal
Req.Services.Add(TMyService, TMyService.Create);
LService := TMyService(Req.Services.Resolve(TMyService));
```

## Arena — `Arena`

```pascal
property Arena: THorseArenaAllocator;
```

Uma arena de 64 KB para alocações de vida curta dentro do request (infraestrutura de zero-allocation do roteador e dos providers). É um detalhe interno: o uso normal — handlers e middlewares — não precisa tocar nela. Veja [Internos e avançados](internals.md).

## Membros de infraestrutura

Estes membros existem para o roteador e os providers; não fazem parte do uso típico de handlers e middlewares.

| Membro | Efeito |
|---|---|
| `GetPathSegments: TArray<THorseBufferSlice>` | Segmentos do caminho, como fatias do buffer (zero-allocation) |
| `DecodePathParam(const AValue: string): string` | Decodifica um parâmetro de rota (`%`-decoding) |
| `Populate(AMethod, AMethodType, APath, AContentType, ARemoteAddr)` | Preenche o request a partir dos dados do provider |
| `PopulateCookiesFromHeader(ACookieHeader)` | Parseia o cabeçalho `Cookie` para `Cookie` |
| `SetBodyString(AValue)` / `SetCSRawWebRequest(...)` | Setters internos usados pelos providers |
| `Clear` | Limpa o request para reutilização |

## Próximos passos

- [THorseResponse](response.md) — o que o handler devolve.
- [Requisição e resposta](../guide/request-response.md) — o guia narrativo com exemplos.
- [Parâmetros, cookies e sessões](params.md) — a referência de `THorseCoreParam` e `THorseCookie`.
- [Erros e status HTTP](errors.md) — como levantar `EHorseException` no handler.

--8<-- "includes/abbreviations.md"
