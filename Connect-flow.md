# Connect flow

End-to-end path: **Host → Connect → Grant → Messages**.

```text
Host backend                    InboxLink                         User browser
     |                               |                                  |
     |-- POST /v1/link/sessions ---->|  (Bearer required on Production)|
     |<-- { connectUrl, ... } -------|                                  |
     |-- redirect user to connectUrl ---------------------------------->|
     |                               |<-- Connect + Gmail OAuth --------|
     |                               |-- 302 to host redirectUri ------>|
     |<-- GET ?public_token=… ------------------------------------------|
     |-- POST /v1/grants/exchange -->|  (Bearer required on Production)|
     |<-- { grantId } ---------------|                                  |
```

## Who configures what

| Concern | Who |
|---------|-----|
| Google OAuth (`GOOGLE_CLIENT_*`) | **InboxLink server only** |
| Postgres / vault / master key | **InboxLink server only** |
| Host redirect URI | Host |
| API Bearer secret | Host — **required** on Production (`multi`); optional only for `single` self-hosts |

## Session create

`POST /v1/link/sessions` with `externalUserId`, `redirectUri`, optional `products` (default `["messages"]`), plus `Authorization: Bearer <INBOXLINK_API_SECRET>` against Production.

Optional `replacesGrantId`: the same user's grant this Connect replaces, when your app asked the person whether to add the new mailbox next to the existing one or replace it and they chose replace. If they connect a different address, that grant is retired. A grant that is not this user's in your tenant is refused (400 `invalid_replaces_grant`).

Response includes `connectUrl` — send the browser there.

## Same mailbox connected again

Per tenant (`INBOXLINK_CONNECT_POLICY` on the server):

| Setting | Same address as a live grant | Different address |
|---------|------------------------------|-------------------|
| `replace` (default) | New grant; the old one retired (`revoked`, 409 `grant_replaced`, token and cache deleted) | Added, or replaces the grant named by `replacesGrantId` |
| `reuse` | Same `grantId`: fresh token, cache kept, `active`, owned by the user who connected | Added, or replaces the grant named by `replacesGrantId` |

A user who loses a mailbox this way gets a `grant.revoked` webhook.

`redirectUri` is **your** callback (receives `public_token`), not Google’s OAuth redirect.

## After Connect

Success redirect query params:

| Param | Meaning |
|-------|---------|
| `public_token` | One-time exchange token (required) |
| `link_token` | Optional correlation |

Exchange once via `POST /v1/grants/exchange` → durable `grantId`. Persist `grantId` only. Exchange from a **server** route that already has the API secret — never from a browser that would need the secret.

On OAuth error, InboxLink shows an HTML error page instead of redirecting — treat a missing `public_token` as incomplete connect.

## Auth modes

| Mode | Host Bearer |
|------|-------------|
| `single` (local demo default) | Omit |
| `multi` (**Production today**) | Required on host API routes |

Connect (`/v1/connect/…`) and OAuth callback stay public (session-bound). `/health` stays public.

Connect issues **S256 PKCE** and binds Google’s `state` to the link session. The callback **consumes `oauth_state` atomically** on first use — replaying the same callback URL yields the unknown-state error page. If Google omits a refresh token, InboxLink **fails closed** (no grant).

## Details

[docs/host-integration.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/docs/host-integration.md) · Product landing: [`/home`](https://inboxlink-two.vercel.app/home) · [Quick start](Quick-start) · [Security](Security)
