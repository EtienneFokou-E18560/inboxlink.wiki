# Security

InboxLink vaults Gmail refresh tokens (AES-256-GCM). Hosts store only `grantId`. Revoke deletes vault ciphertext.

## Reporting

**Do not** open a public GitHub issue for security reports involving tokens, vault keys, API secrets, or mailbox data.

Prefer **GitHub Private Vulnerability Reporting** on [EtienneFokou-E18560/inboxlink](https://github.com/EtienneFokou-E18560/inboxlink): Security → Advisories → Report a vulnerability.

Include impact, component (SDK / server / Connect), and whether Production or self-host was involved. Do **not** attach live refresh tokens, master keys, or full message bodies.

## Scope (summary)

**In scope:** auth bypass, vault/ciphertext flaws, token leakage via logs or API, tenant privilege issues in `multi`, supply-chain issues in published `@inboxlink/*`.

**Out of scope examples:** compromised Google accounts; hosts that log `public_token` insecurely; misconfigured self-hosts; third-party CVEs already tracked by Dependabot unless InboxLink usage makes them newly exploitable.

## Production multi + host secrets

Production runs `INBOXLINK_MODE=multi` with `INBOXLINK_API_SECRET`. Host backends must send Bearer (SDK `apiSecret`).

- **Never** put the API secret in browser JS, mobile apps, or public repos
- Rotate by deploying a new secret, updating hosts, then retiring the old value
- `/health` is public by design — it does not expose secrets
- Connect and OAuth callback stay public but session-bound
- `GET /v1/schema.sql` requires Bearer (DDL not world-readable)

## Connect / OAuth hardening

| Control | Notes |
|---------|--------|
| **PKCE S256** | `code_challenge` on Google auth URL; `code_verifier` on token exchange |
| **Atomic `oauth_state`** | First callback use clears state; replay → unknown-state error page |
| **Refresh fail-closed** | No refresh token / rejected refresh → `needs_reauth` (no silent half-grant) |
| **Access-token cache** | In-process short-lived **access** tokens only; refresh tokens stay in the vault |
| **HTML CSP** | Connect / landing / status / docs send Content-Security-Policy + frame/nosniff/referrer headers |

## Operator hygiene

- Keep Production / npm publisher 2FA on
- Prefer npm Trusted Publishing (OIDC) over long-lived tokens
- Never commit secrets
- Confirm health via [`/status`](https://inboxlink-two.vercel.app/status) / [`/health`](https://inboxlink-two.vercel.app/health) or `./scripts/smoke-health.sh` (and the scheduled [production-health-smoke](https://github.com/EtienneFokou-E18560/inboxlink/actions/workflows/production-health-smoke.yml) workflow) before Connect

## Full policy

[SECURITY.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/SECURITY.md) · Ops: [docs/ops-runbook.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/docs/ops-runbook.md)

## License

MIT — [LICENSE](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/LICENSE).
