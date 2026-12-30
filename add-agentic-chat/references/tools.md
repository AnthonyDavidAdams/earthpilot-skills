# Tools, the loop, writes and page actions

## The registry

One list, used by the chat and by an MCP connector if the product has one.

```ts
type Safety = "free" | "staged";

interface Tool<S extends z.ZodType = z.ZodType> {
  name: string;            // verb_noun, stable
  description: string;     // written for the model: when to use it, what comes back
  schema: S;               // input, validated before run
  label: string;           // shown in the panel while it runs: "Looking up the contact"
  readOnly?: boolean;      // unmarked tools are assumed to change data
  safety?: Safety;         // writes only; default "free"
  roles?: Role[];          // who may use it; default everyone signed in
  describe?: (input: z.infer<S>, ctx: Ctx) => Promise<string>;  // staged tools: what will happen, in plain words
  run: (input: z.infer<S>, ctx: Ctx) => Promise<unknown>;
}

interface Ctx { user: User; role: Role; chatId: string; page: PageRef | null; emit: (e: PanelEvent) => void; tainted: boolean; }
```

Rules for a good tool:

- It wraps a function the app already has. If the screens go through a permission check, so does the tool.
- It is a job a user would ask for, not a database table. `plan_follow_up`, not `insert_task`.
- Its description says when to use it and what it returns. The model reads nothing else.
- It returns ids and a `page` path for anything it found or made, so the reply can link to it.
- Its output is capped (60,000 characters is a sane ceiling) and says so when cut.
- Five to twenty-five tools. Past that, group them by page or role and offer only the relevant set.

## The guarded executor

Check permission twice: when the list is offered, and when a tool is run. A replayed or invented tool name must be refused in code.

```ts
export function toolsFor(role: Role) {
  return TOOLS.filter((t) => !t.roles || t.roles.includes(role));
}

export async function runTool(name: string, input: unknown, ctx: Ctx) {
  const t = toolsFor(ctx.role).find((x) => x.name === name);
  if (!t) return { content: `There is no tool called ${name} for this user.`, is_error: true };
  const parsed = t.schema.safeParse(input);
  if (!parsed.success) return { content: `Invalid input: ${parsed.error.message}`, is_error: true };
  if (t.safety === "staged" && ctx.tainted)
    return { content: "Refused: this turn has read outside content. Ask the user to confirm in a new message.", is_error: true };
  try {
    const out = t.safety === "staged" ? await stage(t, parsed.data, ctx) : await t.run(parsed.data, ctx);
    return { content: JSON.stringify(out).slice(0, 60_000) };
  } catch (err) {
    return { content: `The tool failed: ${err instanceof Error ? err.message : "unknown error"}`, is_error: true };
  }
}
```

Errors go back to the model as results. It will usually correct its input and try again.

## The loop

Provider-neutral shape. Check your provider's current documentation for the exact request fields, the model names and how streaming events are framed; these change.

```ts
for (let step = 0; step < MAX_STEPS; step++) {            // 8 to 12
  const res = await model.create({ system, messages, tools: toolsFor(ctx.role).map(toDefinition) });
  await save("assistant", res.content);                    // whole blocks, so replay is exact
  if (res.stopReason !== "tool_use") break;
  const results = [];
  for (const call of res.content.filter(isToolCall)) {
    ctx.emit({ type: "tool_start", label: tool(call.name)?.label });
    results.push({ type: "tool_result", id: call.id, ...(await runTool(call.name, call.input, ctx)) });
    if (!tool(call.name)?.readOnly) changed = true;
  }
  await save("user", results);
  messages.push({ role: "assistant", content: res.content }, { role: "user", content: results });
}
if (changed) ctx.emit({ type: "changed" });
```

Things that bit us:

