# Architecture patterns

This guide shows how to structure large-scale Horse applications: split the code into layers, organize routes in Controllers, and decouple business rules with per-request dependency injection.

> **Version:** Horse 3.3.16.

## Suggested project structure

When every route and rule lives in the `.dpr`, the main file becomes an unreadable tangle. Split the application into logical layers:

```
MeuProjetoHorse/
├── bin/                       # Compiled executables
├── src/                       # Source code
│   ├── Controllers/           # Receive the HTTP Request and return the HTTP Response
│   ├── Services/              # Business rules and system logic
│   ├── Repositories/          # Persistence (SQL queries, FireDAC, etc.)
│   ├── Models/                # Entities and data mapping (classes or records)
│   └── Providers/             # Infrastructure (database, loggers, etc.)
├── tests/                     # Unit and integration tests
└── MeuProjeto.dpr             # Bootstrap and server startup
```

Each layer has a single responsibility: the Controller only translates HTTP into service calls; the Service only knows business rules; the Repository only knows the database. No layer knows HTTP details except the Controller.

## The Controller pattern

Avoid the massive use of anonymous methods (`procedure begin end`) in route declarations. Prefer dedicated Controller classes per domain, exposing normal methods and registering routes cleanly.

### Example: `src/Controllers/Controller.Usuarios.pas`

```pascal
unit Controller.Usuarios;

interface

uses
  Horse;

type
  TUsuarioController = class
  private
    class procedure GetUsuarios(Req: THorseRequest; Res: THorseResponse; Next: TProc);
    class procedure GetUsuarioPorId(Req: THorseRequest; Res: THorseResponse; Next: TProc);
  public
    class procedure Registry;
  end;

implementation

uses
  System.SysUtils, System.JSON;

{ TUsuarioController }

class procedure TUsuarioController.Registry;
begin
  // Registers the routes for this domain
  THorse.Get('/usuarios', GetUsuarios);
  THorse.Get('/usuarios/:id', GetUsuarioPorId);
end;

class procedure TUsuarioController.GetUsuarios(Req: THorseRequest; Res: THorseResponse; Next: TProc);
begin
  // Logic to fetch multiple users (delegating to the Service layer)
  Res.Send('{"usuarios": []}').ContentType('application/json');
end;

class procedure TUsuarioController.GetUsuarioPorId(Req: THorseRequest; Res: THorseResponse; Next: TProc);
var
  LId: string;
begin
  LId := Req.Params.Items['id'];
  Res.Send(Format('{"id": %s, "nome": "Usuario de Exemplo"}', [LId])).ContentType('application/json');
end;

end.
```

### The main `.dpr` file

In the main file, just load the global configuration and invoke each Controller's registration:

```pascal
program MeuProjeto;

{$APPTYPE CONSOLE}

uses
  Horse,
  Controller.Usuarios in 'src/Controllers/Controller.Usuarios.pas';

begin
  // 1. Global middlewares
  THorse.Use(CORS);

  // 2. Route/Controller registration
  TUsuarioController.Registry;

  // 3. Startup
  THorse.Listen(9000);
end;
```

The `Registry` method is a convention — a class method that registers the domain's routes. It keeps the `.dpr` short even when the API has dozens of domains: each new Controller is one `uses` entry and one `Registry` call.

## Dependency injection with request scope

Horse offers a DI container scoped to each request (`Req.Services`). It decouples the Controller from the concrete implementation of Services and Repositories. The full reference is in [Dependency injection](dependency-injection.md); here is the design applied to the Controller pattern.

### Step A: define the contract and the implementation

```pascal
type
  IEmailService = interface
    ['{E8F3C538-4A00-47F1-BEA3-0FE345B50A0E}']
    procedure Enviar(const ADestinatario, AAssunto, ACorpo: string);
  end;

  TEmailService = class(TInterfacedObject, IEmailService)
  public
    procedure Enviar(const ADestinatario, AAssunto, ACorpo: string);
  end;
```

### Step B: register via middleware

Register the dependency in the pipeline, directly or with an on-demand factory (*lazy loading*):

```pascal
begin
  THorse.Use(
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
    begin
      // Lazy loading: the instance is only created at Resolve time
      Req.Services.AddFactory(TEmailService,
        function: TObject
        begin
          Result := TEmailService.Create;
        end
      );
      Next;
    end
  );
end;
```

### Step C: resolve in the Controller

The Controller does not need to know which class implements the service — it resolves the dependency from the request and works with the interface:

```pascal
class procedure TUsuarioController.GetUsuarios(Req: THorseRequest; Res: THorseResponse; Next: TProc);
var
  LEmailService: IEmailService;
begin
  LEmailService := Req.Services.Resolve(TEmailService) as IEmailService;

  LEmailService.Enviar('cliente@email.com', 'Sua Conta', 'Olá!');

  Res.Send('{"status": "E-mail enviado"}');
end;
```

> **The container key is the concrete class.** `Req.Services.Add`, `AddFactory`, and `Resolve` take a `TClass` — the internal key is the `ClassName`. That is why registration and resolution use `TEmailService` (the class), and the cast to `IEmailService` happens at the point of use. The core's original documentation shows the example registering the interface directly; that form does not match the current API signature (`Horse.Core.Context.pas`) and must not be used.
>
> **Automatic memory management.** The container takes ownership of objects registered with `Add` or created via `AddFactory`. They are destroyed automatically and safely as soon as the response is sent — do not free the instance in the handler.

## Rules that apply at any project size

1. **A Controller never touches the database.** If a handler contains SQL, that logic belongs in a Repository called by a Service.
2. **A Service knows nothing about HTTP.** A Service receives parameters and returns data — never `THorseRequest` or `THorseResponse`. That way it can be tested without starting the server.
3. **One route, one named handler.** Inline anonymous methods are fine for `/ping` and prototypes; in production code, prefer Controller methods with names that say what they do.
4. **A database connection is never global.** Each request gets its own connection (or one from the pool) — see [Database connection pooling](database-pooling.md).
5. **Middleware registers dependencies; the Controller resolves them.** The registration middleware runs before the handlers and guarantees `Req.Services` is already populated when the Controller needs it.

## Next steps

- [Dependency injection](dependency-injection.md) — `Req.Services` reference (`Add`, `AddFactory`, `Resolve`).
- [Database connection pooling](database-pooling.md) — how the Repository obtains connections safely.
- [Request and response](request-response.md) — what the Controller can read from `Req` and return with `Res`.

--8<-- "includes/abbreviations.md"
