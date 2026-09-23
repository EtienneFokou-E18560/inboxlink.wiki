# Connect flow

End-to-end path: **Host → Connect → Grant → Messages**.

```text
Host backend                    InboxLink                         User browser
     |                               |                                  |
     |-- POST /v1/link/sessions ---->|                                  |
     |<-- { connectUrl, ... } -------|                                  |
     |-- redirect user to connectUrl ---------------------------------->|
     |                               |<-- Connect + Gmail OAuth --------|
     |                               |-- 302 to host redirectUri ------>|
     |<-- GET ?public_token=… ------------------------------------------|
     |-- POST /v1/grants/exchange -->|                                  |
     |<-- { grantId } ---------------|                                  |
```

## Who configures what

| Concern | Who |
|---------|-----|
| Google OAuth (`GOOGLE_CLIENT_*`) | **InboxLink server only** |
| Postgres / vault / master key | **InboxLink server only** |
| Host redirect URI | Host |
| API Bearer secret | Host **only if** server is `multi` (Production is `single`) |

## Session create

`POST /v1/link/sessions` with `externalUserId`, `redirectUri`, optional `products` (default `["messages"]`).

Response includes `connectUrl` — send the browser there.

`redirectUri` is **your** callback (receives `public_token`), not Google’s OAuth redirect.

## After Connect

Success redirect query params:

| Param | Meaning |
|-------|---------|
| `public_token` | One-time exchange token (required) |
| `link_token` | Optional correlation |

Exchange once via `POST /v1/grants/exchange` → durable `grantId`. Persist `grantId` only.

On OAuth error, InboxLink shows an HTML error page instead of redirecting — treat a missing `public_token` as incomplete connect.

## Auth modes

| Mode | Host Bearer |
|------|-------------|
| `single` (Production today) | Omit |
| `multi` | Required on host API routes |

Connect (`/v1/connect/…`) and OAuth callback stay public (session-bound).

## Details

[docs/host-integration.md](https://github.com/EtienneFokou-E18560/inboxlink/blob/main/docs/host-integration.md) · Product landing: [`/home`](https://inboxlink-two.vercel.app/home)
