---
title: Como contribuir
type: iniciante
order: 1
---

# Como contribuir

Toda contribuição é bem-vinda ao **horse-doc** — correção de texto, tradução, exemplo novo ou página nova. Este guia explica como reportar um problema, enviar um pull request e rodar o site localmente.

## Antes de começar

- Confira as [issues abertas](https://github.com/HashLoad/horse-doc/issues) para não duplicar um trabalho já em andamento.
- Para mudanças maiores (página nova, reestruturação do nav, mudança de ferramenta), discuta antes no canal do Telegram [@hashload](https://t.me/hashload). Mudanças triviais — typo, ajuste de formatação — podem ir direto em pull request.

## Reportando issues

Abra uma [issue](https://github.com/HashLoad/horse-doc/issues/new/choose) para perguntas, pedidos de recurso e relatos de bug. Para facilitar a ajuda, inclua:

- O que você esperava encontrar e o que encontrou (com o link da página, se for o caso);
- Uma referência ou motivação, quando a ideia vier de outra documentação (por exemplo, um link para a página correspondente do Express ou do Fiber);
- Passos para reproduzir, no caso de um bug do site.

## Pull requests

1. Faça um fork do repositório e clone o seu fork:

    ```bash
    git clone git@github.com:<seu usuário>/horse-doc.git
    cd horse-doc
    ```

2. Crie uma branch a partir da `master`:

    ```bash
    git checkout -b minha-nova-pagina
    ```

3. Faça as alterações, confira o build local (abaixo) e envie o pull request para a `master`.

Mantenha cada pull request focado em um assunto. O workflow de build (`build-check.yml`) roda `mkdocs build` em todo PR para a `master` — um PR com o build quebrado não é mergeado.

## Rodando o site localmente

Você precisa de **Python 3.12** (a mesma versão usada pelos workflows do repositório) e **git**.

```bash
# 1. Clone o seu fork e entre no diretório do repositório
git clone git@github.com:<seu usuário>/horse-doc.git
cd horse-doc

# 2. Instale as dependências (na raiz do repositório)
pip install -r requirements.txt

# 3. Suba o servidor local de desenvolvimento
mkdocs serve
# O site fica disponível em http://127.0.0.1:8000, com reload automático

# 4. Confira o build completo antes de enviar o PR
mkdocs build
```

O deploy para o GitHub Pages acontece automaticamente a cada push na `master` (`mkdocs gh-deploy`).

## Regra bilíngue

O site é publicado em **português (padrão) e inglês**:

- Toda página precisa das duas versões: `docs/pagina.md` (pt) e `docs/pagina.en.md` (en). Páginas sem `.en.md` caem no fallback e aparecem em português no site em inglês.
- O título H1 da página é o título que aparece na navegação — mantenha o H1 da versão en traduzido.
- Inclua o snippet de abreviações no fim de todas as páginas:

    ```md
    --8<-- "includes/abbreviations.md"
    ```

- Os títulos das seções do nav são traduzidos em `mkdocs.yml` (`nav_translations` do plugin i18n). Ao criar uma seção nova, adicione a tradução correspondente.

## Dúvidas

- Dúvidas e suporte da comunidade: canal do Telegram [@hashload](https://t.me/hashload).
- Bugs e sugestões nesta documentação: [issues do repositório horse-doc](https://github.com/HashLoad/horse-doc/issues).

--8<-- "includes/abbreviations.md"
