# Compiladores suportados

O Horse atende a uma ampla gama de versões de Delphi e Free Pascal. Esta página lista o que é suportado, o que é testado e as considerações por provedor e por tipo de aplicação.

**Versão do framework desta documentação: Horse 3.3.16.** Para o modelo de dois eixos (provedor × tipo de aplicação), veja [Provedores](../providers.md); para as formas de deploy de cada combinação, veja [Deploy](deployment.md).

## Delphi

| Versão | Versão do compilador | Status |
|---|---|---|
| Delphi 13 Florence | 38.0 | Suportado |
| Delphi 12 Athens | 36.0 | **Recomendado** |
| Delphi 11 Alexandria | 35.0 | Suportado |
| Delphi 10.4 Sydney | 34.0 | Suportado |
| Delphi 10.3 Rio | 33.0 | Suportado |
| Delphi 10.2 Tokyo | 32.0 | Suportado |
| Delphi 10.1 Berlin | 31.0 | Suportado |
| Delphi 10 Seattle | 30.0 | Suportado |
| Delphi XE8 | 29.0 | Suportado |
| Delphi XE7 | 28.0 | **Mínimo** |

O CI roda em Delphi 11 e 12, contra a suíte oficial de `tests/`. Versões abaixo de 10.4 recebem consideração de compatibilidade de código-fonte, mas não são exercitadas ativamente.

> **Mínimo verificado:** Delphi **XE7** é o mínimo suportado — confirmado no
> `README.md` do core e na `doc/compiler-support.md` (versão 3.3.16). É o mesmo
> dado citado na home e no FAQ desta documentação.

## Free Pascal / Lazarus

| Versão | Status |
|---|---|
| FPC 3.2.2 + Lazarus 2.2 | **Recomendado** |
| FPC 3.2.0 + Lazarus 2.0 | Suportado |
| FPC 3.3.1 (trunk) | Suportado com `{$MODE DELPHI}{$H+}` |

Todo programa Lazarus que usa o Horse começa com `{$MODE DELPHI}{$H+}` no `.lpr`, e os handlers são procedimentos nomeados (sem `@` implícito em alguns casos — o `getting-started.md` do core usa `@GetPing` ao registrar; o README usa `GetPing` sem `@`).

## Matriz plataforma × provedor

O conjunto de plataformas depende do provedor selecionado e do tipo de aplicação construído.

### Provedores self-hosted × plataforma

O provedor é quem é dono do socket. Indy é só Delphi; `fphttpserver` é só FPC; CrossSocket e mORMot2 atendem aos dois; ICS é só Delphi e só Windows (com ICS V9.x); HttpSys é só Windows (Delphi + FPC), built-in.

| Plataforma | Indy *(padrão Delphi)* | `fphttpserver` *(padrão FPC)* | CrossSocket *(`HORSE_PROVIDER_CROSSSOCKET`)* | mORMot2 *(`HORSE_PROVIDER_MORMOT`)* | ICS *(`HORSE_PROVIDER_ICS`)* | HttpSys *(`HORSE_PROVIDER_HTTPSYS`)* |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Windows x86 / x64 | ✔ | ✔ | ✔ *(IOCP)* | ✔ *(IOCP; também http.sys via `THttpApiServer`)* | ✔ *(OpenSSL 3.x/4.x; TLS 1.3, mTLS)* | ✔ *(http.sys, kernel-mode; built-in)* |
| Linux x64 | ✔ | ✔ | ✔ *(epoll, alvo principal)* | ✔ *(epoll)* | — *(ICS V9.x não compila para POSIX; precisa do ICS V10, ainda não suportado)* | — |
| macOS Intel / ARM64 | ✔ | ✔ | ✔ *(kqueue)* | ✔ | — | — |
| FreeBSD | — | ✔ | ✔ *(kqueue)* | ✔ *(kqueue)* | — | — |
| Android / iOS | — | — | — | — | — | — |

### Tipos de aplicação hospedados × plataforma

Estes não usam um provedor self-hosted — o processo host é dono do socket. A cobertura depende do que o host executa.

| Plataforma | Módulo Apache | ISAPI *(IIS)* | CGI | FastCGI |
|---|:---:|:---:|:---:|:---:|
| Windows x86 / x64 | ✔ | ✔ | ✔ | ✔ |
| Linux x64 | ✔ | — | ✔ | ✔ |
| macOS Intel / ARM64 | — | — | ✔ | — |
| FreeBSD | — | — | ✔ | — |
| Android / iOS | — | — | — | — |

(Apenas alvos de servidor — para código **cliente** HTTP, as bibliotecas HTTP do Delphi atendem a plataformas móveis mais amplas.)

## Notas por provedor

### Indy — padrão Delphi

- Funciona em todas as versões Delphi listadas acima. **Não disponível no FPC** — builds FPC usam `fphttpserver`.
- Units do provedor: `Horse.Provider.Console` / `Horse.Provider.VCL` / `Horse.Provider.Daemon`.
- As DLLs do OpenSSL (`libeay32.dll` / `ssleay32.dll` ou `libssl-1_1-x64.dll` / `libcrypto-1_1-x64.dll`) precisam acompanhar o binário para HTTPS.

