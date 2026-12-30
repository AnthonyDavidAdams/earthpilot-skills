# The endpoint

Two ways to build the same thing. Both are stateless Streamable HTTP: one POST carries one JSON-RPC message (or a batch), the reply is JSON, there are no sessions.

## The tool registry (both ways use it)

```ts
// lib/mcp/tools.ts
export interface Ctx { userId: string | null; orgId: string | null; maxRows?: number }

export interface Tool {
  name: string;            // verb_noun
  title: string;           // shown to people
  description: string;     // shown to the assistant: what, when, how it differs from siblings
  inputSchema: {           // JSON Schema; or keep a zod schema and convert in tools/list
    type: "object";
    properties: Record<string, unknown>;
    required?: string[];
    additionalProperties: false;
  };
  readOnly: boolean;
  run: (args: Record<string, unknown>, ctx: Ctx) => Promise<string>; // text the assistant reads
}

export const TOOLS: Tool[] = [
  {
    name: "get_started",
    title: "Where to start",
    description: "What this connector can do and what is waiting for this user. Call this first in any session.",
    inputSchema: { type: "object", properties: {}, additionalProperties: false },
    readOnly: true,
    run: async (_args, ctx) => JSON.stringify(await summaryFor(ctx)),
  },
  // one tool per job from the onboarding interview
];

const MAX_CHARS = 60_000;

export async function runTool(name: string, args: unknown, ctx: Ctx) {
  const tool = TOOLS.find((t) => t.name === name);
  if (!tool) return null; // caller turns this into a -32602 protocol error
  try {
    const text = await tool.run(validate(tool, args), ctx); // validate throws a readable Error
    return { content: [{ type: "text", text: text.slice(0, MAX_CHARS) }], isError: false };
  } catch (e) {
    // A failed tool is a result the assistant can read, never a dead connection.
    return { content: [{ type: "text", text: `That did not work: ${e instanceof Error ? e.message : String(e)}` }], isError: true };
  }
}
```

If the product already has an in-app assistant with a tool list, that list is the registry. Add `title` and `readOnly` to it and import it here.

## Hand-rolled handler

Use this when the framework gives you `Request` and wants a `Response`, and the server only offers tools.

```ts
// lib/mcp/server.ts
import { TOOLS, runTool, type Ctx } from "./tools";

// Newest first. Check modelcontextprotocol.io for the current list before shipping.
export const PROTOCOL_VERSIONS = ["2025-11-25", "2025-06-18", "2025-03-26", "2024-11-05"];

const SERVER = { name: "your-product", title: "Your Product", version: "1.0.0" };

const INSTRUCTIONS =
  "Your Product does <one line>. Start with get_started. " +
  "<What the main tools are for.> " +
  "Nothing can be sent, approved or deleted through this connector; a person does that in the app.";

interface Rpc { jsonrpc?: string; id?: string | number | null; method?: string; params?: Record<string, unknown> }

const result = (id: Rpc["id"], r: unknown) => ({ jsonrpc: "2.0", id, result: r });
const error = (id: Rpc["id"], code: number, message: string) => ({ jsonrpc: "2.0", id: id ?? null, error: { code, message } });

export function listTools() {
  return TOOLS.map((t) => ({
    name: t.name,
    title: t.title,
    description: t.description,
    inputSchema: t.inputSchema,
    annotations: { readOnlyHint: t.readOnly, destructiveHint: false, idempotentHint: t.readOnly, openWorldHint: false },
  }));
}

/** Answer one message. Returns null for notifications, which get no reply. */
export async function handleRpc(msg: Rpc, ctx: Ctx): Promise<object | null> {
  if (msg?.jsonrpc !== "2.0" || typeof msg.method !== "string") return error(msg?.id, -32600, "Not a JSON-RPC 2.0 request.");
  if (msg.id === undefined) return null; // notifications/initialized, notifications/cancelled
  switch (msg.method) {
    case "initialize": {
      const asked = String(msg.params?.protocolVersion ?? "");
      return result(msg.id, {
        protocolVersion: PROTOCOL_VERSIONS.includes(asked) ? asked : PROTOCOL_VERSIONS[0],
        capabilities: { tools: { listChanged: false } },
        serverInfo: SERVER,
        instructions: INSTRUCTIONS,
      });
    }
    case "ping":
      return result(msg.id, {});
    case "tools/list":
      return result(msg.id, { tools: listTools() });
    case "tools/call": {
      const out = await runTool(String(msg.params?.name ?? ""), msg.params?.arguments ?? {}, ctx);
      return out ? result(msg.id, out) : error(msg.id, -32602, `Unknown tool: ${msg.params?.name}`);
    }
    case "resources/list":
      return result(msg.id, { resources: [] });
    case "prompts/list":
      return result(msg.id, { prompts: [] });
    default:
      return error(msg.id, -32601, `Method not found: ${msg.method}`);
  }
}
```

