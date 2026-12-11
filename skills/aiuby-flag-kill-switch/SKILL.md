---
name: aiuby-flag-kill-switch
description: Desliga (ou religa) uma feature flag da AIUBY num ambiente pelo kill switch, mostrando o estado atual e só depois da aprovação da pessoa na AIUBY. Use em incidente ("desliga a flag do checkout novo em produção") ou ao fim de um rollout.
---

# Kill switch de feature flag

Precisa do servidor MCP por **OAuth com `mcp:write`** e de papel de quem administra o workspace.

## Passos

1. **Ache a flag:** `aiuby_list` `{ "type": "flag" }`; depois `aiuby_get` `{ "type": "flag", "id": "<chave>" }` para
   ver o estado por ambiente.
2. **Proponha:** `aiuby_flag_kill` com `{ "key", "environment", "killed": true, "reason": "<motivo curto>" }`, sem
   `confirmation`. A resposta mostra o estado atual daquele ambiente, o `approvalUrl` e o token. Nada mudou.
3. **Mostre à pessoa** o que vai acontecer e o link: com a flag desligada, quem avalia recebe o valor padrão (motivo
   `DISABLED`), sem versão nova. Ela aprova ou recusa na AIUBY; você não consegue aprovar.
4. Quando ela disser que aprovou: repita a chamada **com os mesmos argumentos** e `confirmation: "<token>"`.
5. Confira com `aiuby_get` da flag que o ambiente ficou `killed: true`.

## Religar

`killed: false` segue o mesmo caminho. Em ambiente protegido (exige revisão), religar é recusado com
`review_required`: a pessoa pede a mudança na tela e outra pessoa aprova. Não tente contornar.

## Cuidados

- Sempre um `reason`: ele vai para a auditoria e para o histórico da flag.
- Mesmo em incidente, a aprovação é da pessoa, na AIUBY. Se ela não aprovar, nada muda.
