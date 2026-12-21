---
title: Middlewares no Horse
type: iniciante
order: 1
---

# Middlewares no Horse

Um middleware é um procedimento que roda antes — ou ao redor — do handler da rota, recebendo a requisição, a resposta e um `Next`. É o lugar da lógica transversal da API: autenticação, log, CORS, parse do corpo JSON, compressão, tratamento de erros. O Horse separa os middlewares em dois grupos: os **oficiais**, mantidos pela [HashLoad](https://github.com/HashLoad) em repositórios próprios, e os **da comunidade**, mantidos por terceiros. Se você nunca usou um middleware, comece por [Usando middlewares](using-middlewares.md); se quer criar o seu, leia [Escrevendo middlewares](writing-middlewares.md).

## Uma composição típica

Na prática, um servidor Horse combina vários middlewares numa cadeia. Uma composição típica, do mais externo ao mais interno, é:

```text
HandleException → Logger → CORS → Jhonson → JWT → Rotas
```

```delphi
THorse
  .Use(HandleException) // 1. mais externo — exceções viram respostas limpas
  .Use(Logger)          // 2. log de cada requisição
  .Use(CORS)            // 3. headers CORS
  .Use(Jhonson)         // 4. parse do corpo JSON
  .Use(JWT(SECRET));    // 5. autenticação, próximo do handler

THorse.Get('/users', ListUsers);
```

## A ordem importa

A ordem de registro é a ordem de execução — o primeiro registrado é o mais externo da cebola (veja [Usando middlewares](using-middlewares.md)). Duas regras de ordem são obrigatórias entre os oficiais:

- **`Compression` antes do `Jhonson`**: a compressão precisa envolver o corpo já serializado; registrada depois, ela não comprime nada.
- **`Jhonson` antes do `HandleException`**: o `HandleException` depende do Jhonson para serializar a resposta de erro em JSON (é o pré-requisito declarado no README do `handle-exception`, e o Boss o instala junto).

> **Nota:** a composição típica acima registra o `HandleException` como o mais externo, enquanto o README do `handle-exception` pede o `Jhonson` antes dele. As duas ordens circulam na documentação e nos READMEs; na dúvida, siga o README do `handle-exception` (Jhonson antes) e veja a discussão em `NOTES.md` do lote.

## 🧬 Middlewares oficiais

Cada middleware oficial vive no seu próprio repositório, com versão própria. A versão do Horse usada como referência nestas páginas é a **3.3.16**.

| Middleware | Repositório | Versão | Delphi | Lazarus | Descrição |
| --- | --- | --- | --- | --- | --- |
| [Jhonson](jhonson.md) | [HashLoad/jhonson](https://github.com/HashLoad/jhonson) | 1.2.5 | ✔️ | ✔️ | Parse do corpo JSON (`Req.Body<T>`) |
| [Horse JWT](horse-jwt.md) | [HashLoad/horse-jwt](https://github.com/HashLoad/horse-jwt) | 2.0.23 | ✔️ | ✔️ | Autenticação via **JWT** |
| [Horse CORS](horse-cors.md) | [HashLoad/horse-cors](https://github.com/HashLoad/horse-cors) | 1.0.9 | ✔️ | ✔️ | Habilita o **CORS** |
| [Octet Stream](octet-stream.md) | [HashLoad/horse-octet-stream](https://github.com/HashLoad/horse-octet-stream) | 1.9.13 | ✔️ | ✔️ | Envio e recebimento de **streams** (arquivos) |
| [Horse Basic Auth](basic-auth.md) | [HashLoad/horse-basic-auth](https://github.com/HashLoad/horse-basic-auth) | 1.2.6 | ✔️ | ✔️ | Autenticação **Basic** (usuário/senha) |
| [Horse Compression](horse-compression.md) | [HashLoad/horse-compression](https://github.com/HashLoad/horse-compression) | 1.1.15 | ✔️ | ✔️ | Compressão **DEFLATE/GZIP** da resposta |
| [Handle Exception](handle-exception.md) | [HashLoad/handle-exception](https://github.com/HashLoad/handle-exception) | 0.2.1 | ✔️ | ✔️ | Tratamento de exceções com resposta em JSON |
| [Horse Logger](horse-logger/how-to-use.md) | [HashLoad/horse-logger](https://github.com/HashLoad/horse-logger) | 2.0.11 | ✔️ | ✔️ | Log de acesso (manager + providers) |
| [Horse Logger — Console](horse-logger/providers/console.md) | [HashLoad/horse-logger-provider-console](https://github.com/HashLoad/horse-logger-provider-console) | 1.0.11 | ✔️ | ✔️ | Provider de log para o **console** |
| [Horse Logger — Arquivo](horse-logger/providers/file.md) | [HashLoad/horse-logger-provider-logfile](https://github.com/HashLoad/horse-logger-provider-logfile) | 1.0.15 | ✔️ | ✔️ | Provider de log para **arquivo** |
| [Response Cache](response-cache.md) | [HashLoad/response-cache](https://github.com/HashLoad/response-cache) | 1.0.0 | ? | ? | Cache de respostas HTTP |
| [Horse Wizard](horse-wizard.md) | [HashLoad/horse-wizard](https://github.com/HashLoad/horse-wizard) | 1.0.0 | ✔️ | ❌ | Wizard de projeto e controller na IDE Delphi |

## 🌱 Middlewares da comunidade

Estes middlewares são criados e mantidos pela comunidade Horse. Se você criou um middleware e quer que ele apareça nesta lista, envie um `pull request` no [horse-doc](https://github.com/HashLoad/horse-doc).

| Middleware | Delphi | Lazarus |
| --- | --- | --- |
| [bittencourtthulio/etag](https://github.com/bittencourtthulio/Horse-ETag) | ✔️ | ✔️ |
| [bittencourtthulio/paginate](https://github.com/bittencourtthulio/Horse-Paginate) | ✔️ | ✔️ |
| [bittencourtthulio/cachecontrol](https://github.com/bittencourtthulio/horse-cachecontrol) | ✔️ | ❌ |
| [gabrielbaltazar/gbswagger](https://github.com/gabrielbaltazar/gbswagger) | ✔️ | ❌ |
| [WillHubner/socketIO](https://github.com/WillHubner/Horse-SocketIO) | ✔️ | ❌ |
| [dliocode/ratelimit](https://github.com/dliocode/horse-ratelimit) | ✔️ | ❌ |
| [dliocode/slowdown](https://github.com/dliocode/horse-slowdown) | ✔️ | ❌ |
| [giorgiobazzo/upload](https://github.com/giorgiobazzo/horse-upload) | ✔️ | ❌ |
| [dliocode/query](https://github.com/dliocode/horse-query) | ✔️ | ❌ |
| [CarlosHe/healthcheck](https://github.com/CarlosHe/horse-healthcheck) | ✔️ | ❌ |
| [CarlosHe/staticfiles](https://github.com/CarlosHe/horse-staticfiles) | ✔️ | ❌ |
| [CachopaWeb/horse-server-static](https://github.com/CachopaWeb/horse-server-static) | ✔️ | ✔️ |
| [arvanus/horse-exception-logger](https://github.com/arvanus/horse-exception-logger) | ✔️ | ✔️ |
| [claudneysessa/Horse-CSResponsePagination](https://github.com/claudneysessa/Horse-CSResponsePagination) | ✔️ | ❌ |
| [claudneysessa/Horse-XSuperObjects](https://github.com/claudneysessa/Horse-XSuperObjects) | ✔️ | ❌ |
| [andre-djsystem/horse-bearer-auth](https://github.com/andre-djsystem/horse-bearer-auth) | ✔️ | ✔️ |
| [andre-djsystem/horse-manipulate-request](https://github.com/andre-djsystem/horse-manipulate-request) | ✔️ | ✔️ |
| [andre-djsystem/horse-manipulate-response](https://github.com/andre-djsystem/horse-manipulate-response) | ✔️ | ✔️ |
| [antoniojmsjr/Horse-IPGeoLocation](https://github.com/antoniojmsjr/Horse-IPGeoLocation) | ✔️ | ❌ |
| [antoniojmsjr/Horse-XMLDoc](https://github.com/antoniojmsjr/Horse-XMLDoc) | ✔️ | ❌ |
| [isaquepinheiro/horse-jsonbr](https://github.com/HashLoad/JSONBr) | ✔️ | ❌ |
| [IagooCesaar/Horse-JsonInterceptor](https://github.com/IagooCesaar/Horse-JsonInterceptor) | ✔️ | ❌ |
| [dliocode/horse-datalogger](https://github.com/dliocode/horse-datalogger) | ✔️ | ❌ |
| [weslleycapelari/horse-documentation](https://github.com/weslleycapelari/horse-documentation) | ✔️ | ❌ |
| [weslleycapelari/horse-validator](https://github.com/weslleycapelari/horse-validator) | ✔️ | ❌ |
| [regyssilveira/horse-rate-limit](https://github.com/regyssilveira/horse-rate-limit) | ✔️ | ✔️ |
| [regyssilveira/horse-compression-v2](https://github.com/regyssilveira/horse-compression-v2) | ✔️ | ✔️ |
| [regyssilveira/horse-static](https://github.com/regyssilveira/horse-static) | ✔️ | ✔️ |
| [regyssilveira/horse-dto](https://github.com/regyssilveira/horse-dto) | ✔️ | ✔️ |
| [regyssilveira/horse-rbac](https://github.com/regyssilveira/horse-rbac) | ✔️ | ✔️ |
| [regyssilveira/horse-schema-validation](https://github.com/regyssilveira/horse-schema-validation) | ✔️ | ✔️ |
| [regyssilveira/horse-multipart](https://github.com/regyssilveira/horse-multipart) | ✔️ | ✔️ |
| [regyssilveira/horse-helmet](https://github.com/regyssilveira/horse-helmet) | ✔️ | ✔️ |
| [regyssilveira/horse-ssl-redirect](https://github.com/regyssilveira/horse-ssl-redirect) | ✔️ | ✔️ |
| [regyssilveira/horse-crud](https://github.com/regyssilveira/horse-crud) | ✔️ | ✔️ |
| [regyssilveira/horse-request-id](https://github.com/regyssilveira/horse-request-id) | ✔️ | ✔️ |
| [regyssilveira/horse-sanitize](https://github.com/regyssilveira/horse-sanitize) | ✔️ | ✔️ |
| [usofm/horse-neon](https://github.com/usofm/horse-neon) | ✔️ | ❌ |
| [marcelojaloto/SwagDoc](https://github.com/marcelojaloto/SwagDoc) | ✔️ | ❌ |

O **SwagDoc** é o único middleware da comunidade com página própria nesta documentação: [SwagDoc](swagdoc.md) — ele gera o documento OpenAPI/Swagger da API e publica a interface de documentação. O **gbswagger** é o antecessor do SwagDoc: se você usa o gbswagger, veja o [guia de migração gbswagger → SwagDoc](https://github.com/marcelojaloto/SwagDoc/blob/master/Migration-gbswagger-to-SwagDoc.pt-BR.md).

## 📊 Telemetria

Estes middlewares são focados em observabilidade, métricas e rastreamento da aplicação:

| Middleware | Delphi | Lazarus |
| --- | --- | --- |
| [marcobreveglieri/horse-prometheus-metrics](https://github.com/marcobreveglieri/horse-prometheus-metrics) | ✔️ | ❌ |
| [regyssilveira/horse-opentelemetry](https://github.com/regyssilveira/horse-opentelemetry) | ✔️ | ✔️ |
| [regyssilveira/horse-prometheus](https://github.com/regyssilveira/horse-prometheus) | ✔️ | ✔️ |

## ⚠️ Avisos

- A **HashLoad não dá suporte** aos middlewares oferecidos pela comunidade. Dúvidas e problemas devem ser tratados diretamente no repositório de cada projeto.
- As versões na tabela de oficiais foram conferidas em 21/12/2026 e continuam sendo as últimas releases; confira a versão atual no repositório de cada middleware antes de instalar. A compatibilidade do Response Cache com Delphi/Lazarus ainda não foi confirmada — o README dele não traz essa informação.
- Caso tenha alguma sugestão, envie um **Pull Request**.

--8<-- "includes/abbreviations.md"
