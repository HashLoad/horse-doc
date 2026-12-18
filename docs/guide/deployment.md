# Deploy

O mesmo código Horse, sete formas de deploy. Esta página é o cheatsheet: o padrão de 4 passos que vale para todas as formas, o código mínimo de cada shape, a tabela de sinais de desligamento e os problemas mais comuns. Para o modelo completo (provedor × tipo de aplicação) e os deep-dives de cada provedor, veja [Provedores](../providers.md); para HTTPS, veja [HTTPS e TLS](ssl-tls.md).

## O padrão de 4 passos

Toda forma de deploy segue os mesmos 4 passos:

1. **Definir exatamente um transporte** em Project Options → Conditional Defines — ou nenhum, para usar o padrão (Indy no Delphi, `fphttpserver` no FPC). Os defines de transporte são `HORSE_PROVIDER_*` (veja [abaixo](#defines-de-compilacao)); os dois defines de provedor são mutuamente exclusivos — `Horse.pas` rejeita a combinação em tempo de compilação.
2. **Escolher o tipo de projeto** da forma desejada.
3. **Chamar `THorse.Listen(porta)`** a partir do gancho de ciclo de vida correto daquela forma.
4. **Chamar `THorse.StopListen`** (ou `StopListenGraceful`) a partir do gancho de desligamento, para que o provedor esvazie as requisições ativas.

O comportamento em tempo de execução é dirigido por `IsConsole`:

- **`IsConsole = True`** (binário console, `{$APPTYPE CONSOLE}`) → `Listen` bloqueia a thread chamadora; o gancho de desligamento a desbloqueia via `StopListen`.
- **`IsConsole = False`** (VCL / LCL / TService) → `Listen` inicia as threads de I/O e retorna imediatamente; a thread chamadora fica livre para o loop de mensagens da GUI ou o loop de controle do serviço.

## As 7 formas de deploy

| Forma | `{$APPTYPE CONSOLE}` | Tipo de projeto | `Listen` a partir de | `StopListen` a partir de |
|---|:---:|---|---|---|
| Console (Delphi) | ✔ | Console Application | `begin … end.` | `SetConsoleCtrlHandler` |
| VCL (Delphi) | ❌ | VCL Forms Application | `FormCreate` | `FormClose` |
| Daemon Linux (Delphi) | ✔ | Console (alvo Linux64) | `begin … end.` | `signal(SIGTERM, …)` (POSIX) |
| Windows Service (Delphi) | ❌ | Service Application | `ServiceStart` (thread de trabalho) | `ServiceStop` |
| Daemon Linux (FPC) | ✔ | Console (FPC) | `begin … end.` | `fpSignal(SIGTERM, …)` |
| LCL desktop (FPC) | ❌ | Lazarus Application | `FormCreate` | `FormClose` |
| FPC HTTPApplication | ✔ | Console (FPC) | `begin … end.` | `fpSignal(SIGTERM, …)` |

A maioria das equipes entrega o mesmo código Horse como **daemon Linux** em produção e como binário **Console** ou **Windows Service** em desenvolvimento. Os Conditional Defines não mudam — só o alvo do projeto (Win64 / Linux64). Compile duas vezes, uma por SO.

## Código mínimo por forma

### Console (Delphi) — `SetConsoleCtrlHandler` para parar

```delphi
{$APPTYPE CONSOLE}
function CtrlHandler(dwCtrlType: DWORD): BOOL; stdcall;
begin
  if dwCtrlType in [CTRL_C_EVENT, CTRL_BREAK_EVENT, CTRL_CLOSE_EVENT, CTRL_SHUTDOWN_EVENT] then
  begin
    THorse.StopListen;
    Result := True;
  end
  else
    Result := False;
end;
begin
  SetConsoleCtrlHandler(@CtrlHandler, True);
  THorse.Listen(9000);
end.
```

Instale o handler **antes** de `Listen`: sem ele, o processo termina ao fim do `begin…end.` ou ignora o Ctrl-C sem esvaziar as requisições.

### VCL (Delphi) — `FormCreate` / `FormClose`

```delphi
procedure TfrmMain.FormCreate(Sender: TObject);
begin
  THorse.Listen(9000);
end;

procedure TfrmMain.FormClose(Sender: TObject; var Action: TCloseAction);
begin
  THorse.StopListen;
end;
```

### Daemon Linux (Delphi) — sinal POSIX + systemd

```delphi
{$APPTYPE CONSOLE}
{$IFDEF LINUX}
procedure HandleSignal(ASignal: Integer); cdecl;
begin
  THorse.StopListen;
end;
{$ENDIF}
begin
  {$IFDEF LINUX}
  signal(SIGTERM, @HandleSignal);
  signal(SIGINT, @HandleSignal);
  {$ENDIF}
  THorse.Listen(9000);
end.
```

Unit systemd (`/etc/systemd/system/myhorse.service`):

```ini
[Unit]
After=network.target
[Service]
Type=simple
ExecStart=/opt/myhorse/MyDaemon
Restart=on-failure
[Install]
WantedBy=multi-user.target
```

Depois de instalar a unit: `systemctl daemon-reload && systemctl enable --now myhorse`.

### Windows Service (Delphi) — TService

```delphi
procedure TMyHorseService.ServiceStart(Sender: TService; var Started: Boolean);
begin
  FListenerThread := TThread.CreateAnonymousThread(
    procedure
    begin
      THorse.Listen(9000);
    end);
  FListenerThread.FreeOnTerminate := False;
  FListenerThread.Start;
  Started := True;
end;

procedure TMyHorseService.ServiceStop(Sender: TService; var Stopped: Boolean);
begin
  THorse.StopListen;
  FListenerThread.WaitFor;
  FreeAndNil(FListenerThread);
  Stopped := True;
end;
```

`Listen` precisa rodar numa thread de trabalho: chamado diretamente na thread do SCM, ele bloquearia o `ServiceStart` e o serviço ficaria preso no estado "Starting".

Instalação e operação via os verbos padrão do SCM:

```bat
MyHorseServer.exe /install
sc start MyHorseService
sc stop  MyHorseService
MyHorseServer.exe /uninstall
```

Alternativa mais simples, sem escrever um TService: compile o binário Console acima e envolva-o com o [NSSM](https://nssm.cc/) — `nssm install MyHorseService C:\path\to\Console.exe`. O NSSM envia `Ctrl+Break` ao parar, que o `CtrlHandler` da forma Console captura.

### Daemon Linux (FPC) — `fpSignal` + systemd

```delphi
{$MODE DELPHI}{$H+}
{$APPTYPE CONSOLE}
{$IFDEF UNIX}
procedure HandleSignal(ASignal: cint); cdecl;
begin
  THorse.StopListen;
end;
{$ENDIF}
begin
  {$IFDEF UNIX}
  fpSignal(SIGTERM, @HandleSignal);
  fpSignal(SIGINT, @HandleSignal);
  {$ENDIF}
  THorse.Listen(9000);
end.
```

A unit systemd é idêntica à do daemon Delphi acima.

### LCL (FPC / Lazarus) — `FormCreate` / `FormClose`

```delphi
procedure TfrmMain.FormCreate(Sender: TObject);
begin
  THorse.Listen(9000);
end;

procedure TfrmMain.FormClose(Sender: TObject; var CloseAction: TCloseAction);
begin
  THorse.StopListen;
end;
```

### FPC HTTPApplication — binário console FPC

O mesmo código do daemon Linux FPC: `THorse.Listen` é dono do loop; não chame `fphttpapp.Application.Run`. Se alguma biblioteca espera que um `TFPHTTPApplication` exista, instancie-o, mas deixe o `Run` dele em paz.

## Tabela de sinais de desligamento

O sinal de parada muda conforme o SO e o supervisor. Todos os casos terminam no mesmo lugar: `THorse.StopListen` → o esvaziamento de requisições ativas do provedor → `Listen` retorna → o processo termina limpo.

| Supervisor | Sinal enviado | Como o seu código o captura |
|---|---|---|
| Terminal (Ctrl-C) | `SIGINT` / `CTRL_C_EVENT` | `SetConsoleCtrlHandler` (Windows) / `signal` / `fpSignal` (POSIX) |
| systemd | `SIGTERM` | Handler POSIX `signal` / `fpSignal` |
| Windows SCM | `SERVICE_CONTROL_STOP` | Evento `TService.OnStop` |
| NSSM | `Ctrl+Break` (via console) | `SetConsoleCtrlHandler` capturando `CTRL_BREAK_EVENT` |
| Fechamento de janela VCL / LCL | `WM_CLOSE` | Evento `TForm.OnClose` |
| Docker `docker stop` | `SIGTERM` (depois `SIGKILL`, após o período de carência) | Handler POSIX `signal` / `fpSignal` — o handler deve retornar em menos de 10 s |

Para esperar as requisições ativas terminarem em vez de cortá-las, troque `StopListen` por `StopListenGraceful(ATimeoutMS)` no gancho de desligamento — veja [Desligamento gracioso](graceful-shutdown.md). Atenção: o provedor epoll não implementa o desligamento gracioso.

## Defines de compilação

O Horse seleciona provedor e tipo de aplicação por Conditional Defines, em três eixos (veja o modelo completo em [Provedores](../providers.md)):

| Eixo | Defines novos | Aliases legados |
|---|---|---|
| Transporte (`HORSE_PROVIDER_*`) | `HORSE_PROVIDER_CROSSSOCKET`, `HORSE_PROVIDER_MORMOT`, `HORSE_PROVIDER_ICS`, `HORSE_PROVIDER_HTTPSYS`, `HORSE_PROVIDER_EPOLL`, `HORSE_PROVIDER_IOCP`, `HORSE_GRPC` | `HORSE_CROSSSOCKET` |
| Tipo de aplicação (`HORSE_APPTYPE_*`) | `HORSE_APPTYPE_VCL`, `HORSE_APPTYPE_DAEMON`, `HORSE_APPTYPE_LCL` | `HORSE_VCL`, `HORSE_DAEMON`, `HORSE_LCL` |
| Host (`HORSE_HOST_*`) | `HORSE_HOST_APACHE`, `HORSE_HOST_ISAPI`, `HORSE_HOST_CGI`, `HORSE_HOST_FCGI` | `HORSE_APACHE`, `HORSE_ISAPI`, `HORSE_CGI`, `HORSE_FCGI` |

Sem nenhum define, o padrão é o provedor Console com Indy (Delphi) ou o `Horse.Provider.FPC.HTTPApplication` com `fphttpserver` (FPC). O eixo Host vence e dispensa o provedor: num módulo Apache, ISAPI, CGI ou FastCGI, é o servidor host que é dono do socket — o Horse só recebe a requisição via WebBroker.

> **Built-in x pacote externo.** Indy, `fphttpserver`, HttpSys, epoll e IOCP são
> built-in (estão em `src/` do core). CrossSocket, mORMot2, ICS e nghttp2 são
> pacotes externos, em repositórios separados, com instalação manual — veja
> [Compiladores suportados](compiler-support.md).

## TLS por sistema operacional

O que enviar junto com o binário depende do provedor TLS escolhido:

| Provedor TLS | Linux | Windows |
|---|---|---|
| CrossSocket / mORMot2 (OpenSSL) | Instale `libssl`/`libcrypto` do sistema (`apt install libssl3`, `dnf install openssl-libs`, `apk add openssl`) ou envie os `.so` ao lado do binário com `LD_LIBRARY_PATH` na unit systemd | Envie as DLLs do OpenSSL ao lado do `.exe` (`libssl-3-x64.dll`, `libcrypto-3-x64.dll` para OpenSSL 3.x) — nunca em `C:\Windows\System32` |
| ICS (Delphi, Windows) | Não suportado (ICS V9.x não compila para POSIX) | Com os padrões do ICS V9.7, as DLLs do OpenSSL vão embutidas como recursos no executável e são extraídas para `C:\ProgramData\ICS-OpenSSL\` no primeiro uso — nenhum DLL separado é necessário nessa configuração |
| Indy (padrão Delphi) | DLLs/`.so` do OpenSSL junto ao binário | DLLs do OpenSSL junto ao `.exe` |

Regras que valem para todos: fixe **uma** família de versão do OpenSSL em todos os ambientes (1.1.x e 3.x não coexistem no mesmo processo); e, num Windows Service, as DLLs precisam estar na mesma pasta do `.exe` do serviço — o SCM não herda o `PATH` do usuário. O detalhe da configuração TLS de cada provedor está em [HTTPS e TLS](ssl-tls.md) e em [Provedores](../providers.md).

## Problemas comuns

| Sintoma | Causa | Correção |
|---|---|---|
| O processo termina imediatamente após iniciar | Binário console sem handler de sinal chega ao `end.` depois que `Listen` retorna | Instale o `CtrlHandler` / handler de `signal` **antes** de `Listen` |
| O form VCL trava na inicialização | `{$APPTYPE CONSOLE}` deixado acidentalmente no `.dpr` | Remova a diretiva; apps VCL/LCL precisam de `IsConsole = False` |
| O Windows Service trava em "Starting" | `ServiceStart` bloqueia porque `Listen` foi chamado direto na thread do SCM | Envolva `Listen` em `TThread.CreateAnonymousThread` (veja o snippet do TService) |
| systemd relata "main process exited, code=killed, status=15/TERM" | O processo não capturou o `SIGTERM` — o systemd precisou escalar | Instale o handler POSIX de sinal para o binário sair limpo com código 0 |
| `Address already in use` após reiniciar | O processo anterior segurava o socket e foi morto à força (sem esvaziamento limpo) | Chame sempre `StopListen`; no Docker, ajuste `--stop-grace-period=30s` |
| Requisições em andamento perdidas no desligamento | `Listen` retornou logo após `StopListen`, sem esperar o contador de requisições ativas | Use `StopListenGraceful` (veja [Desligamento gracioso](graceful-shutdown.md)) |
| ~60% de HTTP 500 sob carga no Indy (`EWebBrokerException: "Maximum number of concurrent connections exceeded"`) | O pool de módulos do WebBroker limitava `MaxConnections` a 32 | **Corrigido por padrão** — os provedores Indy elevam o teto para `DEFAULT_MAX_CONNECTIONS` (1024) quando `THorse.MaxConnections` não é definido. Ajuste com `THorse.MaxConnections := N` para ir além (só Indy) |
| Conexões recusadas / descartadas sob rajadas no Indy | O `ListenQueue` do Indy era 15 por padrão | **Corrigido por padrão** — os provedores Indy usam `DEFAULT_LISTEN_QUEUE` (511) quando `THorse.ListenQueue` não é definido; eleve o `somaxconn` do SO para acompanhar, sob concorrência muito alta |
| `EOSError: failed to load libssl` no Linux | Nenhum pacote OpenSSL instalado, ou o container mínimo só tem a `libc` | Instale `libssl3` / `libssl1.1` (Linux) ou copie as DLLs ao lado do binário (Windows) |
| HTTPS funciona em dev e falha em prod ("wrong version number") | Dev com OpenSSL 3.x, prod com 1.1.x (ou vice-versa) | Fixe uma família de versão em todos os ambientes |

## Veja também

- [Provedores](../providers.md) — o modelo de dois eixos e o catálogo completo
- [HTTPS e TLS](ssl-tls.md) — `THorse.IOHandleSSL` e o proxy reverso recomendado
- [Desligamento gracioso](graceful-shutdown.md) — `StopListenGraceful`, `ActiveRequests` e o `/health` com 503
- [Compiladores suportados](compiler-support.md) — versões de Delphi/FPC e a matriz plataforma × provedor

--8<-- "includes/abbreviations.md"
