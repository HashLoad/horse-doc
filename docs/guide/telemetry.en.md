# Telemetry

Observability is a critical aspect of running modern APIs in production. In Horse, telemetry arrives through two complementary paths:

- **Third-party middlewares** — OpenTelemetry (distributed tracing) and Prometheus (metrics), which plug into the middleware pipeline.
- **The native `AddOnTelemetry` hook** — a hook built into the core that measures the latency of each request with millisecond precision, zero-allocation, and which you connect to your own collector or APM.

> **Note:** `horse-opentelemetry` and `horse-prometheus` are third-party
> middlewares (not maintained by HashLoad), so they have no pages of their own
> in this documentation — they are mentioned only here, with installation and
> minimal usage. HashLoad does not support community middlewares; see the
> catalog in [Middlewares in Horse](../middlewares/middlewares.md).

## The three pillars

| Pillar | What it measures | Middleware |
|---|---|---|
| Distributed tracing | The path of each request through the architecture (spans, W3C context, database and microservice calls) | [horse-opentelemetry](https://github.com/regyssilveira/horse-opentelemetry) |
| Metrics | How much and how fast: request rate, error rate, duration percentiles (RED method) | [horse-prometheus](https://github.com/regyssilveira/horse-prometheus) |
| Logs | What happened, per request | [Horse Logger](../middlewares/horse-logger/how-to-use.md) |

## OpenTelemetry and Prometheus via middleware

### Installation

```sh
boss install regyssilveira/horse-opentelemetry
boss install regyssilveira/horse-prometheus
```

### Usage

Register observability middlewares early in the pipeline, to capture the total response latency and any exceptions:

```delphi
uses
  Horse,
  Horse.OpenTelemetry,
  Horse.Prometheus;

begin
  // Register OpenTelemetry first, to trace the entire request lifecycle
  THorse.Use(THorseOpenTelemetry.New('my-horse-api'));

  // Register Prometheus to gather request metrics
  THorse.Use(THorsePrometheus.New);

  THorse.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse)
    begin
      Res.Send('pong');
    end);

  THorse.Listen(9000);
end.
```

- **horse-opentelemetry** — automatically starts and propagates spans, records requests, injects W3C trace context, and exports trace data to OpenTelemetry collectors (Jaeger, Zipkin, Dynatrace, Datadog, and others).
- **horse-prometheus** — tracks metrics internally (counters, histograms, gauges) and exposes an endpoint (typically `/metrics`) in the format expected by the Prometheus scraper.

## Metrics on a separate port

In production, it is often a security best practice to expose metrics endpoints (such as `/metrics`) only internally. To do that, run a second Horse server on a different port, dedicated to administration and metrics collection — see [Multiple instances](multi-instance.md):

```delphi
uses
  Horse,
  Horse.Prometheus;

var
  LMetrics: THorseInstance;
begin
  IsConsole := False;

  // Main API on port 9000
  THorse.Use(THorsePrometheus.New);
  THorse.Get('/api/v1/users', ...);
  THorse.Listen(9000);

  // Metrics endpoint on a private port (the instance exposes /metrics)
  LMetrics := THorseInstance.Create;
  LMetrics.Use(THorsePrometheus.New);
  LMetrics.Listen(9002);
end.
```

The idea is the same as in the example above: the public port serves the API; the private port serves metrics, reachable only from the internal network or by the Prometheus scraper. Adjust the routes exposed by each instance to match the middleware you use.

## Native hook: AddOnTelemetry

Horse ships a native telemetry hook of extremely high precision and *zero-allocation*, based on `TStopwatch` (stack-allocated). It lets you monitor and measure the latency of every HTTP request processed, with millisecond precision, for easy integration with logging, APM (Application Performance Monitoring) tools, and custom observability collectors.

### Signature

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

`AExecutionTimeMS` is the total execution time of the request in milliseconds, including middlewares, route processing, and any error generated in the pipeline.

### Registering the hook globally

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

The matching sample is in `samples/delphi/console_telemetry` (Delphi).

### Per instance

If the application uses the multi-instance architecture (`THorseInstance`), telemetry hooks can be registered in isolation per port/instance — Horse resolves the instance associated with the active request:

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

### Performance guarantees

- **Zero-allocation:** time tracking uses `TStopwatch` allocated directly on the thread stack, generating no pressure on the garbage collector (FPC/Lazarus) or heap allocation stress in Delphi.
- **Security & isolation:** the telemetry hook is triggered synchronously within the `finally` block of the physical routing, ensuring that the total time captures middlewares, route processing, and any error generated in the pipeline.

## What to measure: a minimal guide

| Signal | Source | What it is for |
|---|---|---|
| Latency per route (`AExecutionTimeMS` + `Req.MatchedRoute`) | `AddOnTelemetry` | Finding slow routes; alerting above a threshold |
| Error rate (5xx / 4xx status) | `AddOnTelemetry` (`Res.Status`) or Prometheus | Alerting when the error rate rises |
| Active requests | `THorse.ActiveRequests` | Saturation; sizing graceful shutdown |
| Shutdown in progress | `THorse.IsShuttingDown` | Knowing whether the instance is leaving rotation |

`THorse.ActiveRequests` and `THorse.IsShuttingDown` are covered in [Graceful shutdown](graceful-shutdown.md).

## See also

- [Multiple instances](multi-instance.md) — metrics and admin on a separate port
- [Graceful shutdown](graceful-shutdown.md) — `ActiveRequests` and `IsShuttingDown`
- [Lifecycle hooks](lifecycle-hooks.md) — `onResponse`, the other guaranteed per-request hook
- [Horse Logger](../middlewares/horse-logger/how-to-use.md) — the logs pillar
- [Middlewares in Horse](../middlewares/middlewares.md) — the catalog, including third-party middlewares

--8<-- "includes/abbreviations.md"
