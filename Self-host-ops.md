# Self-host / ops

Operator guide for Production and self-hosted InboxLink. **Never** paste refresh tokens, Bearer secrets, `public_token`, `link_token`, vault keys, or `DATABASE_URL` into git, PRs, chat, or this wiki.

## Health

| Check | URL |
|-------|-----|
| Human status | [`/status`](https://inboxlink-two.vercel.app/status) |
| Machine JSON | [`/health`](https://inboxlink-two.vercel.app/health) (also `/`, `/health/`) — **public**, no Bearer |

Expect Production: `"ok": true`, `"mode": "multi"`, `"store": "postgres"` before live Connect.

```bash
./scripts/smoke-health.sh https://inboxlink-two.vercel.app
# Local memory store:
# ./scripts/smoke-health.sh http://localhost:8787 --allow-memory
```

| Response | Meaning |
|----------|---------|
| `200` + `mode: "multi"` + `store: "postgres"` | Production shape today |
| `200` + `store: "memory"` + `ephemeral_store` | Do not Connect on multi-instance / Vercel |
| `503` + `database_unavailable` | Fix Postgres / `DATABASE_URL` |

Unauthenticated host APIs (e.g. `POST /v1/link/sessions` without Bearer) → **401** when mode is `multi`.

## Production mode (operators)

Production is deployed with:

| Env (names only) | Role |
|------------------|------|
| `INBOXLINK_MODE=multi` | Require Bearer on host APIs |
| `INBOXLINK_API_SECRET` | Non-placeholder secret for the default tenant |

Hosts pass the same secret as SDK `apiSecret` or `Authorization: Bearer …`. Connect (`/v1/connect/…`) and OAuth callback stay session-bound (not gated by the API secret). `/health` remains public.

## Local quick start

```bash
git clone https://github.com/EtienneFokou-E18560/inboxlink.git
cd inboxlink
cp .env.example .env   # placeholders only
pnpm install && pnpm build
docker compose up -d   # Postgres recommended
pnpm --filter @inboxlink/server dev
```

Env **names** (no values here): `DATABASE_URL`, `INBOXLINK_MASTER_KEY`, `PUBLIC_BASE_URL`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`, optional `INBOXLINK_MODE` / `INBOXLINK_API_SECRET`. Default mode is `single` until you set `multi`. See [`.env.example`](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/.env.example).

## Ops topics (in-repo)

Full runbook: [docs/ops-runbook.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/docs/ops-runbook.md)

- Structured JSON logs (secrets redacted)
- `needs_reauth` triage (refresh **fail-closed**)
- Access-token cache (in-process; access tokens only)
- OAuth callback failure matrix (**PKCE**; atomic `oauth_state` consume)
- Gmail **429** / inline sync timeout notes
- Deploy smoke checklist + scheduled [production-health-smoke](https://github.com/EtienneFokou-E18560/inboxlink/actions/workflows/production-health-smoke.yml)
- `GET /v1/schema.sql` is Bearer-gated in `multi`

Product: [`/home`](https://inboxlink-two.vercel.app/home) · Docs: [`/docs`](https://inboxlink-two.vercel.app/docs) · Status: [`/status`](https://inboxlink-two.vercel.app/status)
