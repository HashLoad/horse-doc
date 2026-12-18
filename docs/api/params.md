# Parâmetros, cookies e sessões

Referência normativa dos tipos usados para ler parâmetros da requisição, trabalhar com cookies tipados e guardar estado por requisição. Versão do Horse: **3.3.16**.

Os tipos desta página vivem em três units:

| Tipo | Unit |
|---|---|
| `THorseCoreParam`, `THorseCoreParamField` | `Horse.Core.Param.pas`, `Horse.Core.Param.Field.pas` |
| `THorseCoreParamFieldLhsBrackets` | `Horse.Core.Param.Field.Brackets.pas` |
| `THorseCookie`, `TSameSite` | `Horse.Core.Cookie.pas` |
| `THorseSessions`, `TSession` | `Horse.Session.pas` |

As quatro coleções de parâmetros de `THorseRequest` — `Req.Params`, `Req.Query`, `Req.Headers` e `Req.Cookie` — são todas `THorseCoreParam`. `Req.ContentFields` também é `THorseCoreParam` (form-urlencoded e multipart). O comportamento de leitura é o mesmo nas quatro; o que muda é a origem dos dados. Veja também [THorseRequest](request.md) e o guia [Requisição e resposta](../guide/request-response.md).

---

## THorseCoreParam

Coleção de pares chave/valor de uma requisição. A instância pertence ao request; não a libere nem a guarde para depois do fim do request.

```pascal
property Items[const AKey: string]: string read GetItem; default;
function TryGetValue(const AKey: string; var AValue: string): Boolean;
function Field(const AKey: string): THorseCoreParamField;
function ContainsKey(const AKey: string): Boolean;
function ContainsValue(const AValue: string): Boolean;
function ToArray: TArray<TPair<string, string>>;
property Count: Integer read GetCount;
property Content: TStrings read GetContent;
property Dictionary: THorseList read GetDictionary;
function Required(const AValue: Boolean): THorseCoreParam;
function AddStream(const AKey: string; const AContent: TStream): THorseCoreParam; overload;
function AddStream(const AKey: string; const AContent: TStream; const AOwnsStream: Boolean): THorseCoreParam; overload;
constructor Create(const AParams: THorseList; const ADecodeValues: Boolean = True);
```

### Items[]

```pascal
property Items[const AKey: string]: string read GetItem; default;
```

Retorna o valor da chave, ou `''` quando a chave não existe. É a propriedade `default`: `Req.Query['name']` equivale a `Req.Query.Items['name']`. Nunca levanta exceção por chave ausente.

```pascal
THorse.Get('/users', procedure(Req: THorseRequest; Res: THorseResponse)
begin
  Res.Send('Looking for ' + Req.Query['name'] + ' in ' + Req.Query['category']);
end);
```

### TryGetValue

```pascal
function TryGetValue(const AKey: string; var AValue: string): Boolean;
```

Retorna `True` e preenche `AValue` quando a chave existe; retorna `False` quando não existe, sem levantar exceção. Prefira este método a `Items[]` quando precisar distinguir "ausente" de "presente com valor vazio".

```pascal
var
  LName: string;
begin
  if Req.Query.TryGetValue('name', LName) then
    Res.Send('Hello, ' + LName)
  else
    Res.Status(THTTPStatus.BadRequest).Send('{"error":"missing name"}');
end;
```

### Field

```pascal
function Field(const AKey: string): THorseCoreParamField;
```

Retorna um `THorseCoreParamField` para acesso tipado ao valor (conversões, obrigatoriedade, upload). A busca pela chave é **case-insensitive**. O campo retornado pertence ao `THorseCoreParam`; não o libere. Veja a seção `THorseCoreParamField` abaixo.

### ContainsKey / ContainsValue

```pascal
function ContainsKey(const AKey: string): Boolean;
function ContainsValue(const AValue: string): Boolean;
```

`ContainsKey` informa se a chave existe; `ContainsValue` informa se algum valor é igual a `AValue`.

### ToArray / Count / Content / Dictionary

```pascal
function ToArray: TArray<TPair<string, string>>;
property Count: Integer read GetCount;
property Content: TStrings read GetContent;
property Dictionary: THorseList read GetDictionary;
```

- `ToArray` retorna todos os pares como `TArray<TPair<string, string>>`.
- `Count` é o número de pares.
- `Content` é o conteúdo bruto (`TStrings`) quando a coleção foi populada a partir de um corpo.
- `Dictionary` é o dicionário interno (`TDictionary<string, string>` no Delphi; `TStringList` no FPC). Não o libere nem o substitua.

