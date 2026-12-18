# Provedor IOCP (Windows)

Referência do provider IOCP: transporte assíncrono nativo do Windows, built-in no core do Horse. Versão do Horse: **3.3.16**.

| | |
|---|---|
| Unit | `Horse.Provider.IOCP` |
| Define | `HORSE_PROVIDER_IOCP` |
| Plataforma | Windows apenas (Vista / Server 2008 ou superior) |
| Status | Built-in — nenhuma dependência externa |
| Sample | `samples/delphi/iocp/IocpConsole.dpr` |

```delphi
program MyServer;

{$DEFINE HORSE_PROVIDER_IOCP}

uses
  Horse;

begin
  THorse.UseRadixRouter;

  THorse.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse)
    begin
      Res.Send('pong');
    end);

  THorse.Listen(9000);
end.
```

---

## Arquitetura

O IOCP usa as **I/O Completion Ports** do Windows e a API Winsock2 (`AcceptEx` / `GetAcceptExSockaddrs`) para aceitar e servir conexões sem bloquear threads.

- **Accepts assíncronos (`AcceptEx`)**: em vez de bloquear uma thread esperando conexões (como o Indy), o provider agenda vários accepts assíncronos concorrentes via extensão do kernel `AcceptEx`. Rajadas de tentativas de conexão são absorvidas imediatamente.
- **Event loop assíncrono**: um pool de worker threads (`THorseIocpWorker`, uma `TThread` por núcleo — veja abaixo) monitora o Completion Port via `GetQueuedCompletionStatus`. As threads dormem sem tráfego e acordam quando chegam pacotes.
- **Dispatch para o pool de threads do Windows**: quando o cabeçalho HTTP completo é recebido e parseado pelo scanner zero-allocation, a thread de IO delega a execução da cadeia de middlewares e do handler ao pool de threads do Windows (`QueueUserWorkItem`). O código do usuário (que pode fazer queries bloqueantes ou trabalho pesado) não bloqueia o loop de rede do IOCP.
- **Zero dependências externas**: o provider se liga diretamente às APIs do kernel do Windows e à Winsock (`ws2_32.dll`); não há DLLs de terceiros para distribuir.
- **Keep-alive**: reutilização de conexão gerenciada nativamente.

### Pool de workers — o que o código faz

O código cria **um worker por núcleo** (`LCPUCount := CPUCount; for I := 1 to LCPUCount do ... THorseIocpWorker.Create(...)`). A `doc/iocp.md` do core afirma que o pool é "tipicamente escalado para `CPUCount * 2`" — essa afirmação **não corresponde ao código** (`Horse.Provider.IOCP.pas`, `OpenListenResources`): o número efetivo de workers é `CPUCount`, um por núcleo. O número de workers não é configurável publicamente.

Da mesma forma, o dispatch da execução usa o **pool de threads do Windows via `QueueUserWorkItem`**; a doc do core menciona `TThread.Queue` nesse ponto, mas o código chama `QueueUserWorkItem(@IocpWorkItemCallback, ...)`. O efeito prático é o mesmo (o handler não roda na thread de IO), mas o mecanismo é o do Windows, não o da RTL.

---

## Defaults e API pública

```pascal
THorseProviderIOCP = class(THorseProviderAbstract)
  class property Host: string read GetHost write SetHost;
  class property Port: Integer read GetPort write SetPort;
  class procedure Listen; overload; override;
  class procedure Listen(const APort: Integer; const AHost: string = '0.0.0.0';
    const ACallbackListen: Horse.Proc.TProc = nil; const ACallbackStopListen: Horse.Proc.TProc = nil); reintroduce; overload; static;
  class procedure Listen(const APort: Integer; const ACallbackListen: Horse.Proc.TProc;
    const ACallbackStopListen: Horse.Proc.TProc = nil); reintroduce; overload; static;
  class procedure Listen(const AHost: string; const ACallbackListen: Horse.Proc.TProc = nil;
    const ACallbackStopListen: Horse.Proc.TProc = nil); reintroduce; overload; static;
  class procedure Listen(const ACallbackListen: Horse.Proc.TProc; const ACallbackStopListen: Horse.Proc.TProc = nil); reintroduce; overload; static;
  class procedure ListenWithConfig(const APort: Integer; const AConfig: THorseCrossSocketConfig); override;
  class function GetActivePort: Integer; override;
  class procedure StopListen; override;
  class procedure StopListenGraceful(const ATimeoutMS: Integer = 5000); override;
  class function IsRunning: Boolean;
end;
```

Defaults:

| Propriedade | Default |
|---|---|
| `Port` | `9000` |
| `Host` | `'0.0.0.0'` |

`StopListenGraceful(ATimeoutMS = 5000)` **é implementado** neste provider: ele marca `IsShuttingDown`, aguarda os requests ativos drenarem (polling a cada 10 ms, até o timeout) e então para o listener. Veja [Desligamento gracioso](../guide/graceful-shutdown.md).

---

## Compatibilidade

| Recurso | Suporte | Nota |
|---|---|---|
| Plataforma | Windows | Vista / Server 2008 ou superior |
| Compiladores | Delphi e Lazarus | |
| Tipos de lifecycle | Console, VCL, Daemon | self-hosted |
| Keep-alive | ✔ | gerenciado nativamente |
| Radix Router | ✔ | combine com `THorse.UseRadixRouter` antes das rotas |
| WebSocket | ✔ | veja [WebSocket (API)](../api/websocket.md) |
| Streaming | ✔ | factory própria (`IocpStreamWriterFactory`); veja [Streaming (API)](../api/streaming.md) |
| SSL/TLS | ✘ | veja abaixo |

## Sem SSL/TLS

O provider IOCP **não oferece SSL/TLS**. Para terminação TLS no Windows, coloque um reverse proxy (IIS, Nginx ou Caddy) na frente do executável Horse, ou use os providers ICS/CrossSocket. Veja [HTTPS e TLS](../guide/ssl-tls.md) e [Provedores](../providers.md). Valores TLS não-default em `THorseCrossSocketConfig` são rejeitados em `ListenWithConfig` antes de abrir o listener.

---

--8<-- "includes/abbreviations.md"
