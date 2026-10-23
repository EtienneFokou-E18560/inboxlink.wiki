# Messages API + filters

After you hold a `grantId`, read mail through InboxLink (not Gmail APIs directly).

**Default list is the synced store cache.** Pass `?source=live` for live Gmail list + filters. Production is `multi` — send `Authorization: Bearer <INBOXLINK_API_SECRET>` (or SDK `apiSecret`) on these host routes. Never put the secret in a browser.

## List (synced store — default)

```http
GET /v1/grants/:grantId/messages?limit=20
Authorization: Bearer <INBOXLINK_API_SECRET>
```

Response includes `source: "store"` plus freshness when a sync cursor exists:

| Field | Meaning |
|-------|---------|
| `syncedAt` | Last `sync_cursors.updated_at` |
| `historyId` | Gmail history watermark from last successful sync |
| `nextCursor` | Decimal offset into the newest-first cache |

SDK:

```ts
await il.grants.sync(grantId); // enqueue job (202); poll getSyncJob or webhook
const page = await il.messages.list(grantId, { limit: 25 });
// page.syncedAt, page.historyId
```

Run `POST …/sync` after Connect (then wait for job completion) before expecting non-empty store lists.

## List (live Gmail escape hatch)

```http
GET /v1/grants/:grantId/messages?source=live&limit=20&label=INBOX
Authorization: Bearer <INBOXLINK_API_SECRET>
```

```ts
const live = await il.messages.list(grantId, {
  source: "live",
  limit: 25,
  label: ["INBOX"],
  from: "ada@example.com",
});
```

### Filters (optional — **live only**)

| Param | Behavior |
|-------|----------|
| `source` | Omit / `store` (default) or `live` |
| `q` | Full Gmail search string |
| `from` / `to` / `subject` | Composed into `q` (AND-merged with raw `q`) |
| `label` | Repeatable → Gmail `labelIds` (e.g. `INBOX`, `UNREAD`) |
| `includeSpamTrash` | `true` / `false` |
| `limit` | 1–25 (default 20) |
| `cursor` | Store: offset; live: Gmail `nextPageToken` → `nextCursor` |

Invalid live filters → `400` without calling Gmail.

## Get one message

```http
GET /v1/grants/:grantId/messages/:messageId
Authorization: Bearer <INBOXLINK_API_SECRET>
```

Returns normalized fields plus attachment **metadata** (id, filename, mimeType, size) — not attachment bytes. Id may be InboxLink `msg_…` or Gmail id. Still hits live Gmail (`format=full`).

## Sync

```http
POST /v1/grants/:grantId/sync
Authorization: Bearer <INBOXLINK_API_SECRET>
```

Inline Gmail history sync (`bootstrap` / `incremental` / `full`). Bootstrap **upserts without wiping** prior cache; incremental `getMessage` is concurrency-bounded. Redis not required. Vercel `maxDuration` is 60s while sync stays inline. SDK: `il.grants.sync(grantId)`.

## Reauth

Responses return **409 `needs_reauth`** only when Google requires the person to connect again: the refresh token is refused (`invalid_grant`: revoked, expired, consent withdrawn), Gmail answers 401, or Gmail answers 403 for a reason other than a rate limit. Start a new Connect for the same `externalUserId`; do not reuse an old `public_token`. Temporary failures (Google 5xx, network, rate limits) answer **502 `gmail_unavailable`** and the grant stays `active`. Store list does not require a refresh token.

## Owner check and replaced grants

Every grant route accepts an optional `?externalUserId=`. When the grant now belongs to another of your users (the same mailbox was connected again under a tenant set to `reuse`), the call answers **409 `grant_replaced`** and does nothing. A grant retired by a later Connect answers `grant_replaced` too.

`GET /v1/grants?all=true&limit=&cursor=` lists every grant of the calling tenant, oldest first (ids, `externalUserId`, status, dates, `lastSyncAt`; no address).

## Details

[docs/host-integration.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/docs/host-integration.md) · [SDK README](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/packages/sdk/README.md) · Ops: [`/status`](https://inboxlink-two.vercel.app/status) · [Quick start](Quick-start)
