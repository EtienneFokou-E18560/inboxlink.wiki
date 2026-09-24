# Quick start (host)

Integrate Connect in a host app without touching Google OAuth credentials.

## 1. Install the SDK

```bash
npm install @inboxlink/sdk
# latest on npm: 0.1.0
```

[`@inboxlink/core@0.1.1`](https://www.npmjs.com/package/@inboxlink/core/v/0.1.1) is live. **SDK 0.1.1 on main / after [#40](https://github.com/EtienneFokou-E18560/inboxlink/pull/40) publish** for typed list filters — until then use Production HTTP filter query params (see [Messages API](Messages-API)). Workspace / git deps still work — [docs/publishing.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/docs/publishing.md).

## 2. Create a session and send the user to Connect

```ts
import { InboxLink } from "@inboxlink/sdk";

// Production + single mode: zero config
const il = new InboxLink();

const session = await il.createConnectSession({
  externalUserId: user.id,
  redirectUri: "https://your-app.example.com/inboxlink/done",
});
// Redirect the browser to session.connectUrl
```

Production base URL defaults to `https://inboxlink-two.vercel.app`. Hosts **never** set `GOOGLE_*`.

## 3. Exchange `public_token` → `grantId`

On your redirect handler (server-side):

```ts
const { grantId } = await il.completeConnect({ redirectUrl: request.url });
// Persist grantId for this user — never a refresh token
```

## 4. List messages

```ts
const page = await il.messages.list(grantId, { limit: 20 });
```

## Checklist

Confirm Production is healthy before live Connect:

- Product: [`/home`](https://inboxlink-two.vercel.app/home)
- Docs hub: [`/docs`](https://inboxlink-two.vercel.app/docs)
- Human status: [`/status`](https://inboxlink-two.vercel.app/status)
- Machine: [`/health`](https://inboxlink-two.vercel.app/health) → `"store":"postgres"`

## Full guide

- [docs/host-integration.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/docs/host-integration.md)
- [examples/host-integration/](https://github.com/EtienneFokou-E18560/inboxlink/tree/main/examples/host-integration)
- Wiki: [Connect flow](Connect-flow) · [Messages API](Messages-API) · [SDK](SDK)
