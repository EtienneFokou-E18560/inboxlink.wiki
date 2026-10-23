# SDK (`@inboxlink/sdk`)

Host-app HTTP client for InboxLink. Gmail-first: Connect sessions, grant exchange, list/get messages, history sync.

**Do not** ship `INBOXLINK_API_SECRET` to browsers. Hosts **never** set `GOOGLE_*`.

## Install

```bash
npm install @inboxlink/sdk
# → @inboxlink/sdk@0.2.0
```

**Companion:** [`@inboxlink/core`](https://www.npmjs.com/package/@inboxlink/core) of the same version.

### Filters

| Surface | Status |
|---------|--------|
| Production HTTP `GET /v1/grants/:id/messages` | **Live** (`q`, `from` / `to` / `subject`, `label`, `includeSpamTrash`) |
| npm `@inboxlink/sdk@0.1.2`+ | **Live** — typed filter options, `apiSecret`, and `source: "live"` |

**Upgrading from 0.1.1:** `messages.list` reads the synced cache by default, and the server applies `q` / `label` only with `source: "live"`. 0.1.1 had no way to send it, so filters were silently ignored. Pass `source: "live"` (0.1.2+) when you filter; the cache fallback omits it.

```ts
await il.messages.list(grantId, { q: "newer_than:21d", label: "INBOX", source: "live" });
```

See [Messages API](Messages-API) for HTTP shape.

## Quick start (Production, multi)

Production runs `INBOXLINK_MODE=multi`. Host APIs need Bearer:

```ts
import { InboxLink, InboxLinkApiError } from "@inboxlink/sdk";

const il = new InboxLink({
  // baseUrl → https://inboxlink-two.vercel.app
  apiSecret: process.env.INBOXLINK_API_SECRET, // server-side only
});

const session = await il.createConnectSession({
  externalUserId: "user-1",
  redirectUri: "https://your-app.example.com/inboxlink/done",
});

const { grantId } = await il.completeConnect({ redirectUrl: request.url });
const page = await il.messages.list(grantId, {
  limit: 20,
  q: "is:unread",
  label: "INBOX",
});
```

Omit `apiSecret` only against a **`single`**-mode self-host. Against Production, missing Bearer → **401**.

### Webhooks

When operators set `INBOXLINK_WEBHOOK_URL` + `INBOXLINK_WEBHOOK_SECRET` on InboxLink, your host receives signed POSTs (`grant.connected`, `grant.needs_reauth`, `grant.revoked`, `sync.completed`, `message.created`). Verify with the raw body:

```ts
const ok = il.webhooks.verify({
  payload: rawBody,
  signatureHeader: request.headers.get("x-inboxlink-signature") ?? "",
  secret: process.env.INBOXLINK_WEBHOOK_SECRET!,
});
```

Header: `X-InboxLink-Signature: sha256=<hex>`. Full payload + retry notes: [host-integration.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/docs/host-integration.md#host-webhooks-signed-events).

### Async sync

`grants.sync` returns `{ jobId, status: "queued" }` (HTTP 202). Poll `grants.getSyncJob(grantId, jobId)` or wait for the `sync.completed` webhook.

### Local / self-host overrides

```ts
const il = new InboxLink({
  baseUrl: process.env.INBOXLINK_BASE_URL ?? "http://localhost:8787",
  apiSecret: process.env.INBOXLINK_API_SECRET, // required when that server is multi
});
```

## 0.2.0: reconnects, owners and clean-up

- **Connect rule per tenant** (server `INBOXLINK_CONNECT_POLICY`, `tenantId=reuse`): a reconnect of an address the tenant already has keeps the same `grantId` and its cached messages, back to `active`, owned by the user who connected. Unlisted tenants keep `replace` (new grant; the old one retired, 409 `grant_replaced`).
- `link.createSession({ externalUserId, redirectUri, replacesGrantId })`: when your app asked the person and they chose to replace a mailbox, name it; a different address then retires it. Without it, a different address is added next to the existing ones.
- `{ externalUserId }` on `messages.list` / `get` / `iterate`, `grants.sync` / `getSyncJob` / `revoke`: answers **409 `grant_replaced`** when the grant now belongs to another of your users.
- `grants.listAll({ limit, cursor })` / `grants.iterateAll()`: every grant of your tenant (ids, owner, status, dates, `lastSyncAt`; no address).
- Webhook `grant.revoked` (`reason: "replaced" | "reassigned"`, `externalUserId` = the user who lost it): handle like 409 `grant_replaced`.
- `needs_reauth` only when Google requires a reconnect (refresh `invalid_grant`, Gmail 401, non-rate-limit 403). Temporary failures answer 502 `gmail_unavailable` and the grant stays `active`.

## Surface (`@inboxlink/sdk@0.2.0`)

| Area | Methods |
|------|---------|
| Connect | `createConnectSession`, `completeConnect`, `link.createSession` (`replacesGrantId`) |
| Helpers | `parseConnectRedirect`, `connectUrlForToken`, `INBOXLINK_PRODUCTION_URL` |
| Grants | `grants.exchange`, `grants.list`, `grants.listAll`, `grants.iterateAll`, `grants.revoke`, `grants.sync`, `grants.getSyncJob` |
| Messages | `messages.list`, `messages.get`, `messages.iterate` |
| Webhooks | `webhooks.verify` (HMAC over raw body; use with server-delivered events) |

## Host env

Minimal knobs only — see [host.env.example](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/examples/host-integration/host.env.example). Set `INBOXLINK_API_SECRET` for Production. Do **not** copy the server `.env.example` into a host app.

## Details

[packages/sdk/README.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/packages/sdk/README.md) · [CHANGELOG](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/packages/sdk/CHANGELOG.md) · [publishing.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/docs/publishing.md) · Product: [`/home`](https://inboxlink-two.vercel.app/home) · Docs hub: [`/docs`](https://inboxlink-two.vercel.app/docs)
