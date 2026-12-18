# Dependency injection

Horse's contextual dependency injection manages the lifecycle of service instances bound to the lifecycle of the active HTTP request, through the `Req.Services` property. Each request has its own service container: registering a service in it guarantees state isolation between concurrent requests and automatic disposal of resources at the end of the routing pipeline — no `try..finally` inside handlers and no memory leaks.

The container is `THorseRequestContext` (see the reference in [THorseRequest](../api/request.md)). It is created on demand on the first access to `Req.Services` and destroyed together with the request.

## Lifecycle

1. The request starts; `Req.Services` is lazily initialized on first access.
2. A middleware or handler registers services with `Add` or `AddFactory`.
3. Any later handler in the same request resolves the services with `Resolve`.
4. The pipeline ends; the container is destroyed and every instance it owns is freed automatically.

Services registered in one request are never visible in another request. If you need an object shared by all requests (a connection pool, for example), register it with `AOwns = False` — see [below](#sharing-one-instance-between-requests) — or use a global field managed by yourself.

## Registering services

### 1. Direct instance: Add

Registers an already created instance in the request's context. By default, the container takes ownership of the object and destroys it automatically at the end of the request.

```delphi
Req.Services.Add(TMyService, TMyService.Create);
```

Signature:

```delphi
procedure THorseRequestContext.Add(const AClass: TClass; const AInstance: TObject; const AOwns: Boolean = True);
```

The registration key is the class name (`ClassName`): each class can have **one** registered instance per request.

### 2. Lazy factory: AddFactory

Registers a factory that defines how to create the service on demand (*lazy loading*). The service is only physically instantiated at the moment it is resolved (when `Resolve` is called). Once created, it is cached in the request's context and destroyed automatically when the request ends.

```delphi
Req.Services.AddFactory(TMyService,
  function: TObject
  begin
    Result := TMyService.Create('Lazy');
  end);
```

Signature:

```delphi
procedure THorseRequestContext.AddFactory(const AClass: TClass; const AFactory: THorseServiceFactory);
```

Use `AddFactory` when creating the service is expensive and not every route needs it — for example, a repository only some routes use, or an HTTP client created only when the route requires it.

| | `Add` | `AddFactory` |
|---|---|---|
| When the object is created | Immediately, at the call | Only on the first `Resolve` |
| Ownership and disposal | Automatic at the end of the request (unless `AOwns = False`) | Automatic at the end of the request |
| Typical use | Cheap service, always needed | Expensive service, sometimes used |

## Resolving services

```delphi
LService := TMyService(Req.Services.Resolve(TMyService));
```

`Resolve` returns `TObject`, so a cast to the service type is required. The recommended pattern is to register the service in a middleware at the start of the route and resolve it in the handler:

```delphi
THorse.Get('/resolve',
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  var
    LService: TMyService;
  begin
    LService := TMyService.Create('Direct');
    Req.Services.Add(TMyService, LService);
    Next();
  end,
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  var
    LService: TMyService;
  begin
    LService := TMyService(Req.Services.Resolve(TMyService));
    Res.Send(LService.GetMessage);
  end);
```

Note that `THorse.Get` accepts more than one callback: the first registers the service and calls `Next`, the second is the handler that uses it.

## Complete example

```delphi
program ConsoleDependencyInjection;

{$APPTYPE CONSOLE}

uses
  Horse, Horse.Commons, System.SysUtils;

type
  TMyService = class
  private
    FId: string;
  public
    constructor Create(const AId: string);
    destructor Destroy; override;
    function GetMessage: string;
  end;

{ TMyService }

constructor TMyService.Create(const AId: string);
begin
  inherited Create;
  FId := AId;
  Writeln(Format('[TMyService] Instantiated with ID: %s', [FId]));
end;

destructor TMyService.Destroy;
begin
  Writeln(Format('[TMyService] Destroyed with ID: %s (Automatically cleaned up)', [FId]));
  inherited Destroy;
end;

function TMyService.GetMessage: string;
begin
  Result := 'Hello from a Contextual Service! ID: ' + FId;
end;

begin
  // Route 1: direct instance injection
  THorse.Get('/resolve',
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
    var
      LService: TMyService;
    begin
      LService := TMyService.Create('Direct');
      Req.Services.Add(TMyService, LService);
      Next();
    end,
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
    var
      LService: TMyService;
    begin
      LService := TMyService(Req.Services.Resolve(TMyService));
      Res.Send(LService.GetMessage);
    end);

  // Route 2: lazy factory (lazy loading)
  THorse.Get('/lazy',
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
    begin
      Req.Services.AddFactory(TMyService,
        function: TObject
        begin
          Result := TMyService.Create('Lazy');
        end);
      Next();
    end,
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
    var
      LService: TMyService;
    begin
      // The factory only runs and the service is only instantiated on the line below!
      LService := TMyService(Req.Services.Resolve(TMyService));
      Res.Send(LService.GetMessage);
    end);

  THorse.Listen(9000);
end.
```

When run, the console shows each service being instantiated and destroyed — the `Destroy` with "(Automatically cleaned up)" confirms the automatic disposal at the end of the request. The matching sample is in `samples/delphi/console_dependency_injection` (Delphi) and `samples/lazarus/console_dependency_injection` (Lazarus).

## Sharing one instance between requests

The third parameter of `Add` controls ownership:

```delphi
// The instance belongs to the caller: the container does NOT destroy it at the end of the request.
Req.Services.Add(TMySharedPool, MySharedPool, False);
```

Use `AOwns = False` for long-lived objects you manage yourself — a connection pool, a shared HTTP client, a cache. In that case, **you** are responsible for freeing the object when the application shuts down; the container only makes it available via `Resolve` during the request.

Never register with `AOwns = True` (the default) an object that another part of the code will also free: it would be destroyed twice.

## Pitfalls

- **One instance per class per request.** Because the key is the `ClassName`, you cannot register two instances of the same class in the same request. If you need two implementations, register them under different classes (for example, two subclasses) or resolve by interface — see [Architecture patterns](architecture-patterns.md).
- **Do not share database connections between requests.** A connection registered with `AOwns = False` and shared by concurrent requests is not safe for simultaneous use. The correct pattern is a *pool* (the pool is shared; the connection checked out of it belongs to a single request). See [Database connection pooling](database-pooling.md).
- **Do not keep `Req.Services` around.** The container dies with the request; any reference kept outside the handler points to a destroyed object.

## See also

- [Database connection pooling](database-pooling.md) — pools via `Req.Services`
- [Architecture patterns](architecture-patterns.md) — Controllers, Services and Repositories with per-request DI
- [THorseRequest](../api/request.md) — reference for the `Services` property

--8<-- "includes/abbreviations.md"
