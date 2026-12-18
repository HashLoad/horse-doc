---
title: AI agents and skills
type: beginner
order: 1
---

# AI agents and skills

The Horse repository ships, in [`doc/skills/`](https://github.com/HashLoad/horse/tree/master/doc/skills), a set of **skills for AI agents** — instructions written so that coding assistants (Antigravity, Copilot, Claude and others) work with Horse following the framework conventions, instead of guessing the API.

Each skill is a `horse-<topic>/` folder with a `SKILL.md` file. The agent loads the skill matching the task — routing, middlewares, providers, security — and starts generating and reviewing code within the rules of that topic. The repository also ships a `.agents/AGENTS.md` with general guidance for agents.

This page only **presents** the skills and points to the repository — the content of each skill lives in the Horse repository and is not reproduced here.

## The skills

There are **20 folders** in `doc/skills/`:

| Skill | Topic |
| ----- | ----- |
| [`horse-routing`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-routing) | Routes, groups, parameters and precedence |
| [`horse-request-response`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-request-response) | `THorseRequest` and `THorseResponse` |
| [`horse-middlewares`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-middlewares) | Using middlewares and chain order |
| [`horse-writing-middleware`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-writing-middleware) | How to write a middleware |
| [`horse-providers`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-providers) | HTTP providers and application types |
| [`horse-websocket`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-websocket) | WebSocket |
| [`horse-telemetry-observability`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-telemetry-observability) | Telemetry and observability |
| [`horse-security-auth`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-security-auth) | Security and authentication |
| [`horse-ssl-tls`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-ssl-tls) | HTTPS and TLS |
| [`horse-database-pooling`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-database-pooling) | Database connection pooling |
| [`horse-dependency-injection`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-dependency-injection) | Per-request dependency injection |
| [`horse-mvc-architecture`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-mvc-architecture) | MVC architecture |
| [`horse-app-structure`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-app-structure) | Project structure |
| [`horse-minimal-api`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-minimal-api) | Minimal API |
| [`horse-multi-instance`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-multi-instance) | Multiple instances |
| [`horse-performance-tuning`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-performance-tuning) | Performance |
| [`horse-zero-allocation`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-zero-allocation) | Zero-allocation and arena |
| [`horse-files-streams`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-files-streams) | Files and streams |
| [`horse-integration-tests`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-integration-tests) | Integration tests |
| [`horse-lazarus-compatibility`](https://github.com/HashLoad/horse/tree/master/doc/skills/horse-lazarus-compatibility) | Lazarus/FPC compatibility |

The full list, with a description of each skill, is in the repository's [`skills/README.md`](https://github.com/HashLoad/horse/blob/master/doc/skills/README.md) — its table lists 19 skills; `horse-websocket` exists as a folder but does not appear in the table.

## Critical rules the skills carry

Some rules appear in several skills and apply to any Horse code — human-written or agent-generated:

- **Middleware order matters** (for example, `Compression` before `Jhonson`; `Jhonson` before `HandleException`).
- **Jhonson owns JSON**: without it, `Req.Body` is just a string; with it, `Req.Body<T>` and `Res.Send<T>` work with parsed JSON.
- **Route parameters use `:`** (for example, `/users/:id`).
- **Never share a database connection between requests** — use a per-request pool.
- **The streams of `SendFile`, `Download` and `Render` belong to the response** — whoever sends owns the stream.

## How to use

Point your agent to the Horse repository (`https://github.com/HashLoad/horse`) and to the skill for the task's topic, at `doc/skills/horse-<topic>/SKILL.md`. The skills are reference documentation for the agent — the framework behavior remains documented on these pages.

--8<-- "includes/abbreviations.md"
