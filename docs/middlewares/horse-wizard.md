---
title: Horse Wizard
type: iniciante
order: 1
---

# Horse Wizard

O **[Horse Wizard](https://github.com/HashLoad/horse-wizard)** é um assistente (wizard) para a IDE do Delphi que cria novos projetos Horse e novos controllers, com a estrutura inicial já pronta.

Ele **não é um middleware**: é uma ferramenta de desenvolvimento, instalada na IDE, que gera código. Depois de criado, o projeto gerado é um projeto Horse comum.

> **Versão:** 1.0.0 · **Repositório:** [HashLoad/horse-wizard](https://github.com/HashLoad/horse-wizard)

!!! warning "Estado do projeto"
    O Horse Wizard **não tem release desde 01/02/2022 (v1.0.0)** — é o item oficial mais desatualizado do ecossistema. O repositório recebeu commits depois dessa data, mas nenhuma versão nova foi publicada. **Confirme com os mantenedores se o wizard ainda é suportado nas versões atuais do Delphi e do Horse antes de adotá-lo.**

## O que faz

O wizard tem duas funções:

| Função | Descrição |
| ------ | --------- |
| **Horse Project** | Cria um projeto novo já com o Horse e seus middlewares oficiais. Alvos no Windows: Apache, CGI, Console, IIS, VCL e WinService. Alvos no Linux: Apache, Console e Daemon. |
| **Horse Controller** | Cria um controller novo, mapeando as rotas de cada verbo HTTP. |

## Pré-requisitos

- **TurboPack DOSCommand** (Delphi).

## Compatibilidade

| Delphi | Lazarus |
| ------ | ------- |
| ✔️     | ❌      |

O Horse Wizard é o **único item oficial sem suporte a Lazarus** — ele é um wizard da IDE do Delphi.

## Instalação

O README do repositório **não traz comando Boss nem passo a passo de instalação** — apenas um vídeo de demonstração e instalação. Nenhum passo de instalação foi incluído aqui para não inventar um procedimento não verificado.

Assista ao vídeo de demonstração/instalação: [Horse Wizard (YouTube)](https://www.youtube.com/watch?v=44gM_teUmzQ).

## Saiba mais

- Link para o repositório: [https://github.com/HashLoad/horse-wizard](https://github.com/HashLoad/horse-wizard).
- Caso tenha alguma sugestão, envie um **Pull Request**.
- O `horse-wizard` é gratuito e Open Source, está licenciado pela [MIT License](https://github.com/HashLoad/horse-wizard/blob/master/LICENSE).

--8<-- "includes/abbreviations.md"
