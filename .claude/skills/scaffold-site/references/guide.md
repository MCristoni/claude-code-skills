# Guia: replicar a estrutura de deploy do Salão Vi em um novo site

Este documento descreve, em detalhe, a arquitetura de CI/CD self-hosted usada no projeto **Salão Vi** (`SalaoViWebApp`), pra você conseguir montar a base de um novo site do zero seguindo exatamente as mesmas regras — com ou sem a skill `scaffold-site` automatizando os passos mecânicos.

## 1. Filosofia

Um repositório, uma imagem Docker (multi-stage: builda frontend + backend, roda os dois no mesmo container), publicada automaticamente no GitHub Container Registry (GHCR) a cada push em `main`. No servidor, o **Watchtower** faz polling no registry e recria o container sozinho quando encontra imagem nova. Não existe passo manual de deploy nem SSH de rotina — só na configuração inicial.

```
git push main
   -> GitHub Actions builda a imagem (docker/build-push-action)
   -> publica em ghcr.io/<owner>/<slug>:latest e :<sha>
   -> Watchtower (rodando no host, polling a cada 60s) detecta a tag latest nova
   -> recria só o container "app" (nunca o "db")
   -> Cloudflare Tunnel expõe o container publicamente em HTTPS
```

Tempo típico entre o push e a mudança em produção: menos de 2 minutos, zero intervenção manual depois do setup inicial.

## 2. Fluxo de branches (GitFlow)

- `main` — sempre estável, reflete produção. Todo push aqui dispara o CI/deploy. Protegida (sem push direto, sem force-push, sem deleção).
- `develop` — integração, base pra novas features. Também protegida contra force-push/deleção.
- `feature/<nome>` — a partir de `develop`, mescladas de volta via PR.

## 3. Alocação de portas (evita colisão entre sites no mesmo host)

Cada site nesta linha de produtos ganha um bloco de portas reservado, `+10` em relação ao anterior, registrado em [`ports.md`](./ports.md) — esse arquivo é a fonte de verdade e deve ser atualizado a cada novo site criado.

| Uso | Porta base (Salão Vi) | Convenção pro próximo site |
|---|---|---|
| App (host + container, prod e dev) | `4000` | `+10` a cada novo site (4010, 4020, ...) |
| Postgres local de dev (`docker run -p`) | `5432` | `+10` a cada novo site (5442, 5452, ...) — só usado localmente; em produção o Postgres **não** é exposto ao host, só à rede interna do compose |

Por que reservar mesmo a porta do Postgres, que não é exposta em produção: se você tocar dois sites ao mesmo tempo em dev local (dois `docker run` de Postgres simultâneos), portas repetidas colidem. Reservar previne isso sem precisar lembrar na hora.

## 4. Empacotamento (Dockerfile multi-stage)

```dockerfile
# syntax=docker/dockerfile:1

# ---- Frontend build ----
FROM node:20-alpine AS frontend-build
WORKDIR /app/frontend
COPY frontend/package.json frontend/package-lock.json* ./
RUN npm install
COPY frontend/ ./
RUN npm run build

# ---- Server build ----
FROM node:20-alpine AS server-build
WORKDIR /app/server
COPY server/package.json server/package-lock.json* ./
RUN npm install
COPY server/ ./
RUN npm run build

# ---- Runtime ----
FROM node:20-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production

COPY server/package.json server/package-lock.json* ./
RUN npm install --omit=dev

COPY --from=server-build /app/server/dist ./dist
COPY --from=frontend-build /app/frontend/dist ./public

EXPOSE <APP_PORT>
CMD ["sh", "-c", "node dist/index.js"]
```

O backend serve os arquivos estáticos do frontend buildado (pasta `public/`) — front e back ficam na mesma origem em produção, então não existe CORS entre eles. Ajuste nomes de pasta (`frontend/`, `server/`) e o comando de start pro stack real do site, se for diferente de Express+React.

## 5. GitHub Actions — build e publish (`.github/workflows/deploy.yml`)

