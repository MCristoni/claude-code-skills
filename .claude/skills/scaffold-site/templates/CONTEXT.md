# Contexto do projeto

## O que é

{{PROJECT_DESCRIPTION}}

## Stack

| Camada | Tecnologia |
|---|---|
| Frontend | React + Vite + TypeScript |
| Backend | Express + TypeScript |
| Banco | PostgreSQL |
| Empacotamento | Uma única imagem Docker multi-stage: o Express serve a API **e** os arquivos estáticos do frontend buildado |
| CI/CD | GitHub Actions builda e publica em `ghcr.io/{{GH_OWNER}}/{{PROJECT_SLUG}}` (privado) a cada push em `main` que toque `{{APP_SUBDIR}}/**` |
| Deploy | TrueNAS SCALE (Apps > Custom App, "Install via YAML") + Watchtower (auto-update por polling no registry) + Cloudflare Tunnel (HTTPS público) |

**Produção:** https://{{DOMAIN}}
**Repo GitHub:** github.com/{{GH_OWNER}}/{{PROJECT_SLUG}}
**Porta app:** {{APP_PORT}} (host = container, prod e dev)

## Estrutura do repositório

```
{{PROJECT_SLUG}}/                    (raiz do repo git)
├── CLAUDE.md / CONTEXT.md / COMMANDS.md / LESSONS_LEARNED.md
├── .github/workflows/deploy.yml     (CI — context: ./{{APP_SUBDIR}})
└── {{APP_SUBDIR}}/                  (app web)
    ├── server/                      (backend Express)
    ├── frontend/                    (SPA React/Vite)
    ├── deploy/truenas-custom-app.yml
    ├── Dockerfile, docker-compose.yml
    └── DEVELOPMENT.md / DEPLOY.md
```

## Fluxo de branches (GitFlow)

- `main` — sempre estável. Todo push em `main` dispara o CI (build + publish no GHCR).
- `develop` — branch de integração; novas features partem daqui.
- `feature/<nome>` — branch curta a partir de `develop`, mesclada de volta via PR.

## Onde fica o banco de dados (fora do git, sempre)

- **Produção:** TrueNAS, dataset próprio `{{PROJECT_SLUG}}-db-data` (bind mount configurado em `deploy/truenas-custom-app.yml`).
- **Dev local:** `{{PROJECT_SLUG}}DbData`, pasta irmã do repo, configurada em `docker-compose.yml`.
- Os dois ficam **fora** da árvore do repositório de propósito — banco de produção já foi apagado sem querer em outro projeto desta mesma linha por não seguir essa regra (ver LESSONS_LEARNED.md).

## Alocação de porta

Porta `{{APP_PORT}}` reservada pra este site no ledger central de portas (`references/ports.md`, junto da skill `scaffold-site`) da linha de produtos self-hosted — não reusar em outro site sem checar lá primeiro.
