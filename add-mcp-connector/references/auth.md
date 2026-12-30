# Auth: three tiers

Pick the lowest tier that is honest about the data. Moving up later is straightforward; the endpoint and the tools do not change.

## Tier 1: open

For public, read-only data. No key, no sign-in: paste the URL and go. This is the best demo a connector can have, so keep it if the data allows.

- Every tool is read-only and annotated so.
- Rate-limit anonymous callers per address per hour. Be generous; the aim is to make scraping not worth the time, not to ration real users. An in-memory map is enough.
- Take the address from the header your proxy sets (`x-real-ip` or the platform's equivalent), never from the left end of `x-forwarded-for`, which the caller controls.
- When the limit trips, return a tool result with `isError: true` that says what happened and what to do. A protocol error makes the assistant report a broken connector.
- If the server ever gains a write tool, it needs tier 3 first.

## Tier 2: open plus a personal URL

For read-only servers where signed-in customers should get more (full depth, no rate limit, usage attributed to their account). The token rides in the URL path, because a URL is the one thing every assistant's "add connector" box accepts. Several of the most used clients take no custom header.

```
https://yourproduct.com/api/mcp               open
https://yourproduct.com/api/mcp/t/<token>     the same server, identified
```

Both routes call the same handler. Accept `Authorization: Bearer <token>` too, for clients that can send it.

Rules:

- **Token shape:** a short product prefix and at least 32 random bytes, base64url (`abc_…`). The prefix lets you and secret scanners recognise it.
- **Store only the SHA-256.** Show the token once at issue and say so on the page. No recovery; lose it, revoke it, issue another.
- **Issue and revoke on a page behind the product's normal sign-in.** A connector token must never be able to mint or list tokens, or one leaked URL becomes permanent.
- **Cap tokens per user** (eight is plenty) so a loop cannot grow the table.
- **List them** with a label, created date, last used and call count, each with a Revoke button. Match revocation to the signed-in user.
- **Look the token up on every call.** Revocation then works on the next question.
- **A bad or revoked token falls back to the open tier,** not to an error. A connector that quietly does less is better than one that stops.
- **Same tool list for both tiers.** Cap rows for anonymous callers and say so in the result text.
- **Give tokens an expiry or a last-used cut-off** unless there is a reason not to.

This is a bearer credential in a URL. It can be seen over a shoulder and it sits in the client's config. That is acceptable only because the server is read-only, the data is something the customer can already see, and revocation is one click. Do not use this tier for writes or for private personal data.

## Tier 3: OAuth 2.1

For any write and for private per-user data. The assistant discovers your authorization server, registers itself, sends the user to your sign-in and consent page, and comes back with a token. Claude and ChatGPT both do this without the user ever seeing a key.

If the product already uses an identity provider that supports dynamic client registration and PKCE, point the metadata at it and skip to "The resource server". Otherwise build this small one. It is five routes and three tables.

### Routes

| Route | Purpose |
|---|---|
| `GET /.well-known/oauth-protected-resource` | Says which authorization server protects the MCP endpoint. Also answer the same path with the MCP path appended (`…/oauth-protected-resource/api/mcp`); clients ask for either. |
| `GET /.well-known/oauth-authorization-server` | Authorization server metadata. |
| `POST /api/oauth/register` | Dynamic client registration (RFC 7591), public clients. |
| `GET /oauth/authorize` | A page: sign in if needed, then Allow or Cancel. |
| `POST /api/oauth/token` | Authorization code and refresh token grants. Accept form-encoded and JSON bodies. |

Protected resource metadata:

```json
{ "resource": "https://yourproduct.com/api/mcp",
  "authorization_servers": ["https://yourproduct.com"],
  "bearer_methods_supported": ["header"],
  "scopes_supported": ["yourproduct"],
  "resource_name": "Your Product" }
```

Authorization server metadata:

```json
{ "issuer": "https://yourproduct.com",
  "authorization_endpoint": "https://yourproduct.com/oauth/authorize",
  "token_endpoint": "https://yourproduct.com/api/oauth/token",
  "registration_endpoint": "https://yourproduct.com/api/oauth/register",
  "response_types_supported": ["code"],
  "grant_types_supported": ["authorization_code", "refresh_token"],
  "code_challenge_methods_supported": ["S256"],
  "token_endpoint_auth_methods_supported": ["none"],
  "scopes_supported": ["yourproduct"] }
```

All of these, and the MCP endpoint, need permissive CORS headers and an OPTIONS handler. Token and registration responses carry `Cache-Control: no-store`.

### Tables

- `oauth_client`: id, name, redirect_uris, created_at
- `oauth_code`: code_hash, client_id, user_id, redirect_uri, code_challenge, expires_at, used
- `mcp_token`: id, client_id, client_name, user_id, access_hash, refresh_hash, access_expires_at, refresh_expires_at, last_used, created_at

### The resource server

When a request has no valid bearer, answer:

```
HTTP/1.1 401
WWW-Authenticate: Bearer resource_metadata="https://yourproduct.com/.well-known/oauth-protected-resource"
```

That header is what starts the whole flow in the client. Without it the assistant just reports a failed connector.

On each request: hash the presented token, find a row that has not expired, confirm the user still has access to the product, and return the user. Update `last_used` at most every few minutes.

### Rules

- **PKCE with S256 only.** Reject requests without a challenge. Compare in constant time.
- **Redirect URIs:** https, or plain http on `localhost`, `127.0.0.1` and `[::1]` for desktop apps and CLIs. No fragments, no embedded credentials, no other schemes. One to ten per client. At authorize time the URI must exactly match one that was registered.
- **Until the client and redirect URI are validated, show errors on your own page.** Never redirect an error to an address you have not checked.
- **Codes:** single use, ten minutes. Mark a code used in the same statement that finds it, so it cannot be redeemed twice.
- **Access tokens** about eight hours. **Refresh tokens** about sixty days, rotated on every use in one statement, so the old one dies as the new pair is created.
- **Store only hashes** of codes, access tokens and refresh tokens.
- **Re-check the user's standing on every exchange and every call.** Removing someone from the product cuts their connector off at once.
- **Re-validate everything in the Allow handler.** The hidden form fields on the consent page are not trusted.
- **Scope the token to the connector.** It must work on the MCP endpoint and nothing else: not the admin API, not account settings. If the product's own API accepts the same token format, check the scope there.
- **Tokens always expire and can always be revoked.**

### The consent page

Registration is open, so the client's name is whatever the client says it is. Someone can register "Claude (Official)". The page therefore has to carry signals the client cannot fake:

- Show the host of the redirect address prominently beside the name.
- Say who it will act as ("It will act as you@company.com").
- Three short lists: what it can read, what it can change, what it cannot do. Use the same words in the connector's `instructions`.
- Allow and Cancel. Cancel returns `error=access_denied` to the redirect address with the `state`.
- If the user is not signed in, send them through the product's normal sign-in and bring them back to the same authorize URL with its query intact.
- A line saying where to disconnect.

### Connected apps

On the account or settings page, list each connected app: client name, connected date, last used, and a Disconnect button that deletes the token row. Show the MCP address on the same page with a copy button, so the page is both where you connect and where you disconnect.

## What each tier should log

Tool name, a readable form of the arguments, the client's user agent, and the account or organisation when known. Not the bearer token, and not a per-person record of questions unless the product's privacy terms cover it.
