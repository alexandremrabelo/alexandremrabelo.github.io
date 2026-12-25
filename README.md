# Site acadêmico de Alexandre Rabelo

Site em Jekyll, publicado pelo GitHub Pages direto da branch `main` (sem tema externo nem plugins).

## Onde editar

| O quê | Arquivo |
| --- | --- |
| Artigos, working papers, work in progress | `_data/papers.yml` |
| Bio, notícias, foto | `index.md` (foto em `assets/img/profile.jpg`) |
| Disciplinas e material de curso | `teaching.md` e pasta `teaching/` |
| Códigos e dados | `code.md` |
| CV | `cv.md` e o PDF em `files/cv.pdf` |
| Links (ORCID, Lattes, SSRN, Scholar) e menu | `_config.yml` |

Para esconder um item sem apagar, use `hidden: true` em `_data/papers.yml`.

## Ver localmente

    gem install jekyll
    jekyll serve

e abra http://localhost:4000.

## Publicar

Settings > Pages > Source: "Deploy from a branch", branch `main`, pasta `/ (root)`.
O GitHub Pages grátis exige repositório público.

## CV em PDF

O texto do CV fica em `_cv_source/cv.md`. Para gerar o PDF de novo:

    cd _cv_source
    pandoc cv.md -s -o cv.html --css cv.css --embed-resources --metadata pagetitle="CV Alexandre Rabelo"
    soffice --headless --convert-to pdf:writer_web_pdf_Export cv.html
    mv cv.pdf ../files/cv.pdf

## PDFs dos artigos

Salve em `files/papers/` e ponha o link no item em `_data/papers.yml`.
