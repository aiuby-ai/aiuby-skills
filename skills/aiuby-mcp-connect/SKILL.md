---
name: aiuby-mcp-connect
description: Conecta o agente ao servidor MCP da AIUBY (https://aiuby.com/api/mcp), por OAuth (sem chave) ou por chave de API, e confere a conexão. Use quando a pessoa pedir para "ligar a AIUBY", quando uma ferramenta aiuby_* não existir ou quando o MCP responder 401.
---

# Conectar ao servidor MCP da AIUBY

## 1. Escolha o jeito de entrar

- **OAuth (preferido quando disponível):** nenhuma chave no disco. O cliente recebe `401` com `resource_metadata`,
  registra-se, abre o navegador, a pessoa entra na AIUBY, escolhe o workspace e autoriza. Para as ferramentas de
  escrita, ela marca na tela a caixa de escritas (escopo `mcp:write`, desmarcada por padrão).
- **Chave de API:** para CI e automações sem pessoa. Crie em **Plataforma > Chaves de API** com o escopo
  `engineering:read` e ligada a um workspace. Só leitura (e as ferramentas dos escopos extras da chave).

## 2. Configure

Claude Code com OAuth:

```bash
claude mcp add --transport http aiuby https://aiuby.com/api/mcp
```

Depois rode `/mcp` no Claude Code e escolha **Authenticate** para abrir o navegador.

Claude Code com chave (a chave fica na variável, nunca no arquivo):

```bash
export AIUBY_TOKEN=...   # no seu gerenciador de segredos ou no perfil do shell
claude mcp add --transport http aiuby https://aiuby.com/api/mcp --header "Authorization: Bearer $AIUBY_TOKEN"
```

Cursor e outros: `npx @aiuby-ia/cli mcp config --client cursor` imprime o bloco pronto.

## 3. Confira

1. Chame `aiuby_describe`. Deve listar os tipos de recurso e as intenções de `aiuby_ask`.
2. Chame `aiuby_list` com `{ "type": "service", "limit": 5 }`.
3. Se só aparecem ferramentas de leitura e a pessoa queria escrever: a conexão é por chave ou o OAuth foi
   autorizado sem marcar a caixa de escritas. Peça para revogar em Conexões MCP e autorizar de novo marcando a caixa.

## Erros comuns

| Resposta | Causa | O que fazer |
|---|---|---|
| `401` | Sem credencial, token vencido ou conexão revogada | OAuth: autentique de novo. Chave: confira `AIUBY_TOKEN`. |
| `403 forbidden` | Chave sem `engineering:read` ou sem workspace | Crie outra chave com o escopo e o workspace. |
| `402` | Conta de faturamento da organização inválida | A pessoa regulariza em **Cobrança**. |
| `404` | Organização sem o Cortex ou não liberada | Fale com quem administra a organização. |
| `429` | Teto por minuto | Espere o `Retry-After` (60 s). |

Para revogar o acesso OAuth: **Plataforma > Conexões MCP** (`/plataforma/mcp/conexoes`).
