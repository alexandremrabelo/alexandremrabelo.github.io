# Como atualizar site, CV e Lattes

Roteiro para usar com o Claude (no Claude Duet ou no Claude Code, abrindo esta pasta). Diga a novidade, por exemplo "saiu o aceite do paper X" ou "nova orientação de TCC da Fulana", e peça para seguir este roteiro.

## Onde fica cada coisa

| O quê | Arquivo |
| --- | --- |
| Artigos (publicados, working papers, em andamento, relatórios) | `_data/papers.yml` (campos `_pt` para a versão em português; `hidden: true` esconde) |
| Notícias, destaque e áreas | `index.md` e `pt/index.md` |
| Ensino e orientações | `teaching.md` e `pt/ensino.md` |
| Cargos e formação (resumo) | `cv.md` e `pt/cv.md` |
| CV completo | `cv-latex/cv.tex` → `files/cv.pdf` |
| Links e menu | `_config.yml` |

## Passos

1. Conferir a fonte da novidade (e-mail de aceite, SSRN, DOI, ata de banca, site do coautor). Não inventar data, coautor ou veículo.
2. Atualizar o site em inglês e em português.
3. Atualizar `cv-latex/cv.tex`, compilar duas vezes (`pdflatex cv.tex`) e copiar o PDF para `files/cv.pdf`.
4. Gerar o site fora da pasta (`jekyll build -d /tmp/site-out`) e conferir as páginas mudadas.
5. Mostrar a lista de mudanças antes de publicar; com o sim, commit e push na `main` e conferir no ar.
6. Lattes: listar o que muda, editar no Chrome só com pedido explícito, e deixar o clique em Enviar para o Alexandre.

## Decisões já tomadas

- Sem link do GitHub no site; Code & Data fora do menu até haver repositório para mostrar.
- Só e-mails institucionais (Mackenzie e FGV).
- Foto do escritório, sem óculos, sem edição de IA.
- Títulos de artigos como publicados; o resto em EN e PT.

Uma rotina do Claude Duet revisa tudo a cada três meses (5/fev, 5/mai, 5/ago, 5/nov) e traz a lista do que falta.
