# SDK (`@inboxlink/sdk`)

Host-app HTTP client for InboxLink. Gmail-first: Connect sessions, grant exchange, list/get messages, history sync.

**Do not** ship `INBOXLINK_API_SECRET` to browsers. Hosts **never** set `GOOGLE_*`.

## Install

```bash
npm install @inboxlink/sdk
```

Also available: `@inboxlink/core` (types / crypto helpers). Both MIT.

## Quick start (Production, single)

```ts
import { InboxLink, InboxLinkApiError } from "@inboxlink/sdk";

const il = new InboxLink(); // baseUrl → https://inboxlink-two.vercel.app

const session = await il.createConnectSession({
  externalUserId: "user-1",
  redirectUri: "https://your-app.example.com/inboxlink/done",
});

const { grantId } = await il.completeConnect({ redirectUrl: request.url });
const page = await il.messages.list(grantId, { limit: 20, q: "is:unread" });
```

### Local / multi overrides

```ts
const il = new InboxLink({
  baseUrl: process.env.INBOXLINK_BASE_URL ?? "http://localhost:8787",
  apiSecret: process.env.INBOXLINK_API_SECRET, // multi only
});
```

## Surface (v0.1)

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

[packages/sdk/README.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/packages/sdk/README.md) · [publishing.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/docs/publishing.md) · Product: [`/home`](https://inboxlink-two.vercel.app/home)