### Required

```pascal
function Required(const AValue: Boolean): THorseCoreParam;
```

Marca a coleção como obrigatória (`True`) ou não (`False`, default). O efeito prático é sobre `Field(...).AsString` e demais conversores: com a coleção marcada como obrigatória, acessar um campo ausente levanta `EHorseException` com status `400 Bad Request`. O método retorna o próprio `THorseCoreParam` (fluente). Para obrigatoriedade por campo, use `Field('id').Required` — veja abaixo.

### AddStream

```pascal
function AddStream(const AKey: string; const AContent: TStream): THorseCoreParam; overload;
function AddStream(const AKey: string; const AContent: TStream; const AOwnsStream: Boolean): THorseCoreParam; overload;
```

Registra um stream sob uma chave, para ser lido depois via `Field(AKey).AsStream`. É o mecanismo usado pelos providers para expor arquivos de upload multipart.

- `AOwnsStream = False` (default, overload de 2 parâmetros): o stream continua pertencendo a quem o criou; o `THorseCoreParam` nunca o libera.
- `AOwnsStream = True`: a posse é transferida para o `THorseCoreParam`, que libera o stream em `Clear`/`Destroy`.

Retorna o próprio `THorseCoreParam` (fluente). Este método existe para middlewares e providers; handlers normalmente só leem via `Field(...).AsStream`.

---

## THorseCoreParamField

Acesso tipado a um único campo. Obtido por `THorseCoreParam.Field(AKey)`.

```pascal
function AsString: string;
function AsInteger: Integer;
function AsInt64: Int64;
function AsFloat: Double;
function AsExtended: Extended;
function AsCurrency: Currency;
function AsBoolean: Boolean;
function AsDate: TDateTime;
function AsTime: TTime;
function AsDateTime: TDateTime;
function AsISO8601DateTime: TDateTime;
function AsStream: TStream;
function AsList: TList<string>; overload;
function AsList<T>: TList<T>; overload;             // Delphi apenas
procedure SaveToFile(const AFileName: String);
property LhsBrackets: THorseCoreParamFieldLhsBrackets read FLhsBrackets;

// Configuração fluente (retornam o próprio campo):
function Required: THorseCoreParamField; overload;
function Required(const AValue: Boolean): THorseCoreParamField; overload;
function RequiredMessage(const AValue: string): THorseCoreParamField;
function InvalidFormatMessage(const AValue: string): THorseCoreParamField;
function DateFormat(const AValue: string): THorseCoreParamField;
function TimeFormat(const AValue: string): THorseCoreParamField;
function TrueValue(const AValue: string): THorseCoreParamField;
function ReturnUTC(const AValue: Boolean): THorseCoreParamField;
```

### Regra de campo ausente

Quando o campo **não existe** na coleção:

- sem `Required`: os conversores retornam o valor zero do tipo — `AsString` retorna `''`, `AsInteger`/`AsInt64` retornam `0`, `AsFloat` retorna `0`, `AsBoolean` retorna `False`, `AsStream` retorna `nil`.
- com `Required` (ou com a coleção marcada por `THorseCoreParam.Required(True)`): os conversores levantam `EHorseException` com status `400 Bad Request` e a mensagem configurada em `RequiredMessage` (default: `The <campo> param is required.`).

```pascal
THorse.Get('/users/:id', procedure(Req: THorseRequest; Res: THorseResponse)
var
  LId: Integer;
begin
  LId := Req.Params.Field('id').Required.AsInteger;
  Res.Send('User: ' + LId.ToString);
end);
```

### Conversores

| Método | Conversão | Falha de formato |
|---|---|---|
| `AsString` | valor cru | — |
| `AsInteger` / `AsInt64` | `StrToInt` / `StrToInt64` do valor aparado | `EHorseException` 400 |
| `AsFloat` / `AsExtended` | `StrToFloat` do valor aparado | `EHorseException` 400 |
| `AsCurrency` | `StrToCurr` do valor aparado | `EHorseException` 400 |
| `AsBoolean` | compara o valor aparado com `TrueValue` (case-insensitive) | nunca — retorna `False` quando diferente |
| `AsDate` | `StrToDate` com `DateFormat` | `EHorseException` 400 |
| `AsTime` | `StrToTime` com `TimeFormat` | `EHorseException` 400 |
| `AsDateTime` | `StrToDateTime` com `DateFormat` + `TimeFormat` | `EHorseException` 400 |
| `AsISO8601DateTime` | parse ISO 8601 (`yyyy-mm-ddThh:nn:ss`, com `Z` ou offset) | `EHorseException` 400 |
| `AsStream` | stream registrado via `AddStream`; reposiciona em `0` | `nil` quando não há stream; 400 quando ausente + `Required` |
| `AsList` | divide o valor por `,` em `TList<string>` | — |
| `AsList<T>` | divide por `,` e converte cada item para `T` (`Integer`, `Double`, `TDateTime`, `TDate`, `string`) — **Delphi apenas** | `EHorseException` 400 |

