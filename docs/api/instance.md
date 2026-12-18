# THorseInstance

Referência normativa de `THorseInstance`: uma instância isolada do núcleo do Horse, com seu próprio roteador, middlewares, hooks e porta de escuta. Versão do Horse: **3.3.16**.

`THorseInstance` vive em `Horse.Instance.pas`. A fachada `THorse` delega para uma instância default; tudo o que `THorse` oferece como método `class` existe aqui como método de instância. Use `THorseInstance` quando precisar de **mais de um servidor no mesmo processo** (por exemplo, uma API pública e um painel de administração em portas diferentes). O guia narrativo está em [Múltiplas instâncias](../guide/multi-instance.md).

---

## Criação e ciclo de vida

```pascal
constructor Create; virtual;
destructor Destroy; override;

procedure Listen(const APort: Integer = 9000; const AHost: string = '0.0.0.0';
  const ACallbackListen: TProc = nil; const ACallbackStopListen: TProc = nil); overload;
procedure Listen(const APort: Integer; const ACallbackListen: TProc;
  const ACallbackStopListen: TProc = nil); overload;
procedure Listen(const AHost: string; const ACallbackListen: TProc = nil;
  const ACallbackStopListen: TProc = nil); overload;
procedure Listen(const ACallbackListen: TProc; const ACallbackStopListen: TProc = nil); overload;
procedure StopListen;
procedure StopListenGraceful(const ATimeoutMS: Integer = 5000);

property Host: string read FHost write FHost;
property Port: Integer read FPort write FPort;
property Running: Boolean read FRunning write FRunning;
property ErrorHandler: THorseOnError read FOnError;
```

### Listen

```pascal
procedure Listen(const APort: Integer = 9000; const AHost: string = '0.0.0.0';
  const ACallbackListen: TProc = nil; const ACallbackStopListen: TProc = nil); overload;
```

Inicia a escuta na porta e host informados. Defaults: porta `9000`, host `0.0.0.0` (todas as interfaces). As outras três overloads são conveniências: só porta, só host ou só callbacks. `ACallbackListen` executa quando o listener sobe; `ACallbackStopListen`, quando ele para.

**Bloqueio:** em um programa de console, `Listen` bloqueia a thread chamadora enquanto o servidor estiver no ar, porque a variável global `IsConsole` do RTL (`System.IsConsole`) é `True`. Para subir duas instâncias no mesmo processo sem criar threads manualmente, defina `IsConsole := False` antes de chamar `Listen` — o listener sobe em background e `Listen` retorna imediatamente. Em aplicações GUI (VCL/LCL) e serviços (Daemon), `IsConsole` já é `False` e `Listen` nunca bloqueia. `IsConsole` é uma variável do RTL, não um membro do Horse.

```pascal
var
  FPublicApi, FAdminPanel: THorseInstance;
begin
  IsConsole := False;

  FPublicApi := THorseInstance.Create;
  FPublicApi.Get('/ping', PingHandler);
  FPublicApi.Listen(9001);

  FAdminPanel := THorseInstance.Create;
  FAdminPanel.Get('/ping', AdminPingHandler);
  FAdminPanel.Listen(9002);

  Readln;
  FPublicApi.StopListen;
  FAdminPanel.StopListen;
end;
```

### StopListen / StopListenGraceful

```pascal
procedure StopListen;
procedure StopListenGraceful(const ATimeoutMS: Integer = 5000);
```

- `StopListen` para o listener imediatamente.
- `StopListenGraceful(ATimeoutMS)` marca a instância como em desligamento (`IsShuttingDown = True`, visível em `GetIsShuttingDown`), aguarda os requests ativos até `ATimeoutMS` milissegundos (default `5000`) e então para o listener. A implementação efetiva depende do provider: o provider **epoll não implementa** o desligamento gracioso — herda o comportamento base, que ignora o timeout e chama `StopListen` diretamente. Veja [Desligamento gracioso](../guide/graceful-shutdown.md).

### Host / Port / Running

```pascal
property Host: string read FHost write FHost;
property Port: Integer read FPort write FPort;
property Running: Boolean read FRunning write FRunning;
```

`Host` e `Port` podem ser definidos antes de `Listen` (ou passados a ele); `Running` indica se a instância está escutando. `Host`/`Port` refletem os valores configurados na instância, não necessariamente a porta efetiva quando o provider resolve o binding.

### ErrorHandler

