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

Env **names** (no values here): `DATABASE_URL`, `INBOXLINK_MASTER_KEY`, `PUBLIC_BASE_URL`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`, optional `INBOXLINK_MODE` / `INBOXLINK_API_SECRET`, optional `INBOXLINK_CONNECT_POLICY` (per-tenant Connect rule, `tenantId=reuse`), optional `INBOXLINK_WEBHOOK_URL` / `INBOXLINK_WEBHOOK_SECRET` (host event delivery — both required to enable), optional `GMAIL_PUBSUB_TOPIC` / `GMAIL_PUSH_SECRET` / `CRON_SECRET` (Gmail push + cron). Default mode is `single` until you set `multi`. See [`.env.example`](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/.env.example).

## Host webhooks

Outbound signed POSTs when URL + secret are both set. Events: `grant.connected`, `grant.needs_reauth`, `grant.revoked`, `sync.completed`, `message.created` (push). Signature: `X-InboxLink-Signature: sha256=<hex>` (HMAC-SHA256 over raw body). Hosts verify with `@inboxlink/sdk` `webhooks.verify`. Delivery failures never break Connect. Details: [host-integration.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/docs/host-integration.md#host-webhooks-signed-events) · [ops-runbook.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/docs/ops-runbook.md).

## Gmail push + async sync (Wave D)

Optional Pub/Sub push (poll via `POST …/sync` remains the fallback):

1. Create a Pub/Sub topic; grant **Publisher** to `gmail-api-push@system.gserviceaccount.com`.
2. Push subscription → `https://<host>/v1/internal/gmail/push?token=<GMAIL_PUSH_SECRET>`.
3. Set `GMAIL_PUBSUB_TOPIC`, `GMAIL_PUSH_SECRET`, `CRON_SECRET` on the server (never commit values).
4. Watches renew daily via `GET|POST /v1/internal/cron/renew-gmail-watches` (Vercel daily cron + GitHub Action).
5. `POST /v1/grants/:id/sync` → **202** + `jobId`; poll `GET …/sync/jobs/:jobId`. Drain via GitHub Action (every 15m) + Vercel daily backup + deferred drain after enqueue.

**Hobby note:** Vercel Hobby only allows **once-per-day** crons — sub-daily schedules fail the deployment. Use the GitHub Action for frequent `drain-sync-jobs`.

History **404** / expired watch → re-bootstrap without crash. Full detail: [ops-runbook.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/docs/ops-runbook.md).

## Ops topics (in-repo)

Full runbook: [docs/ops-runbook.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/docs/ops-runbook.md)

- Structured JSON logs (secrets redacted)
- `needs_reauth` triage (only when Google refuses the token)
- Grant health report: `psql "$DATABASE_URL" -f scripts/grant-health-report.sql` (counts by status, age and last sync; no addresses)
- OAuth callback failure matrix
- Deploy smoke checklist

Product: [`/home`](https://inboxlink-two.vercel.app/home) · Docs: [`/docs`](https://inboxlink-two.vercel.app/docs) · Status: [`/status`](https://inboxlink-two.vercel.app/status)