Notas:

- `AsBoolean` **não tem valor verdadeiro fixo**: por default, nenhum valor é considerado verdadeiro até que `TrueValue` seja configurado. `Field('active').TrueValue('yes').AsBoolean` retorna `True` para `yes`, `YES` ou `Yes` (comparação case-insensitive) e `False` para qualquer outro valor.
- `DateFormat`/`TimeFormat` definem o formato esperado por `AsDate`/`AsTime`/`AsDateTime` (ex.: `DateFormat('yyyy-mm-dd')`). O separador de data é ajustado automaticamente quando o formato contém `-`.
- `ReturnUTC(True)` faz `AsISO8601DateTime` converter o valor para UTC.
- `InvalidFormatMessage` customiza a mensagem do erro 400 de formato inválido; `RequiredMessage` customiza a do campo obrigatório.

### AsStream (upload multipart)

Para campos de arquivo de um `multipart/form-data`, `Field('file').AsStream` retorna o stream do upload, já reposicionado em `0`. **Não libere o stream**: ele pertence ao request e é liberado no fim do request.

```pascal
THorse.Post('/upload', procedure(Req: THorseRequest; Res: THorseResponse)
var
  LStream: TStream;
begin
  LStream := Req.ContentFields.Field('file').AsStream;
  if Assigned(LStream) then
  begin
    LStream.SaveToFile('uploaded.bin');
    Res.Send('uploaded');
  end
  else
    Res.Status(THTTPStatus.BadRequest).Send('{"error":"missing file"}');
end);
```

### SaveToFile

```pascal
procedure SaveToFile(const AFileName: String);
```

Grava o conteúdo do campo (stream, quando houver) no arquivo `AFileName`.

### LhsBrackets — variantes com brackets

```pascal
property LhsBrackets: THorseCoreParamFieldLhsBrackets read FLhsBrackets;
```

Quando a query usa a sintaxe de brackets (`?age[gte]=18&name[like]=%vin%`), os operadores ficam disponíveis em `Field('age').LhsBrackets`:

```pascal
THorseCoreParamFieldLhsBrackets = class
  property Eq: string read FEq;               // [eq]
  property Ne: string read FNe;               // [ne]
  property Lt: string read FLt;               // [lt]
  property Lte: string read FLte;             // [lte]
  property Gt: string read FGt;               // [gt]
  property Gte: string read FGte;             // [gte]
  property Range: string read FRange;         // [range]
  property Like: string read FLike;           // [like]
  property Contains: string read FContains;   // [contains]
  property StartsWith: string read FStartsWith; // [startsWith]
  property EndsWith: string read FEndsWith;   // [endsWith]
  property Types: TLhsBrackets read FTypes write FTypes;
  function GetValue(const AType: TLhsBracketsType): string;
end;

TLhsBracketsType = (Equal, NotEqual, LessThan, LessThanOrEqual, GreaterThan,
  GreaterThanOrEqual, Range, Like, Contains, StartsWith, EndsWith);
```

Os sufixos são exatos — note o camelCase em `[startsWith]` e `[endsWith]`. `Types` é o conjunto de operadores presentes para o campo; os membros do enum são qualificados (`TLhsBracketsType.GreaterThanOrEqual`).

**Os brackets são opt-in e desligados por default.** Eles só são populados quando a aplicação habilita a checagem antes de qualquer request:

```pascal
uses Horse.Core.Param.Config;

THorseCoreParamConfig.GetInstance.CheckLhsBrackets(True);
```

Com a checagem desligada (default), `LhsBrackets.Gte` retorna `''` e `Types` fica vazio, mesmo que a query contenha `age[gte]=18`. A chave `age[gte]` continua acessível normalmente como chave literal via `Req.Query['age[gte]']`.

```pascal
THorse.Get('/users', procedure(Req: THorseRequest; Res: THorseResponse)
var
  LAge: THorseCoreParamField;
begin
  LAge := Req.Query.Field('age');
  if TLhsBracketsType.GreaterThanOrEqual in LAge.LhsBrackets.Types then
    Res.Send('age >= ' + LAge.LhsBrackets.Gte)
  else
    Res.Send('no age filter');
end);
```

