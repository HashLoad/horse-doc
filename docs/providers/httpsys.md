# Provedor HttpSys (Windows)

Referência do provider HttpSys: transporte em kernel-mode sobre o stack HTTP do Windows (`http.sys`), built-in no core do Horse. Versão do Horse: **3.3.16**.

| | |
|---|---|
| Unit | `Horse.Provider.HttpSys` |
| Define | `HORSE_PROVIDER_HTTPSYS` |
| Plataforma | Windows apenas (7 / Server 2008 ou superior) |
| Status | Built-in — nenhum pacote externo |
| Sample | `samples/delphi/httpsys/HttpSys.dpr` |

```delphi
program MyServer;

{$APPTYPE CONSOLE}
{$DEFINE HORSE_PROVIDER_HTTPSYS}

uses
  Horse;

begin
  THorse.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse)
    begin
      Res.Send('pong');
    end);

  // Inicia o listener HttpSys na porta 9095
  THorse.Listen(9095);
end.
```

---

## Arquitetura

O HttpSys usa o stack de protocolo HTTP em kernel-mode do Windows (`http.sys`, via `httpapi.dll`). Como o parse HTTP, o gerenciamento de filas e o despacho de requests acontecem em Ring 0 (kernel), o overhead de troca de contexto é drasticamente reduzido.

- **Parse em kernel-mode**: sockets e processamento do protocolo HTTP são gerenciados diretamente pelo kernel, liberando CPU de user-space.
- **Port sharing por prefixo**: várias aplicações podem compartilhar a mesma porta (ex.: 80/443) registrando prefixos de URL distintos (ex.: `http://+:80/app1/` e `http://+:80/app2/`). O provider registra o prefixo `http://+:<porta>/`.
- **Thread pool estático**: um pool pré-alocado de threads worker persistentes atende os requests sem overhead de criação de thread no caminho quente.
- **Auto-reset events**: sincronização otimizada, sem busy-waiting de CPU.
- **Performance (doc do core)**: cerca de **~12.000 req/s** com latências muito baixas.

---

## Privilégios administrativos e reserva de URL

Como o HttpSys registra prefixos de URL diretamente no kernel do Windows, rodar a aplicação em portas como 80, 443 ou outras portas customizadas exige:

1. **Rodar a aplicação como Administrador** (prompt elevado); ou
2. **Reservar o namespace de URL** para usuários não-administrativos, uma única vez, em um PowerShell elevado:

```powershell
netsh http add urlacl url=http://+:9095/ user=Todos
# Em Windows em inglês, use "Everyone" no lugar de "Todos"
netsh http add urlacl url=http://+:9095/ user=Everyone
```

Para remover a reserva:

```powershell
netsh http delete urlacl url=http://+:9095/
```

O comando relacionado `netsh http add sslcert` vincula um certificado a um prefixo no `http.sys` — mas isso **não habilita HTTPS no provider Horse**: o provider registra apenas um prefixo `http://` e serve somente HTTP (veja abaixo).

---

## Defaults e API pública

```pascal
THorseProviderHttpSys = class(THorseProviderAbstract)
  class property Host: string read GetHost write SetHost;
  class property Port: Integer read GetPort write SetPort;
  class procedure Listen; overload; override;
  class procedure Listen(const APort: Integer; const AHost: string = 'localhost';
    const ACallbackListen: TProc = nil; const ACallbackStopListen: TProc = nil); reintroduce; overload; static;
  class procedure Listen(const APort: Integer; const ACallbackListen: TProc;
    const ACallbackStopListen: TProc = nil); reintroduce; overload; static;
  class procedure Listen(const AHost: string; const ACallbackListen: TProc = nil;
    const ACallbackStopListen: TProc = nil); reintroduce; overload; static;
  class procedure Listen(const ACallbackListen: TProc; const ACallbackStopListen: TProc = nil); reintroduce; overload; static;
  class procedure ListenWithConfig(const APort: Integer; const AConfig: THorseCrossSocketConfig); override;
  class function GetActivePort: Integer; override;
  class procedure StopListen; override;
  class procedure StopListenGraceful(const ATimeoutMS: Integer = 5000); override;
  class function IsRunning: Boolean;
  class property ServerSessionId: HTTP_SERVER_SESSION_ID read FServerSessionId;
  class property UrlGroupId: HTTP_URL_GROUP_ID read FUrlGroupId;
  class property ReqQueue: THandle read FReqQueue;
end;
```

Defaults:

| Propriedade | Default |
|---|---|
| `Port` | `9000` |
| `Host` | `'0.0.0.0'` |

Note que a overload `Listen(APort, AHost, ...)` tem default `'localhost'` para `AHost` — passe o host explicitamente quando quiser escutar em todas as interfaces. `StopListenGraceful(ATimeoutMS = 5000)` **é implementado** neste provider. `ServerSessionId`, `UrlGroupId` e `ReqQueue` expõem os handles internos do `http.sys` (diagnóstico/interop — não são API de aplicação).

---

## HttpSys NÃO oferece HTTPS

O provider HttpSys serve **somente HTTP**. Ele registra um prefixo `http://+:<porta>/` no `http.sys` e não configura TLS: não há `THorse.IOHandleSSL` nem campos TLS neste provider, e valores TLS não-default em `THorseCrossSocketConfig` são rejeitados em `ListenWithConfig`.

Para HTTPS com HttpSys, termine o TLS em um reverse proxy (Nginx/Caddy) na frente do executável Horse — o mesmo padrão recomendado para epoll e IOCP. O ponto é reforçado em [HTTPS e TLS](../guide/ssl-tls.md): `netsh http add sslcert` não muda isso no lado do Horse.

## Compatibilidade

| Recurso | Suporte | Nota |
|---|---|---|
| Plataforma | Windows | 7 / Server 2008 ou superior |
| Compiladores | Delphi e Lazarus | |
| Tipos de lifecycle | Console, VCL, Daemon | self-hosted |
| Keep-alive | ✔ | gerenciado pelo `http.sys` |
| WebSocket | ✘ | fail-fast 501 em `Res.UpgradeToWebSocket`; veja [WebSocket (API)](../api/websocket.md) |
| Streaming | ✔ | factory própria (`HttpSysStreamWriterFactory`); veja [Streaming (API)](../api/streaming.md) |
| HTTPS | ✘ | só HTTP; use reverse proxy |

---

--8<-- "includes/abbreviations.md"
