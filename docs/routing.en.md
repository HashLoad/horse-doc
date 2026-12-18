---
title: Routing
type: guide
order: 1
---

# Routing

A *route* binds a URL path + an HTTP method to a callback. If you have not declared any route yet, start with [Basic routing](basic-routing.md) — this page goes deeper: groups, per-route middlewares, optional and regex parameters, precedence and the Radix router.

For what to do inside the callback, see [Request and response](guide/request-response.md). The normative reference for the routing types (`THorseCoreGroup`, `THorseCoreRoute`, `IHorseRouter`) is in [Router, groups and routes](api/routing.md).

## Verbs

`THorse` exposes one method per HTTP verb. Each takes a path string and a callback:

```delphi
THorse.Get   ('/ping',      procedure(Req: THorseRequest; Res: THorseResponse) begin Res.Send('pong');    end);
THorse.Post  ('/items',     procedure(Req: THorseRequest; Res: THorseResponse) begin Res.Send('created'); end);
THorse.Put   ('/items/:id', ...);
THorse.Patch ('/items/:id', ...);
THorse.Delete('/items/:id', ...);
THorse.Head  ('/items/:id', ...);
THorse.Query ('/search',    ...);
THorse.All   ('/items',     ...);
```

- `THorse.All` registers the route for **any** method.
- `THorse.Query` registers the `QUERY` verb, a custom method supported by Horse.
- Method routing is exact: a `THorse.Get` only matches `GET` requests to that path. A request with the wrong method on a known path returns **405 Method Not Allowed**; a request with an unknown path returns **404 Not Found**.

Internally, routes are stored by method, in the `TMethodType` enum (unit `Horse.Commons`):

```pascal
type
  TMethodType = (mtAny, mtGet, mtPut, mtPost, mtHead, mtDelete, mtPatch, mtQuery);
```

`mtAny` is the wildcard used by middlewares (`THorse.Use`) — it matches any method. The verbs `OPTIONS`, `TRACE` and `CONNECT` are **not** in the enum: they route as `mtAny` (matching wildcard middlewares only). That is how the `Horse.CORS` middleware intercepts `OPTIONS` for preflight handling. If you need to discriminate by raw verb inside your own middleware, use `Req.Method: string`.

## Path parameters

Use a colon-prefixed segment to capture part of the URL:

```delphi
THorse.Get('/users/:id',
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    Res.Send('User: ' + Req.Params['id']);
  end);
```

- `GET /users/42` → `User: 42` (and `Req.Params['id'] = '42'`)
- `GET /users/` → `404`
- `GET /users` → `404`

Multiple parameters in a single path work the same way:

```delphi
THorse.Get('/teams/:teamId/members/:memberId',
  procedure(Req: THorseRequest; Res: THorseResponse)
  var
    T, M: string;
  begin
    T := Req.Params['teamId'];
    M := Req.Params['memberId'];
    Res.Send(Format('Team %s, member %s', [T, M]));
  end);
```

Path parameters are always strings — convert them yourself with `StrToInt`, `TryStrToInt`, etc. A parameter segment cannot have two colons (`/users/:id:name` is invalid; use two segments instead: `/users/:id/:name`).

## Query strings

Query strings are accessed via `Req.Query`:

```delphi
// GET /search?name=Horse&category=framework
THorse.Get('/search',
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    Res.Send('Looking for ' + Req.Query['name'] + ' in ' + Req.Query['category']);
  end);
```

Missing keys return an empty string. If you need to know whether a key was present, use `Req.Query.TryGetValue` (returns `False` when absent).

## Route groups

Group related routes under a common prefix:

```delphi
THorse.Group.Prefix('/api/v1')
  .Get   ('/users',     ListUsers)
  .Post  ('/users',     CreateUser)
  .Get   ('/users/:id', GetUser)
  .Put   ('/users/:id', UpdateUser)
  .Delete('/users/:id', DeleteUser);
```

The above is identical to writing `THorse.Get('/api/v1/users', ...)`, and so on. Groups can carry their own middleware:

```delphi
THorse.Group
  .Use(JWT(SECRET))           // middleware applies to everything in this group
  .Prefix('/api/v1/admin')
  .Get ('/stats', GetStats)
  .Post('/audit', WriteAudit);
```

To return to `THorse` and keep registering routes outside the group, use `.&End`:

```delphi
THorse.Group.Prefix('/api/v1')
  .Get('/users', ListUsers)
  .&End
  .Get('/ping', DoPing);   // route outside the group
```

Groups also let you mount sub-resources without duplication — useful for API versioning:

```delphi
procedure RegisterUsersRoutes(const AGroup: IHorseCoreGroup<THorseCore>);
begin
  AGroup
    .Get   ('',     ListUsers)
    .Post  ('',     CreateUser)
    .Get   ('/:id', GetUser);
end;

// In the main program:
RegisterUsersRoutes(THorse.Group.Prefix('/api/v1/users'));
RegisterUsersRoutes(THorse.Group.Prefix('/api/v2/users'));
```

## Fluent route (`THorse.Route`)

When several verbs share the same path, use the fluent syntax:

```delphi
THorse.Route('/reports')
  .Get([AuthMiddleware, LoggerMiddleware], GetReportsHandler)
  .Post([AuthMiddleware], PostReportHandler);
```

## Per-route middlewares

Pass an array of middlewares (`array of THorseCallback`) to apply checks only to a single endpoint:

```delphi
THorse.Get('/admin/dashboard', [AuthMiddleware, LoggerMiddleware],
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    Res.Send('Admin Dashboard');
  end);
```

Route-level middlewares execute after global middlewares and after any group-level middlewares, immediately before the route's final handler. Global and path-scoped middlewares are registered with `THorse.Use`:

```delphi
THorse.Use(MyLogger);            // every request goes through the logger
THorse.Use('/api', RequireAuth); // only /api/* requires authentication
```

See [Using middlewares](middlewares/using-middlewares.md) for the full model.

## Optional and regex parameters

### Optional parameter

By adding `?` at the end of a parameter (`:id?`), Horse accepts the URL with or without that segment:

```delphi
THorse.Get('/users/:id?',
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    if Req.Params.Items['id'].IsEmpty then
      Res.Send('Listing all users')
    else
      Res.Send('Retrieving user ' + Req.Params.Items['id']);
  end);
```

- `GET /users/123` → matches; returns `Retrieving user 123`
- `GET /users` → matches; returns `Listing all users` (`Req.Params.Items['id'] = ''`)

### Regular expression restriction

Pass a regex pattern in parentheses right after the parameter name to restrict what it accepts:

```delphi
// This route only matches if the 'id' parameter contains only decimal digits
THorse.Get('/users/:id(\d+)',
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    Res.Send('Numeric user: ' + Req.Params.Items['id']);
  end);
```

- `GET /users/456` → matches; returns `Numeric user: 456`
- `GET /users/john` → does not match the restriction (falls through to other routes or returns `404 Not Found`)

### Precedence

When several routes could match the same URL, the engine resolves by specificity, from most specific to most generic:

1. **Exact static route:** `GET /users/new`
2. **Regex parametric route:** `GET /users/:id(\d+)`
3. **Parametric or optional route:** `GET /users/:id?`

> **Note:** in runtime tests with Horse 3.3.16, the static-vs-parametric precedence holds (the static route wins in both routers), and regex routes work on their own in both routers. But when an optional parameter (`:id?`) and a regex (`:id(\d+)`) coexist for the same prefix, the optional one wins for numeric values in both routers, regardless of registration order. In practice, do not rely on regex-vs-optional precedence: prefer distinct prefixes or a single parameter style for the same prefix.

## Matching rules

- **Case-insensitive by default** — `THorse.CaseSensitive` is `False` since version 3.3.0: `/Users` and `/users` match the same route. Set `THorse.CaseSensitive := True` to treat them as distinct routes. When `False`, matching folds ASCII letters only; non-ASCII UTF-8 text must be registered and requested with the same spelling (`/AÇÃO` and `/ação` are not considered equal).
- **No trailing slash normalisation:** `/users` and `/users/` are different routes. Decide your project convention and stick to it.
- **A duplicate route is an error** — registering `/users/:id` twice under the same method raises an exception (`Duplicate route detected: [GET] /users/:id`). In case-insensitive mode, `/users/:id` and `/Users/:id` resolve to the same route and the first registration wins silently, with no error raised.

## Radix Router (optional, high performance)

The default router (`THorseRouterTree`) resolves paths in linear time, scanning routes in sequence. For applications with hundreds of routes, Horse offers an optional prefix-tree (Radix Tree) engine, which resolves URLs in time proportional to the path length, regardless of how many routes are registered.

Enable it with `THorse.UseRadixRouter` **before** registering any route:

```delphi
begin
  THorse.UseRadixRouter;

  THorse.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse)
    begin
      Res.Send('pong');
    end);

  THorse.Listen(9000);
end.
```

Optional parameters (`:id?`) and regex (`:id(\d+)`) work in both routers, with the same precedence.

## See also

- [Basic routing](basic-routing.md) — the minimal route syntax.
- [Request and response](guide/request-response.md) — what to do inside the callback.
- [Using middlewares](middlewares/using-middlewares.md) — `THorse.Use`, the `Next` proc and registration order.
- [Router, groups and routes](api/routing.md) — the normative reference for the routing types.

--8<-- "includes/abbreviations.md"
