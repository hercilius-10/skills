---
name: negativacao-search-terms
description: Audita os termos de busca de um cliente Google Ads e gera lista de palavras-chave a negativar por campanha. Cruza termos de pesquisa com keywords ativas, aplica filtros de limiar, concorrentes, geo, intenção e prefixos informativos. Use quando o usuário pedir para revisar negativos, limpar termos de busca, negativar keywords, auditoria de search terms, ou lista de negativação. Também dispara com /negativacao-search-terms.
---

# Negativação de Search Terms — Google Ads

Skill de auditoria de termos de busca para geração de listas de negativação por campanha. Aplica um processo estruturado de 12 etapas que cruza termos de busca com keywords ativas e filtra por múltiplos critérios.

---

## DEPENDÊNCIAS

Esta skill usa os scripts da skill `google-ads-ratos`:
- `~/.claude/skills/google-ads-ratos/scripts/read.py`
- `~/.claude/skills/google-ads-ratos/contas.yaml` — fonte dos dados do cliente (customer_id, concorrentes, mercados, idiomas)

---

## EXTENSÃO DO contas.yaml

O contas.yaml do google-ads-ratos DEVE ter os campos abaixo para cada cliente. Se estiverem ausentes, perguntar ao usuário antes de prosseguir e oferecer para preenchê-los:

```yaml
clientes:
  - nome: "Nome do Cliente"
    customer_id: "1234567890"
    notas: "..."
    # Campos usados por esta skill:
    mercados:
      - "brasil"
      - "chile"
      - "argentina"
    concorrentes:
      - "global66"
      - "afex"
      - "takenos"
    idiomas:
      - "pt"
      - "es"
```

Se os campos `mercados`, `concorrentes` e `idiomas` não existirem no contas.yaml, aplicar apenas os filtros universais (threshold, branded próprio, prefixos informativos) e sinalizar ao usuário que os filtros de geo e concorrente ficaram incompletos.

---

## PERÍODO PADRÃO

Usar sempre os últimos 15 dias como período padrão, calculando `since` e `until` a partir da data atual.

O usuário pode especificar outro período. Se não especificar, usar 15 dias sem perguntar.

---

## PROCESSO — 12 ETAPAS

### Etapa 1 — Identificar o cliente

Ler `~/.claude/skills/google-ads-ratos/contas.yaml` e resolver o nome do cliente para `customer_id`, `mercados`, `concorrentes` e `idiomas`.

Se o cliente não estiver cadastrado, parar e pedir os dados.

---

### Etapa 2 — Puxar keywords ativas por campanha

```bash
python ~/.claude/skills/google-ads-ratos/scripts/read.py keywords --customer-id CUSTOMER_ID
```

Extrair para cada campanha:
- Nome da campanha
- ID da campanha
- Keywords com texto e match type (BROAD, PHRASE, EXACT)

Armazenar internamente como mapa `campanha → lista de keywords`.

---

### Etapa 3 — Puxar termos de busca do período

```bash
python ~/.claude/skills/google-ads-ratos/scripts/read.py search-terms --customer-id CUSTOMER_ID --since YYYY-MM-DD --until YYYY-MM-DD
```

Para cada termo, registrar:
- Campanha
- Ad group
- Termo de busca
- Status (`ADDED` = já é keyword, `NONE` = capturado por match, `EXCLUDED` = já negativado)
- Impressões, cliques, conversões, custo

---

### Etapa 4 — Pré-filtros: remover o que NÃO deve ser analisado

Antes de qualquer análise, descartar automaticamente:

- Status `ADDED` → já é keyword ativa, não negativar
- Status `EXCLUDED` → já é negativo, não duplicar
- Conversões > 0 → protegido. Nenhum termo com conversão registrada vai para a lista, independente de qualquer outro critério

---

### Etapa 5 — Cruzar termo com keyword que o disparou

Para cada termo restante, identificar qual keyword o gerou com base na campanha e no match type.

Classificar a relação em três casos:

| Caso | Diagnóstico | Ação |
|---|---|---|
| Termo faz sentido semântico com a keyword | Relevante | Não negativar |
| Termo não faz sentido com a keyword | Termo irrelevante | Negativar o termo |
| Termo não faz sentido E a keyword é BROAD ou PHRASE com escopo amplo | Keyword problemática | Negativar o termo E sinalizar a keyword como candidata a virar EXACT |

Sinalizar keywords problemáticas em seção separada no output, não na lista de negativação.

---

### Etapa 6 — Filtro de limiar

Aplicar sobre os termos que passaram do Etapa 4:

- `impressões >= 3 AND cliques = 0` → candidato a negativo
- `cliques >= 2 AND conversões = 0 AND custo > 0` → candidato a negativo
- Demais (impressões < 3 ou cliques = 1 sem conversão) → manter em observação, não negativar ainda

---

### Etapa 7 — Filtro de concorrentes

Comparar cada termo contra a lista `concorrentes` do contas.yaml.

Critério: se o termo **contém** o nome de algum concorrente como substring → candidato a negativo com razão `[concorrente]`.

Se a lista de concorrentes estiver vazia, pular esta etapa e sinalizar no output.

**EXCEÇÃO OBRIGATÓRIA — campanhas de conquista de concorrente:** se a campanha do termo for uma campanha de conquista/conquest (nome contém "Conquista", "Concorrentes", "Conquest", "vs [Marca]", ou o ad group tem nome tipo "vs Concorrente"), **NÃO negativar** os termos de concorrente ali — esses termos são o alvo intencional da campanha. Nesse caso, mover o termo para a seção D (abaixo) como "candidato a otimização de anúncio/copy/LP", nunca para a lista de negativação. Os demais critérios (limiar, geo, prefixo informativo) continuam valendo normalmente nessas campanhas — só o filtro de concorrente tem essa exceção.

