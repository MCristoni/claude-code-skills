# {{PROJECT_NAME}} — instruções para agentes

Leia isto primeiro. Antes de explorar o código ou repetir investigação já feita, veja:

- **[CONTEXT.md](CONTEXT.md)** — o que é o projeto, arquitetura, stack, onde cada coisa vive.
- **[COMMANDS.md](COMMANDS.md)** — comandos prontos (dev local, produção, git, docker).
- **[LESSONS_LEARNED.md](LESSONS_LEARNED.md)** — incidentes reais já resolvidos. Leia antes de mexer em CORS, auth, Watchtower, banco de dados ou renomear pastas — evita redescobrir bugs já corrigidos.

## Regras não negociáveis neste projeto

- **Nunca** rode `rm -rf`, `git clean -f` ou qualquer exclusão em massa dentro da pasta do repositório sem antes rodar `git status`/`ls` e confirmar o que existe.
- **Nunca** rode `git config --global ...` você mesmo (nem `safe.directory`). Peça pro usuário rodar.
- **Nunca** use `git add -A && git commit` sem pathspec explícito e sem checar `git status` antes.
- O banco de dados **não** faz parte do repositório. Produção fica em `{{PROJECT_SLUG}}-db-data` (fora do repo), dev local em `{{PROJECT_SLUG}}DbData` (pasta irmã do repo) — nunca dentro de `{{APP_SUBDIR}}/`.

## Estrutura

```
{{PROJECT_SLUG}}/          (raiz do repo git)
├── {{APP_SUBDIR}}/         (app web — Express + React)
└── .github/workflows/      (CI: builda e publica no GHCR)
```

**Produção:** https://{{DOMAIN}} (TrueNAS SCALE, self-hosted, sem dependência de nuvem de terceiros).

## Fluxo de branches (GitFlow)

- `main` — sempre estável, reflete produção. Merge aqui dispara o deploy via CI.
- `develop` — branch de integração, base pra novas features.
- `feature/<nome>` — a partir de `develop`, mescladas de volta via PR.

Nunca commitar direto em `main`.
