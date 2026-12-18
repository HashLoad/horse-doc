# Provedores

Hub dos provedores de transporte do Horse: como o Horse escolhe o que escuta na porta, quais providers existem, o que é built-in e o que é pacote externo, e quais são os defaults. Versão do Horse: **3.3.16**.

O código usa o termo *provider* para a camada de transporte HTTP (quem aceita o socket, faz o parse do request e escreve a resposta). O handler, as rotas e os middlewares são os mesmos em qualquer provider: o código da aplicação não muda quando o provider muda.

---

## O modelo de dois eixos (+ o eixo Host)

A seleção do provider acontece em **tempo de compilação**, por defines, em `Horse.pas`. São três eixos:

| Eixo | Prefixo | Significado |
|---|---|---|
| A · **Provider** | `HORSE_PROVIDER_*` | biblioteca de transporte HTTP — Indy (default Delphi), `fphttpserver` (default FPC), CrossSocket, mORMot2, ICS, HttpSys, epoll, IOCP, nghttp2 |
| B · **Application type** | `HORSE_APPTYPE_*` | forma do binário — Console (default), VCL, Daemon, LCL, HTTPApplication |
| C · **Host-managed** | `HORSE_HOST_*` | o servidor web é dono do socket — Apache, ISAPI, CGI, FastCGI |

Regras de composição:

- O eixo C **vence**: quando um `HORSE_HOST_*` está definido, nenhum provider é usado — o servidor web hospedeiro é dono do socket.
- Os eixos A e B combinam livremente (dentro do que cada provider suporta — veja a matriz abaixo).
- Combinações impossíveis são erro de compilação (`{$MESSAGE FATAL}` em `Horse.pas`): `HORSE_PROVIDER_*` × `HORSE_HOST_*`, VCL no FPC, LCL no Delphi, ISAPI no FPC e `HORSE_NOPROVIDER` combinado com qualquer outra coisa.
- `HORSE_NOPROVIDER` seleciona o provider abstrato (`Horse.Provider.Abstract.pas`): o núcleo funciona sem escutar em socket (uso embarcado/testes).

**Defaults quando nenhum define é informado:**

- **Delphi**: Indy + Console (`Horse.Provider.Console`).
- **FPC/Lazarus**: `fphttpserver` + HTTPApplication (`Horse.Provider.FPC.HTTPApplication`).

---

## Catálogo completo

### Built-in (neste repositório)

| Provider | Unit | Define | Compiladores |
|---|---|---|---|
| **Indy — Console** (default Delphi) | `Horse.Provider.Console` | *(nenhum)* | Delphi |
| **Indy — VCL** | `Horse.Provider.VCL` | `HORSE_APPTYPE_VCL` | Delphi |
| **Indy — Daemon** (Windows Service / systemd) | `Horse.Provider.Daemon` | `HORSE_APPTYPE_DAEMON` | Delphi |
| **Indy — Apache** | `Horse.Provider.Apache` | `HORSE_HOST_APACHE` | Delphi |
| **Indy — ISAPI** | `Horse.Provider.ISAPI` | `HORSE_HOST_ISAPI` | Delphi |
| **Indy — CGI** | `Horse.Provider.CGI` | `HORSE_HOST_CGI` | Delphi |
| **fphttpserver — HTTPApplication** (default FPC) | `Horse.Provider.FPC.HTTPApplication` | *(nenhum, FPC)* | FPC |
| **fphttpserver — Daemon** | `Horse.Provider.FPC.Daemon` | `HORSE_APPTYPE_DAEMON` | FPC |
| **fphttpserver — LCL** | `Horse.Provider.FPC.LCL` | `HORSE_APPTYPE_LCL` | FPC |
| **fphttpserver — Apache** | `Horse.Provider.FPC.Apache` | `HORSE_HOST_APACHE` | FPC |
| **fphttpserver — CGI** | `Horse.Provider.FPC.CGI` | `HORSE_HOST_CGI` | FPC |
| **fphttpserver — FastCGI** | `Horse.Provider.FPC.FastCGI` | `HORSE_HOST_FCGI` | FPC |
| **HttpSys** (Windows, kernel-mode) | `Horse.Provider.HttpSys` | `HORSE_PROVIDER_HTTPSYS` | Delphi, FPC |
| **epoll** (Linux, event loop) | `Horse.Provider.Epoll` | `HORSE_PROVIDER_EPOLL` | Delphi, FPC |
| **IOCP** (Windows, completion ports) | `Horse.Provider.IOCP` | `HORSE_PROVIDER_IOCP` | Delphi, FPC |
| **gRPC / HTTP/2 h2c** (nativo) | `Horse.Provider.Grpc` | `HORSE_GRPC` / registro manual | Delphi |
| Abstrato / base | `Horse.Provider.Abstract` | `HORSE_NOPROVIDER` | Delphi, FPC |

