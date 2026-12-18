# Parameters, Cookies and Sessions

Normative reference for the types used to read request parameters, work with typed cookies, and keep per-request state. Horse version: **3.3.16**.

The types on this page live in three units:

| Type | Unit |
|---|---|
| `THorseCoreParam`, `THorseCoreParamField` | `Horse.Core.Param.pas`, `Horse.Core.Param.Field.pas` |
| `THorseCoreParamFieldLhsBrackets` | `Horse.Core.Param.Field.Brackets.pas` |
| `THorseCookie`, `TSameSite` | `Horse.Core.Cookie.pas` |
| `THorseSessions`, `TSession` | `Horse.Session.pas` |

The four parameter collections of `THorseRequest` — `Req.Params`, `Req.Query`, `Req.Headers` and `Req.Cookie` — are all `THorseCoreParam`. `Req.ContentFields` is also a `THorseCoreParam` (form-urlencoded and multipart). Reading behavior is the same in all four; only the data source changes. See also [THorseRequest](request.md) and the [Request and response](../guide/request-response.md) guide.

---

## THorseCoreParam

A collection of key/value pairs from a request. The instance belongs to the request; do not free it or keep it past the end of the request.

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

Returns the value for the key, or `''` when the key is absent. It is the `default` property: `Req.Query['name']` is the same as `Req.Query.Items['name']`. It never raises for a missing key.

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

Returns `True` and fills `AValue` when the key exists; returns `False` when it does not, without raising. Prefer this over `Items[]` when you need to tell "absent" apart from "present with an empty value".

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

Returns a `THorseCoreParamField` for typed access to the value (conversions, required checks, upload). The key lookup is **case-insensitive**. The returned field belongs to the `THorseCoreParam`; do not free it. See the `THorseCoreParamField` section below.

### ContainsKey / ContainsValue

```pascal
function ContainsKey(const AKey: string): Boolean;
function ContainsValue(const AValue: string): Boolean;
```

`ContainsKey` reports whether the key exists; `ContainsValue` reports whether any value equals `AValue`.

### ToArray / Count / Content / Dictionary

```pascal
function ToArray: TArray<TPair<string, string>>;
property Count: Integer read GetCount;
property Content: TStrings read GetContent;
property Dictionary: THorseList read GetDictionary;
```

- `ToArray` returns all pairs as `TArray<TPair<string, string>>`.
- `Count` is the number of pairs.
- `Content` is the raw content (`TStrings`) when the collection was populated from a body.
- `Dictionary` is the internal dictionary (`TDictionary<string, string>` on Delphi; `TStringList` on FPC). Do not free or replace it.

### Required

```pascal
function Required(const AValue: Boolean): THorseCoreParam;
```

Marks the collection as required (`True`) or not (`False`, the default). The practical effect is on `Field(...).AsString` and the other converters: with the collection marked required, accessing a missing field raises `EHorseException` with status `400 Bad Request`. The method returns the `THorseCoreParam` itself (fluent). For per-field required checks, use `Field('id').Required` — see below.

### AddStream

```pascal
function AddStream(const AKey: string; const AContent: TStream): THorseCoreParam; overload;
function AddStream(const AKey: string; const AContent: TStream; const AOwnsStream: Boolean): THorseCoreParam; overload;
```

Registers a stream under a key, to be read later via `Field(AKey).AsStream`. This is the mechanism providers use to expose multipart upload files.

- `AOwnsStream = False` (default, 2-parameter overload): the stream stays owned by whoever created it; the `THorseCoreParam` never frees it.
- `AOwnsStream = True`: ownership moves to the `THorseCoreParam`, which frees the stream in `Clear`/`Destroy`.

Returns the `THorseCoreParam` itself (fluent). This method exists for middlewares and providers; handlers normally only read via `Field(...).AsStream`.

---

## THorseCoreParamField

Typed access to a single field. Obtained from `THorseCoreParam.Field(AKey)`.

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
function AsList<T>: TList<T>; overload;             // Delphi only
procedure SaveToFile(const AFileName: String);
property LhsBrackets: THorseCoreParamFieldLhsBrackets read FLhsBrackets;

