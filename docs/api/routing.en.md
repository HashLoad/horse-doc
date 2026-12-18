# Router, groups and routes

This page is the **normative reference** for Horse's routing system: groups, fluent routes, the router interface, and the two routers. The narrative guide — how to register routes, use groups, and choose the router — is in [Routing](../routing.md).

> **Version:** Horse 3.3.16. Units: `Horse.Core.Group` (+ `.Contract`), `Horse.Core.Route` (+ `.Contract`), `Horse.Core.Router.Contract`, `Horse.Core.RouterTree`, `Horse.Core.Router.Radix`, `Horse.Commons`.

## Overview

Routing has three pieces:

| Piece | Role |
|---|---|
| `IHorseRouter` | Common router interface: registers routes and middlewares, executes the request |
| `THorseRouterTree` | Default router (linear, O(N)) |
| `THorseRadixRouter` | Radix router (tree, O(K)), enabled by `THorse.UseRadixRouter` |

`THorse` (and `THorseInstance`) register routes in the active router through the verbs, `Group`, and `Route`. The router resolves the path, extracts the parameters, and runs the route's callback chain.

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

| Member | Effect |
|---|---|
| `GetPrefix` / `Prefix(APrefix)` | Reads/sets the current prefix (used by groups) |
| `RegisterRoute(AHTTPType, APath, ACallback)` | Registers a route for a verb and a path |
| `RegisterRouteMiddleware(AHTTPType, APath, ACallback)` | Registers a middleware valid only for that route and verb |
| `RegisterMiddleware(APath, AMiddleware)` | Registers a global middleware for the `APath` prefix |
| `RegisterMiddleware(AMiddleware)` | Registers a global middleware for any path |
| `Execute(ARequest, AResponse): Boolean` | Runs request routing; returns `True` when a route matched |

Direct use of `IHorseRouter` is rare: the public registration API is the `THorse` verbs, `Group`, and `Route`. `THorse.Routes` exposes the active router.

## Groups — `THorseCoreGroup<T>` / `IHorseCoreGroup<T>`

A group is opened by `THorse.Group` and configured by chaining. The type is `IHorseCoreGroup<THorseCore>` on the facade (and `IHorseCoreGroup<THorseInstance>` on instances).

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

- **`Prefix('/api/v1')`** sets the group prefix. Every route registered in the chain receives the prefix.
- **`Use(...)`** registers the group middlewares: they apply to every route in the group, and only to them. The four forms are the same as `THorse.Use`, restricted to the group.
- **The verbs** share the `THorse` verb overloads: full callback, `THorseCallbackRequestResponse`, `THorseCallbackRequest`, and (Delphi only) `THorseCallbackResponse`. `Patch` and `Delete` require Delphi with `CompilerVersion > 27.0` (or FPC).
- **`Route(APath)`** opens a fluent route inside the group. In Delphi it returns `IHorseCoreRoute<IHorseCoreGroup<T>>` (`&End` goes back to the group); in FPC it returns `IHorseCoreRoute<T>`.
- **`&End: T`** closes the group and returns the object it came from (`THorse` or the `THorseInstance`), so chaining can continue outside the group. Routes registered after `&End` do not belong to the group.

```pascal
THorse.Group.Prefix('/api/v1')
  .Use(HorseJWT('your_secret_key_here'))
  .Get('/clientes', GetClientesHandler)
  .Get('/vendas', GetVendasHandler)
  .&End;

// outside the group: no JWT
THorse.Get('/health', GetHealthHandler);
```

In `AddCallbacks`, Delphi takes `TArray<THorseCallback>` and FPC takes `TList<THorseCallback>`.

## Fluent routes — `THorseCoreRoute<T>` / `IHorseCoreRoute<T>`

A fluent route is opened by `THorse.Route(APath)` (or by `Group.Route(APath)`). The path is fixed at opening; verbs are called without a path.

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

- The fluent route verbs have overloads with a full callback, `THorseCallbackRequestResponse`, `THorseCallbackRequest`, and (Delphi only) `THorseCallbackResponse` — plus variants with an `array of THorseCallback` of local middlewares.
- **`All`** additionally accepts the `(AMiddleware, ACallback)` and `(ACallbacks)` / `(ACallbacks, ACallback)` forms, which the other verbs do not have.
- **`&End: T`** closes the fluent route and returns the object it came from.

```pascal
THorse.Route('/reports')
  .Get([AuthMiddleware, LoggerMiddleware], GetReportsHandler)
  .Post([AuthMiddleware], PostReportHandler);
```

