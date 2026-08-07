# skills

Skills do [Claude Code](https://claude.com/claude-code) prontas pra instalar em qualquer projeto,
extraídas de uso real e publicadas isoladas aqui (fora do workspace privado onde nasceram).

## Skills disponíveis

| Skill | O que faz |
|---|---|
| [`renomear-criativos/`](renomear-criativos/) | Renomeia criativos enviados por clientes (ex.: dumps de imagens do WhatsApp) para o padrão `Produto - Marca - Mês Ano`, detectando duplicatas por hash e marcando versões 9:16 como `(Story)`. |
| [`html-para-pptx/`](html-para-pptx/) | Converte um deck HTML/CSS (slides em `<div class="slide">`) num `.pptx` de verdade editável no PowerPoint — texto, tabelas e formas nativos, nunca um screenshot colado como imagem. |

## Como instalar uma skill

1. Copie a pasta da skill desejada (ex. `html-para-pptx/`) pra dentro de `.claude/skills/` do seu
   projeto, ou de `~/.claude/skills/` pra ficar disponível em todos os projetos.
2. No Claude Code, a skill passa a aparecer na lista de skills disponíveis. Cada pasta tem seu
   próprio `README.md` com instruções específicas (dependências, como chamar, etc.).

## Contribuindo

Cada skill vive na própria subpasta, com `SKILL.md` (as instruções que o Claude Code lê) e um
`README.md` de instalação. Pra publicar uma nova skill aqui, extraia-a do workspace onde ela foi
criada, remova qualquer referência a dados de cliente/projeto específico, e adicione a linha na
tabela acima.
