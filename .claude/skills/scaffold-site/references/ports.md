# Ledger de portas — sites self-hosted (TrueNAS)

Fonte de verdade pra evitar colisão de porta entre sites rodando no mesmo host/rede de dev. Toda vez que a skill `scaffold-site` roda, ela lê a última linha, soma `+10` em cada coluna de porta e adiciona uma nova linha aqui.

Convenção: App = porta pública do site (host + container, prod e dev). DB local = porta do Postgres exposta só em dev local via `docker run -p` (produção nunca expõe porta de DB ao host).

| Projeto | Slug | App port | DB port (dev local) | Domínio (Cloudflare Tunnel) | Repositório |
|---|---|---|---|---|---|
| Salão Vi | `salao-vi` | 4000 | 5432 | clinic.mmontanarii.com | github.com/MCristoni/SalaoViWebApp |
