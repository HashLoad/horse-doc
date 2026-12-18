# HTTPS e TLS

Este guia mostra como servir uma API Horse por HTTPS, quando configurar o TLS direto na aplicação e quando deixar essa tarefa para um proxy reverso.

> **Versão:** Horse 3.3.16. A política de TLS descrita aqui vale para os provedores Indy embutidos (Console, Daemon e VCL) no Delphi.

## O que cada provider oferece

Nem todo provider do Horse faz TLS. Antes de escolher como habilitar o HTTPS, confirme o que o seu transporte suporta:

| Provider | HTTPS |
|---|---|
| Indy (Console, Daemon, VCL — padrão no Delphi) | Sim, via `THorse.IOHandleSSL` (OpenSSL) |
| HttpSys (Windows, embutido) | **Não** — só HTTP |
| IOCP (Windows, embutido) | **Não** — sem TLS; use proxy reverso ou ICS/CrossSocket |
| epoll (Linux, embutido) | **Não** — sem TLS; use proxy reverso |
| fphttpserver (padrão no FPC) | **Não** — sem TLS; use proxy reverso |

Se o seu provider não oferece HTTPS, vincular um certificado no sistema operacional não muda isso: a terminação TLS precisa acontecer em outro lugar — na prática, em um proxy reverso à frente do Horse (veja [Proxy reverso](#proxy-reverso-nginx-ou-caddy)).

## HTTPS no Indy: `THorse.IOHandleSSL`

O provider padrão (Indy) gerencia o TLS com a biblioteca OpenSSL, através da propriedade `THorse.IOHandleSSL`, do tipo `IHorseProviderIOHandleSSL` (unit `Horse.Provider.IOHandleSSL.Contract`).

Pré-requisitos:

- Um certificado (por exemplo, `server.crt`) e uma chave privada (por exemplo, `server.key`) em formato PEM.
- Os binários OpenSSL compatíveis com o adaptador `IdSSLOpenSSL` do Indy, na mesma pasta da aplicação ou no `Path` do sistema, na arquitetura correta (32 ou 64 bits).

```pascal
uses
  Horse,
  IdSSLOpenSSL; // unit do Indy com o adaptador OpenSSL

begin
  THorse.IOHandleSSL
    .CertFile('caminho/para/o/certificado.crt')
    .KeyFile('caminho/para/a/chave.key')
    .SSLVersions([sslvTLSv1_2]);

  THorse.Listen(9000);
end;
```

### A interface `IHorseProviderIOHandleSSL`

Todos os métodos são fluentes (retornam a própria interface) e têm sobrecarga de leitura — `CertFile` sem argumento devolve o valor atual, `CertFile('...')` define e retorna a interface para encadear:

| Método | Efeito |
|---|---|
| `Active: Boolean` / `Active(const AValue: Boolean)` | Habilita ou desabilita o handler SSL |
| `CertFile` / `CertFile(const AValue: string)` | Arquivo do certificado (PEM) |
| `RootCertFile` / `RootCertFile(const AValue: string)` | Arquivo do certificado raiz (cadeia de confiança) |
| `KeyFile` / `KeyFile(const AValue: string)` | Arquivo da chave privada (PEM) |
| `Method` / `Method(const AValue: TIdSSLVersion)` | Versão SSL/TLS única (ver abaixo) |
| `SSLVersions` / `SSLVersions(const AValue: TIdSSLVersions)` | Conjunto de versões permitidas |
| `DHParamsFile` / `DHParamsFile(const AValue: string)` | Arquivo de parâmetros Diffie-Hellman |
| `CipherList` / `CipherList(const AValue: string)` | Lista de cifras (TLS até 1.2) |
| `OnGetPassword` / `OnGetPassword(const AValue: TPasswordEvent)` | Evento chamado quando a chave privada pede senha |

### Versão padrão: só TLS 1.2

Novos handlers passam a aceitar **somente TLS 1.2 por padrão** — antes, herdava-se o padrão do Indy, que aceitava TLS 1.0. Aplicações que dependem de TLS 1.0 implícito precisam migrar seus clientes; configurações legadas explícitas continuam aceitas por compatibilidade, mas habilitar TLS 1.0/1.1 é desencorajado.

### `Method` vs. `SSLVersions`: o último setter vence

`Method(...)` e `SSLVersions(...)` são duas visões da **mesma** política — não são configurações independentes. O último setter chamado vence, usando a normalização do próprio Indy instalado. Por exemplo:

```pascal
THorse.IOHandleSSL
  .SSLVersions([sslvTLSv1])   // seria TLS 1.0...
  .Method(sslvTLSv1_2);       // ...mas este setter vence: vale TLS 1.2
```

`SSLVersions` é uma lista de permissão **não ordenada**, não uma lista de preferência ou de tentativas: com várias versões permitidas, Indy/OpenSSL negocia a maior versão suportada pelos dois lados. O Horse não tenta cada elemento na ordem do enum.

### `sslvSSLv23` não é TLS 1.3

`sslvSSLv23` é o seletor histórico de negociação do Indy — **não** é TLS 1.3. Ele mantém a semântica legada do Indy, incluindo a permissão para versões obsoletas de SSL. Prefira sempre um conjunto explícito de versões, como `[sslvTLSv1_2]`.

### Limite do adaptador padrão: no máximo TLS 1.2

O adaptador `IdSSLOpenSSL` que acompanha o Indy suporta **no máximo TLS 1.2** e exige binários OpenSSL compatíveis. Essa política **não** adiciona TLS 1.3 nem atualiza o OpenSSL. Se você precisa de TLS 1.3, use um provider externo com suporte a TLS (ICS, CrossSocket) ou um proxy reverso.

## HttpSys não oferece HTTPS

O provider HttpSys embutido (Windows, modo kernel) atende **apenas HTTP**. Ele não oferece HTTPS atualmente, e vincular um certificado com `netsh http add sslcert` não altera essa capacidade no Horse. Para servir HTTPS com HttpSys, use terminação TLS em um proxy reverso ou um provider com suporte a HTTPS documentado.

## Proxy reverso: Nginx ou Caddy

Em ambientes corporativos e de alta concorrência, a prática recomendada é colocar um **proxy reverso** (Nginx, Caddy ou Apache) à frente do servidor Horse e deixar o TLS com ele.

```
[ Cliente ]  --- ( HTTPS / porta 443 ) --->  [ Nginx / Caddy ]  --- ( HTTP / porta 9000 ) --->  [ API Horse ]
```

Vantagens:

1. **Segurança e isolação.** O proxy intercepta o tráfego público e repassa o tráfego limpo (geralmente via HTTP local) para o executável do Horse.
2. **Renovação automática.** Servidores de borda modernos como o Caddy gerenciam e renovam certificados Let's Encrypt válidos sem parar ou recompilar a aplicação Delphi.
3. **Desempenho.** O executável Delphi não gasta CPU com o *handshake* TLS.

Exemplo mínimo de Nginx (o Horse continua ouvindo HTTP na porta 9000, sem nenhuma configuração de TLS no código):

```nginx
server {
    listen 443 ssl;
    server_name api.exemplo.com;

    ssl_certificate     /etc/letsencrypt/live/api.exemplo.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.exemplo.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:9000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Detalhes que merecem atenção ao usar proxy reverso:

- **O Horse vê o IP do proxy, não o do cliente.** Se a aplicação precisa do IP real (logs, rate limit), leia o cabeçalho `X-Forwarded-For` — ou `Req.RemoteAddr` retornará o endereço do proxy. Veja [THorseRequest](../api/request.md).
- **A aplicação continua em HTTP internamente.** Não há nada a configurar no `THorse.IOHandleSSL` nesse desenho — e é justamente esse o ponto: o TLS termina no proxy.
- **Redirecione HTTP para HTTPS no proxy**, para que nenhum cliente alcance a API por HTTP puro sem perceber.

## Resumo da decisão

| Cenário | Recomendado |
|---|---|
| Desenvolvimento local ou teste rápido com HTTPS | `THorse.IOHandleSSL` com certificado autoassinado |
| Produção no Windows/Linux com um único servidor | Proxy reverso (Nginx/Caddy) + Horse em HTTP local |
| Produção e o time exige TLS 1.3 | Proxy reverso ou provider externo com TLS |
| Provider HttpSys, IOCP ou epoll | Proxy reverso (esses providers não fazem TLS) |

## Próximos passos

- [Segurança e autenticação](security-auth.md) — nunca transmita tokens ou credenciais por HTTP puro.
- [Provedores](../providers.md) — matriz de capacidades por provider.
- [Deploy](deployment.md) — formas de publicar a aplicação, incluindo systemd e serviços Windows.

--8<-- "includes/abbreviations.md"
