# Telemetria

Observabilidade é um aspecto crítico para operar APIs modernas em produção. No Horse, a telemetria chega por dois caminhos complementares:

- **Middlewares de terceiros** — OpenTelemetry (tracing distribuído) e Prometheus (métricas), que se conectam ao pipeline de middlewares.
- **Hook nativo `AddOnTelemetry`** — um gancho do próprio núcleo que mede a latência de cada requisição com precisão de milissegundos, sem alocação, e que você conecta ao seu coletor ou APM.

> **Nota:** `horse-opentelemetry` e `horse-prometheus` são middlewares de terceiros
> (não são mantidos pela HashLoad) e por isso não têm páginas próprias nesta
> documentação — são citados apenas aqui, com instalação e uso mínimo. A HashLoad
> não dá suporte a middlewares da comunidade; veja o catálogo em
> [Middlewares no Horse](../middlewares/middlewares.md).

## Os três pilares

| Pilar | O que mede | Middleware |
|---|---|---|
| Tracing distribuído | O caminho de cada requisição pela arquitetura (spans, contexto W3C, chamadas a banco e a microsserviços) | [horse-opentelemetry](https://github.com/regyssilveira/horse-opentelemetry) |
| Métricas | Quanto e quão rápido: taxa de requisições, taxa de erros, percentis de duração (método RED) | [horse-prometheus](https://github.com/regyssilveira/horse-prometheus) |
| Logs | O que aconteceu, por requisição | [Horse Logger](../middlewares/horse-logger/how-to-use.md) |

## OpenTelemetry e Prometheus via middleware

### Instalação

```sh
boss install regyssilveira/horse-opentelemetry
boss install regyssilveira/horse-prometheus
```

### Uso

Registre os middlewares de observabilidade no início do pipeline, para capturar a latência total da resposta e eventuais exceções:

```delphi
uses
  Horse,
  Horse.OpenTelemetry,
  Horse.Prometheus;

begin
  // Registra o OpenTelemetry primeiro, para rastrear todo o ciclo de vida da requisição
  THorse.Use(THorseOpenTelemetry.New('my-horse-api'));

  // Registra o Prometheus para coletar as métricas das requisições
  THorse.Use(THorsePrometheus.New);

  THorse.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse)
    begin
      Res.Send('pong');
    end);

  THorse.Listen(9000);
end.
```

- **horse-opentelemetry** — inicia e propaga spans automaticamente, registra requisições, injeta o contexto de trace W3C e exporta os dados para coletores OpenTelemetry (Jaeger, Zipkin, Dynatrace, Datadog, entre outros).
- **horse-prometheus** — mantém contadores, histogramas e *gauges* internamente e expõe um endpoint (tipicamente `/metrics`) no formato esperado pelo *scraper* do Prometheus.

## Métricas numa porta separada

Em produção, é uma boa prática de segurança expor endpoints de métricas (como `/metrics`) apenas internamente. Para isso, rode um segundo servidor Horse numa porta diferente, dedicado à administração e à coleta de métricas — veja [Múltiplas instâncias](multi-instance.md):

```delphi
uses
  Horse,
  Horse.Prometheus;

var
  LMetrics: THorseInstance;
begin
  IsConsole := False;

  // API principal na porta 9000
  THorse.Use(THorsePrometheus.New);
  THorse.Get('/api/v1/users', ...);
  THorse.Listen(9000);

  // Endpoint de métricas numa porta privada (a instância expõe o /metrics)
  LMetrics := THorseInstance.Create;
  LMetrics.Use(THorsePrometheus.New);
  LMetrics.Listen(9002);
end.
```

A ideia é a mesma do exemplo acima: a porta pública serve a API; a porta privada serve as métricas, acessível só pela rede interna ou pelo *scraper* do Prometheus. Ajuste as rotas expostas por cada instância conforme o middleware que você usa.

## Hook nativo: AddOnTelemetry

O Horse traz um hook nativo de telemetria de altíssima precisão e *zero-allocation*, baseado em `TStopwatch` (alocado na pilha da thread). Ele permite monitorar e medir a latência de todas as requisições HTTP processadas, com precisão de milissegundos, para integrar com logs, ferramentas de APM (*Application Performance Monitoring*) e coletores de observabilidade personalizados.

### Assinatura

```delphi
THorseOnTelemetry = reference to procedure(
  const ARequest: THorseRequest;
  const AResponse: THorseResponse;
  const AExecutionTimeMS: Double); // Delphi

THorseOnTelemetry = procedure(
  const ARequest: THorseRequest;
  const AResponse: THorseResponse;
  const AExecutionTimeMS: Double); // FPC/Lazarus
```

`AExecutionTimeMS` é o tempo total de execução da requisição em milissegundos, incluindo middlewares, processamento da rota e qualquer erro gerado no pipeline.

### Registrando o hook globalmente

```delphi
uses
  Horse, System.SysUtils;

begin
  THorse.AddOnTelemetry(
    procedure(const Req: THorseRequest; const Res: THorseResponse; const ExecutionTimeMS: Double)
    begin
      Writeln(Format('[Telemetry] %s %s - Status: %d - Latency: %.2f ms',
        [Req.Method, Req.PathInfo, Res.Status, ExecutionTimeMS]));
    end);

  THorse.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse)
    begin
      Res.Send('pong');
    end);

  THorse.Listen(9000);
end.
```

O sample correspondente está em `samples/delphi/console_telemetry` (Delphi).

### Por instância

Se a aplicação usa a arquitetura multi-instância (`THorseInstance`), os hooks de telemetria podem ser registrados isoladamente por porta/instância — o Horse resolve a instância associada à requisição ativa:

```delphi
uses
  Horse, System.SysUtils;

var
  LInstance1, LInstance2: THorseInstance;
begin
  LInstance1 := THorseInstance.Create;
  LInstance1.AddOnTelemetry(
    procedure(const Req: THorseRequest; const Res: THorseResponse; const ExecutionTimeMS: Double)
    begin
      Writeln(Format('[Instance 1 - Port %d] Latency: %.2f ms',
        [LInstance1.Port, ExecutionTimeMS]));
    end);
  LInstance1.Get('/service1', ...);

  LInstance2 := THorseInstance.Create;
  LInstance2.AddOnTelemetry(
    procedure(const Req: THorseRequest; const Res: THorseResponse; const ExecutionTimeMS: Double)
    begin
      Writeln(Format('[Instance 2 - Port %d] Latency: %.2f ms',
        [LInstance2.Port, ExecutionTimeMS]));
    end);
  LInstance2.Get('/service2', ...);
end.
```

### Garantias de performance

- **Zero-allocation:** a medição de tempo usa `TStopwatch` alocado diretamente na pilha da thread, sem pressão sobre o coletor de lixo (FPC/Lazarus) nem sobre a alocação de heap no Delphi.
- **Isolamento e segurança:** o hook de telemetria é disparado de forma síncrona dentro do bloco `finally` do roteamento físico, garantindo que o tempo total capture middlewares, processamento da rota e qualquer erro gerado no pipeline.

## O que medir: um guia mínimo

| Sinal | Fonte | Para que serve |
|---|---|---|
| Latência por rota (`AExecutionTimeMS` + `Req.MatchedRoute`) | `AddOnTelemetry` | Encontrar rotas lentas; alertar acima de um limiar |
| Taxa de erros (status 5xx / 4xx) | `AddOnTelemetry` (`Res.Status`) ou Prometheus | Alertar quando a taxa de erro sobe |
| Requisições ativas | `THorse.ActiveRequests` | Saturação; dimensionar o desligamento gracioso |
| Desligamento em andamento | `THorse.IsShuttingDown` | Saber se a instância está saindo da rota |

`THorse.ActiveRequests` e `THorse.IsShuttingDown` são cobertos em [Desligamento gracioso](graceful-shutdown.md).

## Veja também

- [Múltiplas instâncias](multi-instance.md) — métricas e admin numa porta separada
- [Desligamento gracioso](graceful-shutdown.md) — `ActiveRequests` e `IsShuttingDown`
- [Hooks de ciclo de vida](lifecycle-hooks.md) — `onResponse`, o outro gancho garantido por requisição
- [Horse Logger](../middlewares/horse-logger/how-to-use.md) — o pilar de logs
- [Middlewares no Horse](../middlewares/middlewares.md) — o catálogo, incluindo os middlewares de terceiros

--8<-- "includes/abbreviations.md"
