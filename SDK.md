# SDK (`@inboxlink/sdk@0.1.1`)

Host-app HTTP client for InboxLink. Gmail-first: Connect sessions, grant exchange, list/get messages, history sync.

**Do not** ship `INBOXLINK_API_SECRET` to browsers. Hosts **never** set `GOOGLE_*`.

## Install (pin 0.1.1)

```bash
npm install @inboxlink/sdk@0.1.1
```

Also available: [`@inboxlink/core@0.1.1`](https://www.npmjs.com/package/@inboxlink/core/v/0.1.1) (types / crypto helpers). Both MIT.

### What 0.1.1 adds

Message **list filters** on `messages.list` / `messages.iterate` (forwarded to `GET /v1/grants/:id/messages`):

| Option | Behavior |
|--------|----------|
| `q` | Full Gmail search string |
| `from` / `to` / `subject` | Composed into `q` (AND-merged with raw `q`) |
| `label` | Gmail label id(s) → `labelIds` |
| `includeSpamTrash` | Include SPAM/TRASH |

See [Messages API](Messages-API) for HTTP shape. No breaking changes to Connect / grants / get / sync signatures vs `0.1.0`.

## Quick start (Production, single)

```ts
import { InboxLink, InboxLinkApiError } from "@inboxlink/sdk";

const il = new InboxLink(); // baseUrl → https://inboxlink-two.vercel.app

const session = await il.createConnectSession({
  externalUserId: "user-1",
  redirectUri: "https://your-app.example.com/inboxlink/done",
});

const { grantId } = await il.completeConnect({ redirectUrl: request.url });
const page = await il.messages.list(grantId, {
  limit: 20,
  q: "is:unread",
  label: ["INBOX"],
});
```

### Local / multi overrides

```ts
const il = new InboxLink({
  baseUrl: process.env.INBOXLINK_BASE_URL ?? "http://localhost:8787",
  apiSecret: process.env.INBOXLINK_API_SECRET, // multi only
});
```

## Surface (0.1.1)

| Area | Methods |
|------|---------|
| Connect | `createConnectSession`, `completeConnect` |
| Helpers | `parseConnectRedirect`, `connectUrlForToken`, `INBOXLINK_PRODUCTION_URL` |
| Grants | `grants.exchange`, `grants.list`, `grants.revoke`, `grants.sync` |
| Messages | `messages.list`, `messages.get`, `messages.iterate` (+ filters) |
| Webhooks | `webhooks.verify` (HMAC helper; delivery not shipped yet) |

## Host env

Minimal knobs only — see [host.env.example](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/examples/host-integration/host.env.example). Do **not** copy the server `.env.example` into a host app.

## Details

[packages/sdk/README.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/packages/sdk/README.md) · [CHANGELOG](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/packages/sdk/CHANGELOG.md) · [publishing.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/docs/publishing.md) · Product: [`/home`](https://inboxlink-two.vercel.app/home) · Docs hub: [`/docs`](https://inboxlink-two.vercel.app/docs)
