# InboxLink

**Open-source “Plaid for email.”** Gmail-first mailbox connection infrastructure: Link-style Connect, vaulted OAuth tokens, and a normalized messages API. Host apps never hold Gmail refresh tokens.

## Packages

| Package | npm today | Notes |
|---------|-----------|-------|
| [`@inboxlink/core`](https://www.npmjs.com/package/@inboxlink/core) | **0.2.0** | Types / crypto helpers |
| [`@inboxlink/sdk`](https://www.npmjs.com/package/@inboxlink/sdk) | **0.2.0** | Install: `npm i @inboxlink/sdk` — `apiSecret`, list filters; 0.2.0 adds the per-tenant Connect rule, `grants.listAll`, owner checks and `grant.revoked` ([SDK](SDK)) |

## Production surfaces

| Path | Status | URL |
|------|--------|-----|
| `/home` | **Live** | [inboxlink-two.vercel.app/home](https://inboxlink-two.vercel.app/home) |
| `/status` | **Live** | [inboxlink-two.vercel.app/status](https://inboxlink-two.vercel.app/status) |
| `/health` | **Live** (JSON, **public**) | [inboxlink-two.vercel.app/health](https://inboxlink-two.vercel.app/health) |
| `/docs` | **Live** | [inboxlink-two.vercel.app/docs](https://inboxlink-two.vercel.app/docs) |

**Auth:** Production runs `INBOXLINK_MODE=multi`. Host APIs require `Authorization: Bearer <INBOXLINK_API_SECRET>` (SDK: `apiSecret`). Unauthenticated `POST /v1/link/sessions` returns **401**. `/health` stays public — expect `"mode":"multi"`, `"store":"postgres"`.

Never ship the API secret to browsers. Hosts never set `GOOGLE_*`.

- **Source / README:** [EtienneFokou-E18560/inboxlink](https://github.com/EtienneFokou-E18560/inboxlink)

This wiki is a scannable host portal. Prefer in-repo docs for full detail — links on each page.

## Flow (direction B)

**Host → Connect → Grant → Messages**

| Step | What happens |
|------|----------------|
| **Host** | Create a link session (with Bearer / `apiSecret`); send the user to `connectUrl` |
| **Connect** | User completes Gmail OAuth on InboxLink |
| **Grant** | Host exchanges one-time `public_token` → durable `grantId` (Bearer again) |
| **Messages** | List / get / sync mail with that grant (optional filters; Bearer required) |

## License

MIT ([LICENSE](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/LICENSE)). Apache-2.0–compatible use for host apps is fine under MIT; do not expect dual SPDX on packages unless maintainers add it.

## Next

Use the sidebar: [Quick start](Quick-start) · [Connect flow](Connect-flow) · [Messages API](Messages-API) · [SDK](SDK) · [Self-host / ops](Self-host-ops) · [Security](Security)
