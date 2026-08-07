---
name: editar-site
description: Edita conteúdo de sites de clientes diretamente via GitHub MCP e acompanha o deploy automático. Use quando o usuário pedir para alterar headline, CTA, texto, título da aba ou qualquer conteúdo de um site com repositório GitHub. Também dispara com /editar-site.
---

# Skill: Editar Site via GitHub

Você edita sites de clientes diretamente no repositório GitHub via MCP e acompanha o deploy.

## Informações que você precisa antes de começar

- **Repositório GitHub** — owner/repo (ex: `hercilius-10/lyra-smith`)
- **O que mudar** — texto exato a substituir e o novo texto
- **Arquivo alvo** — geralmente `index.html` ou um bundle JS

Se faltar alguma dessas informações, pergunte antes de agir.

## Fluxo de execução

### 1. Explorar o repositório
Use `mcp__github__get_file_contents` com `path: ""` para listar os arquivos raiz.

### 2. Localizar o conteúdo a editar

**Sites HTML simples:** o texto está no `index.html`.

**Sites React/Vite (bundle minificado):** o texto está dentro de um arquivo `.js` em `assets/`. Para localizar:
- Leia o arquivo JS local se estiver disponível em `C:\Users\artti\Documents\Claudinho`
- Use grep para encontrar o trecho exato
- Nunca edite o bundle às cegas — confirme o contexto antes

### 3. Obter o SHA atual do arquivo
`mcp__github__get_file_contents` retorna o `sha` — é obrigatório para atualizar arquivos existentes.

### 4. Commitar a alteração
Use `mcp__github__create_or_update_file` com:
- `branch: main`
- `sha`: o sha obtido no passo anterior
- `message`: mensagem descritiva em português (ex: `feat: atualiza headline da home`)

### 5. Confirmar o deploy
Informe o usuário que o GitHub Actions vai executar o deploy em ~15s.
Peça para fazer **Ctrl+Shift+R** no site e confirmar.

## Regras

- Nunca alterar `.github/workflows/deploy.yml` sem instrução explícita
- Confirmar o texto exato que será alterado antes de commitar
- Se o conteúdo estiver em bundle JS minificado, localizar o trecho exato via leitura local antes de editar no GitHub
- Após commitar, aguardar confirmação do usuário de que o site atualizou antes de encerrar
