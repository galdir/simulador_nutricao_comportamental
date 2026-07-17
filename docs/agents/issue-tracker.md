# Rastreador: Markdown local

PRDs e tarefas vivem como arquivos Markdown em `.scratch/`.

## Convenções

- Uma pasta por iniciativa: `.scratch/<slug>/`
- PRD: `.scratch/<slug>/PRD.md`
- Tarefas: `.scratch/<slug>/issues/<NN>-<slug>.md`
- Estado registrado numa linha `Status:`
- Comentários adicionados ao final em `## Comments`

Quando uma skill pedir publicação no rastreador, deve criar o arquivo correspondente em `.scratch/`.

Operações de wayfinding usam `map.md`, tarefas numeradas, relações `Blocked by:` e estados `claimed`/`resolved`.
