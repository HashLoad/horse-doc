# Roteador, grupos e rotas

Esta página é a **referência normativa** do sistema de roteamento do Horse: grupos, rotas fluentes, a interface do roteador e os dois roteadores. O guia narrativo — como registrar rotas, usar grupos e escolher o roteador — está em [Roteamento](../routing.md).

> **Versão:** Horse 3.3.16. Units: `Horse.Core.Group` (+ `.Contract`), `Horse.Core.Route` (+ `.Contract`), `Horse.Core.Router.Contract`, `Horse.Core.RouterTree`, `Horse.Core.Router.Radix`, `Horse.Commons`.

## Visão geral

O roteamento tem três peças:

| Peça | Papel |
|---|---|
| `IHorseRouter` | Interface comum dos roteadores: registra rotas e middlewares, executa o request |
| `THorseRouterTree` | Roteador padrão (linear, O(N)) |
| `THorseRadixRouter` | Roteador radix (árvore, O(K)), ativado por `THorse.UseRadixRouter` |

`THorse` (e `THorseInstance`) registram rotas no roteador ativo através dos verbos, de `Group` e de `Route`. O roteador resolve o caminho, extrai os parâmetros e executa a cadeia de callbacks da rota.

## `IHorseRouter`

```pascal
IHorseRouter = interface
  function GetPrefix: string;
  procedure Prefix(const APrefix: string);
  procedure RegisterRoute(const AHTTPType: TMethodType; const APath: string; const ACallback: THorseCallback);
  procedure RegisterRouteMiddleware(const AHTTPType: TMethodType; const APath: string; const ACallback: THorseCallback);
  procedure RegisterMiddleware(const APath: string; const AMiddleware: THorseCallback); overload;
  procedure RegisterMiddleware(const AMiddleware: THorseCallback); overload;
  function Execute(const ARequest: THorseRequest; const AResponse: THorseResponse): Boolean;
end;
```

| Membro | Efeito |
|---|---|
| `GetPrefix` / `Prefix(APrefix)` | Lê/define o prefixo corrente (usado pelos grupos) |
| `RegisterRoute(AHTTPType, APath, ACallback)` | Registra uma rota para um verbo e um caminho |
| `RegisterRouteMiddleware(AHTTPType, APath, ACallback)` | Registra um middleware válido só para aquela rota e verbo |
| `RegisterMiddleware(APath, AMiddleware)` | Registra um middleware global para o prefixo `APath` |
| `RegisterMiddleware(AMiddleware)` | Registra um middleware global para qualquer caminho |
| `Execute(ARequest, AResponse): Boolean` | Executa o roteamento do request; devolve `True` quando uma rota casou |

O uso direto de `IHorseRouter` é raro: a API pública de registro são os verbos de `THorse`, `Group` e `Route`. `THorse.Routes` expõe o roteador ativo.

## Grupos — `THorseCoreGroup<T>` / `IHorseCoreGroup<T>`

Um grupo é aberto por `THorse.Group` e configurado por encadeamento. O tipo é `IHorseCoreGroup<THorseCore>` na fachada (e `IHorseCoreGroup<THorseInstance>` nas instâncias).

```pascal
function Prefix(const APrefix: string): IHorseCoreGroup<T>;
function Route(const APath: string): IHorseCoreRoute<...>;
function AddCallback(const ACallback: THorseCallback): IHorseCoreGroup<T>;
function AddCallbacks(const ACallbacks: ...): IHorseCoreGroup<T>;
function Use(const ACallback: THorseCallback): IHorseCoreGroup<T>; overload;
function Use(const AMiddleware, ACallback: THorseCallback): IHorseCoreGroup<T>; overload;
function Use(const ACallbacks: array of THorseCallback): IHorseCoreGroup<T>; overload;
function Use(const ACallbacks: array of THorseCallback; const ACallback: THorseCallback): IHorseCoreGroup<T>; overload;
function Get / Post / Put / Patch / Delete / Head / Query / All
  (const APath: string; const ACallback: ...): IHorseCoreGroup<T>; overload;
function &End: T;
```

