# Desligamento gracioso

O desligamento gracioso (*graceful shutdown*) do Horse permite encerrar o servidor de forma coordenada em ambientes de produção — Kubernetes, Docker ou atrás de um balanceador de carga. Em vez de fechar o socket físico imediatamente (o que abortaria as requisições em andamento e geraria erros 502/504 para os usuários), o desligamento gracioso suspende a escuta de novas conexões e aguarda as requisições ativas terminarem de responder com segurança, dentro de um tempo limite.

## O fluxo do desligamento coordenado

Quando o desligamento gracioso é solicitado via `StopListenGraceful`, o ciclo de vida segue esta sequência:

1. `THorse.IsShuttingDown` passa a ser `True`.
2. O socket físico para de escutar — novas conexões são recusadas.
3. O orquestrador consulta o *readiness* (`/health`) e recebe **503 Service Unavailable**, removendo a instância da rota.
4. As requisições ativas terminam e respondem normalmente (200 OK).
5. Quando `ActiveRequests` chega a zero — ou o tempo limite é atingido — o servidor desativa e libera os recursos, e o processo termina com código de saída 0.

```delphi
// Encerra esperando até 5 segundos pelo esvaziamento das requisições ativas.
THorse.StopListenGraceful(5000);
```

Assinatura:

```delphi
class procedure THorseProviderAbstract.StopListenGraceful(const ATimeoutMS: Integer = 5000); virtual;
procedure THorseInstance.StopListenGraceful(const ATimeoutMS: Integer = 5000);
```

O padrão é **5000 ms**. Se o tempo limite expirar com requisições ainda ativas, o servidor encerra mesmo assim — o *timeout* é um teto de segurança, não uma garantia de que tudo terminará. Escolha-o maior que a sua requisição mais lenta aceitável e menor que o *grace period* do orquestrador (o Docker, por exemplo, envia `SIGKILL` após o período de carência).

## Telemetria do desligamento: ActiveRequests e IsShuttingDown

Duas propriedades públicas existem para monitorar o desligamento e integrá-lo a ambientes *cloud-native*:

| Propriedade | O que devolve |
|---|---|
| `THorse.ActiveRequests` | O total instantâneo de requisições processando ativamente no pipeline de roteamento |
| `THorse.IsShuttingDown` | `True` a partir do momento em que o desligamento gracioso foi iniciado |

O uso canônico é o endpoint `/health`, que combina as duas: ele devolve 503 quando o desligamento começou — para o balanceador tirar a instância da rota — e 200 com a carga atual enquanto o servidor está saudável.

```delphi
// Endpoint de health check (readiness / liveness)
THorse.Get('/health',
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  begin
    if THorse.IsShuttingDown then
    begin
      // Devolve 503 para o balanceador remover a instância da rota
      Res.Status(THTTPStatus.ServiceUnavailable).Send('Shutting down');
    end
    else
    begin
      Res.Send(Format('Healthy. Active requests: %d', [THorse.ActiveRequests]));
    end;
  end);
```

`THorse.ActiveRequests` também serve para exportar métricas de carga concorrente para coletores como o Prometheus; veja [Telemetria](telemetry.md).

## Exemplo completo

```delphi
program ConsoleGracefulShutdown;

{$APPTYPE CONSOLE}

uses
  Horse, System.SysUtils, System.Classes, Horse.Commons;

begin
  // Endpoint que simula um processo lento (por exemplo, exportar um relatório)
  THorse.Get('/slow-report',
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
    begin
      TThread.Sleep(2000);
      Res.Send('Report exported successfully!');
    end);

  // Endpoint de health check (readiness / liveness)
  THorse.Get('/health',
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
    begin
      if THorse.IsShuttingDown then
      begin
        // Devolve 503 para o balanceador remover a instância da rota
        Res.Status(THTTPStatus.ServiceUnavailable).Send('Shutting down');
      end
      else
      begin
        Res.Send(Format('Healthy. Active requests: %d', [THorse.ActiveRequests]));
      end;
    end);

  // Callback de quando o servidor inicia
  THorse.OnListen :=
    procedure
    begin
      Writeln('Server running on port ', THorse.Port);
      Writeln('Press ENTER to trigger Graceful Shutdown...');
    end;

  // Inicia o servidor Horse
  THorse.Listen(9000);

  // Aguarda o comando no console
  Readln;

  // Dispara o desligamento gracioso, esperando até 5 segundos pelo esvaziamento
  Writeln('Shutting down gracefully (waiting for completions)...');
  THorse.StopListenGraceful(5000);
  Writeln('Server stopped successfully!');
end.
```

