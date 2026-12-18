# Database connection pooling

This guide shows how to configure and manage database connections safely in multithreaded Horse applications — and why sharing a connection between requests is the most serious mistake you can make on this topic.

> **Version:** Horse 3.3.16.

## The golden rule

Horse serves each HTTP request on a separate thread. Because of that:

> **NEVER share a database connection component (such as a global/static `TFDConnection` or `TUniConnection`) between requests.**
>
> Sharing the same connection instance causes race conditions, memory corruption, and the dreaded Access Violations.

The architecture rule is simple: **each request thread gets its own connection instance** (or takes an active connection from a thread-safe connection pool) and releases it immediately after the response completes.

## Connection pooling with FireDAC

FireDAC has a robust connection pool manager. The flow has two phases: define the pool once, at bootstrap, and obtain one connection per request in the handler.

### Phase A: global pool definition (bootstrap)

Configure the connection definition in the `.dpr` or in the application startup class, using `TFDManager`:

```pascal
uses
  FireDAC.Stan.Intf, FireDAC.Phys.PG, FireDAC.Comp.Client, System.Classes;

procedure SetupConnectionPool;
var
  LParams: TStrings;
begin
  LParams := TStringList.Create;
  try
    LParams.Values['DriverID'] := 'PG'; // PostgreSQL example
    LParams.Values['Server'] := 'localhost';
    LParams.Values['Database'] := 'minha_api_db';
    LParams.Values['User_Name'] := 'postgres';
    LParams.Values['Password'] := 'segredo';

    // CRITICAL: enables connection pooling
    LParams.Values['Pooled'] := 'True';

    // Pool size limits
    LParams.Values['POOL_MaximumItems'] := '50';
    LParams.Values['POOL_CleanupTimeout'] := '30000'; // 30s

    // Registers the definition in the global manager
    FDManager.AddConnectionDef('MyPooledPGDef', 'PG', LParams);
  finally
    LParams.Free;
  end;
end;
```

`Pooled=True` is what turns the definition into a pool: without it, each `TFDConnection` opens a new physical connection. `POOL_MaximumItems` limits how many physical connections the pool keeps; above that limit, new requests wait for a connection to be returned.

### Phase B: use in the route handler

In the handler, create the connection locally and point it at the pool definition. FireDAC manages the acquisition and the safe return to the pool when the connection is destroyed:

```pascal
procedure GetUsuariosHandler(Req: THorseRequest; Res: THorseResponse; Next: TProc);
var
  LConnection: TFDConnection;
  LQuery: TFDQuery;
begin
  LConnection := TFDConnection.Create(nil);
  LQuery := TFDQuery.Create(nil);
  try
    // References the pooled connection: pulls a connection from the pool instantly
    LConnection.ConnectionDefName := 'MyPooledPGDef';
    LConnection.Connected := True;

    LQuery.Connection := LConnection;
    LQuery.SQL.Text := 'SELECT id, nome FROM usuarios';
    LQuery.Open;

    Res.Send(LQuery.ToJSONArray); // Jhonson takes care of sending the JSON
  finally
    LQuery.Free;
    LConnection.Free; // frees and returns the connection to the pool automatically
  end;
end;
```

Freeing the connection **does not close the physical connection** — it returns it to the pool. That is the mechanism that makes the pool cheap: opening a physical connection is expensive; reusing one is not.

## Connection pooling with UniDAC (Devart)

With Devart UniDAC, pooling is configured directly in the connection class options:

