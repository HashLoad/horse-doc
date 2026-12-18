---
title: Agentes de IA e skills
type: iniciante
order: 1
---

# Agentes de IA e skills

O repositório do Horse traz, em [`doc/skills/`](https://github.com/HashLoad/horse/tree/master/doc/skills), um conjunto de **skills para agentes de IA** — instruções escritas para que assistentes de código (Antigravity, Copilot, Claude e outros) trabalhem com o Horse seguindo as convenções do framework, em vez de adivinhar a API.

Cada skill é uma pasta `horse-<tema>/` com um arquivo `SKILL.md`. O agente carrega a skill correspondente à tarefa — roteamento, middlewares, provedores, segurança — e passa a gerar e revisar código dentro das regras daquele tema. O repositório também traz um `.agents/AGENTS.md` com as orientações gerais para agentes.

Esta página apenas **apresenta** as skills e aponta para o repositório — o conteúdo de cada skill vive no repositório do Horse e não é reproduzido aqui.

## As skills

São **20 pastas** em `doc/skills/`:

| Skill | Tema |
| ----- | ---- |
| [`horse-routing`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-routing) | Rotas, grupos, parâmetros e precedência |
| [`horse-request-response`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-request-response) | `THorseRequest` e `THorseResponse` |
| [`horse-middlewares`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-middlewares) | Uso de middlewares e ordem da cadeia |
| [`horse-writing-middleware`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-writing-middleware) | Como escrever um middleware |
| [`horse-providers`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-providers) | Provedores HTTP e tipos de aplicação |
| [`horse-websocket`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-websocket) | WebSocket |
| [`horse-telemetry-observability`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-telemetry-observability) | Telemetria e observabilidade |
| [`horse-security-auth`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-security-auth) | Segurança e autenticação |
| [`horse-ssl-tls`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-ssl-tls) | HTTPS e TLS |
| [`horse-database-pooling`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-database-pooling) | Pool de conexões de banco de dados |
| [`horse-dependency-injection`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-dependency-injection) | Injeção de dependência por request |
| [`horse-mvc-architecture`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-mvc-architecture) | Arquitetura MVC |
| [`horse-app-structure`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-app-structure) | Estrutura de projeto |
| [`horse-minimal-api`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-minimal-api) | API mínima |
| [`horse-multi-instance`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-multi-instance) | Múltiplas instâncias |
| [`horse-performance-tuning`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-performance-tuning) | Performance |
| [`horse-zero-allocation`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-zero-allocation) | Zero-allocation e arena |
| [`horse-files-streams`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-files-streams) | Arquivos e streams |
| [`horse-integration-tests`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-integration-tests) | Testes de integração |
| [`horse-lazarus-compatibility`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-lazarus-compatibility) | Compatibilidade com Lazarus/FPC |

A lista completa, com descrição de cada skill, está no [`skills/README.md`](https://github.com/HashLoad/horse/blob/master/doc/skills/README.md) do repositório — a tabela dele lista 19 skills; `horse-websocket` existe como pasta, mas não aparece na tabela.

## Regras críticas que as skills carregam

Algumas regras aparecem em várias skills e valem para qualquer código Horse — humano ou gerado por agente:

- **A ordem dos middlewares importa** (por exemplo, `Compression` antes do `Jhonson`; `Jhonson` antes do `HandleException`).
- **O Jhonson é o dono do JSON**: sem ele, `Req.Body` é só string; com ele, `Req.Body<T>` e `Res.Send<T>` trabalham com JSON parseado.
- **Parâmetros de rota usam `:`** (por exemplo, `/users/:id`).
- **Nunca compartilhar uma conexão de banco de dados entre requisições** — usar pool por request.
- **Os streams de `SendFile`, `Download` e `Render` pertencem ao response** — quem envia é dono do stream.

## Como usar

Aponte o seu agente para o repositório do Horse (`https://github.com/HashLoad/horse`) e para a skill do tema da tarefa, em `doc/skills/horse-<tema>/SKILL.md`. As skills são documentação de referência para o agente — o comportamento do framework continua documentado nestas páginas.

--8<-- "includes/abbreviations.md"