```yaml
name: Build and publish image

on:
  push:
    branches: [main]
    paths: ["<app-subdir>/**", ".github/workflows/deploy.yml"]

env:
  IMAGE: ghcr.io/<owner>/<slug>

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          context: ./<app-subdir>
          push: true
          tags: |
            ${{ env.IMAGE }}:latest
            ${{ env.IMAGE }}:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

Nenhum secret manual é necessário — `secrets.GITHUB_TOKEN` é gerado automaticamente pelo GitHub a cada run, com permissão de escrita em packages já concedida via o bloco `permissions:`. Se o app não vive numa subpasta (repo de propósito único, sem monorepo), remova o `paths:` e troque `context: ./<app-subdir>` por `context: .`.

## 6. GitHub Container Registry (GHCR)

- Repositório de imagem privado (`ghcr.io/<owner>/<slug>`), criado automaticamente na primeira publicação — não precisa criar nada manualmente antes.
- Pra puxar a imagem privada de fora do Actions (no servidor), autenticar uma vez com `docker login ghcr.io` usando um Personal Access Token com escopo `read:packages`.

## 7. Deploy no servidor (TrueNAS SCALE + Watchtower + Cloudflare Tunnel)

Três containers por site:

1. **`app`** — imagem `ghcr.io/<owner>/<slug>:latest`, label `com.centurylinklabs.watchtower.enable=true`, porta `<APP_PORT>:<APP_PORT>` publicada no host.
2. **`db`** — Postgres, **sem** a label do Watchtower (nunca deve ser recriado automaticamente), **sem** porta publicada ao host em produção (só acessível pela rede interna do compose).
3. **`watchtower`** — um por site (escopado só àquele container `app` via label), monta `/root/.docker/config.json:/config.json:ro` pra reusar a credencial que `docker login ghcr.io` já gerou no host. Não existe variável de ambiente genérica tipo `REPO_USER`/`REPO_PASS` pra autenticar em registry privado — é esse mount que faz a autenticação de verdade.

### Cloudflare Tunnel — mapeamento a fazer

Depois de decidir `<APP_PORT>` e o subdomínio desejado (ex.: `novosite.mmontanarii.com`), existem duas formas de mapear, dependendo de como o cloudflared está rodando no seu ambiente:

**A) Zero Trust Dashboard (Public Hostname) — método usado quando o cloudflared roda como app/serviço gerenciado (ex.: app do TrueNAS SCALE apontando pro túnel existente):**

1. Acesse [one.dash.cloudflare.com](https://one.dash.cloudflare.com) → **Networks** → **Tunnels**.
2. Abra o túnel já existente (o mesmo que expõe `clinic.mmontanarii.com`).
3. Aba **Public Hostname** → **Add a public hostname**.
4. **Subdomain**: `novosite` (ou o nome escolhido) · **Domain**: `mmontanarii.com` (ou o domínio configurado no túnel).
5. **Service**: Type `HTTP`, URL `localhost:<APP_PORT>` (ex.: `localhost:4010`).
6. Save. Propaga em segundos — sem reiniciar nada no host.

**B) Arquivo `config.yml` do cloudflared — método usado quando o cloudflared roda direto via Docker/systemd com um arquivo de config local:**

```yaml
tunnel: <tunnel-id>
credentials-file: /etc/cloudflared/<tunnel-id>.json

ingress:
  - hostname: clinic.mmontanarii.com
    service: http://localhost:4000
  - hostname: novosite.mmontanarii.com
    service: http://localhost:<APP_PORT>
  - service: http_status:404   # catch-all, sempre por último
```

Depois de editar, `cloudflared tunnel ingress validate` e reiniciar o serviço/container do cloudflared.

Use o método **A** se o Salão Vi já está exposto via um túnel gerenciado pelo painel do TrueNAS/Zero Trust (mais provável nesse ambiente); use o **B** só se você sabe que roda um `cloudflared` próprio com config file.

## 8. Requisitos no código pra funcionar atrás de proxy reverso

- `app.set("trust proxy", true)` (Express) — sem isso, `req.protocol` sempre reporta `http`, mesmo com HTTPS real na frente do túnel, quebrando qualquer checagem de origem/protocolo.
- CORS (se necessário) escopado só nas rotas de API, nunca globalmente — scripts com `crossorigin` (Vite, por exemplo) mandam header `Origin` mesmo em requests same-origin pros próprios assets estáticos, e CORS global rejeita isso com erro 500.
- Nenhum fallback tipo `http://localhost:xxxx` hardcoded no client de produção — usar URL relativa / `window.location` como base, já que a env var de dev normalmente não existe no bundle de produção.

## 9. Banco de dados

Fora do repositório e fora da árvore do código, sempre — pasta irmã do repo, nunca dentro dela (nem em produção, nem em dev local). Motivo real, não hipotético: no Salão Vi, uma pasta de teste local e o bind mount de produção chegaram a ser, sem querer, a mesma pasta física acessada por dois caminhos diferentes — um `rm -rf` "de limpeza" apagou o banco de produção. Isolamento físico de pasta entre dev e prod é regra, não sugestão.

## 10. TrueNAS "Install via YAML" — cuidado com segredos mascarados

Ao reabrir o Custom App do TrueNAS pra editar, qualquer valor que pareça segredo aparece como `sk_test_••••••••` (pontinhos), mesmo que o valor real seja outro. Editar só uma variável sem retocar as outras salva o texto mascarado *literal* como valor real, quebrando auth com erro enganoso. **Regra:** ao editar qualquer coisa nesse YAML, redigitar/recolar o valor inteiro de TODAS as variáveis sensíveis daquela seção, e depois confirmar via SSH: `sudo docker exec <container> printenv <VAR>`.

## 11. Checklist pra montar isso do zero num site novo

1. Rodar a skill `scaffold-site` (ou seguir manualmente os passos abaixo).
2. Criar o repo no GitHub (`main` como default branch) + branch `develop`.
3. Escrever/gerar o Dockerfile multi-stage com a porta correta.
4. Adicionar `.github/workflows/deploy.yml` com o nome de imagem correto.
5. Primeiro push em `main` → conferir que o Actions builda e o pacote aparece em **Packages** no GitHub.
6. Proteger `main` e `develop` (branch protection rules — ver seção de branch protection do projeto principal).
7. No servidor: `docker login ghcr.io` (gera a credencial usada pelo Watchtower), subir `db` + `app` (com label do Watchtower) + `watchtower` via Custom App/compose.
8. Mapear o subdomínio no Cloudflare Tunnel (seção 7 acima).
9. Testar o ciclo completo: alterar algo, `git push` em `main`, cronometrar até a mudança aparecer em produção sozinha.
10. Atualizar `ports.md` com a porta usada por este site, pro próximo não colidir.