> **Attention:** `THorse.Route('/reports').Get(...)` is not the same as `THorse.Get('/reports', ...)`. In the fluent form, the path belongs to the route; each verb adds a handler to that path. Mixing the two forms on the same path registers duplicate routes — see [Duplicate route — error](#duplicate-route-error).

## The two routers

### `THorseRouterTree` (default)

The default router is linear: to resolve a request, it walks the registered routes until it finds a match (O(N) in the number of routes). For most APIs, with dozens or a few hundred routes, the cost is negligible and the behavior is the most predictable.

### `THorseRadixRouter` (optional)

The radix router organizes routes in a prefix tree (O(K) in the path length). It is the choice for APIs with many routes or with latency-sensitive routing.

```pascal
THorse.UseRadixRouter; // before registering any route
THorse.Get('/users/:id', ...);
```

Rules:

- **`UseRadixRouter` must be called before registering routes.** Routes registered with the linear router do not migrate to the radix router.
- **Parameter support is the same in both routers**: parameters (`:id`), optionals (`:id?`), and regex (`:id(\d+)`).
- **Precedence is the same in both routers** (see below).

## Matching rules and precedence

### Case sensitivity

By default, matching is **case-insensitive** (since version 3.3.0): `/Users` matches the `/users` route. To distinguish, set `THorse.CaseSensitive := True` **before** registering routes. See [THorse](thorse.md).

### Trailing slash

There is no trailing-slash normalization: `/users` and `/users/` are different paths. Register the form the API exposes — or register both, if both must answer.

### Parameters

| Form | Example | Matches |
|---|---|---|
| Parameter | `/users/:id` | `/users/42` (any single segment without `/`) |
| Optional parameter | `/users/:id?` | `/users` and `/users/42` |
| Regex parameter | `/users/:id(\d+)` | `/users/42`, but not `/users/abc` |

### Precedence

When more than one pattern matches the same path, the preference order is:

1. **Exact static route** (`/users/new` beats `/users/:id` for the path `/users/new`)
2. **Regex route** (`/users/:id(\d+)` beats `/users/:id`)
3. **Parametric / optional route** (`/users/:id`, `/users/:id?`)

### Duplicate route — error

Registering the same route (same verb, same path) twice is an error: the framework raises an exception with the message `Duplicate route detected: [GET] /users/:id`. It is a **registration** error, not a request error — it appears when the application starts, not when traffic arrives.

## `TMethodType`

```pascal
TMethodType = (mtAny, mtGet, mtPut, mtPost, mtHead, mtDelete, mtPatch, mtQuery);
```

The enum includes **`mtQuery`** — the custom `QUERY` verb, registered by `THorse.Query(...)`. The core documentation lists the enum without `mtQuery`; the code (`Horse.Commons.pas`) includes it, and the verb is tested in the core's integrity tests.

Helpers (`Horse.Commons.pas`):

```pascal
TMethodTypeHelper = record helper for TMethodType
  class function FromString(const AMethod: string): TMethodType; static;
  function ToString: string;
end;
```

`FromString('QUERY')` returns `mtQuery`; unknown verbs return `mtAny`. `ToString` returns `'Get'`, `'Post'`, `'Query'`, and so on.

## `THTTPStatus` and `THTTPStatusHelper`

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

The enum is *scoped*: values are always used qualified (`THTTPStatus.NotFound`, `THTTPStatus.Imateapot`). What each status means in the error response is in [Errors and HTTP status](errors.md).

```pascal
THTTPStatusHelper = record helper for THTTPStatus
  function ToInteger: Integer;
end;
```

`THTTPStatus.NotFound.ToInteger` returns `404`. (There is no `ToString` on `THTTPStatusHelper` — conversion to string uses the enum name when needed.)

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

`ToString` returns the corresponding media type: `TMimeTypes.ApplicationJSON.ToString` is `'application/json'`; `TMimeTypes.TextHTML.ToString` is `'text/html'`; `TMimeTypes.MultiPartFormData.ToString` is `'multipart/form-data'`; `TMimeTypes.Download.ToString` is `'application/x-download'`. The full value list is in the source code (`Horse.Commons.pas`).

## Next steps

- [Routing](../routing.md) — the narrative guide with examples of groups, parameters, and precedence.
- [THorse](thorse.md) — verbs, `Use`, `Group`, `Route`, and `UseRadixRouter` on the facade.
- [THorseRequest](request.md) — how to read `Params`, `Query`, and `MatchedRoute` in the handler.
- [Errors and HTTP status](errors.md) — `THTTPStatus` in error handling.

--8<-- "includes/abbreviations.md"