- **`Prefix('/api/v1')`** define o prefixo do grupo. Todas as rotas registradas na cadeia recebem o prefixo.
- **`Use(...)`** registra middlewares do grupo: valem para todas as rotas do grupo, e só para elas. As quatro formas são as mesmas de `THorse.Use`, restritas ao grupo.
- **Os verbos** têm os mesmos overloads dos verbos de `THorse`: callback completo, `THorseCallbackRequestResponse`, `THorseCallbackRequest` e (só no Delphi) `THorseCallbackResponse`. `Patch` e `Delete` exigem Delphi com `CompilerVersion > 27.0` (ou FPC).
- **`Route(APath)`** abre uma rota fluente dentro do grupo. No Delphi, devolve `IHorseCoreRoute<IHorseCoreGroup<T>>` (o `&End` volta ao grupo); no FPC, devolve `IHorseCoreRoute<T>`.
- **`&End: T`** fecha o grupo e devolve o objeto de origem (`THorse` ou a `THorseInstance`), para continuar o encadeamento fora do grupo. Rotas registradas depois de `&End` não pertencem ao grupo.

```pascal
THorse.Group.Prefix('/api/v1')
  .Use(HorseJWT('sua_chave_secreta_aqui'))
  .Get('/clientes', GetClientesHandler)
  .Get('/vendas', GetVendasHandler)
  .&End;

// fora do grupo: sem o JWT
THorse.Get('/health', GetHealthHandler);
```

Em `AddCallbacks`, o Delphi recebe `TArray<THorseCallback>` e o FPC recebe `TList<THorseCallback>`.

## Rotas fluentes — `THorseCoreRoute<T>` / `IHorseCoreRoute<T>`

Uma rota fluente é aberta por `THorse.Route(APath)` (ou por `Group.Route(APath)`). O caminho é fixado na abertura; os verbos são chamados sem caminho e sem `Next` explícito no registro.

```pascal
function AddCallback(const ACallback: THorseCallback): IHorseCoreRoute<T>;
function AddCallbacks(const ACallbacks: ...): IHorseCoreRoute<T>;
function All(const ACallback: THorseCallback): IHorseCoreRoute<T>; overload;
function All(const AMiddleware, ACallback: THorseCallback): IHorseCoreRoute<T>; overload;
function All(const ACallbacks: array of THorseCallback): IHorseCoreRoute<T>; overload;
function All(const ACallbacks: array of THorseCallback; const ACallback: THorseCallback): IHorseCoreRoute<T>; overload;
function Get / Put / Head / Post / Patch / Delete
  (const ACallback: ...): IHorseCoreRoute<T>; overload;
function Get / Put / Head / Post / Patch / Delete
  (const AMiddlewares: array of THorseCallback; const ACallback: ...): IHorseCoreRoute<T>; overload;
function &End: T;
```

- Os verbos da rota fluente têm overloads com callback completo, `THorseCallbackRequestResponse`, `THorseCallbackRequest` e (só no Delphi) `THorseCallbackResponse` — e variantes com `array of THorseCallback` de middlewares locais.
- **`All`** aceita ainda as formas `(AMiddleware, ACallback)` e `(ACallbacks)` / `(ACallbacks, ACallback)`, que os demais verbos não têm.
- **`&End: T`** fecha a rota fluente e devolve o objeto de origem.

```pascal
THorse.Route('/reports')
  .Get([AuthMiddleware, LoggerMiddleware], GetReportsHandler)
  .Post([AuthMiddleware], PostReportHandler);
```

