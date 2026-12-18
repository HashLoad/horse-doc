# Múltiplas instâncias

A arquitetura multi-instância do Horse permite instanciar, configurar e executar vários servidores independentes simultaneamente dentro do mesmo processo da aplicação. Cada `THorseInstance` tem sua própria tabela de rotas, seu próprio pipeline de middlewares e seus próprios hooks — isolados do estado global da fachada `THorse`.

O caso clássico é separar a API pública do painel administrativo (ou das métricas) por porta: a API pública escuta na 9001, o admin/métricas na 9002, no mesmo processo, com rotas e middlewares diferentes — sem precisar de dois executáveis.

## Uso básico

Para executar vários servidores simultaneamente sem gerenciar threads manualmente, desative o loop de bloqueio do console com `IsConsole := False` e controle o encerramento com um `Readln`:

```delphi
program MultiInstanceConsole;

{$APPTYPE CONSOLE}

uses
  System.SysUtils,
  System.Classes,
  Horse;

var
  FPublicApi: THorseInstance;
  FAdminPanel: THorseInstance;

begin
  // Desativa o loop de bloqueio do console para que os Listen() retornem imediatamente
  IsConsole := False;

  // 1. Configura a primeira instância (API pública)
  FPublicApi := THorseInstance.Create;
  FPublicApi.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TNextProc)
    begin
      Res.Send('Pong from Public API');
    end);

  // 2. Configura a segunda instância (painel de administração)
  FAdminPanel := THorseInstance.Create;
  FAdminPanel.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TNextProc)
    begin
      Res.Send('Pong from Admin Panel');
    end);

  // 3. Inicia a escuta (ambos retornam o controle imediatamente)
  FPublicApi.Listen(9001);
  FAdminPanel.Listen(9002);

  Writeln('Servers are listening on ports 9001 and 9002.');
  Writeln('Press [ENTER] to exit...');
  Readln;

  // 4. Encerra e libera as instâncias
  FPublicApi.StopListen;
  FAdminPanel.StopListen;

  FPublicApi.Free;
  FAdminPanel.Free;
end.
```

`GET /ping` na porta 9001 devolve "Pong from Public API"; na 9002, "Pong from Admin Panel". A mesma rota, dois servidores isolados. O sample correspondente está em `samples/delphi/console_multi_instance` (Delphi) e `samples/lazarus/console_multi_instance` (Lazarus).

## O que é isolado por instância

Cada `THorseInstance` carrega seu próprio:

- **Roteador** — rotas, grupos e middlewares de rota registrados na instância.
- **Pipeline global de middlewares** — `Use` da instância não afeta as outras.
- **Hooks de requisição** — `AddOnRequest`, `AddPreParsing`, `AddPreValidation`, `AddOnSend`, `AddOnResponse` por instância.
- **Hooks de servidor** — `AddOnBeforeListen`, `AddOnAfterListen`, `AddOnBeforeStop`, `AddOnAfterStop` por instância.
- **Hook de telemetria** — `AddOnTelemetry` por instância.
- **Contadores** — `ActiveRequests` e `IsShuttingDown` por instância.

