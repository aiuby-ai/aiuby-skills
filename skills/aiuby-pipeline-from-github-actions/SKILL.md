---
name: aiuby-pipeline-from-github-actions
description: Migra um workflow do GitHub Actions para um pipeline de CI da AIUBY - converte, mostra o relatório item a item, valida e cria o pipeline depois da aprovação da pessoa na AIUBY. Use quando pedirem para "migrar o CI para a AIUBY" ou "criar um pipeline a partir do .github/workflows".
---

# Do GitHub Actions para um pipeline da AIUBY

Precisa do servidor MCP conectado por **OAuth com `mcp:write`** para o último passo (criar). Converter e validar
funcionam com chave `engineering:read`. Criar pipeline exige papel de quem administra o workspace.

## Passos

1. **Leia o workflow** do repositório local (`.github/workflows/<arquivo>.yml`). Só o texto; não rode nada.
2. **Converta:** `aiuby_pipeline_import_github_actions` com `{ "text": "<yaml>", "sourcePath": ".github/workflows/ci.yml" }`.
   Mostre à pessoa o `status` (`complete`, `partial`, `failed`), os itens `adapted`, `unsupported` e `dropped` com a
   linha de origem, e os segredos a criar.
3. **Ajuste** o que for `unsupported` junto com a pessoa, editando a definição devolvida (`text`).
4. **Valide:** `aiuby_pipeline_validate` com `{ "text": "<definição>", "format": "yaml" }` até não haver erro.
5. **Ache o repositório no grafo:** `aiuby_list` `{ "type": "entity", "filters": { "kind": "repo", "q": "<nome>" } }`.
   Guarde o `id` (é o `repoId`).
6. **Proponha a criação:** `aiuby_pipeline_create` com `{ "slug", "name", "repoId", "text", "format": "yaml" }` e
   **sem** `confirmation`. A resposta traz `status: "approval_required"`, o `summary` (com a validação), o
   `approvalUrl` e o token. Nada foi criado.
7. **Mostre o resumo e o link** à pessoa: slug, repositório, stages, avisos. Ela abre o `approvalUrl` na AIUBY e
   aprova ou recusa. Você não consegue aprovar.
8. Quando ela disser que aprovou: chame `aiuby_pipeline_create` **com os mesmos argumentos** e
   `confirmation: "<token>"`. Se ainda não aprovou, a resposta é `conflict` (aguardando). Argumento diferente invalida
   o token, que vale 10 minutos e uma vez só.

## Cuidados

- Segredos nunca vão na definição: crie-os em **Pipelines > Segredos** na tela e referencie pelo nome.
- Se o token vencer ou a pessoa recusar, volte ao passo 6 (proposta nova) só se ela pedir.
- `403`: a pessoa não administra o workspace. Pare e diga quem pode.
