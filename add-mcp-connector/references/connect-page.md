# The connect page

A connector nobody can find or set up does not exist. Give it a page in the product (`/mcp`, `/connect`, or a section of account settings).

## What the page carries

1. **One sentence on what it is for**, in the user's terms: "Ask your assistant about <thing> without opening the app."
2. **The address**, in a box that selects on click, with a Copy button.
3. **A one-click button for Claude** (below).
4. **Steps for each assistant** from the list the owner gave in the interview.
5. **Three to five things worth asking.** Use the sentences from onboarding question 1. People copy these.
6. **The tools**, rendered from the registry so the page cannot go stale.
7. **What it will and will not do.** Same words as the consent screen.
8. **Sign-in or token controls** for tier 2 and tier 3, and the list of connected apps with Disconnect.

There is one server and one address. Say so. Nothing on the page should suggest a separate build for each vendor.

## The Claude button

Claude accepts a link that opens its "Add custom connector" box with the name and address filled in. The user still reviews and confirms.

```
https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=<url-encoded name>&connectorUrl=<url-encoded address>
```

For a workspace owner adding it for a whole organisation, the same query on `https://claude.ai/admin-settings/connectors`.

Confirm the link format against Anthropic's connector documentation before shipping; it is theirs to change. For a personal tokened URL (tier 2), open the link from a click handler and do not render it as an `href`, so the token does not sit in the page for anything that reads links.

## Steps for each client

Client menus move. Check each one against the vendor's current documentation when you write the page, and put the date you checked on the page.

**Claude (web and desktop).** Customize, then Connectors, then Add custom connector. Paste the address and confirm. If the server uses OAuth, Claude opens the sign-in. In a chat, switch the connector on from the + menu.

**Claude Code.**

```bash
claude mcp add --transport http yourproduct https://yourproduct.com/api/mcp
```

**ChatGPT.** Custom MCP servers are added in developer mode: turn it on in settings, then add a connector with the server address. The location of that switch has changed more than once.

**Cursor.** Add to `mcp.json`:

```json
{ "mcpServers": { "yourproduct": { "url": "https://yourproduct.com/api/mcp" } } }
```

**VS Code with GitHub Copilot.** Run "MCP: Add Server" from the command palette, choose HTTP, paste the address.

**Microsoft 365 Copilot and Copilot Studio.** The exception. An individual usually cannot add a server; an admin attaches it to an agent in Copilot Studio (Tools, add a tool, Model Context Protocol) and publishes that agent to the tenant. If the product has enterprise customers on Microsoft, give this its own section with a short request the user can forward to their IT team. Copilot Studio requires Streamable HTTP and `readOnlyHint` on read-only tools. Some tenants will only accept a custom connector definition file their admin can review; that is a Swagger 2.0 file with `x-ms-agentic-protocol: mcp-streamable-1.0` on the POST operation.

**Anything else.** "Any client that takes an MCP server URL will work."

## Naming and appearance

- `serverInfo.name` is a stable slug; `serverInfo.title` is what people see.
- Add `websiteUrl` pointing at the connect page and an `icons` entry if you have a square PNG. Clients that do not understand the fields ignore them.
- The connector name in the Claude link, the `title`, and the page heading should match.

## Getting listed

A custom connector works the moment the address is live. Directory listings (Anthropic's connector directory, OpenAI's, the community MCP registry) are a separate submission with their own review, and they generally expect OAuth for anything personal, complete tool annotations, and a privacy policy. Treat it as a follow-up once real users are on the custom connector.