---

### Etapa 8 — Filtro de geo

Comparar cada termo contra os países/regiões que **não estão** em `mercados` do contas.yaml.

Manter um dicionário interno de países LATAM e suas variações em PT/ES:

```
brasil, brazil, chile, argentina, peru, colombia, venezuela, 
bolivia, ecuador, mexico, haiti, paraguay, uruguay, panama,
estados unidos, usa, eeuu, china, europa, españa, ...
```

Se o termo menciona um país fora de `mercados` → candidato a negativo com razão `[geo fora do escopo]`.

---

### Etapa 9 — Filtro de prefixos informativos por idioma

Aplicar por idioma listado em `idiomas` do cliente.

**Português:**
`como fazer`, `o que é`, `o que são`, `para que serve`, `como funciona`, `como usar`, `como ter`, `onde`, `quando`, `por que`, `diferença entre`, `é possível`, `dá para`

**Espanhol:**
`cómo`, `qué es`, `para qué`, `cómo funciona`, `cómo usar`, `cómo tener`, `dónde`, `cuándo`, `por qué`, `diferencia entre`, `es posible`, `se puede`, `cómo se`, `qué significa`

**Inglês (se aplicável):**
`how to`, `what is`, `what are`, `how does`, `where to`, `when to`, `why`, `difference between`

Qualquer termo que começa com esses prefixos → candidato a negativo com razão `[intenção informativa]`.

---

### Etapa 10 — Filtro de branded próprio incorreto

Comparar o nome do cliente e variações contra os termos.

Se o termo contém o nome do cliente mas em forma que não converte (ex: razão social completa, typo, nome de outra empresa com nome similar) → candidato a negativo com razão `[branded incorreto]`.

Termos com o nome correto do cliente → nunca negativar.

---

### Etapa 11 — Classificar: conta vs. campanha

Para cada candidato a negativo, verificar se aparece em 2 ou mais campanhas diferentes.

- Aparece em 2+ campanhas → negativo de **conta** (maior impacto, evita retrabalho)
- Aparece em só 1 campanha → negativo de **campanha**

---

### Etapa 12 — Gerar output

Apresentar o resultado nesta sequência:

#### A) Negativos de conta (aplicar em todas as campanhas)

Lista de termos que apareceram em 2+ campanhas, com razão de cada um.

#### B) Negativos por campanha

Para cada campanha com candidatos, listar os termos com:
- Termo
- Razão: `[concorrente]`, `[geo fora do escopo]`, `[intenção informativa]`, `[branded incorreto]`, `[limiar: X impressões, 0 cliques]`, `[limiar: X cliques, 0 conversões]`
- Match type recomendado: padrão `[Exato]` para termos específicos, `"Phrase"` para prefixos amplos

#### C) Keywords problemáticas (para revisão separada)

Listar keywords sinalizadas na Etapa 5 como candidatas a virar EXACT, com o motivo.

#### C.2) Candidatos a otimização de anúncio (campanhas de conquista de concorrente)

Termos de concorrente capturados em campanha de conquista (ver exceção da Etapa 7) — NÃO fazem parte da lista de negativação. Listar aqui com clique/custo/conversão, para orientar melhoria de copy do anúncio e/ou landing page, já que o termo em si é o alvo certo da campanha.

#### D) Formato copy-paste

Ao final, perguntar ao usuário:

> "Quer a lista em formato só para copiar e colar (termos entre aspas, separados por campanha)?"

Se sim, repetir a lista em formato limpo sem tabelas, só os termos entre aspas, separados por campanha.

---

## APÓS O OUTPUT

Perguntar ao usuário:

> "Quer que eu aplique as negativações diretamente nas campanhas?"

Se sim, usar `create.py negative` para cada termo, campanha por campanha, confirmando antes de cada lote.

```bash
python ~/.claude/skills/google-ads-ratos/scripts/create.py negative \
  --customer-id CUSTOMER_ID \
  --campaign-id CAMPAIGN_ID \
  --text "termo aqui" \
  --match-type EXACT
```

Para negativos de conta, usar `--level account` se o script suportar, ou aplicar em todas as campanhas ativas individualmente.

---

## REGRAS DE SEGURANÇA

1. **Nunca negativar termo com conversão** — verificar duas vezes antes de qualquer aplicação
2. **Nunca negativar branded próprio correto** — qualquer termo com o nome do cliente em forma reconhecível é intocável
3. **Confirmar antes de aplicar** — sempre mostrar a lista completa e pedir confirmação antes de executar `create.py negative`
4. **Não negativar termos com status ADDED** — são keywords ativas

---

## EXEMPLO DE OUTPUT

```
## Auditoria de Negativação — [Cliente] — 09/06 a 23/06/2026

### Negativos de conta (todas as campanhas)
| Termo | Razão |
|---|---|
| "global66" | [concorrente] — aparece em 3 campanhas |
| "como enviar dinero" | [intenção informativa] — aparece em 2 campanhas |

---

### Campanha: Pesquisa | LATAM | Pagamentos
| Termo | Razão | Match |
|---|---|---|
| "afex go" | [concorrente] | [Exato] |
| "enviar dinero a bolivia" | [geo fora do escopo] | [Exato] |
| "billeteras internacionales" | [intenção informativa] | "Phrase" |

---

### Keywords que merecem revisão de match type
- `transferencias internacionales` (PHRASE) → Está disparando termos de concorrentes e geos fora do escopo. Considerar mudar para EXACT ou criar versões mais específicas.
```
