---
name: renomear-criativos
description: Analisa e renomeia criativos enviados por clientes (ex. dumps do WhatsApp) para o padrão "Produto - Marca - Mês Ano". Use quando o usuário pedir para renomear, organizar ou identificar criativos/imagens de qualquer cliente. Dispara com /renomear-criativos.
---

# Renomear Criativos

Renomeia imagens de criativos de QUALQUER cliente para: `Produto - Marca - Mês Ano.ext`
Versões 9:16 recebem sufixo ` (Story)`. Duplicatas recebem ` (duplicado)`.

## Entradas (inferir antes de perguntar)
- **Pasta**: informada pelo usuário.
- **Marca**: nome do cliente — inferir do caminho (`Clientes-Arttico/<cliente>/`) ou do conteúdo das imagens.
- **Mês/Ano**: mês corrente, abreviado em PT-BR (ex: `Jul 2026`), salvo instrução contrária.

Só perguntar se a pasta não existir ou a marca for ambígua.

## Fluxo (otimizado para gastar o mínimo de tokens)

1. **Dedup ANTES de ler**: `md5sum` em todos os arquivos num único comando Bash. Arquivos com hash repetido: NÃO ler — herdam o nome do original + ` (duplicado)`. Isso evita leituras de imagem desnecessárias.
2. **Ler cada imagem única UMA vez**, em lotes de até 8 chamadas Read paralelas. Decidir o nome na hora — nunca reler.
   - Produto = o que está estampado no criativo (nome no rótulo/headline). Linhas de produto: `Linha X`. Institucional/tema de campanha: nomear pelo tema (ex: `Dia dos Pais Institucional`). Promoções: `Promo X`.
   - Proporção 9:16 (mais alta que larga, ~1080x1920) = ` (Story)`. 4:5/1:1 = sem sufixo. Mesma arte em dois formatos = mesmo nome de produto.
3. **Renomear tudo num ÚNICO comando Bash** com `mv` encadeados por `&&`, terminando com `ls -1` pra confirmar.
4. **Registrar** uma linha no `CHANGELOG.md` do cliente (obrigatório na pasta Clientes-Arttico): data, pasta, "N criativos renomeados para o padrão Produto - Marca - Mês Ano".
5. **Responder compacto**: tabela produto × formatos (Feed/Story) + duplicatas encontradas (dizer que são idênticas byte a byte e podem ser apagadas). Sem parágrafos longos.

## Regras
- Nunca sobrescrever: se o nome de destino já existir, adicionar ` (2)`, ` (3)`...
- Não apagar nada sem o usuário pedir — duplicata só marca no nome.
- Vídeos (.mp4 etc.): não dá pra ler o conteúdo; nomear por contexto/legenda se houver, senão listar como pendência pro usuário nomear.
- Se a imagem não deixar claro o produto, usar o tema visível — não inventar nome de produto.
