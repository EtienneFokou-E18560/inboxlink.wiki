# SDK (`@inboxlink/sdk`)

Host-app HTTP client for InboxLink. Gmail-first: Connect sessions, grant exchange, list/get messages, history sync.

**Do not** ship `INBOXLINK_API_SECRET` to browsers. Hosts **never** set `GOOGLE_*`.

## Install

```bash
npm install @inboxlink/sdk
# → @inboxlink/sdk@0.1.1
```

**Companion:** [`@inboxlink/core@0.1.1`](https://www.npmjs.com/package/@inboxlink/core/v/0.1.1).

### List source + filters

| Surface | Status |
|---------|--------|
| Default `messages.list` | **Synced store** — may return `syncedAt` / `historyId` |
| `source: "live"` | Live Gmail list + filters (`q`, `from` / `to` / `subject`, `label`, `includeSpamTrash`) |
| npm `@inboxlink/sdk@0.1.1` | Typed filter options + `apiSecret`; pass `source: "live"` for filters |

See [Messages API](Messages-API) for HTTP shape and freshness fields.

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
await il.grants.sync(grantId);
const page = await il.messages.list(grantId, { limit: 20 });
const live = await il.messages.list(grantId, {
  source: "live",
  q: "is:unread",
  label: "INBOX",
});
```

Omit `apiSecret` only against a **`single`**-mode self-host. Against Production, missing Bearer → **401**.

### Local / self-host overrides

```ts
const il = new InboxLink({
  baseUrl: process.env.INBOXLINK_BASE_URL ?? "http://localhost:8787",
  apiSecret: process.env.INBOXLINK_API_SECRET, // required when that server is multi
});
```

## Surface (`@inboxlink/sdk@0.1.1`)

| Area | Methods |
|------|---------|
| Connect | `createConnectSession`, `completeConnect` |
| Helpers | `parseConnectRedirect`, `connectUrlForToken`, `INBOXLINK_PRODUCTION_URL` |
| Grants | `grants.exchange`, `grants.list`, `grants.revoke`, `grants.sync` |
| Messages | `messages.list`, `messages.get`, `messages.iterate` |
| Webhooks | `webhooks.verify` (HMAC helper; delivery not shipped yet) |

## Host env

Minimal knobs only — see [host.env.example](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/examples/host-integration/host.env.example). Set `INBOXLINK_API_SECRET` for Production. Do **not** copy the server `.env.example` into a host app.

## Details

[packages/sdk/README.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/packages/sdk/README.md) · [CHANGELOG](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/packages/sdk/CHANGELOG.md) · [publishing.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/docs/publishing.md) · Product: [`/home`](https://inboxlink-two.vercel.app/home) · Docs hub: [`/docs`](https://inboxlink-two.vercel.app/docs)