Detalhes de HttpSys, epoll e IOCP estão nas páginas próprias: [HttpSys](providers/httpsys.md), [epoll](providers/epoll.md), [IOCP](providers/iocp.md). O provider gRPC está em [gRPC](api/grpc.md).

### Pacotes externos (não estão neste repositório)

Estes providers vivem em repositórios separados e precisam ser instalados (Boss) antes de definir o `HORSE_PROVIDER_*` correspondente. Não têm página própria nesta documentação.

| Provider | Pacote | Define | Compiladores |
|---|---|---|---|
| **CrossSocket** | `freitasjca/horse-provider-crosssocket` | `HORSE_PROVIDER_CROSSSOCKET` | Delphi, FPC |
| **mORMot2** | `freitasjca/horse-provider-mormot` | `HORSE_PROVIDER_MORMOT` | Delphi, FPC |
| **ICS** (OverbyteICS V9.x) | `freitasjca/horse-provider-ics` | `HORSE_PROVIDER_ICS` | Delphi, Windows |
| **nghttp2** (HTTP/2 + gRPC, `libnghttp2` ≥ 1.59 em runtime) | `freitasjca/horse-provider-nghttp2` | `HORSE_PROVIDER_NGHTTP2` | Delphi, FPC |

Notas:

- **ICS é Delphi/Windows apenas** (ICS V9.x); selecionar `HORSE_PROVIDER_ICS` no FPC é erro de compilação (`FATAL`). O ICS V10 não é suportado no momento.
- CrossSocket e mORMot2 distribuem units de cross-product por application type (ex.: `Horse.Provider.CrossSocket.VCL`, `Horse.Provider.Mormot.FPC.LCL`); veja a matriz abaixo.
- O provider gRPC nativo (`Horse.Provider.Grpc`) não depende do nghttp2; o nghttp2 é um provider externo alternativo para HTTP/2 + gRPC.

---

## Defines: nomes novos e aliases legados

Os defines novos usam três namespaces explícitos. Os aliases legados continuam funcionando — `Horse.pas` os traduz para os novos no topo do arquivo.

| Define novo | Alias legado | Significado |
|---|---|---|
| `HORSE_PROVIDER_CROSSSOCKET` | `HORSE_CROSSSOCKET` | CrossSocket |
| `HORSE_PROVIDER_MORMOT` | — | mORMot2 |
| `HORSE_PROVIDER_ICS` | — | ICS |
| `HORSE_PROVIDER_HTTPSYS` | — | HttpSys |
| `HORSE_PROVIDER_EPOLL` | — | epoll |
| `HORSE_PROVIDER_IOCP` | — | IOCP |
| `HORSE_PROVIDER_NGHTTP2` | `HORSE_NGHTTP2` | nghttp2 |
| `HORSE_APPTYPE_VCL` | `HORSE_VCL` | VCL |
| `HORSE_APPTYPE_DAEMON` | `HORSE_DAEMON` | Daemon |
| `HORSE_APPTYPE_LCL` | `HORSE_LCL` | LCL |
| `HORSE_HOST_APACHE` | `HORSE_APACHE` | Apache |
| `HORSE_HOST_ISAPI` | `HORSE_ISAPI` | ISAPI |
| `HORSE_HOST_CGI` | `HORSE_CGI` | CGI |
| `HORSE_HOST_FCGI` | `HORSE_FCGI` | FastCGI |
| `HORSE_GRPC` | — | gRPC (registro manual via `THorseGrpcProvider`) |