// Fluent configuration (return the field itself):
function Required: THorseCoreParamField; overload;
function Required(const AValue: Boolean): THorseCoreParamField; overload;
function RequiredMessage(const AValue: string): THorseCoreParamField;
function InvalidFormatMessage(const AValue: string): THorseCoreParamField;
function DateFormat(const AValue: string): THorseCoreParamField;
function TimeFormat(const AValue: string): THorseCoreParamField;
function TrueValue(const AValue: string): THorseCoreParamField;
function ReturnUTC(const AValue: Boolean): THorseCoreParamField;
```

### Missing-field rule

When the field **does not exist** in the collection:

- without `Required`: converters return the zero value of the type — `AsString` returns `''`, `AsInteger`/`AsInt64` return `0`, `AsFloat` returns `0`, `AsBoolean` returns `False`, `AsStream` returns `nil`.
- with `Required` (or with the collection marked by `THorseCoreParam.Required(True)`): converters raise `EHorseException` with status `400 Bad Request` and the message set in `RequiredMessage` (default: `The <field> param is required.`).

```pascal
THorse.Get('/users/:id', procedure(Req: THorseRequest; Res: THorseResponse)
var
  LId: Integer;
begin
  LId := Req.Params.Field('id').Required.AsInteger;
  Res.Send('User: ' + LId.ToString);
end);
```

### Converters

| Method | Conversion | Format failure |
|---|---|---|
| `AsString` | raw value | — |
| `AsInteger` / `AsInt64` | `StrToInt` / `StrToInt64` of the trimmed value | `EHorseException` 400 |
| `AsFloat` / `AsExtended` | `StrToFloat` of the trimmed value | `EHorseException` 400 |
| `AsCurrency` | `StrToCurr` of the trimmed value | `EHorseException` 400 |
| `AsBoolean` | compares the trimmed value with `TrueValue` (case-insensitive) | never — returns `False` when different |
| `AsDate` | `StrToDate` with `DateFormat` | `EHorseException` 400 |
| `AsTime` | `StrToTime` with `TimeFormat` | `EHorseException` 400 |
| `AsDateTime` | `StrToDateTime` with `DateFormat` + `TimeFormat` | `EHorseException` 400 |
| `AsISO8601DateTime` | ISO 8601 parse (`yyyy-mm-ddThh:nn:ss`, with `Z` or offset) | `EHorseException` 400 |
| `AsStream` | stream registered via `AddStream`; repositioned to `0` | `nil` when there is no stream; 400 when missing + `Required` |
| `AsList` | splits the value on `,` into a `TList<string>` | — |
| `AsList<T>` | splits on `,` and converts each item to `T` (`Integer`, `Double`, `TDateTime`, `TDate`, `string`) — **Delphi only** | `EHorseException` 400 |

Notes:

- `AsBoolean` **has no fixed true value**: by default, no value counts as true until `TrueValue` is set. `Field('active').TrueValue('yes').AsBoolean` returns `True` for `yes`, `YES` or `Yes` (case-insensitive comparison) and `False` for any other value.
- `DateFormat`/`TimeFormat` set the format expected by `AsDate`/`AsTime`/`AsDateTime` (e.g. `DateFormat('yyyy-mm-dd')`). The date separator is adjusted automatically when the format contains `-`.
- `ReturnUTC(True)` makes `AsISO8601DateTime` return the value converted to UTC.
- `InvalidFormatMessage` customizes the 400 message for an invalid format; `RequiredMessage` customizes the one for a missing required field.

### AsStream (multipart upload)

For a file field of a `multipart/form-data` body, `Field('file').AsStream` returns the upload stream, already repositioned to `0`. **Do not free the stream**: it belongs to the request and is freed at the end of the request.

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

Writes the field content (the stream, when present) to the file `AFileName`.

### LhsBrackets — bracket variants

```pascal
property LhsBrackets: THorseCoreParamFieldLhsBrackets read FLhsBrackets;
```

When the query uses bracket syntax (`?age[gte]=18&name[like]=%vin%`), the operators are available at `Field('age').LhsBrackets`:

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

The suffixes are exact — note the camelCase in `[startsWith]` and `[endsWith]`. `Types` is the set of operators present for the field; enum members are qualified (`TLhsBracketsType.GreaterThanOrEqual`).

**Brackets are opt-in and off by default.** They are only populated when the application enables the check before any request:

```pascal
uses Horse.Core.Param.Config;