### Membros que não fazem parte da API pública

`Contains`, `FieldName`, `Value` e `Stream` são propriedades **`protected`** de `THorseCoreParamField` — não podem ser lidas por código de usuário. Use `AsString` para o valor, `AsStream` para o stream, e `THorseCoreParam.ContainsKey` para testar a existência da chave.

---

## THorseCookie

Cookie tipado, com construção fluente e validação segundo a RFC 6265. Obtido via `Res.Cookie(AName, AValue)` ou criado diretamente; enviado com `Res.AddCookie`. Veja também [THorseResponse](response.md).

```pascal
TSameSite = (ssNotSet, ssStrict, ssLax, ssNone);

THorseCookie = class
  constructor Create(const AName: string = ''; const AValue: string = '');
  function Value(const AValue: string): THorseCookie;
  function Domain(const AValue: string): THorseCookie;
  function Path(const AValue: string): THorseCookie;
  function Expires(const AValue: TDateTime): THorseCookie;
  function MaxAge(const AValue: Integer): THorseCookie;
  function Secure(const AValue: Boolean = True): THorseCookie;
  function HttpOnly(const AValue: Boolean = True): THorseCookie;
  function SameSite(const AValue: TSameSite): THorseCookie;
  function ToHeaderValue: string;
  function State: THorseCookieState;
  property Name: string read FName;
end;
```

Todos os setters retornam o próprio `THorseCookie` (fluente). Defaults: `Secure = False`, `HttpOnly = False`, `SameSite = ssNotSet` (atributo omitido), sem `Domain`, sem `Path`, sem `Expires` e sem `Max-Age`.

```pascal
THorse.Get('/login', procedure(Req: THorseRequest; Res: THorseResponse)
begin
  Res.Cookie('sid', SessionId)
    .Path('/')
    .HttpOnly(True)
    .Secure(True)
    .SameSite(ssLax)
    .MaxAge(3600);
  Res.Send('logged in');
end);
```

### Expires — UTC, formato IMF-fixdate

```pascal
function Expires(const AValue: TDateTime): THorseCookie;
```

O `TDateTime` passado é **tratado como UTC** e emitido como IMF-fixdate (`Fri, 01 Jan 2027 00:00:00 GMT`), com locale fixo — nunca `DateTimeToStr`. Converta para UTC antes de chamar, se o valor estiver em hora local.

### MaxAge

```pascal
function MaxAge(const AValue: Integer): THorseCookie;
```

Emite `Max-Age=<segundos>`. `ToHeaderValue` emite os dois atributos quando ambos estão definidos (`Expires` antes de `Max-Age`).

### ToHeaderValue / State

```pascal
function ToHeaderValue: string;
function State: THorseCookieState;
```

`ToHeaderValue` retorna o valor do cabeçalho `Set-Cookie` conforme a RFC 6265 §4.1, **sem** o prefixo `Set-Cookie:`. Exemplo de saída:

```text
sid=abc123; Path=/; Expires=Fri, 01 Jan 2027 00:00:00 GMT; Max-Age=3600; Secure; HttpOnly; SameSite=Lax
```

`State` retorna um record (`THorseCookieState`) com os campos atuais do cookie (`Name`, `Value`, `Domain`, `Path`, `HasExpires`/`Expires`, `HasMaxAge`/`MaxAge`, `Secure`, `HttpOnly`, `SameSite`).

### Validação (RFC 6265)

Nome e valor são validados na criação e em cada setter; valor inválido levanta `EHorseException`:

- o nome precisa ser um *token*: não pode ser vazio nem conter caracteres de controle, `DEL` ou separadores (`()<>@,;:\"/[]?={} ` e espaço);
- nome, valor, `Domain` e `Path` não podem conter caracteres de controle, `CR`/`LF` ou `;`.

```pascal
THorseCookie.Create('bad;name', 'x');
// levanta EHorseException: Invalid character in cookie name "bad;name" (RFC 6265 token)
```

### Limitações por provedor e por compilador