Exemplo — combinação comum: Console assíncrono com CrossSocket: defina `HORSE_PROVIDER_CROSSSOCKET`. VCL com CrossSocket: `HORSE_PROVIDER_CROSSSOCKET` + `HORSE_APPTYPE_VCL`. Daemon Linux com mORMot2 no FPC: `HORSE_PROVIDER_MORMOT` + `HORSE_APPTYPE_DAEMON`.

---

## Matriz de compatibilidade

Provider × Application type. ✔ = suportado e expressível com os defines atuais. ❌ = arquitetonicamente impossível. n/a = combinação sem sentido.

|  | Console (D) | VCL (D) | Daemon (D) | Daemon (FPC) | LCL (FPC) | HTTPApplication (FPC) | Apache | ISAPI | CGI | FCGI |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Indy** *(default Delphi)* | ✔ | ✔ | ✔ | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| **fphttpserver** *(default FPC)* | n/a | n/a | n/a | ✔ | ✔ | ✔ | n/a | n/a | n/a | n/a |
| **CrossSocket** | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ | ❌ | ❌ |
| **mORMot2** | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ | ❌ | ❌ |
| **ICS** *(Delphi, Windows, ICS V9.x)* | ✔ | ✔ | ✔ | n/a | n/a | n/a | ❌ | ❌ | ❌ | ❌ |
| **HttpSys** *(Windows, built-in)* | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ | ❌ | ❌ |
| **epoll** *(Linux, built-in)* | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ | ❌ | ❌ |
| **IOCP** *(Windows, built-in)* | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ | ❌ | ❌ |
| *Host-managed* (Apache/ISAPI/CGI/FCGI) | n/a | n/a | n/a | n/a | n/a | n/a | ✔ | ✔ | ✔ | ✔ |

Notas sobre a matriz:

- **epoll e IOCP não aparecem na matriz da `doc/providers.md` do core** — as linhas foram acrescentadas aqui a partir da seleção em `Horse.pas`: os três providers built-in de transporte (HttpSys, epoll, IOCP) são selecionados diretamente pelo define, sem units de cross-product por application type. O define de application type não muda o transporte nesses providers.
- **❌**: Apache/ISAPI/CGI/FCGI são donos do socket; um transporte self-hosted assíncrono não pode coexistir com eles. `Horse.pas` impõe isso em tempo de compilação.
- **n/a**: o Indy não roda no FPC; o `fphttpserver` não roda no Delphi; tipos host-managed não usam provider self-hosted; tipos self-hosted não rodam sob o ciclo de vida de um host.
- CrossSocket e mORMot2 têm units de cross-product por application type (ex.: `Horse.Provider.CrossSocket.VCL`, `Horse.Provider.Mormot.FPC.Daemon`); por isso todas as células self-hosted são ✔.

---

## THorseCrossSocketConfig e ListenWithConfig

Configuração compartilhada dos providers, em `Horse.Provider.Config.pas`. É o contrato de `ListenWithConfig`:

```pascal
class procedure THorseProviderAbstract.ListenWithConfig(
  const APort: Integer; const AConfig: THorseCrossSocketConfig); virtual;
```

