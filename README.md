# Site pessoal (GitHub Pages + Jekyll)

Portfólio e blog de projetos de eletrônica. O GitHub Pages gera o site a partir destes arquivos, então não é preciso instalar nada para publicar.

## 1. Publicação

O site é publicado pelo GitHub Pages a partir da branch `main` deste repositório (`EricFellip.github.io`) e fica em https://ericfellip.github.io. Qualquer alteração enviada para a `main` aparece no site em 1 ou 2 minutos.

## 2. Estrutura

```
_config.yml          configurações: título, links, plugins
index.html           página inicial
projetos.html        lista de projetos
blog.html            lista de artigos
sobre.md             página Sobre
_projetos/           uma página por projeto (Markdown)
_posts/              artigos publicados (Markdown)
_drafts/             rascunhos (não são publicados)
_layouts/            modelos das páginas
_includes/           cabeçalho e rodapé
assets/css/          estilo do site
assets/img/          imagens (renders, fotos, esquemáticos)
```

## 3. Escrever um artigo

Crie um arquivo em `_posts/` com o nome no formato `AAAA-MM-DD-titulo-curto.md`, por exemplo `_posts/2027-01-12-anatomia-de-um-boost.md`, começando assim:

```markdown
---
title: "Título do artigo"
resumo: Uma frase que aparece na lista do blog.
serie: Projeto de PCB do zero no KiCad   # opcional
projeto: boost-microamp                  # opcional: liga o artigo ao diário do projeto
math: true                               # só se o artigo tiver fórmulas
---

Texto em Markdown.

![Render da placa](/assets/img/boost-render.png)
```

As fórmulas usam LaTeX entre `$$`, cada uma em uma linha separada:

```markdown
$$
f_c = \frac{1}{2\pi R C}
$$
```

Há um rascunho de exemplo em `_drafts/anatomia-de-um-boost.md`. Ele não aparece no site até ser movido para `_posts/`.

## 4. Adicionar um projeto

Crie um arquivo em `_projetos/`, copiando `boost-microamp.md` como modelo. Os campos do topo:

| Campo | Uso |
| --- | --- |
| `title` | Nome do projeto |
| `slug` | Identificador curto, igual ao nome do arquivo; os artigos usam ele no campo `projeto` |
| `ordem` | Posição na lista (1 aparece primeiro) |
| `status` | `Em andamento` ou `Concluído` |
| `resumo` | Uma frase para o cartão |
| `ferramentas` | Lista de ferramentas e componentes principais |
| `repositorio` | Link para o repositório do projeto no GitHub |
| `imagem` | Render ou foto principal, em `assets/img/` |

## 5. Testar no computador (opcional)

Com Ruby instalado:

```bash
bundle install
bundle exec jekyll serve --drafts
```

O site abre em `http://localhost:4000`, incluindo os rascunhos.

## 6. Domínio próprio (opcional)

Depois de registrar um domínio (por exemplo, no Registro.br), configure em **Settings → Pages → Custom domain** e siga as instruções de DNS do GitHub.
