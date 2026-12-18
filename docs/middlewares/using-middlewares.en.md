---
title: Using middlewares
type: iniciante
order: 1
---

# Using middlewares

A middleware is a procedure that receives the request, the response, and a `Next`, and runs before — or around — the route handler. It is the right place for the cross-cutting logic of your API: authentication, logging, CORS, JSON body parsing, error handling.

## The model

A middleware has this shape:

```delphi
procedure MyMiddleware(
  Req: THorseRequest;
  Res: THorseResponse;
  Next: {$IF DEFINED(FPC)}TNextProc{$ELSE}TProc{$ENDIF});
```

It can:

1. **Inspect or change** the request and the response.
2. **Call `Next()`** to continue the chain — control passes to the next middleware or, at the end, to the route handler.
3. **Not call `Next()`** to interrupt the chain — useful on authentication failure.
4. **Raise an exception** — `EHorseCallbackInterrupted` ends the chain silently; any other becomes a `500`.

Note the type of `Next`: in Delphi it is `TProc`; in Lazarus/FPC it is `TNextProc`. Use the conditional above so the same code compiles on both.

## A first middleware

A simple logger that measures request time:

=== "Delphi"

    ```delphi
    uses
      Horse,
      System.SysUtils,
      System.DateUtils;

    procedure Logger(Req: THorseRequest; Res: THorseResponse; Next: TProc);
    var
      LStart: TDateTime;
    begin
      LStart := Now;
      try
        Next();
      finally
        WriteLn(Format('[%s] %s %s -> %d (%dms)',
          [FormatDateTime('yyyy-mm-dd hh:nn:ss', LStart),
           Req.Method, Req.PathInfo, Res.Status,
           MilliSecondsBetween(Now, LStart)]));
      end;
    end;

    begin
      // Register at startup, before the routes:
      THorse.Use(Logger);

      THorse.Get('/ping',
        procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
        begin
          Res.Send('pong');
        end);

      THorse.Listen(9000);
    end.
    ```

=== "Lazarus"

    ```pascal
    {$MODE DELPHI}{$H+}

    uses
      Horse,
      SysUtils,
      DateUtils;

    procedure Logger(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    var
      LStart: TDateTime;
    begin
      LStart := Now;
      try
        Next();
      finally
        WriteLn(Format('[%s] %s %s -> %d (%dms)',
          [FormatDateTime('yyyy-mm-dd hh:nn:ss', LStart),
           Req.Method, Req.PathInfo, Res.Status,
           MilliSecondsBetween(Now, LStart)]));
      end;
    end;

    procedure GetPing(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      Res.Send('pong');
    end;

    begin
      // Register at startup, before the routes:
      THorse.Use(Logger);

      THorse.Get('/ping', GetPing);

      THorse.Listen(9000);
    end.
    ```

The `try / finally` is the canonical way to wrap the whole request: the `finally` code runs whether the handler finished well, failed, or interrupted the chain.

## Where to register: global, group, or route

You can register middlewares in three scopes:

1. **Global**: `THorse.Use(...)` — applies to all routes.
2. **Group**: `.Use(...)` inside a group (`THorse.Group`) — applies only to the routes of that group.
3. **Route**: an array (`array of THorseCallback`) passed directly to the route's HTTP verb — applies only to that route.

=== "Delphi"

    ```delphi
    THorse.Use(MyGlobalMiddleware); // Global

    THorse.Group.Prefix('/admin')
      .Use(MyGroupMiddleware) // Group
      .Get('/users', [MyRouteMiddleware], ListUsers); // Route
    ```

=== "Lazarus"

    ```pascal
    THorse.Use(MyGlobalMiddleware); // Global

    THorse.Group.Prefix('/admin')
      .Use(MyGroupMiddleware) // Group
      .Route('/users')
      .Get([MyRouteMiddleware], ListUsers); // Route
    ```

**Registration order matters.** The middleware runs in the order it was registered, in an onion model:

```delphi
THorse.Use(A); // Global (outermost)
THorse.Group.Prefix('/admin')
  .Use(B) // Group
  .Get('/x', [C], Handler); // Route (innermost)
```

Request flow:

```text
A (global) -> B (group) -> C (route) -> Handler -> C -> B -> A
```

The right side of each arrow is the code that runs **after** `Next()` returns. In other words: `A` runs first and has the last word; `C` wraps the handler most closely. Register middlewares in *outermost-first* order: if the log needs to see the final status, register the `Logger` first; if error handling needs to catch errors from everything, register `HandleException` first; if body parsing is needed by the rest, register `Jhonson` early.

A typical startup block:

```delphi
THorse
  .Use(HandleException) // 1. outermost — exceptions become clean responses
  .Use(Logger)          // 2. log every completed request
  .Use(CORS)            // 3. add CORS headers
  .Use(Jhonson)         // 4. parse the JSON body
  .Use(JWT(SECRET));    // 5. authenticate (close to the handler)

THorse.Get('/users', ListUsers);
```

## Interrupting the chain