> **Atenção:** `THorse.Route('/reports').Get(...)` não é o mesmo que `THorse.Get('/reports', ...)`. Na forma fluente, o caminho pertence à rota; cada verbo adiciona um handler àquele caminho. Misturar as duas formas no mesmo caminho registra rotas duplicadas — veja [Rota duplicada](#rota-duplicada-erro).

## Os dois roteadores

### `THorseRouterTree` (padrão)

O roteador padrão é linear: para resolver um request, ele percorre as rotas registradas até encontrar um casamento (O(N) no número de rotas). Para a maioria das APIs, com dezenas ou poucas centenas de rotas, o custo é desprezível e o comportamento é o mais previsível.

### `THorseRadixRouter` (opcional)

O roteador radix organiza as rotas em uma árvore de prefixos (O(K) no tamanho do caminho). É a escolha para APIs com muitas rotas ou com latência de roteamento sensível.

```pascal
THorse.UseRadixRouter; // antes de registrar qualquer rota
THorse.Get('/users/:id', ...);
```

Regras:

- **`UseRadixRouter` deve ser chamado antes de registrar rotas.** Rotas registradas com o roteador linear não migram para o radix.
- **O suporte a parâmetros é o mesmo nos dois roteadores**: parâmetros (`:id`), opcionais (`:id?`) e regex (`:id(\d+)`).
- **A precedência é a mesma nos dois roteadores** (veja abaixo).

## Regras de matching e precedência

### Sensibilidade a maiúsculas

Por padrão, o matching é **case-insensitive** (desde a versão 3.3.0): `/Users` casa com a rota `/users`. Para diferenciar, defina `THorse.CaseSensitive := True` **antes** de registrar as rotas. Veja [THorse](thorse.md).

### Trailing slash

Não há normalização de trailing slash: `/users` e `/users/` são caminhos diferentes. Registre a forma que a API expõe — ou registre as duas, se ambas devem responder.

### Parâmetros

| Forma | Exemplo | Casa com |
|---|---|---|
| Parâmetro | `/users/:id` | `/users/42` (qualquer segmento sem `/`) |
| Parâmetro opcional | `/users/:id?` | `/users` e `/users/42` |
| Parâmetro com regex | `/users/:id(\d+)` | `/users/42`, mas não `/users/abc` |

### Precedência

Quando mais de um padrão casa com o mesmo caminho, a ordem de preferência é:

1. **Rota estática exata** (`/users/new` vence `/users/:id` para o caminho `/users/new`)
2. **Rota com regex** (`/users/:id(\d+)` vence `/users/:id`)
3. **Rota paramétrica / opcional** (`/users/:id`, `/users/:id?`)

### Rota duplicada — erro

Registrar a mesma rota (mesmo verbo, mesmo caminho) duas vezes é erro: o framework levanta uma exceção com a mensagem `Duplicate route detected: [GET] /users/:id`. É um erro de **registro**, não de request — aparece ao subir a aplicação, não ao receber tráfego.

## `TMethodType`

```pascal
TMethodType = (mtAny, mtGet, mtPut, mtPost, mtHead, mtDelete, mtPatch, mtQuery);
```

O enum inclui **`mtQuery`** — o verbo customizado `QUERY`, registrado por `THorse.Query(...)`. A documentação do core lista o enum sem `mtQuery`; o código (`Horse.Commons.pas`) o inclui, e o verbo é testado nos testes de integridade do core.

Helpers (`Horse.Commons.pas`):

```pascal
TMethodTypeHelper = record helper for TMethodType
  class function FromString(const AMethod: string): TMethodType; static;
  function ToString: string;
end;
```

`FromString('QUERY')` devolve `mtQuery`; verbos desconhecidos devolvem `mtAny`. `ToString` devolve `'Get'`, `'Post'`, `'Query'` etc.

## `THTTPStatus` e `THTTPStatusHelper`

```pascal
{$SCOPEDENUMS ON}
THTTPStatus = (
  Continue = 100, SwitchingProtocols = 101, Processing = 102,
  OK = 200, Created = 201, Accepted = 202, NonAuthoritativeInformation = 203,
  NoContent = 204, ResetContent = 205, PartialContent = 206,
  MultiStatus = 207, AlreadyReported = 208, IMUsed = 226,
  MultipleChoices = 300, MovedPermanently = 301, Found = 302, SeeOther = 303,
  NotModified = 304, UseProxy = 305, TemporaryRedirect = 307, PermanentRedirect = 308,
  BadRequest = 400, Unauthorized = 401, PaymentRequired = 402, Forbidden = 403,
  NotFound = 404, MethodNotAllowed = 405, NotAcceptable = 406,
  ProxyAuthenticationRequired = 407, RequestTimeout = 408, Conflict = 409,
  Gone = 410, LengthRequired = 411, PreconditionFailed = 412, PayloadTooLarge = 413,
  RequestURITooLong = 414, UnsupportedMediaType = 415,
  RequestedRangeNotSatisfiable = 416, ExpectationFailed = 417,
  Imateapot = 418, MisdirectedRequest = 421, UnprocessableEntity = 422,
  Locked = 423, FailedDependency = 424, UpgradeRequired = 426,
  PreconditionRequired = 428, TooManyRequests = 429,
  RequestHeaderFieldsTooLarge = 431, ConnectionClosedWithoutResponse = 444,
  UnavailableForLegalReasons = 451, ClientClosedRequest = 499,
  InternalServerError = 500, NotImplemented = 501, BadGateway = 502,
  ServiceUnavailable = 503, GatewayTimeout = 504, HTTPVersionNotSupported = 505,
  VariantAlsoNegotiates = 506, InsufficientStorage = 507, LoopDetected = 508,
  NotExtended = 510, NetworkAuthenticationRequired = 511,
  NetworkConnectTimeoutError = 599);
{$SCOPEDENUMS OFF}
```

O enum é *scoped*: os valores são usados sempre qualificados (`THTTPStatus.NotFound`, `THTTPStatus.Imateapot`). O comportamento de cada status na resposta de erro está em [Erros e status HTTP](errors.md).

```pascal
THTTPStatusHelper = record helper for THTTPStatus
  function ToInteger: Integer;
end;
```

`THTTPStatus.NotFound.ToInteger` devolve `404`. (Não há `ToString` em `THTTPStatusHelper` — a conversão para string é feita pelo nome do enum quando necessária.)

## `TMimeTypes`

```pascal
TMimeTypes = (
  MultiPartFormData, ApplicationXWWWFormURLEncoded, ApplicationJSON,
  ApplicationOctetStream, ApplicationXML, ApplicationJavaScript,
  ApplicationPDF, ApplicationTypeScript, ApplicationZIP,
  TextPlain, TextCSS, TextCSV, TextHTML,
  ImageJPEG, ImagePNG, ImageGIF, Download);
```

```pascal
TMimeTypesHelper = record helper for TMimeTypes
  function ToString: string;
end;
```

`ToString` devolve o media type correspondente: `TMimeTypes.ApplicationJSON.ToString` é `'application/json'`; `TMimeTypes.TextHTML.ToString` é `'text/html'`; `TMimeTypes.MultiPartFormData.ToString` é `'multipart/form-data'`; `TMimeTypes.Download.ToString` é `'application/x-download'`. A lista completa de valores está no código-fonte (`Horse.Commons.pas`).

## Próximos passos

- [Roteamento](../routing.md) — o guia narrativo com exemplos de grupos, parâmetros e precedência.
- [THorse](thorse.md) — verbos, `Use`, `Group`, `Route` e `UseRadixRouter` na fachada.
- [THorseRequest](request.md) — como ler `Params`, `Query` e `MatchedRoute` no handler.
- [Erros e status HTTP](errors.md) — `THTTPStatus` no tratamento de erros.

--8<-- "includes/abbreviations.md"
