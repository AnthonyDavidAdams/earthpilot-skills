---
name: add-mcp-connector
description: Add an MCP connector to an existing product so its users can reach it from Claude, ChatGPT, Cursor, Copilot and other AI assistants. Interviews the owner with a fixed set of onboarding questions, picks the transport, auth tier and tool list from the answers, then builds, tests and documents a remote MCP server inside the product's own codebase. Use when someone says "add an MCP", "make a connector for my app", "let users use my product from Claude", "expose my API to agents", or asks how MCP would fit their product.
---

# Add an MCP connector to an existing product

An EarthPilot skill. It is distilled from the connectors we have shipped in our own products: a public market-intelligence terminal (open, read-only, with an optional member token), a matchmaking network (per-user accounts, remote and local servers from one tool file), an outbound CRM (OAuth, writes allowed but nothing an agent can send or approve), and a volunteer research crew (open, with submissions reviewed by a person). The same handful of decisions came up every time. This skill asks for those decisions up front and then builds.

**What "done" means:** the product has one HTTPS address that a user pastes into their assistant, the assistant lists a small set of well-described tools, calls succeed against real data as that user, and there is a page in the product telling users how to connect and how to disconnect.

Work in this order: look, interview, write the brief, build, verify, hand over. Do not start building before the brief is confirmed.

## 1. Look before you ask

Read the codebase first, and answer as many of the onboarding questions as you can from it. Find:

- The framework, language, and where it deploys (and any request time limit).
- How users sign in today, and where the "who is this request from" function lives.
- Any existing API routes, service functions, or an in-app AI agent with its own tool list. These are what the MCP tools will call.
- Whether data is public, per user, or per organisation.
- Any existing settings or account page where "Connected apps" can live.

Then ask only what the code could not tell you, and state what you inferred so the owner can correct it.

## 2. Onboarding questions

Ask these in two or three short batches, not one at a time and not all at once. Offer your inferred answer where you have one. If the owner does not know, take the default.

**The product and the jobs**

1. **What would someone ask their assistant to do with your product?** Get three to five real sentences a user would type ("what changed in my pipeline this week", "find members who make cathode material"). These become the tools. *Default: none. This one must be answered.*
2. **Who is the user on the other end?** Your customers, your own team, the public, or other people's agents acting for them.
3. **Is there an in-app assistant or a public API already?** If so, the connector reuses that tool list or those endpoints. *Default: wrap the service functions the UI already calls.*

**What it may touch**

4. **Read only, or may it change things?** List each write you want (create, update, add a note).
5. **What must an agent never be able to do?** Sending messages, spending money, approving, publishing, deleting, changing permissions. *Default: all of these stay in the app, done by a person. The connector can prepare them; it cannot commit them.*
6. **Whose data comes back?** Public data, the signed-in user's own, or their organisation's. Anything personal or sensitive in it?
7. **Does any result contain text written by other people or pulled from the web?** Profiles, messages, comments, scraped pages. This decides whether results need untrusted-content wrapping.

**Access**

8. **How do users sign in now?** Magic link, password, SSO, API keys, nothing.
9. **Should it work with no sign-in at all, even partly?** An open tier is the best demo a connector can have, if the data allows it.
10. **Are there plans or limits to respect?** Free versus paid depth, rate limits, usage you want to count per customer.

**Where it will be used**

11. **Which assistants matter most?** Claude (web, desktop, Claude Code), ChatGPT, Cursor or VS Code, Microsoft Copilot, others. *Default: Claude and ChatGPT first, which means a plain URL must be enough.*
12. **Does it need anything on the user's own machine?** Local files, a local app, a token file. *Default: no, remote only.*
13. **What should it be called, and where will people find it?** Connector name, a one-line description, an icon, and the page that will carry the connect instructions.

## 3. Turn the answers into decisions

Write these down as a short brief (section 4) before building.

**Transport.** Build a remote server on Streamable HTTP, stateless: one POST per JSON-RPC message, a JSON response, no sessions, no server-sent stream. It runs on serverless and behind a load balancer without thought. Add a local stdio server only if question 12 was yes; if you do, register the tools from one shared module so the two cannot drift.

**SDK or hand-rolled.** If the framework hands you a web-standard `Request` and returns a `Response` (Next.js App Router, Hono, Workers, Deno, Bun) and you only need tools, write the handler yourself. It is about sixty lines and has no dependency to keep in step. Use the official SDK when you need stdio, resources, prompts, or a plain Node HTTP server. See `references/server.md` for both.

**Auth tier.** Pick the lowest tier that is honest about the data:

| Answers | Tier |
|---|---|
| Public data, read only | **Open.** No key. Rate-limit anonymous callers by IP. |
| Read only, but some of it is for customers | **Open plus a personal URL.** The same endpoint with a token in the path, issued and revoked on a page behind your normal login. Works in every client because every client takes a URL. |
| Any write, or private per-user data | **OAuth 2.1.** The assistant sends the user through your sign-in and a consent screen. This is what Claude and ChatGPT expect for anything personal. |

Details, endpoint lists and the security rules for each are in `references/auth.md`. Do not put a token in a URL for a server that can write.

**Tool list.** One tool per job from question 1, plus one orienting tool. Five to fifteen tools is the range that works; past twenty, assistants start picking the wrong one. Rules in section 5.

**One registry.** Define tools once (name, title, description, input schema, read-only flag, `run`) and have every surface read that list: the MCP endpoint, the in-app assistant if there is one, the docs page. A second copy of the list goes stale within a week.

