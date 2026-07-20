# renomear-criativos (Claude Code skill)

Skill para o Claude Code que analisa e renomeia criativos enviados por clientes (ex.: dumps de imagens do WhatsApp) para o padrão `Produto - Marca - Mês Ano`, detectando duplicatas por hash e marcando versões 9:16 como `(Story)`.

## Como instalar

1. Copie a pasta `renomear-criativos/` deste repositório para dentro de `.claude/skills/` do seu projeto (ou de `~/.claude/skills/` para ficar disponível em todos os projetos):

   ```
   .claude/skills/renomear-criativos/SKILL.md
   ```

2. No Claude Code, a skill passa a aparecer na lista de skills disponíveis e pode ser chamada com `/renomear-criativos <pasta>` ou pedindo diretamente para renomear/organizar criativos de um cliente.

## Uso

```
/renomear-criativos caminho/para/pasta/com/criativos
```

A skill infere marca e mês/ano automaticamente a partir do caminho e da data atual, só perguntando se a pasta não existir ou a marca for ambígua.
