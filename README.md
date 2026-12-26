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
| Links (ORCID, Lattes, SSRN, Scholar, LinkedIn) | `_config.yml` |
| Menu, rodapé e rótulos em cada língua | `_data/i18n.yml` |
| Versão em português | pasta `pt/` (`index.md`, `pesquisa.md`, `ensino.md`, `cv.md`, `codigo.md`) |

Para esconder um item sem apagar, use `hidden: true` em `_data/papers.yml`.

## Duas línguas

O inglês fica na raiz (`/`, `/research/`, ...) e o português em `/pt/` (`/pt/`, `/pt/pesquisa/`, ...).
Cada página tem no cabeçalho `lang: en` ou `lang: pt` e um `ref` (ex. `ref: research`); as duas versões de uma página têm o mesmo `ref`, e é assim que o botão PT | EN acha o par.
Ao mudar um texto, mude nas duas versões. Nos artigos, `summary_pt`, `note_pt`, `venue_pt` e `label_pt` são a versão em português.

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