THorseCoreParamConfig.GetInstance.CheckLhsBrackets(True);
```

With the check off (the default), `LhsBrackets.Gte` returns `''` and `Types` stays empty, even if the query contains `age[gte]=18`. The `age[gte]` key remains accessible as a plain literal key via `Req.Query['age[gte]']`.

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

### Members that are not part of the public API

`Contains`, `FieldName`, `Value` and `Stream` are **`protected`** properties of `THorseCoreParamField` — they cannot be read by user code. Use `AsString` for the value, `AsStream` for the stream, and `THorseCoreParam.ContainsKey` to test whether the key exists.

---

## THorseCookie

A typed cookie, with fluent construction and validation per RFC 6265. Obtained via `Res.Cookie(AName, AValue)` or created directly; sent with `Res.AddCookie`. See also [THorseResponse](response.md).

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

All setters return the `THorseCookie` itself (fluent). Defaults: `Secure = False`, `HttpOnly = False`, `SameSite = ssNotSet` (attribute omitted), no `Domain`, no `Path`, no `Expires` and no `Max-Age`.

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

### Expires — UTC, IMF-fixdate format

```pascal
function Expires(const AValue: TDateTime): THorseCookie;
```

The `TDateTime` passed is **treated as UTC** and emitted as an IMF-fixdate (`Fri, 01 Jan 2027 00:00:00 GMT`), with a fixed locale — never `DateTimeToStr`. Convert to UTC first if the value is in local time.

### MaxAge

```pascal
function MaxAge(const AValue: Integer): THorseCookie;
```

Emits `Max-Age=<seconds>`. `ToHeaderValue` emits both attributes when both are set (`Expires` before `Max-Age`).

### ToHeaderValue / State

```pascal
function ToHeaderValue: string;
function State: THorseCookieState;
```

`ToHeaderValue` returns the `Set-Cookie` header value per RFC 6265 §4.1, **without** the `Set-Cookie:` prefix. Example output:

```text
sid=abc123; Path=/; Expires=Fri, 01 Jan 2027 00:00:00 GMT; Max-Age=3600; Secure; HttpOnly; SameSite=Lax
```

`State` returns a record (`THorseCookieState`) with the cookie's current fields (`Name`, `Value`, `Domain`, `Path`, `HasExpires`/`Expires`, `HasMaxAge`/`MaxAge`, `Secure`, `HttpOnly`, `SameSite`).

### Validation (RFC 6265)

Name and value are validated at creation and in every setter; an invalid value raises `EHorseException`:

- the name must be a *token*: it cannot be empty and cannot contain control characters, `DEL`, or separators (`()<>@,;:\"/[]?={} ` and space);
- name, value, `Domain` and `Path` cannot contain control characters, `CR`/`LF`, or `;`.

```pascal
THorseCookie.Create('bad;name', 'x');
// raises EHorseException: Invalid character in cookie name "bad;name" (RFC 6265 token)
```

### Per-provider and per-compiler limitations

- **Indy has no `Max-Age`**: Indy's `TCookie` cannot represent `Max-Age`; the Horse mapper uses only `Expires` on that provider. To control expiry on Indy, use `.Expires()` instead of `.MaxAge()`.
- **`HttpOnly` requires Delphi 10.2 Tokyo or later**: Delphi Berlin's `TCookie` lacks the property; on earlier versions the attribute is ignored when mapping to the provider.
- **`SameSite` requires Delphi 11 Alexandria or later**: Delphi 10.4 Sydney's `TCookie` lacks the property (issue #633); on earlier versions the attribute is ignored when mapping.

These limitations affect only the mapping to the Indy provider's `TCookie`. `ToHeaderValue` always emits the configured attributes, and providers that write the header directly (epoll, IOCP, HttpSys) emit them normally.

---

## THorseSessions, Req.Sessions and Req.Session\<T\>

Per-request state kept in session objects. There are two related but distinct mechanisms:

| Mechanism | Access | Use |
|---|---|---|
| Class-keyed session map | `Req.Sessions` (`THorseSessions`) | several typed sessions per request, keyed by class |
| Single session slot | `Req.Session<T>` / `Req.Session(obj)` | one session object per request (used by middlewares such as horse-jwt) |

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

Accessed via `Req.Sessions` (created on demand on first read). The key is the session **class** itself (the class reference, not `ClassName`).

- `SetSession(TMySession, LInstance)` registers the instance; the dictionary **takes ownership** and frees the previous session of the same class, if any. Returns the `THorseSessions` itself (fluent).
- `TryGetSession<TMySession>(LSession)` returns `True` and fills `LSession` when present; `False` otherwise.
- `Contains(TMySession)` tests for existence.
- `Session[TMySession]` returns the registered instance (raises a dictionary exception when absent — prefer `TryGetSession`).
- `Clear` frees all registered sessions. `THorseSessions` is cleared automatically at the end of the request; there is no need to call `Clear` manually.
- The registered class must descend from `TSession`.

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

### Req.Session\<T\> (single slot)

```pascal
function Session<T: class>: T; overload;
function Session(const ASession: TObject; AOwnsSession: Boolean = False): THorseRequest; overload;
```

- `Session<T>` returns the single-slot object cast to `T`. **It creates nothing**: if no object was registered, it returns the `nil` cast.
- `Session(AObject, AOwnsSession)` registers the object in the slot. `AOwnsSession = False` (default): the request does not free the object; `True`: the request frees the object at the end of the request, and frees the previous one when replacing it.

This is the mechanism authentication middlewares use: horse-jwt, for example, stores the claims in `Req.Session<TJWTClaims>`, and the handler reads them with the same call. Do not confuse it with `Req.Sessions` (the map): they are independent stores.

```pascal
// Middleware: registers the claims in the single slot
Req.Session(TMyClaims.Create);

// Handler: reads the claims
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
