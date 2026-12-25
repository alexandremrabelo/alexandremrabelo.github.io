# Site acadêmico de Alexandre Rabelo

Site em Jekyll, publicado pelo GitHub Pages direto da branch `main` (sem tema externo nem plugins).

## Onde editar

| O quê | Arquivo |
| --- | --- |
| Artigos, working papers, work in progress | `_data/papers.yml` |
| Bio, notícias, foto | `index.md` (foto em `assets/img/profile.jpg`) |
| Disciplinas e material de curso | `teaching.md` e pasta `teaching/` |
| Códigos e dados | `code.md` |
| CV | `cv-latex/cv.tex` (fonte), `files/cv.pdf` (PDF) e `cv.md` (resumo na página) |
| Links (ORCID, Lattes, SSRN, Scholar) e menu | `_config.yml` |

Para esconder um item sem apagar, use `hidden: true` em `_data/papers.yml`.

## Ver localmente

    gem install jekyll
    jekyll serve

e abra http://localhost:4000.

## Publicar

Settings > Pages > Source: "Deploy from a branch", branch `main`, pasta `/ (root)`.
O GitHub Pages grátis exige repositório público.

## CV (LaTeX)

O CV fica em `cv-latex/cv.tex` (Palatino, títulos em azul, datas à esquerda). Para atualizar (requer LaTeX):

    cd cv-latex
    pdflatex cv.tex
    pdflatex cv.tex
    cp cv.pdf ../files/cv.pdf

No Overleaf: suba `cv-latex/cv.tex`, compile com pdfLaTeX e baixe o PDF para `files/cv.pdf`.
A página CV do site e o botão de download usam `files/cv.pdf`.

## PDFs dos artigos

Salve em `files/papers/` e ponha o link no item em `_data/papers.yml`.
