# Self-host / ops

Operator guide for Production and self-hosted InboxLink. **Never** paste refresh tokens, Bearer secrets, `public_token`, `link_token`, vault keys, or `DATABASE_URL` into git, PRs, chat, or this wiki.

## Health

| Check | URL |
|-------|-----|
| Human status | [`/status`](https://inboxlink-two.vercel.app/status) |
| Machine JSON | [`/health`](https://inboxlink-two.vercel.app/health) (also `/`, `/health/`) |

Expect Production: `"ok": true`, `"store": "postgres"` before live Connect.

```bash
./scripts/smoke-health.sh https://inboxlink-two.vercel.app
# Local memory store:
# ./scripts/smoke-health.sh http://localhost:8787 --allow-memory
```

| Response | Meaning |
|----------|---------|
| `200` + `store: "postgres"` | Safe to Connect |
| `200` + `store: "memory"` + `ephemeral_store` | Do not Connect on multi-instance / Vercel |
| `503` + `database_unavailable` | Fix Postgres / `DATABASE_URL` |

## Local quick start

```bash
git clone https://github.com/EtienneFokou-E18560/inboxlink.git
cd inboxlink
cp .env.example .env   # placeholders only
pnpm install && pnpm build
docker compose up -d   # Postgres recommended
pnpm --filter @inboxlink/server dev
```

Env **names** (no values here): `DATABASE_URL`, `INBOXLINK_MASTER_KEY`, `PUBLIC_BASE_URL`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`, optional `INBOXLINK_MODE` / `INBOXLINK_API_SECRET`. See [`.env.example`](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/.env.example).

## Ops topics (in-repo)

Full runbook: [docs/ops-runbook.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/docs/ops-runbook.md)

- Structured JSON logs (secrets redacted)
- `needs_reauth` triage
- OAuth callback failure matrix
- Deploy smoke checklist

Product: [`/home`](https://inboxlink-two.vercel.app/home) · Docs: [`/docs`](https://inboxlink-two.vercel.app/docs) · Status: [`/status`](https://inboxlink-two.vercel.app/status)