Para testar: com o servidor no ar, dispare `GET /slow-report` e, antes de os 2 segundos terminarem, pressione ENTER no console. A resposta do relatório ainda chega com 200 — o servidor espera o esvaziamento em vez de cortar a conexão. O sample correspondente está em `samples/delphi/console_graceful_shutdown` (Delphi) e `samples/lazarus/console_graceful_shutdown` (Lazarus).

## Provedores que implementam

O protocolo de desligamento gracioso e o loop de esvaziamento são implementados nativamente nestes provedores:

| Provedor | Unit |
|---|---|
| Console (Indy, Delphi) | `Horse.Provider.Console` |
| VCL (Indy, Delphi) | `Horse.Provider.VCL` |
| Daemon (Indy, Delphi) | `Horse.Provider.Daemon` |
| FPC LCL | `Horse.Provider.FPC.LCL` |
| FPC Daemon | `Horse.Provider.FPC.Daemon` |
| FPC HTTPApplication | `Horse.Provider.FPC.HTTPApplication` |
| IOCP (Windows) | `Horse.Provider.IOCP` |
| HttpSys (Windows) | `Horse.Provider.HttpSys` |

> **Aviso: o provedor epoll NÃO implementa o desligamento gracioso.**
> `Horse.Provider.Epoll` não sobrescreve `StopListenGraceful`, então herda a
> implementação da classe base abstrata, que **descarta o `ATimeoutMS`** e chama
> `StopListen` diretamente. Chamar `StopListenGraceful` com o epoll é uma parada
> abrupta, não um esvaziamento — as requisições em andamento são cortadas.
> Provedores externos são responsáveis pelo próprio override: um provedor que
> apenas herda a base ignora o *timeout* silenciosamente.

`THorseInstance.StopListenGraceful` delega ao `StopListenGraceful` do provedor da instância, então o mesmo aviso vale para instâncias individuais; veja [Múltiplas instâncias](multi-instance.md).

## StopListen x StopListenGraceful

| | `StopListen` | `StopListenGraceful(ATimeoutMS)` |
|---|---|---|
| Novas conexões | Recusadas imediatamente | Recusadas imediatamente |
| Requisições em andamento | Abortadas | Aguardadas até terminar, dentro do *timeout* |
| Quando usar | Parada imediata, testes, encerramento sem clientes ativos | Produção, deploys com *rolling update*, parada sob supervisão |

## Integrando com o sinal de parada do sistema

`StopListenGraceful` é apenas o mecanismo — quem o dispara é o gancho de desligamento da sua forma de deploy: `SetConsoleCtrlHandler` no console Windows, handler de `SIGTERM`/`SIGINT` no daemon Linux, `TService.OnStop` no Windows Service. A tabela de sinais por supervisor e o código de cada gancho estão em [Deploy](deployment.md). Para sinalizar o início do desligamento ao balanceador, combine com os hooks `BeforeStop`/`AfterStop`; veja [Hooks de ciclo de vida](lifecycle-hooks.md).

## Veja também

- [Deploy](deployment.md) — tabela de sinais de shutdown por supervisor e os 7 shapes de deploy
- [Hooks de ciclo de vida](lifecycle-hooks.md) — `BeforeStop`/`AfterStop` e `Req.State` entre hooks
- [Telemetria](telemetry.md) — `ActiveRequests` como métrica de carga
- [Provedores](../providers.md) — o catálogo completo de provedores

--8<-- "includes/abbreviations.md"
