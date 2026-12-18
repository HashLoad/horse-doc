---
title: Horse Wizard
type: beginner
order: 1
---

# Horse Wizard

The **[Horse Wizard](https://github.com/HashLoad/horse-wizard)** is a wizard for the Delphi IDE that creates new Horse projects and new controllers, with the initial structure already in place.

It **is not a middleware**: it is a development tool, installed in the IDE, that generates code. Once created, the generated project is an ordinary Horse project.

> **Version:** 1.0.0 · **Repository:** [HashLoad/horse-wizard](https://github.com/HashLoad/horse-wizard)

!!! warning "Project status"
    Horse Wizard has had **no release since 01/02/2022 (v1.0.0)** — it is the most outdated official item in the ecosystem. The repository received commits after that date, but no new version was published. **Confirm with the maintainers whether the wizard is still supported on current Delphi and Horse versions before adopting it.**

## What it does

The wizard has two functions:

| Function | Description |
| -------- | ----------- |
| **Horse Project** | Creates a new project already set up with Horse and its official middlewares. Targets on Windows: Apache, CGI, Console, IIS, VCL and WinService. Targets on Linux: Apache, Console and Daemon. |
| **Horse Controller** | Creates a new controller, mapping the routes of each HTTP verb. |

## Prerequisites

- **TurboPack DOSCommand** (Delphi).

## Compatibility

| Delphi | Lazarus |
| ------ | ------- |
| ✔️     | ❌      |

Horse Wizard is the **only official item without Lazarus support** — it is a Delphi IDE wizard.

## Installation

The repository README **provides no Boss command and no installation steps** — only a demonstration and installation video. No installation steps were included here, so as not to invent a procedure that has not been verified.

Watch the demonstration/installation video: [Horse Wizard (YouTube)](https://www.youtube.com/watch?v=44gM_teUmzQ).

## Learn more

- Link to the repository: [https://github.com/HashLoad/horse-wizard](https://github.com/HashLoad/horse-wizard).
- If you have any suggestions, send a **Pull Request**.
- `horse-wizard` is free and Open Source, licensed under the [MIT License](https://github.com/HashLoad/horse-wizard/blob/master/LICENSE).

--8<-- "includes/abbreviations.md"