```pascal
THorseCrossSocketConfig = record
  IoThreads: Integer;
  KeepAliveTimeout: Integer;
  ReadTimeout: Integer;
  DrainTimeoutMs: Integer;
  MaxHeaderSize: Integer;
  MaxBodySize: Int64;
  MaxConnections: Integer;
  Compressible: Boolean;
  MinCompressSize: Int64;
  SSLEnabled: Boolean;
  SSLCertFile: string;
  SSLKeyFile: string;
  SSLKeyPassword: string;
  SSLCACertFile: string;
  SSLVerifyPeer: Boolean;
  SSLCipherList: string;
  SSLCipherSuitesTLS13: string;
  SSLMinVersion: THorseTlsMinVersion;
  class function Default: THorseCrossSocketConfig; static;
end;

THorseTlsMinVersion = (htvDefault, htvTLS12, htvTLS13);
```

Defaults de `THorseCrossSocketConfig.Default` — **validados em runtime com FPC 3.2.2** durante esta reescrita:

| Campo | Default | Nota |
|---|---|---|
| `IoThreads` | `0` | 0 = a biblioteca escolhe (núcleos da CPU) |
| `KeepAliveTimeout` | `30` (s) | reservado nos providers built-in |
| `ReadTimeout` | `20` (s) | reservado nos providers built-in |
| `DrainTimeoutMs` | `5000` (ms) | tempo de drenagem no desligamento |
| `MaxHeaderSize` | `8192` (8 KB) | igual ao default do nginx |
| `MaxBodySize` | `4194304` (4 MB) | |
| `MaxConnections` | `10000` | reservado nos providers built-in |
| `Compressible` | `False` | |
| `MinCompressSize` | `512` (bytes) | só comprime acima deste tamanho |
| `SSLEnabled` | `False` | |
| `SSLCertFile` / `SSLKeyFile` / `SSLKeyPassword` / `SSLCACertFile` | `''` | |
| `SSLVerifyPeer` | `False` | |
| `SSLCipherList` | `''` | ciphers TLS ≤ 1.2 |
| `SSLCipherSuitesTLS13` | `''` | cipher suites TLS 1.3, nomes exatos |
| `SSLMinVersion` | `htvDefault` | |

Uso:

```pascal
var
  LConfig: THorseCrossSocketConfig;
begin
  LConfig := THorseCrossSocketConfig.Default;
  LConfig.MaxBodySize := 16 * 1024 * 1024; // 16 MB
  THorse.ListenWithConfig(9000, LConfig);
end;
```

### TLS em ListenWithConfig (rejeição fail-fast)

Os **providers built-in rejeitam valores TLS não-default em `ListenWithConfig` antes de abrir o listener**: se `SSLEnabled` for `True` ou qualquer campo `SSL*` estiver preenchido, o provider levanta exceção em vez de servir HTTP mais fraco. É uma mudança de compatibilidade documentada no core: TLS nos providers built-in só existe no Indy (via `THorse.IOHandleSSL`, abaixo) — os demais providers servem HTTP puro e esperam terminação TLS no reverse proxy. Veja [HTTPS e TLS](guide/ssl-tls.md).

---

## THorse.IOHandleSSL (Indy, Delphi)

```pascal
// Horse.Provider.Console.pas — somente no provider Indy (Delphi)
class property IOHandleSSL: IHorseProviderIOHandleSSL read GetIOHandleSSL write SetIOHandleSSL;
```

Configuração fluente de TLS do Indy, em `Horse.Provider.IOHandleSSL.Contract.pas`. Cada método tem getter e setter fluente:

