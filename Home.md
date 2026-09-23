# InboxLink

**Open-source “Plaid for email.”** Gmail-first mailbox connection infrastructure: Link-style Connect, vaulted OAuth tokens, and a normalized messages API. Host apps never hold Gmail refresh tokens.

## Production surfaces

| Path | Status | URL |
|------|--------|-----|
| `/home` | **Live** | [inboxlink-two.vercel.app/home](https://inboxlink-two.vercel.app/home) |
| `/status` | **Live** | [inboxlink-two.vercel.app/status](https://inboxlink-two.vercel.app/status) |
| `/health` | **Live** (JSON) | [inboxlink-two.vercel.app/health](https://inboxlink-two.vercel.app/health) |
| `/docs` | **Live** | [inboxlink-two.vercel.app/docs](https://inboxlink-two.vercel.app/docs) |

- **npm:** [`@inboxlink/sdk`](https://www.npmjs.com/package/@inboxlink/sdk) / [`@inboxlink/core`](https://www.npmjs.com/package/@inboxlink/core) (MIT)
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
