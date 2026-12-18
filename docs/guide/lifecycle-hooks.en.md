# Lifecycle hooks

Horse *lifecycle hooks* are standardized, guaranteed extension points throughout the lifecycle of an HTTP request — and of the server itself. Unlike an ordinary middleware, a hook runs at a precise architectural phase: you intercept and manipulate request or response data without depending on the ordering of middlewares in the `Next` chain.

There are two groups of hooks:

- **Request hooks** — run at fixed phases of each request's pipeline (`onRequest`, `preParsing`, `preValidation`, `onSend`, `onResponse`).
- **Server hooks** — run when the HTTP socket starts and stops (`BeforeListen`, `AfterListen`, `BeforeStop`, `AfterStop`).

Request hooks are registered on the `THorse` facade (global) or on a `THorseInstance` (isolated per port); server hooks work the same way. The normative reference for the signatures is in [THorseInstance](../api/instance.md) and [THorse](../api/thorse.md).

## The lifecycle of a request

When an HTTP request reaches the server, the pipeline follows this sequence:

```mermaid
sequenceDiagram
    autonumber
    participant Client as Client
    participant Core as Horse Core
    participant Router as Router
    Client->>Core: HTTP Request
    Note over Core: Phase 1: onRequest
    Core->>Core: Global onRequest hooks
    Note over Core: Phase 2: preParsing
    Core->>Core: Global preParsing hooks
    Core->>Router: Resolve the route
    Note over Router: Phase 3: preValidation
    Router->>Router: preValidation hooks (before the endpoint)
    Router->>Router: Route middlewares and handler
    Router->>Router: Res.Send(payload)
    Note over Router: Phase 4: onSend
    Router->>Router: onSend hooks (modify the payload)
    Router->>Client: HTTP Response
    Note over Core: Phase 5: onResponse (guaranteed in finally)
    Core->>Core: onResponse hooks (audit/cleanup)
```

| Phase | Hook | When it runs |
|---|---|---|
| 1 | `onRequest` | At the very start of handling, **before routing** |
| 2 | `preParsing` | After `onRequest`, **before** any body-parsing middleware (such as Jhonson) |
| 3 | `preValidation` | After the route is resolved, **before** the first route middleware or the handler |
| 4 | `onSend` | When `Res.Send` is called, before the payload is written to the socket |
| 5 | `onResponse` | At the exit of the lifecycle, **always** — guaranteed by a `try..finally` |

## 1. onRequest — entry phase

The `onRequest` hook runs at the very beginning of request handling, before routing and before any route path checks.

- **Signature:** `THorseCallback`
- **Use cases:** simple firewalls (WAF) or IP blacklisting; fast global validation that should not pay the price of a router lookup; injecting headers early in the request.

```delphi
THorse.AddOnRequest(
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  begin
    // Block requests without the corporate ID header
    if Req.Headers['X-Corporate-ID'] = '' then
      Res.Send('Unauthorized').Status(THTTPStatus.Unauthorized)
    else
      Next; // Continue to the next phase
  end);
```

If the hook does not call `Next`, the pipeline stops there: the response sent by the hook is the request's final response.

## 2. preParsing — raw payload phase

The `preParsing` hook runs after `onRequest`, but before any body-parsing middleware (such as Jhonson) reads or interprets `Req.Body`.

- **Signature:** `THorseCallback`
- **Use cases:** decrypting the incoming payload so downstream JSON middlewares see clean JSON; decompressing custom input compression formats.

```delphi
THorse.AddPreParsing(
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  var
    RawEncrypted, DecryptedJSON: string;
  begin
    // Decrypt the raw body before it is parsed as JSON
    RawEncrypted := Req.Body;
    DecryptedJSON := MyCryptoHelper.Decrypt(RawEncrypted);
    Req.Body(DecryptedJSON); // Replace the request body
    Next;
  end);
```

## 3. preValidation — rules phase

The `preValidation` hook runs once the active route is resolved, but before the first route-level middleware or the endpoint handler executes.

- **Signature:** `THorseCallback`
- **Use cases:** declarative validation (such as DTO schema validation); validating permissions and authentication tokens specific to the active route.

```delphi
THorse.AddPreValidation(
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  begin
    // Route-specific token validation
    if not IsTokenValidForRoute(Req.MatchedRoute, Req.Headers['Authorization']) then
      Res.Send('Forbidden').Status(THTTPStatus.Forbidden)
    else
      Next;
  end);
```

