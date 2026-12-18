---
title: Bem-vindo
type: iniciante
order: 1
---

# Horse

![Horse](assets/horse.png){: style="display:block;margin-left:auto;margin-right:auto;width:30%;"}

O **[Horse](https://github.com/HashLoad/horse)** é um framework web rápido e minimalista para a construção de APIs REST em **Delphi** e **Lazarus**, inspirado no **Express** do Node.js. Sua arquitetura modular, estruturada em princípios como o SOLID, permite que a sua API contenha apenas os recursos essenciais ao seu funcionamento — o restante chega por [middlewares](middlewares/middlewares.md), instalados sob demanda.

**Versão atual:** 3.3.16 · **IDE:** Delphi e Lazarus · **Aplicações:** Console, Apache, ISAPI, CGI, FastCGI, Daemon (Windows Service / systemd) e VCL · **Plataformas:** Windows e Linux

## Primeiros passos

A forma mais simples de conhecer o Horse é instalar e rodar o primeiro servidor. Em poucos minutos você tem uma rota respondendo:

```delphi
uses Horse;

begin
  THorse.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse)
    begin
      Res.Send('pong');
    end);

  THorse.Listen(9000);
end.
```

Comece por aqui:

- [Instalação](installation.md) — instale o Horse com o Boss ou manualmente.
- [Olá mundo!](hello-world.md) — seu primeiro servidor, em Delphi e Lazarus.
- [Roteamento básico](basic-routing.md) — declare rotas com `THorse.Get`, `Post`, `Put` e `Delete`.

## O que o Horse oferece

- **Roteamento expressivo** — parâmetros de rota (`/users/:id`), query strings, grupos com prefixo e middlewares por rota. Veja [Roteamento](routing.md).
- **Requisição e resposta fluentes** — corpo JSON com o Jhonson, uploads multipart, cookies tipados e erros padronizados com `EHorseException`. Veja [Requisição e resposta](guide/request-response.md).
- **Recursos em tempo real** — [WebSocket](guide/websocket.md) nativo (RFC 6455) e [streaming](guide/streaming.md) NDJSON e SSE, sem dependências externas.
- **Vários provedores de transporte** — Indy (padrão no Delphi), fphttpserver (padrão no Lazarus), epoll, IOCP e HttpSys, além de CrossSocket, mORMot2 e ICS como pacotes externos. Veja [Provedores](providers.md).
- **Ecossistema de middlewares** — JSON, JWT, CORS, compressão, logs, cache e mais, mantidos pela HashLoad ou pela comunidade.

## HashLoad

A [HashLoad](https://github.com/HashLoad) é uma comunidade open-source no GitHub, mantenedora de projetos como o Horse e o Boss. O objetivo principal da comunidade é fomentar e incentivar projetos de código aberto, carentes na comunidade Delphi e Lazarus.

## Middlewares oficiais

Para um ecossistema mais organizado e modular, os [middlewares](middlewares/middlewares.md) oficiais ficam em repositórios separados:

| Middleware | Delphi | Lazarus | Descrição |
| --- | --- | --- | --- |
| [horse/json](https://github.com/HashLoad/jhonson) | ✔️ | ✔️ | Adiciona compatibilidade com **JSON** |
| [horse/basic-auth](https://github.com/HashLoad/horse-basic-auth) | ✔️ | ✔️ | Habilita a autenticação **Basic Auth** |
| [horse/cors](https://github.com/HashLoad/horse-cors) | ✔️ | ✔️ | Habilita o **CORS** |
| [horse/stream](https://github.com/HashLoad/horse-octet-stream) | ✔️ | ✔️ | Habilita o **stream de arquivos** |
| [horse/jwt](https://github.com/HashLoad/horse-jwt) | ✔️ | ✔️ | Habilita a autenticação via **JWT** |
| [horse/exception](https://github.com/HashLoad/handle-exception) | ✔️ | ✔️ | Habilita o **tratamento de exceções** |
| [horse/logger](https://github.com/HashLoad/horse-logger) | ✔️ | ✔️ | Habilita o **registro de logs** via console ou arquivo |
| [horse/compression](https://github.com/HashLoad/horse-compression) | ✔️ | ✔️ | Habilita a **compressão de conteúdo** |
| [horse/logger-provider-console](https://github.com/HashLoad/horse-logger-provider-console) | ✔️ | ✔️ | Provider de log para o **console** |
| [horse/logger-provider-logfile](https://github.com/HashLoad/horse-logger-provider-logfile) | ✔️ | ✔️ | Provider de log para **arquivo** |
| [horse/response-cache](https://github.com/HashLoad/response-cache) | ? | ? | Habilita o **cache de respostas HTTP** |
| [horse/wizard](https://github.com/HashLoad/horse-wizard) | ✔️ | ❌ | Assistente de criação de projetos e controllers na IDE |

A compatibilidade do `horse/response-cache` com Delphi e Lazarus ainda não foi confirmada — o repositório tem pouca documentação e a página própria do middleware ainda está sendo levantada.

## Middlewares de terceiros

Esta é uma lista de middlewares criados pela comunidade Horse. Se você criou um middleware também e deseja que ele apareça na lista abaixo, envie um `pull request`!

| Middleware | Delphi | Lazarus |
| --- | --- | --- |
| [bittencourtthulio/etag](https://github.com/bittencourtthulio/Horse-ETag) | ✔️ | ✔️ |
| [bittencourtthulio/paginate](https://github.com/bittencourtthulio/Horse-Paginate) | ✔️ | ✔️ |
| [bittencourtthulio/cachecontrol](https://github.com/bittencourtthulio/horse-cachecontrol) | ✔️ | ❌ |
| [gabrielbaltazar/gbswagger](https://github.com/gabrielbaltazar/gbswagger) | ✔️ | ❌ |
| [willhubner/socketIO](https://github.com/WillHubner/Horse-SocketIO) | ✔️ | ❌ |
| [dliocode/ratelimit](https://github.com/dliocode/horse-ratelimit) | ✔️ | ❌ |
| [dliocode/slowdown](https://github.com/dliocode/horse-slowdown) | ✔️ | ❌ |
| [giorgiobazzo/upload](https://github.com/giorgiobazzo/horse-upload) | ✔️ | ❌ |
| [dliocode/query](https://github.com/dliocode/horse-query) | ✔️ | ❌ |
| [CarlosHe/healthcheck](https://github.com/CarlosHe/horse-healthcheck) | ✔️ | ❌ |
| [CarlosHe/staticfiles](https://github.com/CarlosHe/horse-staticfiles) | ✔️ | ❌ |
| [CachopaWeb/horse-server-static](https://github.com/CachopaWeb/horse-server-static) | ✔️ | ❌ |
| [arvanus/horse-exception-logger](https://github.com/arvanus/horse-exception-logger) | ✔️ | ✔️ |
| [claudneysessa/Horse-CSResponsePagination](https://github.com/claudneysessa/Horse-CSResponsePagination) | ✔️ | ❌ |
| [claudneysessa/Horse-XSuperObjects](https://github.com/claudneysessa/Horse-XSuperObjects) | ✔️ | ❌ |
| [andre-djsystem/horse-bearer-auth](https://github.com/andre-djsystem/horse-bearer-auth) | ✔️ | ✔️ |
| [andre-djsystem/horse-manipulate-request](https://github.com/andre-djsystem/horse-manipulate-request) | ✔️ | ✔️ |
| [andre-djsystem/horse-manipulate-response](https://github.com/andre-djsystem/horse-manipulate-response) | ✔️ | ✔️ |
| [antoniojmsjr/Horse-IPGeoLocation](https://github.com/antoniojmsjr/Horse-IPGeoLocation) | ✔️ | ❌ |
| [marcelojaloto/SwagDoc](https://github.com/marcelojaloto/SwagDoc) | ✔️ | ❌ |

O [SwagDoc](middlewares/swagdoc.md) é o único middleware da comunidade com página própria nesta documentação — ele gera a documentação OpenAPI/Swagger da sua API. A lista completa, com o aviso de suporte, está no [catálogo de middlewares](middlewares/middlewares.md).

## Compatibilidade

Se você estiver interessado em utilizar o Horse no Delphi, informamos que a versão mínima compatível com o Horse é o **Delphi XE7**. Todas as versões superiores possuem compatibilidade com o framework Horse.

Caso esteja interessado em utilizar o Horse no Lazarus, recomendamos sempre que utilize a última versão disponível, visto que é uma IDE gratuita e não tem custos com a atualização da mesma. A versão recomendada é o **Lazarus 2.2 com FPC 3.2.2**.

--8<-- "includes/abbreviations.md"