```pascal
IHorseProviderIOHandleSSL = interface
  function Active: Boolean; overload;
  function Active(const AValue: Boolean): IHorseProviderIOHandleSSL; overload;
  function CertFile: string; overload;
  function CertFile(const AValue: string): IHorseProviderIOHandleSSL; overload;
  function RootCertFile: string; overload;
  function RootCertFile(const AValue: string): IHorseProviderIOHandleSSL; overload;
  function KeyFile: string; overload;
  function KeyFile(const AValue: string): IHorseProviderIOHandleSSL; overload;
  function Method: TIdSSLVersion; overload;
  function Method(const AValue: TIdSSLVersion): IHorseProviderIOHandleSSL; overload;
  function SSLVersions: TIdSSLVersions; overload;
  function SSLVersions(const AValue: TIdSSLVersions): IHorseProviderIOHandleSSL; overload;
  function DHParamsFile: string; overload;
  function DHParamsFile(const AValue: string): IHorseProviderIOHandleSSL; overload;
  function CipherList: string; overload;
  function CipherList(const AValue: string): IHorseProviderIOHandleSSL; overload;
  function OnGetPassword: TPasswordEvent; overload;
  function OnGetPassword(const AValue: TPasswordEvent): IHorseProviderIOHandleSSL; overload;
end;
```

**Default: TLS 1.2** — `Method = sslvTLSv1_2` e `SSLVersions = [sslvTLSv1_2]` (antes o Indy herdava TLS 1.0). Regras:

- `Method` e `SSLVersions` configuram o mesmo IOHandler: **o último setter chamado vence**.
- `sslvSSLv23` **não é TLS 1.3** — é o modo "negociação automática" do OpenSSL.
- O `IdSSLOpenSSL` padrão vai no máximo até TLS 1.2.

```pascal
THorse.IOHandleSSL
  .CertFile('server.crt')
  .KeyFile('server.key')
  .SSLVersions([sslvTLSv1_2]);
THorse.Listen(9000);
```

`THorse.IOHandleSSL` só existe no provider Indy (Delphi). Não há equivalente nos providers epoll, IOCP, HttpSys ou `fphttpserver` — para HTTPS neles, use um reverse proxy (Nginx/Caddy) ou os providers CrossSocket/ICS. O guia completo está em [HTTPS e TLS](guide/ssl-tls.md).

---

## Defaults do Indy (Console/VCL/Daemon)

Propriedades de classe do provider Indy (`Horse.Provider.Abstract.pas` e `Horse.Provider.Console.pas`). Defina-as **antes** de `Listen`; o valor que você definir vence o default.

| Propriedade | Default | Nota |
|---|---|---|
| `THorse.MaxConnections` | `1024` | teto do pool de módulos WebBroker (o default do WebBroker é 32; 1024 evita HTTP 500 sob keep-alive + concorrência) |
| `THorse.ListenQueue` | `511` | backlog de escuta (o SO limita por `net.core.somaxconn` / `SOMAXCONN`) |
| `THorse.ReadTimeout` | `0` (ms) | 0 = sem timeout (bloqueia indefinidamente); ex.: `10000` = 10 s |
| `THorse.KeepConnectionAlive` | — | controla o keep-alive no Indy |
| `THorse.Host` | `'0.0.0.0'` | |
| `THorse.Port` | `9000` | |

```pascal
THorse.MaxConnections := 4096;   // opcional — substitui o default 1024
THorse.ListenQueue    := 1024;   // opcional — substitui o default 511
THorse.ReadTimeout    := 10000;  // opcional — 10 segundos por leitura
THorse.Listen(9000);
```

Essas configurações valem **somente para os providers Indy self-hosted** (Console/Daemon/VCL). Os demais providers têm seus próprios mecanismos (ou nenhum).

### TCP_NODELAY

Todos os providers self-hosted desabilitam o algoritmo de Nagle (`TCP_NODELAY`) em cada conexão aceita — no Indy, via `AContext.Binding.UseNagle := False` no `OnConnect`. Sem isso, no loopback Linux o ping-pong de request/resposta pequeno colide com o timer de ~40 ms do delayed-ACK do kernel e o throughput fica preso em ~44 ms/request. A família `fphttpserver` e os tipos host-managed **não** são alterados: o `fphttpserver` não expõe um hook limpo por conexão, e nos host-managed o front web server é dono da política de Nagle.

---

--8<-- "includes/abbreviations.md"