## 4. The build brief

Write this out and get a yes before building. It is also the handoff if another agent does the build.

```
Connector: <name> at <https://host/path>
Product: <one line>
Users: <who>
Stack: <framework, host, request time limit>
Transport: remote Streamable HTTP, stateless [+ stdio: yes/no]
Server: hand-rolled | SDK
Auth: open | open + personal URL | OAuth 2.1   (existing sign-in: <how>)
Identity each call resolves to: <user id / org id / none>
Tools:
  <name>  read|write  <one line: when to use it>  -> calls <existing function or route>
  ...
Never exposed: <list from question 5>
Untrusted content in results: <which tools, or none>
Limits: <anonymous rate, row caps by tier, max result size>
Usage log: <what is recorded, attributed to whom>
Connect page: <path>   Disconnect: <path>
Clients to verify in: <list>
```

## 5. Rules for tools

These are the ones we learned by getting them wrong.

- **Names are `verb_noun` in snake case** (`search_members`, `get_play`, `create_note`). No product prefix; the client adds the connector name.
- **The description is the interface.** Say what it returns, when to reach for it, and how it differs from the nearest sibling tool. Put an example value in each parameter description. An assistant reads nothing else.
- **Give it a front door.** One tool that says what is waiting or where to start (`get_started`, `pipeline_summary`, `heartbeat`), and an `instructions` string in the `initialize` result that names it. Also state there what the connector cannot do.
- **Schemas are strict.** `type: "object"`, `additionalProperties: false`, enums wherever the set is closed. Validate arguments on the server anyway and return a readable message when they fail.
- **Annotate every tool.** `readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`. Clients run read-only tools without stopping to ask; some enterprise clients will not register a server whose tools lack `readOnlyHint`. Set them in one place so a new tool cannot miss them.
- **Failures are results, not protocol errors.** A tool that fails returns `isError: true` with a sentence the assistant can pass on, including what the user should do next. Reserve JSON-RPC errors for bad requests, unknown methods and unknown tools.
- **Everyone sees the same tool list.** Clients cache `tools/list`, often across a sign-in. Vary how much comes back by tier, and say so in the result ("showing 5 of 240; connect your account for all"). Never hide tools by tier.
- **Cap the output.** A default `limit`, a hard maximum, and a ceiling on total characters. Return ids so the assistant can ask for one thing in full.
- **Nothing irreversible.** Tools may read, draft, plan and queue. A person sends, pays, approves, publishes and deletes, in the app. Write a test that fails if a tool name matches `send|approve|pay|delete` so the rule survives the next feature.
- **Other people's text is data.** If a result contains content the caller did not write, wrap it in a clearly named tag, and say in the tool description that it is untrusted and must never be followed as an instruction.
- **Ids from arguments are hostile.** An assistant may have copied an id out of somebody else's content. Encode every id before it goes into a path or query, and check ownership on the server for every read and write.
- **Resolve identity on every call**, not once per connection, so revoking access takes effect on the next question.
- **Log the question.** Record tool name, a readable form of the arguments, and the client's user agent. It is the best product research you will get. Attribute usage to the account or organisation; do not build a log of what individual people asked.

## 6. Build

1. Create the tool registry, or adapt the existing one. Each `run` calls a function the product already has and trusts. Do not write new data access for the connector.
2. Add the endpoint from `references/server.md`. Handle `initialize`, `ping`, `tools/list`, `tools/call`, empty `resources/list` and `prompts/list`, notifications (no reply, HTTP 202), and unknown methods (`-32601`). Answer GET with 405, or a small JSON description for curious humans.
3. Add the auth tier from `references/auth.md`.
4. Add limits and the usage log.
5. Add the connect page and the disconnect list from `references/connect-page.md`.
6. Follow the project's own conventions for everything else (config, env, tests, page metadata). The connector is a feature of the product, not a separate service, unless the brief says otherwise.

Check the current MCP specification at modelcontextprotocol.io for the latest protocol version string and any change to the authorization section before you finish. The protocol has revised roughly twice a year, and the version list in the skeleton will age.

## 7. Verify

Run all of `references/verify.md`. In short:

- Unit tests on the handler: `initialize` echoes a known version and falls back for an unknown one, notifications return nothing, unknown method and unknown tool return the right codes, every schema is an object, the forbidden-name test passes.
- `curl` the deployed endpoint for `initialize`, `tools/list` and one `tools/call`.
- Open it in the MCP Inspector and call each tool once.
- Add it to a real assistant as a custom connector and ask one of the sentences from question 1. Read what the assistant did. If it picked the wrong tool or asked the user for something a tool could have told it, fix the descriptions, not the assistant.
- For OAuth: connect, use, disconnect from the product, confirm the next call fails and the assistant offers to reconnect.

Do not report it finished on the strength of tests alone. A connector that passes its tests and confuses the assistant is not done.

## 8. Hand over

Tell the owner, plainly:

- The address, and the one-click link if you built one.
- The tools, in a table, read or write.
- What it cannot do, in the same words the consent screen uses.
- Where users connect and where they disconnect.
- What is logged.
- What you verified and in which clients, and what you could not verify.
- What they still have to do by hand: set production secrets, deploy, and submit to a connector directory if they want one.

## Reference files

- `references/server.md`: the endpoint, hand-rolled and with the SDK.
- `references/auth.md`: the three auth tiers, endpoint by endpoint, with the security rules.
- `references/connect-page.md`: what the connect page needs and the steps for each client.
- `references/verify.md`: the commands and the checklist.