Skip `Next()` to stop the chain without calling the handler. The most common case is authentication:

```delphi
procedure RequireApiKey(Req: THorseRequest; Res: THorseResponse; Next: TProc);
begin
  if Req.Headers['X-Api-Key'] <> 'expected-key' then
  begin
    Res.Status(THTTPStatus.Unauthorized).Send('Invalid or missing API Key');
    Exit; // the chain stops here; the handler does not run
  end;
  Next(); // valid — continue
end;
```

Or raise `EHorseCallbackInterrupted` (defined in `Horse.Exception.Interrupted`) for the same effect — useful when you have already prepared the response and just want to end the chain:

```delphi
uses
  Horse.Exception.Interrupted;

procedure HandlePreflight(Req: THorseRequest; Res: THorseResponse; Next: TProc);
begin
  if Req.Method = 'OPTIONS' then
  begin
    Res.Status(THTTPStatus.NoContent);
    raise EHorseCallbackInterrupted.Create; // skips the rest of the chain
  end;
  Next();
end;
```

Never catch `EHorseCallbackInterrupted` in a generic `on E: Exception` — let it rise. The framework treats it as a normal end-of-chain signal; a generic catch turns every short-circuit into an "error" in the log.

## `AddCallback` or `Use`?

Both register a callback, but with different scopes:

- **`THorse.Use(...)`** registers a real middleware: global (applies to all routes) or, inside a group, to all routes of that group.
- **`THorse.AddCallback(...)`** accumulates the callback in a pending list that is consumed by the **next route registered** — and only by it. That is how the array verbs work under the hood (`THorse.Get('/x', [C], Handler)` is equivalent to registering `C` and then the route).

```delphi
THorse.AddCallback(MyMiddleware);
THorse.Get('/a', HandlerA); // MyMiddleware runs only here
THorse.Get('/b', HandlerB); // here it does NOT run
```

To apply a middleware to all routes of a group, use `.Use(...)` on the group — never `AddCallback`.

## Global error handler (`OnError`) {#manipulador-global-de-erros-onerror}

Horse has a global pipeline to capture the unhandled exceptions of the request cycle. Register a handler with `THorse.OnError`:

```delphi
procedure MyGlobalErrorHandler(const ARequest: THorseRequest; const AResponse: THorseResponse; const AException: Exception);
begin
  // Log the exception to a file or an external service:
  WriteLn('Internal error detected: ' + AException.Message);

  // Return a standardized response to the client:
  AResponse
    .Send('{"error": "Internal Application Error"}')
    .Status(THTTPStatus.InternalServerError);
end;

begin
  THorse.OnError(MyGlobalErrorHandler);

  THorse.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
    begin
      raise Exception.Create('An unexpected error happened!');
    end);

  THorse.Listen(9000);
end.
```

Rules of `OnError`:

- Framework control exceptions — `EHorseCallbackInterrupted` and `EHorseException` — are processed by the internal flow and **do not** trigger `OnError`.
- If the handler itself raises an exception, the framework answers with a generic `500`, without leaking details.
- Without a registered `OnError`, an unhandled exception becomes a generic `500 Internal Server Error` (`Internal Application Error`) — the original message is **not** sent to the client.

For business errors with a status and a JSON body, prefer raising `EHorseException` directly in the handler or using the [Handle Exception](handle-exception.md) middleware.

## When to write a middleware — and when not to

- **Cross-cutting concern, valid for many routes** → middleware (auth, log, CORS, body parsing).
- **Logic specific to one resource** → handler or controller method.
- **Logic for a few routes inside a group** → middleware in the group scope (`THorse.Group.Use(...)`).

If you repeat the same lines at the start of every handler, that is a middleware. The complete authoring guide — provider neutrality, thread safety, Boss packaging, and tests — is in [Writing middlewares](writing-middlewares.md).

## ⚠️ Common pitfalls

| Symptom | Likely cause |
| ------- | -------------- |
| Handler runs twice | `Next()` called twice in the same middleware. |
| Handler never runs | You forgot `Next()` and also did not send a response — the request stays unanswered until the timeout. |
| Middleware headers do not show up | The middleware called `Next()` *before* setting the header; the response was already sent. Set headers before `Next()` or use `try/finally`. |
| Different order than expected | Middleware registered late, after some routes. Register all middlewares before the routes. |
| `EHorseCallbackInterrupted` shows up as an error in the log | A generic `on E: Exception` somewhere is catching the control exception. Catch `EHorseCallbackInterrupted` *before* the generic handler — or, better, do not catch it. |

## See also

- [Writing middlewares](writing-middlewares.md) — the authoring side: skeleton, configuration, thread safety, tests, and publishing on Boss.
- [Middlewares](middlewares.md) — the catalog of official and community middlewares (`Jhonson`, `CORS`, `JWT`, `Handle Exception`...).
- [Routing](../routing.md) — how `THorse.Use` differs from `THorse.Get/Post/...`.

--8<-- "includes/abbreviations.md"