- **Indy sem `Max-Age`**: o `TCookie` do Indy não representa `Max-Age`; o mapeador do Horse usa apenas `Expires` nesse provider. Para controlar a expiração no Indy, use `.Expires()` em vez de `.MaxAge()`.
- **`HttpOnly` exige Delphi 10.2 Tokyo ou superior**: o `TCookie` do Delphi Berlin não tem a propriedade; em versões anteriores o atributo é ignorado no mapeamento para o provider.
- **`SameSite` exige Delphi 11 Alexandria ou superior**: o `TCookie` do Delphi 10.4 Sydney não tem a propriedade (issue #633); em versões anteriores o atributo é ignorado no mapeamento.

Essas limitações afetam apenas o mapeamento para o `TCookie` do provider Indy. `ToHeaderValue` sempre emite os atributos configurados, e providers que escrevem o cabeçalho diretamente (epoll, IOCP, HttpSys) os emitem normalmente.

---

## THorseSessions, Req.Sessions e Req.Session\<T\>

Estado por requisição guardado em objetos de sessão. Há dois mecanismos relacionados, mas distintos:

| Mecanismo | Acesso | Uso |
|---|---|---|
| Mapa de sessões por classe | `Req.Sessions` (`THorseSessions`) | várias sessões tipadas por request, chaveadas pela classe |
| Slot único de sessão | `Req.Session<T>` / `Req.Session(obj)` | um único objeto de sessão por request (usado por middlewares como o horse-jwt) |

### THorseSessions

```pascal
TSession = class end;
TSessionClass = class of TSession;

THorseSessions = class
  function TryGetSession<T: class>(out ASession: T): Boolean;
  function Contains(const ASessionClass: TSessionClass): Boolean;
  function SetSession(const ASessionClass: TSessionClass; const AInstance: TSession): THorseSessions;
  procedure Clear;
  property Session[const ASessionClass: TSessionClass]: TSession read GetSession;
  property &Object[const ASessionClass: TSessionClass]: TObject read GetObject;
  constructor Create;
  destructor Destroy; override;
end;
```

Acesso via `Req.Sessions` (criado sob demanda na primeira leitura). A chave é a **classe** da sessão (`ClassName` não é usado aqui — a chave é a referência da classe em si).

- `SetSession(TMySession, LInstance)` registra a instância; o dicionário **assume a posse** e libera a sessão anterior da mesma classe, se houver. Retorna o próprio `THorseSessions` (fluente).
- `TryGetSession<TMySession>(LSession)` retorna `True` e preenche `LSession` quando existe; `False` caso contrário.
- `Contains(TMySession)` testa a existência.
- `Session[TMySession]` retorna a instância registrada (levanta exceção do dicionário quando ausente — prefira `TryGetSession`).
- `Clear` libera todas as sessões registradas. O `THorseSessions` é limpo automaticamente no fim do request; não é preciso chamar `Clear` manualmente.
- A classe registrada precisa descender de `TSession`.

```pascal
uses Horse.Session;

type
  TMySession = class(TSession)
  public
    UserId: Integer;
  end;

THorse.Use(procedure(Req: THorseRequest; Res: THorseResponse; Next: TNextProc)
var
  LSession: TMySession;
begin
  LSession := TMySession.Create;
  LSession.UserId := 42;
  Req.Sessions.SetSession(TMySession, LSession);
  Next();
end);

THorse.Get('/me', procedure(Req: THorseRequest; Res: THorseResponse)
var
  LSession: TMySession;
begin
  if Req.Sessions.TryGetSession<TMySession>(LSession) then
    Res.Send('User: ' + LSession.UserId.ToString)
  else
    Res.Status(THTTPStatus.Unauthorized).Send('{"error":"no session"}');
end);
```

### Req.Session\<T\> (slot único)

```pascal
function Session<T: class>: T; overload;
function Session(const ASession: TObject; AOwnsSession: Boolean = False): THorseRequest; overload;
```

- `Session<T>` retorna o objeto do slot único convertido para `T`. **Não cria nada**: se nenhum objeto foi registrado, retorna `nil` convertido (o cast de `nil`).
- `Session(AObject, AOwnsSession)` registra o objeto no slot. `AOwnsSession = False` (default): o request não libera o objeto; `True`: o request libera o objeto no fim do request, e libera o anterior ao substituir.

Este é o mecanismo usado por middlewares de autenticação: o horse-jwt, por exemplo, guarda os claims em `Req.Session<TJWTClaims>`, e o handler lê com a mesma chamada. Não confunda com `Req.Sessions` (o mapa): são armazenamentos independentes.

```pascal
// Middleware: registra os claims no slot único
Req.Session(TMyClaims.Create);

// Handler: lê os claims
var
  LClaims: TMyClaims;
begin
  LClaims := Req.Session<TMyClaims>;
  if Assigned(LClaims) then
    Res.Send('Hello, ' + LClaims.Name);
end;
```

---

--8<-- "includes/abbreviations.md"