`Req.MatchedRoute` holds the resolved route (for example, `/users/:id`), which lets you apply per-route rules without repeating the logic in every handler. See also [THorseRequest](../api/request.md).

## 4. onSend — send phase

The `onSend` hook intercepts calls to `Res.Send(string)` and `Res.Send(TBytes)` right before the payload is physically written to the socket. It lets you modify the response body "in transit".

- **Signatures:**
  - `THorseOnSendString = reference to procedure(const ARequest: THorseRequest; const AResponse: THorseResponse; var AContent: string);`
  - `THorseOnSendBytes = reference to procedure(const ARequest: THorseRequest; const AResponse: THorseResponse; var AContent: TBytes);`
- **Use cases:** automatically encrypting outgoing responses; appending digital signatures or watermarks to the payload before sending.

```delphi
// Intercepts Res.Send(string)
THorse.AddOnSend(
  procedure(const Req: THorseRequest; const Res: THorseResponse; var AContent: string)
  begin
    // Encrypt the outgoing JSON response transparently before sending it to the client
    AContent := MyCryptoHelper.Encrypt(AContent);
  end);

// Intercepts Res.Send(TBytes)
THorse.AddOnSend(
  procedure(const Req: THorseRequest; const Res: THorseResponse; var AContent: TBytes)
  begin
    AContent := MyCryptoHelper.EncryptBytes(AContent);
  end);
```

`onSend` receives no `Next`: it is a filter over the content, not a step in the middleware chain. The two overloads are independent — register the string one, the bytes one, or both, depending on what your routes send.

## 5. onResponse — exit phase (guaranteed)

The `onResponse` hook runs at the very exit of the request lifecycle. It is wrapped in a `try..finally` block at the provider's transport layer, which guarantees that it **always runs**, regardless of controller exceptions (such as access violations or database errors).

- **Signature:** `THorseCallback`
- **Use cases:** request auditing (logging the final physical HTTP status code); collecting performance metrics (telemetry/OpenTelemetry); request-scoped resource cleanup (releasing database connections or transaction scopes allocated for the current thread).

```delphi
THorse.AddOnResponse(
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  begin
    try
      // Always close/release the database connection opened for this specific thread
      ReleaseConnectionForCurrentThread;
    finally
      Next;
    end;
  end);
```

Because `onResponse` always runs, it is the right place for cleanup that must not be skipped — unlike an ordinary middleware, which can be bypassed if the chain is interrupted before it. To measure per-request latency, prefer the native telemetry hook; see [Telemetry](telemetry.md).

## Sharing state between hooks: Req.State

All hooks run in the context of the worker thread handling the active request. To pass state from one hook to another (or to the handler), use the `Req.State` dictionary, which is safe to share between the hooks of the same request:

```delphi
type
  TRequestTrace = class
    RequestId: string;
  end;

// In onRequest: create the state
THorse.AddOnRequest(
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  var
    LTrace: TRequestTrace;
  begin
    LTrace := TRequestTrace.Create;
    LTrace.RequestId := TGUID.NewGuid.ToString;
    Req.State.Add('trace', LTrace);
    Next;
  end);

// In onResponse: read the state
THorse.AddOnResponse(
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  var
    LTrace: TRequestTrace;
  begin
    try
      LTrace := TRequestTrace(Req.State['trace']);
      Writeln(Format('[%s] %s %s -> %d',
        [LTrace.RequestId, Req.Method, Req.PathInfo, Res.Status]));
    finally
      Next;
    end;
  end);
```

`Req.State` is a `TObjectDictionary<string, TObject>` attached to the request. The full reference is in [THorseRequest](../api/request.md).

## Server hooks: BeforeListen, AfterListen, BeforeStop, AfterStop

Server lifecycle hooks intercept the startup and shutdown of the physical HTTP socket server. They are registered globally on the `THorse` facade or locally on a `THorseInstance`.

| Hook | Phase | Typical use |
|---|---|---|
| `BeforeListen` | Right before the socket listener starts | Validating host configuration, starting database pools, pre-warming caches |
| `AfterListen` | Right after the server starts listening | Logging startup success, announcing the port to registry/discovery services |
| `BeforeStop` | Right before the socket listener closes | Starting the shutdown sequence, telling the load balancer to remove the node |
| `AfterStop` | Right after the server has fully stopped | Cleaning up global database pools, releasing memory or IPC locks |

