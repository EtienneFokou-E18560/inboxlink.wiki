# Quick start (host)

Integrate Connect in a host app without touching Google OAuth credentials.

## 1. Install the SDK

```bash
npm install @inboxlink/sdk
# → @inboxlink/sdk@0.2.0
```

[`@inboxlink/core@0.2.0`](https://www.npmjs.com/package/@inboxlink/core/v/0.2.0) and [`@inboxlink/sdk@0.2.0`](https://www.npmjs.com/package/@inboxlink/sdk) are live: typed list filters, `apiSecret`, the per-tenant Connect rule, `grants.listAll`, owner checks and `grant.revoked`; see [SDK](SDK). Workspace / git deps still work — [docs/publishing.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/docs/publishing.md).

## 2. Create a session and send the user to Connect

Production is **`INBOXLINK_MODE=multi`**. Pass the host API secret on the **server** only:

```ts
import { InboxLink } from "@inboxlink/sdk";

const il = new InboxLink({
  // baseUrl defaults to https://inboxlink-two.vercel.app
  apiSecret: process.env.INBOXLINK_API_SECRET, // required for Production
});

const session = await il.createConnectSession({
  externalUserId: user.id,
  redirectUri: "https://your-app.example.com/inboxlink/done",
});
// Redirect the browser to session.connectUrl
```

Without Bearer / `apiSecret`, `POST /v1/link/sessions` returns **401**. Hosts **never** set `GOOGLE_*`. **Never** put `INBOXLINK_API_SECRET` in a browser bundle.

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
- Machine: [`/health`](https://inboxlink-two.vercel.app/health) → `"mode":"multi"`, `"store":"postgres"` (public; no secret)
- Host secret set server-side; unauthenticated host APIs → 401

## Full guide

- [docs/host-integration.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/docs/host-integration.md)
- [examples/host-integration/](https://github.com/EtienneFokou-E18560/inboxlink/tree/main/examples/host-integration)
- Wiki: [Connect flow](Connect-flow) · [Messages API](Messages-API) · [SDK](SDK) · [Security](Security)