```pascal
property ErrorHandler: THorseOnError read FOnError;
```

Handler de erro da instância. É uma propriedade **somente leitura**; para defini-la, use o método `OnError` (abaixo). Quando não há handler, exceções seguem o comportamento padrão descrito em [Erros e status HTTP](errors.md). `ErrorHandler` retorna `nil` quando nenhum handler foi registrado.

---

## Mesma superfície do THorseCore

`THorseInstance` oferece, como métodos de instância, toda a superfície de roteamento e middleware de `THorseCore` (documentada em [THorse](thorse.md) e [Roteador, grupos e rotas](routing.md)). Os métodos retornam a própria instância (fluente). As assinaturas são idênticas às da fachada, exceto pelo receptor:

**Verbos** — `Get`, `Post`, `Put`, `Patch`, `Delete`, `Head`, `Query`, `All`, cada um com overloads para callback completo (`THorseCallback`), callback só de request (`THorseCallbackRequest`), só de response (`THorseCallbackResponse`), request+response (`THorseCallbackRequestResponse`) e com middlewares locais (`array of THorseCallback` + callback final):

```pascal
function Get(const APath: string; const ACallback: THorseCallback): THorseInstance; overload;
function Get(const APath: string; const ACallback: THorseCallbackRequestResponse): THorseInstance; overload;
function Get(const APath: string; const ACallback: THorseCallbackRequest): THorseInstance; overload;
function Get(const APath: string; const ACallback: THorseCallbackResponse): THorseInstance; overload;
function Get(const APath: string; const AMiddlewares: array of THorseCallback;
  const ACallback: THorseCallback): THorseInstance; overload;
// ...idem para Post, Put, Patch, Delete, Head e All
```

**Middleware global e composição:**

```pascal
function Use(const ACallback: THorseCallback): THorseInstance; overload;
function Use(const APath: string; const ACallback: THorseCallback): THorseInstance; overload;
function Use(const ACallbacks: array of THorseCallback): THorseInstance; overload;
function Use(const APath: string; const ACallbacks: array of THorseCallback): THorseInstance; overload;
function Group: IHorseCoreGroup<THorseInstance>;
function Route(const APath: string): IHorseCoreRoute<THorseInstance>; overload;
function AddCallback(const ACallback: THorseCallback): THorseInstance; overload;
function AddCallbacks(const ACallbacks: TList<THorseCallback>): THorseInstance; overload;
function AddCallbacks(const ACallbacks: TArray<THorseCallback>): THorseInstance; overload;
```

**Hooks de request e telemetria** (mesma semântica dos hooks globais de `THorse`, mas restritos a esta instância):

```pascal
procedure AddOnRequest(const ACallback: THorseCallback);
procedure AddPreParsing(const ACallback: THorseCallback);
procedure AddPreValidation(const ACallback: THorseCallback);
procedure AddOnSend(const ACallback: THorseOnSendString); overload;
procedure AddOnSend(const ACallback: THorseOnSendBytes); overload;
procedure AddOnResponse(const ACallback: THorseCallback);
procedure AddOnTelemetry(const ACallback: THorseOnTelemetry);
procedure ResetHooks;
```

**Erro e estado:**

```pascal
procedure OnError(const ACallback: THorseOnError);
function HasOnError: Boolean;
procedure ExecuteOnError(const ARequest: THorseRequest; const AResponse: THorseResponse; const AException: Exception);
function GetActiveRequests: Integer;
function GetIsShuttingDown: Boolean;
procedure SetIsShuttingDown(const AValue: Boolean);
```

`OnError` define o handler de erro da instância (o que `ErrorHandler` expõe para leitura). `GetActiveRequests` retorna o número de requests em execução nesta instância. `GetIsShuttingDown`/`SetIsShuttingDown` leem e definem o flag de desligamento.

---

## IHorseStartup e UseStartup

```pascal
IHorseStartup = interface
  ['{8A9C128B-0B8A-4217-BA0E-A8FA98642289}']
  procedure Configure(const AInstance: THorseInstance);
end;

function UseStartup(const AStartup: IHorseStartup): THorseInstance;
```

`IHorseStartup` é o ponto de bootstrapping estruturado (estilo ASP.NET Core `Startup`): uma classe que recebe a instância em `Configure` e registra rotas, middlewares e hooks nela. `UseStartup` chama `Configure` imediatamente e retorna a instância (fluente), permitindo encadear `.Listen(9000)`.

