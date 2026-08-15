# {{PROJECT_NAME}}

{{PROJECT_DESCRIPTION}}

## Estrutura

```
{{PROJECT_SLUG}}/
├── {{APP_SUBDIR}}/         # App web (Express + React)
└── .github/workflows/      # CI: builda e publica a imagem no GHCR a cada push em main
```

O banco de dados **não** faz parte deste repositório — pasta irmã dedicada, fora da árvore do repo (produção e dev local). Ver [CONTEXT.md](CONTEXT.md).

## Fluxo de branches (GitFlow)

- `main` — sempre estável, reflete o que está em produção. Todo merge aqui dispara o deploy (CI builda e publica no GHCR).
- `develop` — branch de integração, base para novas features.
- `feature/<nome>` — branches curtas a partir de `develop`, mescladas de volta via PR.

## Onde começar

- **Contexto pra IA/agente de código** → [CLAUDE.md](CLAUDE.md), [CONTEXT.md](CONTEXT.md), [COMMANDS.md](COMMANDS.md), [LESSONS_LEARNED.md](LESSONS_LEARNED.md)