### The correct signature (the one in the code)

```delphi
// Delphi
THorseServerLifecycleProc = reference to procedure(const AInstance: THorseInstance);
THorseServerLifecycleMethod = procedure(const AInstance: THorseInstance) of object;

// FPC/Lazarus
THorseServerLifecycleProc = procedure(const AInstance: THorseInstance);
THorseServerLifecycleMethod = procedure(const AInstance: THorseInstance) of object;
```

The callback receives the **server instance** (`THorseInstance`), from which you can read `Port`, `Host` and `Running`. Example:

```delphi
THorse.AddOnBeforeListen(
  procedure(const AInstance: THorseInstance)
  begin
    if Assigned(AInstance) then
      Writeln('Server is starting up on port ' + AInstance.Port.ToString);
  end);

THorse.AddOnAfterListen(
  procedure(const AInstance: THorseInstance)
  begin
    Writeln('Server physical socket is listening. Accepting connections...');
  end);

THorse.AddOnBeforeStop(
  procedure(const AInstance: THorseInstance)
  begin
    if Assigned(AInstance) then
      Writeln('Initiating shutdown sequence for port ' + AInstance.Port.ToString);
  end);

THorse.AddOnAfterStop(
  procedure(const AInstance: THorseInstance)
  begin
    Writeln('Physical server has stopped. Socket released.');
  end);
```

> **Warning — divergence between the core documentation and the code.**
> The core's `doc/lifecycle-hooks.md` documents these hooks as
> `THorseServerLifecycleProc = reference to procedure(APort: Integer)`, with examples
> that use `APort.ToString`. **That signature does not exist in the code, and the
> core doc's example does not compile.** The real signature, in
> `src/Horse.Instance.pas`, receives `const AInstance: THorseInstance` — that is
> the one documented on this page. The core's
> `samples/delphi/console_lifecycle_hooks` sample also uses the old signature.
> Maintainers: fix `doc/lifecycle-hooks.md` and the sample, or revert the
> signature in the code to the documented one.

There is one more implementation detail worth knowing: the global triggers (`THorseProviderAbstract.TriggerGlobal*`) invoke the callbacks with `nil`, while an instance's triggers pass the instance itself (`Self`). That is why the example above tests `Assigned(AInstance)` before reading `AInstance.Port`. If you need the port for certain, register the hook on the instance (`LInstance.AddOnBeforeListen(...)`) instead of on the facade — see [Multiple instances](multi-instance.md).

### Object method (instead of an anonymous procedure)

Each server hook has an overload that accepts an object method, useful for classes that manage the server lifecycle:

```delphi
type
  TServerLifecycle = class
    procedure OnBeforeListen(const AInstance: THorseInstance);
  end;

var
  LLifecycle: TServerLifecycle;
begin
  LLifecycle := TServerLifecycle.Create;
  THorse.AddOnBeforeListen(LLifecycle.OnBeforeListen);
end;
```

In FPC/Lazarus, where there are no anonymous procedures, server hooks are plain procedures (or object methods) with the same signature — `procedure(const AInstance: THorseInstance)`.

## Removing hooks

`THorseCore.ResetHooks` removes all registered request hooks (useful in tests, to isolate global state between cases). There is no documented equivalent reset for server hooks — register them once, at application startup.

## Complete example

The `samples/delphi/console_lifecycle_hooks` (Delphi) and `samples/lazarus/console_lifecycle_hooks` (Lazarus) samples show all five request hooks and all four server hooks running in real time, with a `/ping` route to trigger them. Note that the Delphi sample, in version 3.3.16, still uses the old `procedure(APort: Integer)` signature in the server hooks — use the signature on this page (`const AInstance: THorseInstance`) in your own code.

## See also

- [Multiple instances](multi-instance.md) — per-instance server hooks, isolated by port
- [Graceful shutdown](graceful-shutdown.md) — `StopListenGraceful` and the `BeforeStop`/`AfterStop` hooks in practice
- [Telemetry](telemetry.md) — the native `AddOnTelemetry` hook for measuring latency
- [THorse](../api/thorse.md) and [THorseInstance](../api/instance.md) — normative reference for the registration methods

--8<-- "includes/abbreviations.md"