**A assinatura canônica é `Configure(const AInstance: THorseInstance)`.** A documentação antiga do core mostrava os hooks de servidor com `procedure(APort: Integer)`; essa assinatura não existe no código e o exemplo correspondente não compila.

```pascal
type
  THorseStartup = class(TInterfacedObject, IHorseStartup)
  public
    procedure Configure(const AInstance: THorseInstance);
  end;

procedure THorseStartup.Configure(const AInstance: THorseInstance);
begin
  AInstance.AddOnBeforeListen(
    procedure(const AInst: THorseInstance)
    begin
      Writeln('Servidor sera iniciado na porta: ' + AInst.Port.ToString);
    end);

  AInstance.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse)
    begin
      Res.Send('pong');
    end);
end;

var
  LStartup: IHorseStartup;
begin
  LStartup := THorseStartup.Create;
  THorse.UseStartup(LStartup).Listen(9000);
end;
```

A mesma chamada existe na fachada: `THorse.UseStartup(const AStartup: IHorseStartup): THorse`. O sample do core é `samples/delphi/console_use_startup/ConsoleUseStartup.dpr`.

---

## Hooks de servidor (lifecycle)

```pascal
THorseServerLifecycleProc = reference to procedure(const AInstance: THorseInstance);   // Delphi
THorseServerLifecycleProc = procedure(const AInstance: THorseInstance);                 // FPC
THorseServerLifecycleMethod = procedure(const AInstance: THorseInstance) of object;

function AddOnBeforeListen(const ACallback: THorseServerLifecycleProc): THorseInstance; overload;
function AddOnAfterListen(const ACallback: THorseServerLifecycleProc): THorseInstance; overload;
function AddOnBeforeStop(const ACallback: THorseServerLifecycleProc): THorseInstance; overload;
function AddOnAfterStop(const ACallback: THorseServerLifecycleProc): THorseInstance; overload;

function AddOnBeforeListen(const ACallback: THorseServerLifecycleMethod): THorseInstance; overload;
function AddOnAfterListen(const ACallback: THorseServerLifecycleMethod): THorseInstance; overload;
function AddOnBeforeStop(const ACallback: THorseServerLifecycleMethod): THorseInstance; overload;
function AddOnAfterStop(const ACallback: THorseServerLifecycleMethod): THorseInstance; overload;
```

Os quatro hooks recebem **a instância** (`const AInstance: THorseInstance`), não a porta. O callback pode ler `AInstance.Port`, `AInstance.Host` e `AInstance.Running`. Cada hook tem duas overloads: uma para procedimento anônimo/standalone (`THorseServerLifecycleProc`) e outra para método de objeto (`THorseServerLifecycleMethod`).

> **Divergência doc × código.** A `doc/lifecycle-hooks.md` do core define esses hooks como `reference to procedure(APort: Integer)`. O código (`Horse.Instance.pas`) define `reference to procedure(const AInstance: THorseInstance)`. O código é a fonte da verdade: o exemplo da doc com `APort.ToString` não compila. A mesma divergência afeta os hooks globais `THorse.AddOnBeforeListen` etc.

Os disparos manuais também existem como métodos públicos (usados pelo provider e por testes):

```pascal
procedure TriggerBeforeListen;
procedure TriggerAfterListen;
procedure TriggerBeforeStop;
procedure TriggerAfterStop;
```

Sob FPC/Lazarus, a overload de procedimento e a de método podem ficar ambíguas para um procedimento standalone passado com `@`; nesse caso, qualifique com um cast explícito: `AddOnBeforeListen(THorseServerLifecycleProc(@MyHook))`. Handlers de rota no FPC usam a forma de três parâmetros (`procedure(Req; Res; Next: TNextProc)`) sem `@`, como no sample `samples/lazarus/console_multi_instance`.

---

## Resolução por porta

```pascal
function GetHorseInstanceByPort(const APort: Integer): THorseCoreBase;
```

Função global (em `Horse.Core.Base.pas`) que resolve a instância registrada para uma porta. Retorna `nil` quando não há instância naquela porta. É usada internamente pelos providers (por exemplo, para somar os requests ativos da instância ao drenar) e pode ser usada para localizar uma instância criada em outro ponto do processo. O retorno é `THorseCoreBase`; faça o cast para `THorseInstance` quando precisar dos membros de instância.

---

--8<-- "includes/abbreviations.md"
