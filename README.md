# Página pessoal — Prof. Luiz Eduardo da Silva

Código-fonte da página pessoal publicada em <https://luizedsilva.github.io/>.

O site é feito com [Quarto](https://quarto.org) (projeto do tipo *website*),
a mesma ferramenta usada nos livros didáticos.

## Estrutura

| Arquivo | Conteúdo |
|---|---|
| `_quarto.yml` | Configuração do site: título, menu, tema e rodapé |
| `index.qmd` | Início: apresentação, formação, interesses de pesquisa e contato |
| `livros.qmd` | Livros didáticos (Prolog, Algoritmos, TLC, PDI) |
| `disciplinas.qmd` | Disciplinas, ementas e videoaulas |
| `projetos.qmd` | jswi, simtlc, Tales Ludos e projetos de extensão |
| `publicacoes.qmd` | Publicações |
| `agenda.qmd` | Agenda (Google Agenda incorporado) |
| `interesses.qmd` | Música (vídeos do YouTube) |
| `styles.css` | Estilos dos cartões e listas |
| `imagens/` | Imagens usadas nas páginas |

## Gerar e visualizar localmente

Pré-visualização com recarga automática:

```bash
quarto preview
```

Gerar o site completo na pasta `_site/`:

```bash
quarto render
```

## Publicação

A cada `push` na branch `main`, o workflow
[`.github/workflows/publish.yml`](.github/workflows/publish.yml) gera o site
com o Quarto e o publica no GitHub Pages. A pasta `_site/` não é versionada.

No repositório do GitHub, em *Settings → Pages*, a origem (*Source*) deve
estar como **GitHub Actions**.

Como o repositório se chama `luizedsilva.github.io`, o site fica na raiz do
domínio: <https://luizedsilva.github.io/>. Os livros continuam nos seus
próprios endereços (por exemplo, `https://luizedsilva.github.io/livro-pl/`).
