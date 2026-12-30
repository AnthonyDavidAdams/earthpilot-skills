# Verify

Run every part that applies. Report what passed, what failed, and what you could not run.

## 1. Unit tests on the handler

Call `handleRpc` directly; no server needed.

- `initialize` with a known `protocolVersion` echoes it; with an unknown one, returns your newest.
- `initialize` result has `capabilities.tools`, `serverInfo`, and `instructions`.
- A message with no `id` (`notifications/initialized`) returns nothing.
- A message without `jsonrpc: "2.0"` returns `-32600`.
- An unknown method returns `-32601`.
- `tools/call` with an unknown tool returns `-32602`.
- Every tool's `inputSchema.type` is `"object"`.
- Every tool has annotations, and the read-only flags are what you intend.
- No tool name matches the forbidden pattern from the brief (`send|approve|pay|delete|…`).
- A tool whose `run` throws returns a result with `isError: true`, not a protocol error.

For OAuth, also test the pure checks: redirect URI validation (https yes; http only on localhost; fragments, credentials and odd schemes no), PKCE (right verifier yes; wrong, short, or mismatched no), and that the two metadata documents point at each other.

## 2. Against the running server

Set `URL` to the endpoint, local first and then deployed.

```bash
curl -s "$URL" -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"0"}}}'
```

```bash
curl -s "$URL" -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

```bash
curl -s "$URL" -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"get_started","arguments":{}}}'
```

```bash
curl -s -o /dev/null -w '%{http_code}\n' "$URL" -H 'content-type: application/json' -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

The last one prints `202`. A GET prints `405` (or your JSON description, if you chose that).

For the OAuth tier, with no token:

```bash
curl -si "$URL" -H 'content-type: application/json' -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Expect `401` and a `WWW-Authenticate` header naming the protected-resource metadata. Then fetch that metadata and the authorization-server metadata and check every URL in them resolves.

## 3. MCP Inspector

```bash
npx @modelcontextprotocol/inspector
```

Choose Streamable HTTP, enter the address, connect. For OAuth it walks the whole flow and shows where it breaks. Call each tool once with realistic arguments and once with bad ones.

## 4. In a real assistant

Add the address as a custom connector in the first client on the owner's list. Then:

- Ask each of the sentences from onboarding question 1. Watch which tools it calls.
- Ask something the connector cannot do. It should say so plainly, without trying a tool that almost fits.
- Ask something that needs two tools in a row.

When the assistant picks the wrong tool, asks the user for something a tool returns, or misreads a result, change the tool descriptions, parameter descriptions, or result text. That is where connector quality lives.

## 5. Access checks

- Signed in as user A, try to read user B's record by id through a tool. It must fail.
- Pass an id containing `../` or a query string. It must be treated as an id.
- Tier 1: exceed the anonymous rate limit and read the message the assistant receives.
- Tier 2: issue a token, use it, revoke it, use it again. The second use gets the open tier.
- Tier 3: connect, call a tool, disconnect in the product, call again. Expect 401 and an offer to reconnect. Redeem an authorization code twice; the second fails. Use a refresh token twice; the second fails.
- Remove the test user's access to the product. Their connector stops on the next call.

## 6. Docs match the server

Every tool named in the README, the connect page and any skill file must exist on the server. An assistant that reads about a tool that is not there will call it and fail. For a project with much prose, script it: fetch `tools/list`, scan the docs for backticked `verb_noun` names, fail on any that are not live.

## 7. Before calling it done

- [ ] Production secrets and the public site URL are set where the server reads them.
- [ ] The address is https and reachable from outside the network.
- [ ] The platform's request time limit is above your slowest tool.
- [ ] The connect page is live, and its steps were checked against each client today.
- [ ] Disconnect works and is findable.
- [ ] The usage log is recording calls.
- [ ] The newest protocol version in your list is the current one at modelcontextprotocol.io.
