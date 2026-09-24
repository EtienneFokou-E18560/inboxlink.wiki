# Messages API + filters

After you hold a `grantId`, read mail through InboxLink (not Gmail APIs directly).

**Filters are live on Production HTTP and `main`.** Typed SDK filter options ship as **SDK 0.1.1 on main / after [#40](https://github.com/EtienneFokou-E18560/inboxlink/pull/40) publish**. npm `@inboxlink/sdk` latest remains **0.1.0** until that publish.

## List

```http
GET /v1/grants/:grantId/messages?limit=20
```

SDK:

```ts
const page = await il.messages.list(grantId, {
  limit: 25,
  label: ["INBOX"],
  from: "ada@example.com",
});
```

### Filters (optional)

| Param | Behavior |
|-------|----------|
| `q` | Full Gmail search string |
| `from` / `to` / `subject` | Composed into `q` (AND-merged with raw `q`) |
| `label` | Repeatable → Gmail `labelIds` (e.g. `INBOX`, `UNREAD`) |
| `includeSpamTrash` | `true` / `false` |
| `limit` | 1–25 (default 20) |
| `cursor` | Opaque page token from `nextCursor` |

Invalid filters → `400` without calling Gmail.

## Get one message

```http
GET /v1/grants/:grantId/messages/:messageId
```

Returns normalized fields plus attachment **metadata** (id, filename, mimeType, size) — not attachment bytes. Id may be InboxLink `msg_…` or Gmail id.

## Sync

```http
POST /v1/grants/:grantId/sync
```

Inline Gmail history sync (`bootstrap` / `incremental` / `full`). Redis not required. SDK: `il.grants.sync(grantId)`.

## Reauth

If Gmail refresh fails, messages may return `needs_reauth`. Start a new Connect for the same `externalUserId`; do not reuse an old `public_token`.

## Details

[docs/host-integration.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/docs/host-integration.md) · [SDK README](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/packages/sdk/README.md) · Ops: [`/status`](https://inboxlink-two.vercel.app/status)