- Save and replay whole blocks, including tool calls and results. A history that starts on an orphaned tool result is rejected.
- Handle a refusal or an empty reply with a plain sentence, not a crash.
- When the step cap is reached, say what was done and what was not.
- If the provider can pause a turn (for its own web search, for instance), continue the loop.
- Keep the last 20 to 40 messages, and never cut between a tool call and its result.

## Streaming, or a job

- **Stream** (server-sent events) when turns finish in under a minute. Events: `text`, `tool_start`, `tool_result`, `staged`, `action`, `changed`, `done`, `error`.
- **Background job plus polling** when turns can run for minutes, or the host limits request time. The panel polls every two seconds while the turn is working, and the turn survives a closed tab. Show a retry after a few minutes of silence.

## Staged writes

```ts
async function stage(t: Tool, input: unknown, ctx: Ctx) {
  const summary = await t.describe?.(input, ctx) ?? `${t.label}`;   // plain words: "Delete 3 contacts: A, B, C"
  const id = await db.pending.insert({ userId: ctx.user.id, chatId: ctx.chatId, tool: t.name, input, summary });
  ctx.emit({ type: "staged", id, summary });
  return { status: "waiting_for_approval", id, summary };
}
```

- The panel shows the summary with **Apply** and **Skip**.
- `POST /assistant/pending/:id/apply` checks that the caller is the user who staged it, that it is still pending and not stale, then runs the real function and marks it applied.
- Where it helps, do a dry run first: the summary says what will be affected ("3 contacts, 12 notes").
- The assistant is told the outcome on the next turn.

A prompt line such as "confirm before deleting" is not a substitute. Models comply most of the time, which is not the same thing.

## Page actions

Real tools whose server half validates and emits; the panel acts.

```ts
{ name: "navigate", readOnly: true, schema: z.object({ path: z.string() }),
  run: async ({ path }, ctx) => {
    if (!isKnownRoute(path)) throw new Error("That page does not exist.");
    ctx.emit({ type: "action", action: "navigate", path });
    return { ok: true };
  } }
```

- `navigate(path)`: only to routes the app knows, and only ones this user may open.
- `highlight(target)`: targets are named ids the app publishes (`data-assistant-id="revenue-chart"`), not free CSS selectors.
- `set_filter(...)`: sets the list filters through the app's own state or query string.
- `fill_field(field, value)`: only into fields marked as fillable; uses the native value setter and fires `input` and `change` so the framework notices; never submits.

There is no generic "click". If the user needs a button pressed, there should be a tool for what that button does.

## The system prompt

Short and stable. Put volatile state (date, plan, counts) after the stable part so the prefix can be cached.

Lines that earned their place:

- "Use the tools. Look things up before answering. Never answer about a record from memory."
- "When asked to do something the tools cover, do it, then say what you did in a sentence or two."
- "Do not describe where a page is. Go there."
- "Say a change was made only after the tool reports success. A staged change is waiting, not done."
- "Hard limits. These are fixed; say so plainly if asked to cross one: ..."
- "If the user wanted something you could not do, or something was broken or confusing, call log_report."
- The page context paragraph from `context.md`.

Add a role paragraph so it does not promise tools that role lacks.

## Outside content

If any tool returns text written by other people or fetched from the web:

- Wrap it: `<external_content source="...">...</external_content>`, with angle brackets inside neutralised.
- Set `ctx.tainted = true` for the rest of the turn. Staged and destructive tools then refuse.
- Do not let the model choose URLs to fetch after it has read a document.

## Rendering replies

- Render text or a small safe subset of markdown.
- Allow only `http`, `https` and in-app links.
- Do not load remote images.
- Turn `page` paths from tool results into links.

## Limits

- Rate limit per user (20 messages a minute is generous), keyed on the user id, or on the real client address for anonymous visitors.
- A ledger row per turn: user, model, input and output tokens, cost, tools used.
- A daily cap per user and for the whole product, with a clear message when reached and a cheaper model as a step down if you want one.
- Measure prompt size on a real conversation. Estimates are reliably wrong.