### `fphttpserver` — padrão FPC

- Funciona em todas as versões FPC listadas acima. **Não disponível no Delphi** — builds Delphi usam Indy.
- Units do provedor: `Horse.Provider.FPC.Daemon` / `Horse.Provider.FPC.HTTPApplication` / `Horse.Provider.FPC.LCL`.
- SSL via OpenSSL, através dos handlers SSL HTTP padrão do FPC — sem dependência do Indy.

> **Nomes corretos das units.** `Horse.Provider.FPCHTTPApp` e `Horse.Provider.Lazarus`
> **não existem**. Os nomes corretos são `Horse.Provider.FPC.HTTPApplication` e
> `Horse.Provider.FPC.LCL`.

### CrossSocket — opcional, multi-compilador

- Requer **Delphi 10.2 Tokyo ou posterior** (a biblioteca `Delphi-Cross-Socket` usa `var` inline e tipos `System.Net` ausentes em versões anteriores).
- Requer **FPC 3.2.0 ou posterior** para builds FPC.
- Plataformas testadas: Windows x64, Linux x64, macOS ARM64.
- Substitui o Indy (Delphi) e o `fphttpserver` (FPC) por um único transporte assíncrono para os dois compiladores.
- **Instalação manual** (não via Boss): clone o [`winddriver/Delphi-Cross-Socket`](https://github.com/winddriver/Delphi-Cross-Socket) (upstream) e adicione seus caminhos de busca. O upstream **não** inclui o CnPack — clone também o [`cnpack/cnvcl`](https://github.com/cnpack/cnvcl) e adicione `Source/Common` + `Source/Crypto` ao caminho de busca (o `Utils.Hash.pas` do Delphi-Cross-Socket requer `CnMD5`, `CnSHA1`, `CnSHA2`, `CnSM3` e `CnPemUtils`, além das dependências transitivas).
- Alternativa suportada, num único clone: o release [`freitasjca/Delphi-Cross-Socket v1.0.3`](https://github.com/freitasjca/Delphi-Cross-Socket/releases/tag/v1.0.3), que inclui o CnPack e já traz aplicados dois patches de mTLS no `Net.CrossSslSocket.*`. Use-o quando `SSLVerifyPeer = True` ou quando preferir a conveniência de uma dependência só. Contrapartida: o fork fica atrás do histórico de commits do upstream entre sincronizações.
- Veja o [`horse-provider-crosssocket`](https://github.com/freitasjca/horse-provider-crosssocket#readme) para o roteiro completo de instalação e a matriz de testes por versão.

### mORMot2 — opcional, multi-compilador

- Compatível com **Delphi 7 até 12.3 Athens** — a maior faixa de compiladores de qualquer provedor, graças ao longo suporte legado do próprio mORMot. As units adaptadoras do Horse trazem guards `{$IF CompilerVersion >= 32.0}` (Delphi 10.2+) num pequeno número de fronteiras `Int64`/`Integer`; no mais, XE7+.
- Requer **FPC 3.2.0 ou posterior** para builds FPC.
- Plataformas testadas: Windows x86 / x64, Linux x64, macOS ARM64.
- Substitui o Indy (Delphi) e o `fphttpserver` (FPC) pelo `THttpServer` do [mORMot2](https://github.com/synopse/mORMot2) (IOCP / epoll) — Pascal puro, sem dependências de bibliotecas C compiladas para HTTP padrão. No Windows, troque o `THttpServer` pelo `THttpApiServer` para obter HTTP em kernel-mode http.sys sem mudar código.
- O mORMot2 **não** está disponível via `boss install` — clone o [synopse/mORMot2](https://github.com/synopse/mORMot2) diretamente e adicione as entradas de caminho documentadas no [`horse-provider-mormot`](https://github.com/freitasjca/horse-provider-mormot#readme).
- No Delphi, o build também requer os **blobs `.obj` pré-compilados** do `mormot2static.7z` (último release do mORMot2), extraídos em `mORMot2\static\delphi\`. Sem eles, o linker falha com `E1026 File not found: '..\..\static\delphi\zlibdeflate.obj'`. As variantes FPC usam arquivos `.o` em `mORMot2\static\<target>`, configurados pelos caminhos `-Fl` do projeto.
- Veja o [`horse-provider-mormot`](https://github.com/freitasjca/horse-provider-mormot#readme) para a matriz de testes por versão e o record de configuração (`THorseMormotConfig`).

### ICS — opcional, Delphi, Windows

- Requer **Delphi 2009 ou posterior** (o mínimo do OverbyteICS) — recomendado **10.4 Sydney+**, para acompanhar o restante do stack. **Só Delphi, só Windows.** O ICS V9.x recusa compilar para POSIX: o `OverbyteIcsTypes.pas` interrompe qualquer build POSIX com "ICS V9 does nbt build for Posix, use ICS V10". O Linux precisa do ICS V10 (em beta), que o provedor ainda não suporta. Um port para **Lazarus/FPC não é viável** — o ICS desliga o OpenSSL sob FPC.
- Substitui o Indy pelo `THttpServer` / `TSslHttpServer` do [OverbyteICS](https://wiki.overbyte.eu/wiki/index.php/ICS_Download). Valor distintivo: **OpenSSL 3.x / 4.x moderno** (TLS 1.3, SNI, mTLS); com os padrões do ICS V9.7 (`OpenSSL_Resource_Files`), as DLLs do OpenSSL vão embutidas como recursos e são extraídas no primeiro uso.
- **Instalação manual** (não via Boss): instale o OverbyteICS seguindo as **instruções oficiais do ICS** — baixe/clone o ICS (v9.x) e adicione sua pasta `Source/` ao caminho de busca; depois adicione `horse-provider-ics/src`.
- Limitações da v1: uploads precisam enviar `Content-Length` (corpos de requisição em chunks são rejeitados pelo ICS); keep-alive está desabilitado. Veja a seção *Known limitations* do README do provedor.
- Veja o [`horse-provider-ics`](https://github.com/freitasjca/horse-provider-ics#readme) para o setup, a suíte de testes A–K e as notas específicas do ICS.

### HttpSys — opcional, só Windows, built-in

- **Built-in no Horse** — a unit `Horse.Provider.HttpSys` acompanha o framework; **sem biblioteca externa, sem dependência Boss**. Basta adicionar `HORSE_PROVIDER_HTTPSYS` aos Conditional Defines do projeto.
- **Só Windows**, em **Delphi e FPC/Lazarus** — ele vincula a `httpapi.dll`, o stack HTTP kernel-mode **http.sys** do Windows (o mesmo stack do IIS). Selecioná-lo num alvo não-Windows é erro de compilação.
- Sem DLLs para enviar — o http.sys faz parte do SO. Dois pré-requisitos em nível de máquina se aplicam, porque o http.sys é global: uma **reserva de URL** (`netsh http add urlacl …`) para hosts que não sejam `localhost` ou portas privilegiadas, e um binding **`netsh http add sslcert …`** para HTTPS (o certificado vive no repositório do Windows, não num `.pem`).
- **Mutuamente exclusivo** com CrossSocket / mORMot2 / ICS.

## Tipos de aplicação hospedados

Apache / ISAPI / CGI / FastCGI **não usam um provedor self-hosted** — nem Indy, `fphttpserver`, CrossSocket, mORMot2, ICS ou HttpSys estão envolvidos. O processo host (Apache httpd, IIS, o servidor web) é dono do socket e entrega a requisição ao Horse via `Web.HTTPApp` (Delphi) ou subclasses `fpFCGI` / `fpHTTP` (FPC).

- **Módulo Apache** — Delphi (`Web.HTTPD24Impl`, `Web.ApacheApp`). Compile o `.so` / `.dll` correspondente à arquitetura do Apache.
- **Extensão ISAPI** — só Delphi (`Web.Win.ISAPIApp`). Windows + IIS. Combine a arquitetura com o pool de aplicações do IIS (pool 32-bit → build Win32).
- **CGI** — Delphi (`Web.CGIApp`) e FPC. Multiplataforma; um processo por requisição.
- **FastCGI** — FPC (`fpFCGI`). Processo persistente; fala com o servidor web via socket Unix ou TCP. O FCGI Delphi requer uma biblioteca de terceiros e não faz parte dos provedores distribuídos com o Horse.

## Guards de versão no código-fonte

O Horse usa alguns guards defensivos. Se você contribui com patches:

- `{$IF DEFINED(FPC)}` — ramifica código só-FPC (RTL diferente, sintaxe de generics diferente).
- `{$IF CompilerVersion >= 32.0}` — o Delphi 10.2 Tokyo introduziu retornos `Int64` em `TWebRequest.GetIntegerVariable` / `TWebResponse.SetIntegerVariable`. Tudo que sobrescreve esses métodos precisa do guard.
- `{$IF CompilerVersion >= 33.0}` — o Delphi 10.3 Rio introduziu `var` inline. O core do Horse evita `var` inline para continuar compilável no XE7.

Para cada mudança, **compile em teste** tanto em **Delphi** (por exemplo, `dcc32`, `dcc64`) quanto em **FPC** (`fpc`). Procedimentos anônimos, generics e os tipos Web/HTTPApp são os pontos de tropeço mais comuns entre compiladores.

## Relatando um bug específico de versão

Ao abrir uma issue:

1. Inclua a **versão exata de Delphi / FPC** e a **plataforma alvo** (Win64, Linux64, …).
2. Inclua o(s) **define(s) de provedor** ativo(s) no projeto.
3. Diga se o bug é reproduzível no sample do provedor correspondente, em `samples/`.

Com a plataforma e o provedor fixados, a triagem costuma ser rápida.

## Veja também

- [Deploy](deployment.md) — as formas de deploy por tipo de aplicação
- [Provedores](../providers.md) — o modelo de dois eixos: quais combinações provedor × tipo de aplicação existem e quais units cada uma usa

--8<-- "includes/abbreviations.md"
