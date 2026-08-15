# Lições aprendidas

Incidentes reais e bugs já resolvidos nesta linha de projetos self-hosted (herdados do Salão Vi, o primeiro site desta arquitetura). Ler antes de mexer nas áreas citadas — evita gastar tokens redescobrindo o que já foi descoberto.

## 1. Banco de produção apagado sem querer

Já aconteceu em outro projeto desta mesma arquitetura: pasta local mapeada e o bind mount de produção eram, sem querer, a mesma pasta física acessada por dois caminhos diferentes — um `rm -rf` "de teste" apagou o Postgres de produção.

**Regra:** banco de produção e de dev local sempre em pastas irmãs do repo, **fora** dele, nunca a mesma pasta física dos dois ambientes. Nunca `rm -rf`, `git clean -f` ou exclusão em massa dentro da pasta do repo sem checar `git status`/`ls` antes.

## 2. Segredos mascarados no editor YAML do TrueNAS

O "Install via YAML" do TrueNAS mostra qualquer valor que pareça segredo como `sk_test_••••••••` ao reabrir pra editar — mesmo que o valor real seja outro. Editar só uma variável sem retocar as outras salva o texto mascarado *literal* como valor real, quebrando auth com erro enganoso.

**Regra:** ao editar QUALQUER coisa nesse YAML, redigitar/recolar o valor inteiro de TODAS as variáveis sensíveis daquela seção. Depois de salvar, sempre confirmar via `sudo docker exec <container> printenv <VAR>`.

## 3. CORS bloqueando os próprios assets estáticos

Vite adiciona `crossorigin` em `<script type="module">`, então o browser manda header `Origin` mesmo em requests same-origin pros próprios JS/CSS. CORS middleware global rejeita isso (erro 500 ao carregar a página).

**Fix:** escopar CORS só nas rotas de API, nunca globalmente.

## 4. `req.protocol` sempre "http" atrás de proxy reverso (Cloudflare Tunnel)

Quebra qualquer checagem de self-origin/protocolo. **Fix:** `app.set("trust proxy", true)`.

## 5. Watchtower com 403 / "denied: denied"

Não existe env var genérica tipo `REPO_USER`/`REPO_PASS` pra Watchtower autenticar em registry privado. O mecanismo real é montar `/root/.docker/config.json:/config.json:ro` no container do Watchtower (usa a credencial que `sudo docker login ghcr.io` já gerou no host).

## 6. GHCR "unauthorized" depois "denied: denied"

`docker login` sem `sudo` grava credencial no config do usuário errado (dá "unauthorized" no pull depois).

## 7. Colisão de porta entre sites no mesmo host

Cada site desta linha reserva um bloco de portas (`+10` do anterior) no ledger central `ports.md` da skill `scaffold-site` — checar lá antes de fixar qualquer porta nova, tanto pra app quanto pro Postgres de dev local.