```pascal
procedure GetClientesUniDACHandler(Req: THorseRequest; Res: THorseResponse; Next: TProc);
var
  LConnection: TUniConnection;
  LQuery: TUniQuery;
begin
  LConnection := TUniConnection.Create(nil);
  LQuery := TUniQuery.Create(nil);
  try
    LConnection.ProviderName := 'PostgreSQL';
    LConnection.Server := 'localhost';
    LConnection.Database := 'minha_api_db';
    LConnection.Username := 'postgres';
    LConnection.Password := 'segredo';

    // Configures and enables connection pooling
    LConnection.Pooling := True;
    LConnection.PoolingOptions.MaxPoolSize := 50;
    LConnection.PoolingOptions.ConnectionLifetime := 60; // seconds

    LConnection.Connect; // takes an active connection or creates a new one, if below the limit

    LQuery.Connection := LConnection;
    LQuery.SQL.Text := 'SELECT id, razao_social FROM clientes';
    LQuery.Open;

    Res.Send(LQuery.ToJSONArray);
  finally
    LQuery.Free;
    LConnection.Disconnect; // releases the connection, keeping it available in the UniDAC pool
    LConnection.Free;
  end;
end;
```

Note the difference from FireDAC: in UniDAC the explicit `Disconnect` returns the connection to the pool before `Free`. Without it, the connection is also released in `Free`, but `Disconnect` makes the intent explicit in the code.

## Integration with `Req.Services`

For clean architectures based on dependency injection, Horse provides a container scoped to each request. The connection is created on demand (lazy) and freed automatically at the end of the request — no `try/finally` in the handler.

### Step 1: register the connection in the request scope

Use a middleware (or the `onRequest` hook) to inject the connection into the service container:

```pascal
THorse.Use(
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  var
    LConnection: TFDConnection;
  begin
    LConnection := TFDConnection.Create(nil);
    LConnection.ConnectionDefName := 'MyPooledPGDef';

    // Injects the connection into the service container.
    // It will be destroyed automatically by Horse at the end of the request!
    Req.Services.Add(TFDConnection, LConnection);
    Next;
  end
);
```

### Step 2: resolve the connection in Controllers

In Controllers or business rules, resolve the dependency without creating it manually:

```pascal
procedure GetRelatorioHandler(Req: THorseRequest; Res: THorseResponse; Next: TProc);
var
  LConnection: TFDConnection;
  LQuery: TFDQuery;
begin
  // Gets the connection injected at the start of the request
  LConnection := Req.Services.Resolve(TFDConnection) as TFDConnection;

  LQuery := TFDQuery.Create(nil);
  try
    LQuery.Connection := LConnection;
    LQuery.SQL.Text := 'SELECT * FROM vendas';
    LQuery.Open;
    Res.Send(LQuery.ToJSONArray);
  finally
    LQuery.Free;
    // DO NOT free LConnection here! Horse manages it and will free it at the end of the request.
  end;
end;
```

Details of this design:

- **The container key is the class** (`TFDConnection`). `Resolve` returns `nil` if nothing was registered — check before using it when the registration middleware is conditional.
- **Ownership belongs to the container** (`Add` with `AOwns = True`, the default). Horse frees the connection at the end of the request. Freeing it in the handler would cause a *double free*.
- **The injected connection is still one instance per request.** The pool sits underneath (the `MyPooledPGDef` definition); `Req.Services` only organizes who creates and who destroys. The golden rule still applies: no global connection.

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Shared global `TFDConnection` | Intermittent Access Violation under load | One connection per request, via pool |
| Missing `Pooled` in the definition | Each request opens a new physical connection; slowness and connection exhaustion on the database | `LParams.Values['Pooled'] := 'True'` |
| Freeing the injected connection in the handler | *Double free* / Access Violation at the end of the request | Do not free what `Req.Services` owns |
| Pool too small (`POOL_MaximumItems`) | Requests waiting for a connection; high latency under load | Size the pool for the real concurrency |

## Next steps

- [Dependency injection](dependency-injection.md) — `Req.Services` reference (`Add`, `AddFactory`, `Resolve`).
- [Architecture patterns](architecture-patterns.md) — where the Repository and the Service fit in the project structure.
- [Graceful shutdown](graceful-shutdown.md) — what happens to in-flight requests when the server stops.

--8<-- "includes/abbreviations.md"
