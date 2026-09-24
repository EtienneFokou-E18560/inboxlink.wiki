# SDK (`@inboxlink/sdk`)

Host-app HTTP client for InboxLink. Gmail-first: Connect sessions, grant exchange, list/get messages, history sync.

**Do not** ship `INBOXLINK_API_SECRET` to browsers. Hosts **never** set `GOOGLE_*`.

## Install (npm today)

```bash
npm install @inboxlink/sdk
# → @inboxlink/sdk@0.1.0 (latest on the registry)
```

**Live companion:** [`@inboxlink/core@0.1.1`](https://www.npmjs.com/package/@inboxlink/core/v/0.1.1).

**SDK 0.1.1 on main / after [#40](https://github.com/EtienneFokou-E18560/inboxlink/pull/40) publish** — that tarball will include client filter options. Until then, do **not** document or install `@inboxlink/sdk@0.1.1` from npm.

### Filters (where they work today)

| Surface | Status |
|---------|--------|
| Production HTTP `GET /v1/grants/:id/messages` | **Live** (`q`, `from` / `to` / `subject`, `label`, `includeSpamTrash`) |
| `main` source (server + SDK package tree) | **Live** |
| npm `@inboxlink/sdk` | **0.1.0** — filter helpers after #40 publish |

See [Messages API](Messages-API) for HTTP shape.

## Quick start (Production, single)

```ts
import { InboxLink, InboxLinkApiError } from "@inboxlink/sdk";

const il = new InboxLink(); // baseUrl → https://inboxlink-two.vercel.app

const session = await il.createConnectSession({
  externalUserId: "user-1",
  redirectUri: "https://your-app.example.com/inboxlink/done",
});

const { grantId } = await il.completeConnect({ redirectUrl: request.url });
// Filters via HTTP query params work on Production today; SDK typed options land with 0.1.1 after #40.
const page = await il.messages.list(grantId, { limit: 20 });
```

### Local / multi overrides

```ts
const il = new InboxLink({
  baseUrl: process.env.INBOXLINK_BASE_URL ?? "http://localhost:8787",
  apiSecret: process.env.INBOXLINK_API_SECRET, // multi only
});
```

## Surface (npm 0.1.0 · main 0.1.1 pending publish)

| Area | Methods |
|------|---------|
| Connect | `createConnectSession`, `completeConnect` |
| Helpers | `parseConnectRedirect`, `connectUrlForToken`, `INBOXLINK_PRODUCTION_URL` |
| Grants | `grants.exchange`, `grants.list`, `grants.revoke`, `grants.sync` |
| Messages | `messages.list`, `messages.get`, `messages.iterate` |
| Webhooks | `webhooks.verify` (HMAC helper; delivery not shipped yet) |

## Host env

Minimal knobs only — see [host.env.example](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/examples/host-integration/host.env.example). Do **not** copy the server `.env.example` into a host app.

## Details

[packages/sdk/README.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/packages/sdk/README.md) · [CHANGELOG](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/packages/sdk/CHANGELOG.md) · [publishing.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/docs/publishing.md) · Product: [`/home`](https://inboxlink-two.vercel.app/home) · Docs hub: [`/docs`](https://inboxlink-two.vercel.app/docs)
