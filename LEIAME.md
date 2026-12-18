# horse-doc

Documentação oficial do [Horse](https://github.com/HashLoad/horse) — um framework web rápido e minimalista, inspirado no Express, para Delphi e Free Pascal (Lazarus).

O site publicado é **https://hashload.github.io/horse-doc/** — português em `/`, inglês em `/en/`.

Este repositório contém apenas o código-fonte da documentação. O framework em si está em [HashLoad/horse](https://github.com/HashLoad/horse).

> 🇺🇸 Read this file in English: [README.md](README.md)

## Como o site é construído

- [MkDocs](https://www.mkdocs.org/) 1.6.1 com o tema [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) 9.7.7
- [mkdocs-static-i18n](https://github.com/ultrabug/mkdocs-static-i18n) 1.3.1 para os dois idiomas — português é o idioma padrão, inglês é a tradução
- Toda página existe nos dois idiomas: `docs/pagina.md` (pt) e `docs/pagina.en.md` (en). O plugin constrói os dois idiomas juntos, numa única execução.

## Requisitos

- **Python 3.12** ou mais recente (os workflows de CI usam Python 3.12 — ver `.github/workflows/blank.yml`)
- `pip` (já vem com o Python)
- Nenhuma outra ferramenta é necessária: o ambiente virtual usa o módulo `venv`, que já vem no Python.

## Rodar localmente

```bash
# 1. Clone o repositório
git clone https://github.com/HashLoad/horse-doc.git
cd horse-doc

# 2. Crie e ative um ambiente virtual
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS / Linux:
# source .venv/bin/activate

# 3. Instale as dependências
pip install -r requirements.txt

# 4. Inicie o servidor local (recarrega a cada salvamento)
mkdocs serve
```

Abra **http://127.0.0.1:8000** no navegador. Esse é o endereço padrão do MkDocs — nenhuma porta personalizada é necessária.

Para servir em outro endereço, passe-o explicitamente, por exemplo `mkdocs serve -a localhost:8080`.

## Build

```bash
mkdocs build
```

Isso gera o site estático em `site/`. O diretório é ignorado pelo git (ver `.gitignore`) — é um artefato de build, nunca commitado.

Para pegar avisos (links internos quebrados, páginas faltando) antes de abrir um pull request, rode o build estrito localmente:

```bash
mkdocs build --strict
```

## Como o site é publicado

A publicação é automática — ninguém faz deploy manualmente:

| Evento | Workflow | O que acontece |
|---|---|---|
| Push em `master` | `.github/workflows/blank.yml` | Instala o `requirements.txt`, roda `mkdocs build` e depois `mkdocs gh-deploy --force`, que publica o resultado na branch `gh-pages` (GitHub Pages). |
| Pull request para `master` | `.github/workflows/build-check.yml` | Instala o `requirements.txt` e roda `mkdocs build`. Só verifica se o site compila — nunca publica nada. Um build com erro bloqueia o PR. |

Resumindo: fez merge em `master` e o site se atualiza sozinho em poucos minutos.

## Adicionar uma página nova

Toda página precisa existir nos **dois idiomas** — uma página sem a sua tradução não é aceita. O plugin `mkdocs-static-i18n` usa o conteúdo em português como fallback para páginas sem o arquivo `.en.md`, então uma página não traduzida apareceria silenciosamente em português no site em inglês.

1. Crie os dois arquivos, com a mesma estrutura e um título H1 em cada idioma:
   - `docs/<caminho>/minha-pagina.md` — português (idioma padrão, sem sufixo)
   - `docs/<caminho>/minha-pagina.en.md` — inglês
2. Adicione a página **uma vez** no `nav` do `mkdocs.yml` (o nav é escrito em português; o título da página em inglês vem do H1 do arquivo `.en.md`):
   ```yaml
   nav:
     - Guia:
         - routing.md
         - guide/minha-pagina.md
   ```
3. Se você criou uma **seção nova**, traduza o título dela no `nav_translations` do locale `en`, no bloco do plugin `i18n` do `mkdocs.yml`:
   ```yaml
   plugins:
     - i18n:
         languages:
           - locale: en
             nav_translations:
               Guia: "Guide"
               Minha Seção Nova: "My New Section"
   ```
4. Nunca crie arquivos `*.pt.md` — o português é o idioma padrão e não usa sufixo.
5. Rode `mkdocs serve` e confira tanto `/minha-pagina/` quanto `/en/minha-pagina/` antes de abrir o PR.

### Onde ficam as páginas

| Diretório | Conteúdo |
|---|---|
| `docs/` | Páginas da raiz do site: home, primeiros passos, guias (`guide/`), referência da API (`api/`), provedores (`providers/`, hub em `providers.md`), FAQ |
| `docs/middlewares/` | Páginas de middlewares (catálogo, guias de conceito, uma página por middleware) |
| `docs/assets/` | Imagens usadas pelas páginas (ex.: a logo do Horse) |
| `includes/` | Snippets compartilhados pelas páginas (abreviações, incluídos com `--8<--`) |

## Estrutura do repositório

| Caminho | O que é |
|---|---|
| `docs/` | Todas as páginas da documentação (Markdown, pt + en) |
| `includes/` | Snippets compartilhados incluídos nas páginas |
| `mkdocs.yml` | Configuração do site: tema, plugins (incluindo o i18n), `nav`, `nav_translations` |
| `requirements.txt` | Dependências Python pinadas (`mkdocs==1.6.1`, `mkdocs-material==9.7.7`, `mkdocs-material-extensions==1.3.1`, `mkdocs-static-i18n==1.3.1`) |
| `.github/workflows/blank.yml` | Deploy para o GitHub Pages no push em `master` |
| `.github/workflows/build-check.yml` | Verificação de build nos pull requests para `master` |
| `README.md` | Este conteúdo em inglês |
| `LEIAME.md` | Este arquivo (português) |

## Como contribuir

Veja o [Guia de contribuição](https://hashload.github.io/horse-doc/guidelines/) (fonte: [`docs/guidelines.md`](docs/guidelines.md)).

A versão curta: faça um fork do repositório, crie uma branch, faça sua alteração (nos dois idiomas, como descrito acima), confira se o `mkdocs build` passa e abra um pull request para `master`.

## Comunidade

- **Telegram:** https://t.me/hashload
- **YouTube:** https://www.youtube.com/channel/UCl4IApn7H4mZ1V-nmNijL6A
- **Discord:** https://discord.gg/VBBPhv6m
- **Framework Horse:** https://github.com/HashLoad/horse
- **Issues desta documentação:** https://github.com/HashLoad/horse-doc/issues
