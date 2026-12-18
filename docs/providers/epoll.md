# Provedor epoll (Linux)

Referência do provider epoll: transporte assíncrono nativo do Linux, built-in no core do Horse. Versão do Horse: **3.3.16**.

| | |
|---|---|
| Unit | `Horse.Provider.Epoll` |
| Define | `HORSE_PROVIDER_EPOLL` |
| Plataforma | Linux apenas |
| Status | Built-in — nenhum pacote externo |
| Sample | `samples/delphi/epoll/EpollConsole.dpr` |

```delphi
program MyServer;

{$DEFINE HORSE_PROVIDER_EPOLL}

uses
  Horse;

begin
  THorse.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse)
    begin
      Res.Send('pong');
    end);

  THorse.Listen(9095);
end.
```

---

## Arquitetura

O epoll é um *event loop* assíncrono e não-bloqueante sobre a API `epoll` do kernel Linux (`epoll_wait`). Um pool fixo de threads de IO/worker multiplexa milhares de sockets TCP ativos, sem o custo de uma thread por conexão.

- **Thread-local buffer pool (`threadvar`)**: cada worker tira buffers de um pool local; não há contenção de lock global em alocações de memória.
- **Parser zero-allocation**: os cabeçalhos HTTP são parseados e mapeados por offsets de bytes diretamente no buffer do socket, sem alocar strings temporárias no heap.
- **Escritas vetorizadas (`writev`)**: cabeçalho e payload são agrupados em uma única chamada de sistema.
- **Transferência zero-copy (`sendfile`)**: streams de arquivo (`TFileStream`) vão do page cache do SO direto para o socket, sem cópias em user-space.
- **Keep-alive ativo**: conexões ociosas são liberadas por timeout automático de **5 segundos**.
- **Proteção contra Slowloris**: monitora e descarta streams de request lentos e incompletos.
- **Elevação automática de `RLIMIT_NOFILE`**: na inicialização, o provider tenta elevar o limite de descritores de arquivo para **65535** para suportar muitos clientes simultâneos.
- **Performance (benchmark da doc do core)**: até **~29.209 req/s** sem erros, sob carga de 1.000 conexões keep-alive concorrentes.

O provider usa apenas a libc e as APIs do kernel — não há dependências externas nem DLLs.

---

## Defaults e API pública

```pascal
THorseProviderEpoll = class(THorseProviderAbstract)
  class property Host: string read GetHost write SetHost;
  class property Port: Integer read GetPort write SetPort;
  class property PipelineMode: TEpollPipelineMode read FPipelineMode write SetPipelineMode;
  class property PipelineWorkerThreads: Integer read FPipelineWorkerThreads write SetPipelineWorkerThreads;
  class property PipelineQueueCapacity: Integer read FPipelineQueueCapacity write SetPipelineQueueCapacity;
  class procedure Listen; overload; override;
  class procedure Listen(const APort: Integer; const AHost: string = '0.0.0.0';
    const ACallbackListen: TProc = nil; const ACallbackStopListen: TProc = nil); reintroduce; overload; static;
  class procedure Listen(const APort: Integer; const ACallbackListen: TProc;
    const ACallbackStopListen: TProc = nil); reintroduce; overload; static;
  class procedure Listen(const AHost: string; const ACallbackListen: TProc = nil;
    const ACallbackStopListen: TProc = nil); reintroduce; overload; static;
  class procedure Listen(const ACallbackListen: TProc; const ACallbackStopListen: TProc = nil); reintroduce; overload; static;
  class procedure ListenWithConfig(const APort: Integer; const AConfig: THorseCrossSocketConfig); override;
  class function GetActivePort: Integer; override;
  class procedure StopListen; override;
  class function IsRunning: Boolean;
end;
```

Defaults (validados no código e, para porta/host, em runtime com FPC 3.2.2):

| Propriedade | Default |
|---|---|
| `Port` | `9095` |
| `Host` | `'0.0.0.0'` |
| `PipelineMode` | `epmBoundedPool` |
| `PipelineWorkerThreads` | `0` (= automático — veja abaixo) |
| `PipelineQueueCapacity` | `2048` |

## Pipeline: modos e tuning (Delphi apenas)

```pascal
TEpollPipelineMode = (
  epmBoundedPool,   // default
  epmInline
);
```

- **`epmBoundedPool` (default)**: os requests parseados vão para uma fila limitada (*bounded pool*) consumida por um pool de workers. É o modo que absorve picos sem crescer sem limite.
- **`epmInline`**: o request é executado na própria thread de IO, sem passar pela fila. Menor latência sob carga baixa/média; sob carga alta, o trabalho do handler pode atrasar o loop de IO.

```pascal
THorseProviderEpoll.PipelineWorkerThreads := 32;
THorseProviderEpoll.PipelineQueueCapacity := 1024;
THorseProviderEpoll.PipelineMode := epmInline;
```

- `PipelineWorkerThreads`: número de workers do pool. `0` (default) significa automático: `ProcessorCount * 8`.
- `PipelineQueueCapacity`: capacidade da fila do pool (default `2048`).
- Configure **antes** de `Listen`.

> **Delphi apenas.** `TEpollPipelineMode`, `PipelineMode`, `PipelineWorkerThreads` e `PipelineQueueCapacity` são declarados sob `{$IFNDEF FPC}` e **não existem no FPC** (validado por compilação com FPC 3.2.2: `identifier idents no member "PipelineMode"`). No FPC, o provider usa um pool fixo de tarefas (`ProcessorCount * 8` workers, fila de 2048 tarefas) sem ajuste público.

---

## Tuning do sistema (Linux)

O provider eleva `RLIMIT_NOFILE` automaticamente na inicialização, mas os limites do sistema operacional também precisam estar adequados para milhares de conexões. Verifique e ajuste manualmente quando necessário:

```bash
# Verificar o limite atual de descritores do shell
ulimit -n

# Ajustar temporariamente para 65535
ulimit -n 65535
```

Para cargas extremas, ajuste os parâmetros do kernel em `/etc/sysctl.conf`:

```ini
# Aumentar o backlog máximo de conexões enfileiradas
net.core.somaxconn = 65535
net.ipv4.tcp_max_syn_backlog = 65535

# Reutilizar sockets TIME_WAIT rapidamente
net.ipv4.tcp_tw_reuse = 1

# Aumentar a faixa de portas efêmeras de saída
net.ipv4.ip_local_port_range = 1024 65535

# Aumentar o máximo global de descritores abertos
fs.file-max = 2097152
```

Aplique com `sysctl -p`.

---

## Limitações

- **Linux apenas.** Definir `HORSE_PROVIDER_EPOLL` fora do Linux é erro de compilação.
- **`StopListenGraceful` não é implementado.** O provider não sobrescreve `StopListenGraceful`: ele herda o comportamento base (`THorseProviderAbstract`), que marca `IsShuttingDown`, ignora o timeout e chama `StopListen` diretamente. Não há drenagem de requests ativos com timeout neste provider. Veja [Desligamento gracioso](../guide/graceful-shutdown.md).
- **Sem TLS.** O epoll serve HTTP puro; para HTTPS, use um reverse proxy (Nginx/Caddy) ou os providers CrossSocket/ICS. Veja [HTTPS e TLS](../guide/ssl-tls.md) e [Provedores](../providers.md).
- **Sem SSL via `ListenWithConfig`**: valores TLS não-default em `THorseCrossSocketConfig` são rejeitados antes de abrir o listener (veja [Provedores](../providers.md)).

---

--8<-- "includes/abbreviations.md"