The route. This is Next.js App Router; any framework with web-standard handlers looks the same.

```ts
// app/api/mcp/route.ts
import { handleRpc } from "@/lib/mcp/server";
import { identify } from "@/lib/mcp/auth"; // returns a Ctx, or null when sign-in is required and missing

export const dynamic = "force-dynamic";
export const maxDuration = 120; // tools can be slow; raise the platform limit if it allows

const CORS = {
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Methods": "GET, POST, OPTIONS",
  "Access-Control-Allow-Headers": "Content-Type, Authorization, Mcp-Protocol-Version, Mcp-Session-Id",
  "Access-Control-Max-Age": "86400",
};

export async function POST(req: Request) {
  const ctx = await identify(req);
  if (!ctx) return unauthorized(); // OAuth tier only; see auth.md
  const body = await req.json().catch(() => null);
  if (body == null) return Response.json({ jsonrpc: "2.0", id: null, error: { code: -32700, message: "Parse error" } }, { status: 400, headers: CORS });
  const one = (m: unknown) => handleRpc(m as never, ctx);
  const out = Array.isArray(body) ? (await Promise.all(body.map(one))).filter(Boolean) : await one(body);
  const empty = out == null || (Array.isArray(out) && out.length === 0);
  return empty ? new Response(null, { status: 202, headers: CORS }) : Response.json(out, { headers: CORS });
}

// No server-to-client stream is offered.
export const GET = () => new Response(null, { status: 405, headers: { ...CORS, Allow: "POST" } });
export const DELETE = () => new Response(null, { status: 405, headers: { ...CORS, Allow: "POST" } });
export const OPTIONS = () => new Response(null, { status: 204, headers: CORS });
```

Notes:

- Keep `handleRpc` in a library file, not the route file, so it can be unit-tested and shared by a second route (for example the tokened path in `auth.md`).
- For an open server, a GET that returns a small JSON description (name, endpoint, tool names, "POST JSON-RPC here, or add this URL to your assistant") is friendlier than a bare 405 and harmless.
- Identify the caller inside the request, every request.

## With the official SDK

Use `@modelcontextprotocol/sdk` when you need stdio, resources or prompts, or you are running a plain Node HTTP server. Check the SDK's current README for exact import paths; they have moved between versions.

Stateless HTTP on a Node server, with stdio from the same file:

```js
import { createServer as createHttpServer } from "node:http";
import { z } from "zod";
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { StreamableHTTPServerTransport } from "@modelcontextprotocol/sdk/server/streamableHttp.js";

function createServer() {
  const server = new McpServer({ name: "your-product", version: "1.0.0" });
  server.registerTool(
    "search_things",
    { title: "Search things", description: "…", inputSchema: { query: z.string().describe("e.g. 'graphite'") }, annotations: { readOnlyHint: true } },
    async ({ query }) => ({ content: [{ type: "text", text: JSON.stringify(await search(query)) }] }),
  );
  return server;
}

if (process.argv.includes("--http")) {
  createHttpServer(async (req, res) => {
    const url = new URL(req.url, "http://x");
    if (url.pathname === "/healthz") return res.writeHead(200).end("ok");
    if (url.pathname !== "/mcp" || req.method !== "POST") return res.writeHead(405).end();
    const server = createServer();                                         // a fresh server per request
    const transport = new StreamableHTTPServerTransport({ sessionIdGenerator: undefined }); // stateless
    res.on("close", () => { transport.close(); server.close(); });
    await server.connect(transport);
    await transport.handleRequest(req, res);
  }).listen(process.env.PORT ?? 3000);
} else {
  await createServer().connect(new StdioServerTransport());                // what desktop clients spawn
}
```

Inside a web-standard route handler, the SDK also ships a web-standard transport (`WebStandardStreamableHTTPServerTransport`, with `sessionIdGenerator: undefined` and `enableJsonResponse: true`) whose `handleRequest(req)` returns a `Response`. Confirm it exists in the SDK version you install.

## Remote and local from one tool file

If the product needs a local stdio server as well (question 12), write one `registerHandlers(server, { apiBase, bearerToken })` function that both entry points call. The local server reads its token from an environment variable or a file in the user's home directory and calls the product's HTTP API; the remote route passes the caller's bearer straight through. Two hand-kept copies of the tool list will drift.

A local server on stdio must never write to stdout except protocol messages. Log to stderr.