Em outras palavras: uma instância é um servidor Horse completo. O que continua global é apenas a fachada `THorse` — veja [abaixo](#a-fachada-thorse-e-a-instancia-default).

## Sockets, bloqueio e threads

Os provedores de transporte do Horse (Indy, IOCP, HttpSys, epoll) são internamente multithread: ao chamar `Listen()`, o servidor cria pools de threads em segundo plano para aceitar conexões e atender requisições. A thread chamadora só bloqueia dentro de `Listen()` quando `IsConsole := True`. O comportamento depende do tipo de aplicação:

| Tipo de aplicação | `IsConsole` | Comportamento de `Listen` |
|---|---|---|
| Console | `True` (padrão) | Bloqueia a thread chamadora; o gancho de desligamento a desbloqueia via `StopListen` |
| Console com `IsConsole := False` | `False` | Inicia as threads de I/O e retorna imediatamente |
| VCL, LCL, Windows Service, daemon Linux | `False` (natural) | Retorna imediatamente; nunca bloqueia a thread de UI ou de controle |

Há três formas de controlar a execução:

**A. Aplicações não-console (VCL, LCL, Windows Services, daemons Linux).** `IsConsole` já é `False` naturalmente. Chamar `Listen` em sequência na thread principal nunca bloqueia:

```delphi
FInstance1.Listen(9001); // Retorna o controle imediatamente
FInstance2.Listen(9002); // Retorna o controle imediatamente
```

**B. Aplicação console (desativando o bloqueio).** Como no exemplo básico: `IsConsole := False` no início do programa; os dois `Listen` retornam imediatamente e o programa aguarda com `Readln`.

**C. Abordagem híbrida (mantendo o bloqueio do console).** Se quiser manter `IsConsole := True` e deixar o console bloquear naturalmente, inicie as instâncias secundárias em threads de segundo plano e rode a última instância na thread principal:

```delphi
// Inicia a instância 1 numa thread de segundo plano
TThread.CreateAnonymousThread(
  procedure
  begin
    FPublicApi.Listen(9001);
  end).Start;

// Inicia a instância 2 na thread principal (bloqueia e mantém o console aberto)
FAdminPanel.Listen(9002);
```

## Como a resolução por porta funciona

Quando uma requisição HTTP chega ao provedor físico (Indy, IOCP, Http.sys, epoll), o framework extrai a porta de destino do cabeçalho da requisição e resolve o contexto de execução:

1. Chama a função global `GetHorseInstanceByPort(LPort)` para procurar uma `THorseInstance` ativa registrada naquela porta.
2. Se encontra uma instância, executa o pipeline de middlewares e rotas registrado **especificamente** para aquela instância.
3. Se nenhuma instância está registrada na porta, a execução usa as rotas globais do `THorseCore` estático (a fachada `THorse`).

```delphi
LCore := GetHorseInstanceByPort(LPort);
if LCore <> nil then
  LCore.GetRoutes.Execute(LRequest, LResponse)
```

Você raramente precisa chamar `GetHorseInstanceByPort` diretamente — ela é o mecanismo interno que faz o roteamento por porta funcionar. Ela importa quando você escreve código de infraestrutura que precisa descobrir qual instância atende uma porta.

## Matriz de compatibilidade: provedor × multi-porta

A arquitetura multi-instância é compatível com todos os roteadores e provedores de transporte oficiais, mas o comportamento físico varia conforme o transporte:

| Categoria | Provedores | Escuta em portas físicas distintas simultaneamente? | Comportamento |
|---|---|---|---|
| Alta performance / assíncrono | CrossSocket, mORMot2, HttpSys | ✔️ Sim | Cada `THorseInstance` cria e gerencia seu próprio socket de nível de SO, isolado |
| Clássico / monolítico | Indy (Console/VCL/Daemon), fphttpserver (LCL/Daemon/HTTPApplication) | ✔️ Sim | Um listener global compartilhado gerencia vários *bindings* de rede de forma transparente para todas as instâncias registradas |
| Hospedado / gerenciado | IIS (ISAPI), Apache (módulo), CGI / FastCGI | Não aplicável | O servidor host externo (IIS/Apache) é dono dos sockets e das portas, encaminhando as requisições ao `THorseWebModule`, que as roteia logicamente para a instância correspondente |

Os dois roteadores (o linear padrão e o Radix, ativado por `UseRadixRouter`) são agnósticos ao transporte: cada `THorseInstance` gerencia sua própria árvore de rotas isolada em memória.

## A fachada THorse e a instância default

Todo o código existente que usa a fachada estática continua compilando e funcionando sem mudanças. Por baixo, todas as operações de nível de classe em `THorse` (`THorse.Get`, `THorse.Use`, `THorse.Listen`) são encaminhadas automaticamente para uma instância default global de `THorseInstance`, segura para threads.

Isso significa que o programa "Hello World" de uma linha já é, internamente, uma instância default — e que você pode misturar os dois estilos: usar `THorse` para o servidor principal e `THorseInstance` para servidores secundários (como métricas) no mesmo processo. Mas não misture os dois estilos na mesma porta: a fachada e uma instância explícita na mesma porta disputam o mesmo *binding*.

## Desligamento por instância

Cada instância é encerrada individualmente: `StopListen` para a parada imediata ou `StopListenGraceful(ATimeoutMS)` para o esvaziamento das requisições ativas — veja [Desligamento gracioso](graceful-shutdown.md). O aviso do provedor epoll vale aqui também: instâncias sob o epoll não implementam o desligamento gracioso. Depois de parar, libere a instância com `Free`.

## Veja também

- [Desligamento gracioso](graceful-shutdown.md) — `StopListenGraceful` por instância
- [Hooks de ciclo de vida](lifecycle-hooks.md) — hooks de servidor e de requisição por instância
- [Telemetria](telemetry.md) — métricas numa porta separada, com uma instância dedicada
- [THorseInstance](../api/instance.md) — referência normativa da classe
- [Provedores](../providers.md) — o catálogo de provedores e o modelo de dois eixos

--8<-- "includes/abbreviations.md"
