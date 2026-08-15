# Comandos prontos

## Dev local — subir tudo

```bash
# 1. Postgres local (dados fora do repo, pasta irmã)
docker run -d --name {{PROJECT_SLUG}}-dev-db -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB={{DB_NAME}} -p {{DB_PORT}}:5432 -v "../{{PROJECT_SLUG}}DbData:/var/lib/postgresql/data" postgres:16

# 2. Backend
cd {{APP_SUBDIR}}/server
npm install
npm run dev          # http://localhost:{{APP_PORT}}

# 3. Frontend (outro terminal)
cd {{APP_SUBDIR}}/frontend
npm install
npm run dev
```

## Testar o build de produção localmente (Docker completo)

```bash
cd {{APP_SUBDIR}}
docker compose up --build       # http://localhost:{{APP_PORT}}
docker compose down
```

## Produção — verificação e troubleshooting (via SSH)

```bash
# Containers rodando
sudo docker ps

# Confirmar que um segredo editado no YAML do TrueNAS realmente gravou certo
sudo docker exec ix-app-{{PROJECT_SLUG}}-app-1 printenv <VAR>

# Logs
sudo docker logs ix-app-{{PROJECT_SLUG}}-app-1
sudo docker logs ix-app-{{PROJECT_SLUG}}-db-1
sudo docker logs watchtower

# Login no GHCR (precisa rodar de novo se Watchtower começar a dar "denied: denied")
sudo docker login ghcr.io -u {{GH_OWNER}}
```

## Git

```bash
git status
git add <arquivos específicos>     # evitar "git add -A" sem checar status antes
git commit -m "..."
git push
```

## GitHub Actions

- Dispara em push pra `main` que toque `{{APP_SUBDIR}}/**` ou `.github/workflows/deploy.yml`.
- Ver runs: https://github.com/{{GH_OWNER}}/{{PROJECT_SLUG}}/actions
- Builda com `context: ./{{APP_SUBDIR}}`, publica `ghcr.io/{{GH_OWNER}}/{{PROJECT_SLUG}}:latest` e `:<sha>`.
- Watchtower no TrueNAS detecta a imagem nova sozinho (polling a cada 60s) e recria só o container `app` (label `com.centurylinklabs.watchtower.enable=true` — `db` não tem a label, nunca é tocado).
