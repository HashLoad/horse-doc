# Injeção de dependência

A injeção de dependência contextual do Horse gerencia o ciclo de vida de instâncias de serviço acopladas ao ciclo de vida da requisição HTTP ativa, através da propriedade `Req.Services`. Cada requisição tem seu próprio contêiner de serviços: registrar um serviço nele garante isolamento de estado entre requisições concorrentes e o descarte automático dos recursos ao fim do pipeline de roteamento — sem `try..finally` dentro dos handlers e sem vazamento de memória.

O contêiner é o `THorseRequestContext` (veja a referência em [THorseRequest](../api/request.md)). Ele é criado sob demanda no primeiro acesso a `Req.Services` e destruído junto com a requisição.

## Ciclo de vida

1. A requisição começa; `Req.Services` é inicializado sob demanda no primeiro acesso.
2. Um middleware ou handler registra serviços com `Add` ou `AddFactory`.
3. Qualquer handler posterior da mesma requisição resolve os serviços com `Resolve`.
4. O pipeline termina; o contêiner é destruído e todas as instâncias das quais ele é dono são liberadas automaticamente.

Serviços registrados numa requisição nunca são visíveis em outra requisição. Se você precisa de um objeto compartilhado entre todas as requisições (um pool de conexões, por exemplo), registre-o com `AOwns = False` — veja [abaixo](#compartilhando-uma-instancia-entre-requisicoes) — ou use um campo global gerenciado por você.

## Registrando serviços

### 1. Instância direta: Add

Registra uma instância já criada no contexto da requisição. Por padrão, o contêiner assume a posse do objeto e o destrói automaticamente ao fim da requisição.

```delphi
Req.Services.Add(TMyService, TMyService.Create);
```

Assinatura:

```delphi
procedure THorseRequestContext.Add(const AClass: TClass; const AInstance: TObject; const AOwns: Boolean = True);
```

A chave de registro é o nome da classe (`ClassName`): cada classe pode ter **uma** instância registrada por requisição.

### 2. Fábrica lazy: AddFactory

Registra uma fábrica que define como criar o serviço sob demanda (*lazy loading*). O serviço só é instanciado fisicamente no momento em que é resolvido (na chamada a `Resolve`). Depois de criado, fica em cache no contexto da requisição e é destruído automaticamente quando a requisição termina.

```delphi
Req.Services.AddFactory(TMyService,
  function: TObject
  begin
    Result := TMyService.Create('Lazy');
  end);
```

Assinatura:

```delphi
procedure THorseRequestContext.AddFactory(const AClass: TClass; const AFactory: THorseServiceFactory);
```

Use `AddFactory` quando a criação do serviço for cara e nem todas as rotas precisarem dele — por exemplo, um repositório que só algumas rotas usam, ou um cliente HTTP criado apenas quando a rota o exige.

| | `Add` | `AddFactory` |
|---|---|---|
| Quando o objeto é criado | Imediatamente, na chamada | Somente no primeiro `Resolve` |
| Posse e descarte | Automático ao fim do request (salvo `AOwns = False`) | Automático ao fim do request |
| Uso típico | Serviço barato, sempre necessário | Serviço caro, usado às vezes |

## Resolvendo serviços

```delphi
LService := TMyService(Req.Services.Resolve(TMyService));
```

`Resolve` devolve `TObject`, por isso o *cast* para o tipo do serviço é necessário. O padrão recomendado é registrar o serviço num middleware no início da rota e resolvê-lo no handler:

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

Note que `THorse.Get` aceita mais de um callback: o primeiro registra o serviço e chama `Next`, o segundo é o handler que o usa.

## Exemplo completo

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
  // Rota 1: injeção direta de instância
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

  // Rota 2: fábrica lazy (lazy loading)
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
      // A fábrica só executa e o serviço só é instanciado na linha abaixo!
      LService := TMyService(Req.Services.Resolve(TMyService));
      Res.Send(LService.GetMessage);
    end);

  THorse.Listen(9000);
end.
```

Ao executar, o console mostra cada serviço sendo instanciado e destruído — o `Destroy` com "(Automatically cleaned up)" confirma o descarte automático ao fim da requisição. O sample correspondente está em `samples/delphi/console_dependency_injection` (Delphi) e `samples/lazarus/console_dependency_injection` (Lazarus).

## Compartilhando uma instância entre requisições

O terceiro parâmetro de `Add` controla a posse:

```delphi
// A instância pertence ao chamador: o contêiner NÃO a destrói no fim do request.
Req.Services.Add(TMySharedPool, MySharedPool, False);
```

Use `AOwns = False` para objetos de vida longa que você gerencia — um pool de conexões, um cliente HTTP compartilhado, um cache. Nesse caso, **você** é responsável por liberar o objeto quando a aplicação encerrar; o contêiner apenas o disponibiliza via `Resolve` durante a requisição.

Nunca registre com `AOwns = True` (o padrão) um objeto que outra parte do código também vai liberar: ele seria destruído duas vezes.

## Armadilhas

- **Uma instância por classe e por requisição.** Como a chave é o `ClassName`, não é possível registrar duas instâncias da mesma classe no mesmo request. Se precisar de duas implementações, registre-as por classes diferentes (por exemplo, duas subclasses) ou resolva por interface — veja [Padrões de arquitetura](architecture-patterns.md).
- **Não compartilhe conexões de banco entre requisições.** Uma conexão registrada com `AOwns = False` e compartilhada por requests concorrentes não é segura para uso simultâneo. O padrão correto é um *pool* (o pool é compartilhado; a conexão retirada dele pertence a uma única requisição). Veja [Pool de conexões de banco de dados](database-pooling.md).
- **Não guarde `Req.Services` para depois.** O contêiner morre com a requisição; qualquer referência guardada fora do handler aponta para um objeto destruído.

## Veja também

- [Pool de conexões de banco de dados](database-pooling.md) — pool via `Req.Services`
- [Padrões de arquitetura](architecture-patterns.md) — Controllers, Services e Repositories com DI por request
- [THorseRequest](../api/request.md) — referência da propriedade `Services`

--8<-- "includes/abbreviations.md"
