---
name: scaffold-site
description: Scaffolds a new self-hosted web project (site) using the same architecture as Salão Vi — GitFlow branches, multi-stage Dockerfile, GitHub Actions publishing to GHCR, Watchtower auto-deploy, Cloudflare Tunnel mapping, and a reserved port from a shared ledger. Use when the user asks to create/scaffold/bootstrap a new site, a new self-hosted project, or wants "the same structure as Salão Vi" for another app. Interactive — asks for project name, domain, GitHub owner, etc. before generating anything.
---

# scaffold-site

Gera a base completa de um novo site self-hosted seguindo a mesma arquitetura do Salão Vi (`SalaoViWebApp`): GitFlow, Dockerfile multi-stage, GitHub Actions → GHCR, Watchtower, Cloudflare Tunnel. O racional completo de cada decisão está em [`references/guide.md`](references/guide.md) — leia lá se precisar entender o "porquê", não repita aqui.

## Passo 1 — Perguntar ao usuário

Junte estas informações antes de gerar qualquer coisa (pergunte em linguagem natural, não precisa ser um formulário rígido; use `AskUserQuestion` só para as escolhas realmente binárias/multi-opção — nome, descrição e domínio são melhor como pergunta de texto livre no chat):

1. **Nome do projeto** (nome de exibição, ex.: "Barbearia do Zé") e **slug** (kebab-case, vira nome de pasta/repo/imagem Docker — sugira um a partir do nome se não derem um).
2. **Descrição curta** (1-2 frases do que o site faz).
3. **Domínio/subdomínio final** (ex.: `barbearia.mmontanarii.com`) — pergunte também o domínio raiz se não for óbvio que reusa o mesmo do Salão Vi.
4. **Dono do GitHub** (usuário ou organização) e **visibilidade do repo** (private por padrão, igual ao Salão Vi).
5. **Precisa de Postgres?** (assuma que sim, é o padrão desta arquitetura — só pule os arquivos de banco se disser explicitamente que não precisa).
6. **Subpasta ou raiz?** Pergunte se o app vai morar na raiz do repo (recomendado pra repo de propósito único — mais simples) ou numa subpasta tipo monorepo (só faz sentido se já planejam outro componente no mesmo repo, ex. um backend separado do app mobile). Isso define `{{APP_SUBDIR}}` (use `.` se for raiz).
7. **Caminho local** onde criar a pasta do projeto (pergunte; sugira uma pasta irmã do diretório de trabalho atual, seguindo o padrão de pastas-irmãs já usado neste ambiente).
8. **Criar o repositório no GitHub agora e já dar push**, ou só gerar a estrutura local pro usuário revisar antes? Se optar por criar, você vai precisar de uma ferramenta com acesso a GitHub (MCP GitHub, ou `add_repo`/`create_repository` conforme disponível na sessão) — confirme que tem esse acesso antes de prometer.

## Passo 2 — Calcular a porta

Leia [`references/ports.md`](references/ports.md), pegue a última linha da tabela, some `+10` na coluna "App port" e `+10` na coluna "DB port" pra obter `{{APP_PORT}}` e `{{DB_PORT}}` deste novo site. Mostre o resultado pro usuário antes de continuar (ex.: "Vou reservar a porta 4010 (app) e 5442 (Postgres dev local) pra esse site.") — é barato de confirmar e caro de descobrir depois que colidiu com outro site.

## Passo 3 — Gerar os arquivos

Os templates ficam em [`templates/`](templates/), com estes placeholders literais pra substituir por texto exato (não é regex — são só essas strings, não confundir com `${{ github.actor }}` etc. dos workflows do GitHub Actions, que não devem ser tocados):

| Placeholder | Vem de |
|---|---|
| `{{PROJECT_NAME}}` | nome de exibição (passo 1.1) |
| `{{PROJECT_SLUG}}` | slug kebab-case (passo 1.1) |
| `{{PROJECT_DESCRIPTION}}` | descrição curta (passo 1.2) |
| `{{DOMAIN}}` | domínio completo (passo 1.3) |
| `{{GH_OWNER}}` | dono do GitHub (passo 1.4) |
| `{{APP_SUBDIR}}` | subpasta do app, ou `.` (passo 1.6) |
| `{{APP_PORT}}` | calculado no passo 2 |
| `{{DB_PORT}}` | calculado no passo 2 |
| `{{DB_NAME}}` | derive do slug (ex.: slug com `-` vira `_`) |

Copie a árvore de `templates/` pro destino escolhido (passo 1.7), substituindo os placeholders em todos os arquivos de texto (inclusive dentro de `.github/workflows/deploy.yml` e `deploy/truenas-custom-app.yml`). Se `{{APP_SUBDIR}}` for `.` (raiz), ajuste os `README.md`/`CONTEXT.md` gerados pra não mencionar uma subpasta que não existe — bom senso na hora, não precisa de outro conjunto de templates pra isso.

Depois de copiar:

1. `git init` na pasta destino.
2. Criar `.gitignore` adequado à stack (node_modules, dist, .env, etc. — não existe template fixo pra isso porque varia com a stack real escolhida pelo usuário; gere um na hora).
3. Commit inicial na branch `main`.
4. Criar a branch `develop` a partir de `main`.
5. Se o usuário pediu pra já criar o repo no GitHub (passo 1.8): criar o repositório (visibilidade conforme passo 1.4), push de `main` e `develop`.

## Passo 4 — Atualizar o ledger de portas

Adicione uma nova linha em [`references/ports.md`](references/ports.md) com este projeto (slug, portas, domínio, link do repo se criado). Isso é o que evita a próxima invocação da skill colidir com a porta que você acabou de reservar.

## Passo 5 — Resumo final pro usuário

Feche com um resumo objetivo cobrindo, no mínimo:

- O que foi criado e onde (path local, e link do repo se aplicável).
- A porta reservada (app e DB dev local).
- **O mapeamento exato a fazer no Cloudflare Tunnel** — reproduza a seção 7 de `references/guide.md` (métodos A e B) já preenchida com `{{APP_PORT}}` e `{{DOMAIN}}` reais deste site, não genérica.
- Checklist de passos manuais que sobram pro usuário: proteger `main`/`develop` no GitHub (branch protection), `docker login ghcr.io` no host de produção, subir os containers via TrueNAS Custom App (ou docker-compose equivalente).

Não pule o passo 5 — é o que faz o usuário conseguir agir sem reabrir o guia completo.
