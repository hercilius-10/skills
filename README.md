# skills

Skills do [Claude Code](https://claude.com/claude-code) prontas pra instalar em qualquer projeto,
extraídas de uso real e publicadas isoladas aqui (fora do workspace privado onde nasceram).

## Skills disponíveis

**Copywriting e conteúdo**

| Skill | O que faz |
|---|---|
| [`schwartz-copy/`](schwartz-copy/) | Copy de resposta direta pela metodologia de Eugene Schwartz — diagnostica consciência do prospect e sofisticação do mercado antes de escrever. |
| [`ogilvy-copy/`](ogilvy-copy/) | Copy de marca e posicionamento pela metodologia de David Ogilvy — big idea, headlines informativas, construção de marca de longo prazo. |
| [`roteiro-post/`](roteiro-post/) | Transforma uma ideia/texto/link em roteiro de post, vídeo curto, thread ou newsletter. |
| [`email-profissional/`](email-profissional/) | Rascunha um e-mail profissional calibrado ao destinatário e ao objetivo. |
| [`proposta-comercial/`](proposta-comercial/) | Gera uma proposta comercial em HTML a partir de um briefing livre, com a identidade visual do usuário. |
| [`renomear-criativos/`](renomear-criativos/) | Renomeia criativos de cliente (dumps de imagem) pro padrão `Produto - Marca - Mês Ano`, com dedupe por hash. |

**Sites e documentos**

| Skill | O que faz |
|---|---|
| [`slide/`](slide/) | Cria um slide/card visual em HTML pra decks ou posts, com a identidade visual do usuário. |
| [`editar-site/`](editar-site/) | Edita conteúdo de um site (headline, CTA, texto) via GitHub MCP e acompanha o deploy. |
| [`publicar-site/`](publicar-site/) | Publica um HTML no ar via Cloudflare Pages e retorna o link. |
| [`html-para-pptx/`](html-para-pptx/) | Converte um deck HTML/CSS num `.pptx` de verdade editável no PowerPoint (texto/tabela/forma nativos, nunca screenshot). |

**Tráfego pago**

| Skill | O que faz |
|---|---|
| [`negativacao-search-terms/`](negativacao-search-terms/) | Audita termos de busca do Google Ads e gera lista de negativação por campanha. |

**Meta**

| Skill | O que faz |
|---|---|
| [`find-skills/`](find-skills/) | Ajuda a descobrir e instalar outras skills do Claude Code a partir de "tem uma skill pra X". |

## Como instalar uma skill

1. Copie a pasta da skill desejada (ex. `schwartz-copy/`) pra dentro de `.claude/skills/` do seu
   projeto, ou de `~/.claude/skills/` pra ficar disponível em todos os projetos.
2. No Claude Code, a skill passa a aparecer na lista de skills disponíveis. Cada pasta tem seu
   próprio `README.md` com instruções específicas (dependências, como chamar, etc.).

## Contribuindo

Cada skill vive na própria subpasta, com `SKILL.md` (as instruções que o Claude Code lê) e um
`README.md` de instalação. Pra publicar uma nova skill aqui, extraia-a do workspace onde ela foi
criada, remova qualquer referência a dados de cliente/projeto específico, e adicione a linha na
tabela acima.
