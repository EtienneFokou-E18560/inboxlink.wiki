# InboxLink

**Open-source “Plaid for email.”** Gmail-first mailbox connection infrastructure: Link-style Connect, vaulted OAuth tokens, and a normalized messages API. Host apps never hold Gmail refresh tokens.

## Packages

| Package | npm today | Notes |
|---------|-----------|-------|
| [`@inboxlink/core`](https://www.npmjs.com/package/@inboxlink/core/v/0.1.1) | **0.1.1** (live) | Types / crypto helpers |
| [`@inboxlink/sdk`](https://www.npmjs.com/package/@inboxlink/sdk) | **0.1.0** (latest) | Install: `npm i @inboxlink/sdk` |

**SDK 0.1.1** is on **main** (filter helpers in source). It lands on npm **after [#40](https://github.com/EtienneFokou-E18560/inboxlink/pull/40) publish** — do not `npm i @inboxlink/sdk@0.1.1` yet.

**Message list filters** (`q`, `from` / `to` / `subject`, `label`, `includeSpamTrash`) are already live on **Production HTTP** and **main**. Details: [Messages API](Messages-API) · [SDK](SDK).

## Production surfaces

| Path | Status | URL |
|------|--------|-----|
| `/home` | **Live** | [inboxlink-two.vercel.app/home](https://inboxlink-two.vercel.app/home) |
| `/status` | **Live** | [inboxlink-two.vercel.app/status](https://inboxlink-two.vercel.app/status) |
| `/health` | **Live** (JSON) | [inboxlink-two.vercel.app/health](https://inboxlink-two.vercel.app/health) |
| `/docs` | **Live** | [inboxlink-two.vercel.app/docs](https://inboxlink-two.vercel.app/docs) |

- **Source / README:** [EtienneFokou-E18560/inboxlink](https://github.com/EtienneFokou-E18560/inboxlink)

This wiki is a scannable host portal. Prefer in-repo docs for full detail — links on each page.

## Flow (direction B)

**Host → Connect → Grant → Messages**

| Step | What happens |
|------|----------------|
| **Host** | Create a link session; send the user to `connectUrl` |
| **Connect** | User completes Gmail OAuth on InboxLink |
| **Grant** | Host exchanges one-time `public_token` → durable `grantId` |
| **Messages** | List / get / sync mail with that grant (optional filters) |

## License

MIT ([LICENSE](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/LICENSE)). Apache-2.0–compatible use for host apps is fine under MIT; do not expect dual SPDX on packages unless maintainers add it.

## Next

Use the sidebar: [Quick start](Quick-start) · [Connect flow](Connect-flow) · [Messages API](Messages-API) · [SDK](SDK) · [Self-host / ops](Self-host-ops) · [Security](Security)
