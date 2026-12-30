---
name: add-agentic-chat
description: Add an agentic chat to an existing product, an in-app assistant that knows which page the user is on, can do anything that user can do through real tools, and logs features, bugs and insights for the builder. Interviews the owner with a fixed set of onboarding questions, writes a one-page brief, then builds the panel, the page context, the tool registry, the agent loop, write safety and the log inside the product's own codebase. Use when someone says "add an AI chat", "add a copilot", "give my app an assistant", "let users talk to my product", "add a chatbot that can actually do things", or asks how an agent would fit their product.
---

# Add an agentic chat to an existing product

An EarthPilot skill. It is distilled from the in-app assistants we have shipped in our own products: an outbound CRM (floats over every page, knows the record on screen, two dozen tools), a newsletter editor (reads the page, proposes edits on Apply and Skip cards), an author platform (changes any setting, then takes you to the page), a vehicle and a household manager (tools filtered by role and channel), a tournament console, a WordPress admin chat (stages every write for approval) and several small site guides whose only tool files a report. No single one had every part. This skill is the combination we would build today.

**The pattern in one line:** give everything an AI chat that can see what the user sees, do what the user can do, and tell you what the user wished it could do.

**What "done" means:**

1. One chat panel is available on every signed-in page, and it shows which page it can see.
2. "This", "here" and "these" resolve to the record on screen without the user naming it.
3. Asking it to do something does it, through tools that call the app's own functions as that user, and the page updates.
4. It cannot do anything the user could not, and the few actions that are destructive, outbound or paid wait for a click.
5. Features, bugs and insights from conversations land in one log the builder reads.

Work in this order: look, interview, write the brief, build, verify, hand over. Do not start building before the brief is confirmed.

## 1. Look before you ask

Read the codebase first and answer as many onboarding questions as you can from it. Find:

- The framework, where it deploys, and any request time limit (this decides streaming versus a background job).
- How users sign in, and where the "who is this request from, and what role" function lives.
- The signed-in layout, where one panel can be mounted once for every page.
- The routes, and which ones show a single record (`/contacts/[id]`). These are the page context.
- The service functions, server actions or API routes the UI already calls. These become the tools.
- Any existing MCP server, AI feature or tool list. Reuse it. One registry should serve the chat and the connector.
- Whether an LLM provider key and SDK are already in the project.
- Any admin area where the log can be read.

Then ask only what the code could not tell you, and state what you inferred so the owner can correct it.

## 2. Onboarding questions

Ask these in two or three short batches. Offer your inferred answer where you have one. If the owner does not know, take the default.

**The jobs**

1. **What would a user ask it to do?** Get five real sentences, some on a specific page ("tidy up this description", "who here have I not contacted?") and some from anywhere ("what needs my attention today?"). These become the tools and the starter prompts. *Default: none. This one must be answered.*
2. **Who talks to it?** Signed-in customers, your own team, anonymous visitors, or a mix. List the roles if there are several.
3. **What should it be called, and how should it sound?** A name, one line on tone, and whether replies are plain text or markdown. *Default: "Assistant", brief and plain.*

**What it sees**

4. **Which pages matter most, and what is "this" on each?** For each main page: the record it shows, and what a user would point at. *Default: every route with an id in it.*
5. **Is there anything on screen it must not read?** Passwords, payment details, other people's private notes. *Default: password and payment fields are never read; anything marked `data-ai-ignore` is skipped.*

**What it may do**

6. **May it change things, and which things?** *Default: it can do everything the signed-in user can do in the app, except question 7.*
7. **What must wait for a click, and what must it never do?** Deleting, sending to other people, spending money, publishing, changing permissions. *Default: these are staged and applied only when the user presses Apply. Anything you would not want one click from is left out entirely.*
8. **Should it be able to move the page?** Navigate, open a record, apply a filter, fill a form, point at something. *Default: navigate and highlight yes; fill forms only where question 1 calls for it.*
9. **May it search the web or read outside content?** *Default: no. If yes, see the injection rules in section 6.*

**The log**

10. **What do you want to hear about, and where will you read it?** Feature requests, bugs, insights about how people use the product. An admin page, a daily digest, an issue tracker. *Default: all three kinds, one table, a simple admin page.*
11. **Should the user be told when something is logged?** *Default: say so in one line when it is the user's own report; log the assistant's own observations quietly.*

**Running it**

12. **Which model and what budget?** Provider, a ceiling per user per day, and what happens at the ceiling. *Default: the provider already in the project, its current mid-tier model, a per-user rate limit and a daily dollar cap with a clear message when reached.*
13. **Should conversations be kept?** Per user, per record, or not at all, and for how long. *Default: kept per user, resumable, deletable by the user.*

## 3. Turn the answers into decisions

**Context.** The client sends the path, the page title, the headings in view and any selected text with every message. The server parses the path, looks the record up in the database with the user's permissions, and writes a short `<page_context>` block in front of that user message. Ids and names come from the database, never from the browser. See `references/context.md`.

**Tools.** One registry. Each entry has a name, a description written for the model, an input schema, a `readOnly` flag, a safety class (`free`, `staged` or absent from the registry) and a `run(input, ctx)` that calls an existing app function as `ctx.user`. Filter the list by role when it is offered and check it again when a tool is run. See `references/tools.md`.

**Writes.** Three classes, enforced in code and not in the prompt:

- *Free*: create, edit, reorder, tag. Runs at once, is reported in one sentence, and is easy to undo.
- *Staged*: delete, send, publish, pay, change access. The tool saves a pending change with a plain summary and returns "waiting for approval". The panel shows Apply and Skip. A separate endpoint applies it, only for the user who staged it.
- *Never*: not in the registry. The assistant says so plainly when asked.

**Page actions.** `navigate`, `highlight`, and where asked for `set_filter` and `fill_field`. These are real tools whose server half validates the target against an allowlist and emits an event; the panel carries it out. Never let the model click arbitrary buttons.

**The loop.** Call the model with the system prompt, the history and the tools. Run every tool call, feed the results back, repeat until it stops calling tools, with a cap of 8 to 12 steps. Stream text and tool progress to the panel. If turns can run for minutes or the host cuts requests short, run it as a background job and let the panel poll. Save whole message blocks so a conversation replays exactly. See `references/tools.md`.

**Refresh.** Treat every tool as changing data unless it is marked read only. When a turn ends with any such call, tell the panel, and the panel refreshes the page data.

**The log.** One table and one tool, `log_report(kind, title, body, verbatim)`, with kind one of `feature`, `bug`, `insight`. The server fills in the user, the page, the record and the conversation. The panel also accepts `/bug`, `/feature` and `/insight` typed by the user. An admin page lists and triages. See `references/log.md`.

**Limits.** A per-user rate limit, a usage ledger with token counts and cost per turn, a daily cap, and a capped tool output size. Outside content is wrapped and marked untrusted, and after any is read in a turn the staged and destructive tools refuse for the rest of that turn.

## 4. The brief

Write one page and get a yes before building:

```
Agentic chat for <product>
Name and tone:        <name>, <one line>
Who uses it:          <roles>
Where it lives:       <layout file>, shortcut <key>
Page context:         <route -> record> for each main page
Never read:           <fields>
Tools (read):         <name: what it answers>
Tools (free writes):  <name: what it changes>
Tools (staged):       <name: what waits for Apply>
Never:                <actions left out>
Page actions:         <navigate / highlight / filter / fill>
Log:                  kinds <...>, read at <admin path>, told to user: <yes/no>
Model and limits:     <model>, <n> steps, <rate limit>, <daily cap>
History:              <kept how, for how long>
Starter prompts:      <four, from question 1>
Not in this version:  <what was asked for and deferred>
```

## 5. Build

Build in this order, and run the product after each step.

1. **The registry**, with three or four read tools wrapping existing functions. Test each directly as a signed-in user.
2. **The loop and the route.** Authenticate with the app's own session. Pass `{ user, role }` to every tool. Return errors to the model as tool results, not exceptions.
3. **The panel**, mounted once in the signed-in layout. Shortcut to open, Esc to close, starter prompts, a line showing what page it sees, tool progress in plain words ("Looking up the contact"), and a retry for a failed turn.
4. **Page context**, client and server. Confirm "this" works on each main page.
5. **Free writes**, then the refresh signal.
6. **Staged writes**: the pending table, the Apply and Skip card, the apply endpoint.
7. **Page actions.**
8. **The log**: table, tool, slash commands, admin page.
9. **Limits**: rate limit, ledger, cap, output caps.
10. **The system prompt.** Keep it short and stable. See `references/tools.md` for the lines that earned their place.

If the product already has an MCP connector, or should have one, serve the same registry from both. The companion skill is `add-mcp-connector`.

## 6. Rules that do not bend

- **It acts as the user.** Every tool runs with the signed-in user's identity and role, through the same permission checks as the screens. Never a service account that can see more.
- **Limits live in code.** A sentence in the prompt asking the model to confirm first is not a safeguard. Leave the tool out, or stage it.
- **The browser is not trusted.** Ids, names and permissions come from the server. Screen text is labelled as reported by the browser, stripped of angle brackets and capped.
- **What it reads cannot authorise what it does.** Text from a page, a document, a message from another user or the web is data. After reading any in a turn, staged and destructive tools refuse until the user's next message.
- **Do not render remote images or unknown link schemes** from model output. An image URL is a way to leak data.
- **It tells the truth about what it did.** It says a change was made only after the tool returned success, and shows staged changes as waiting.
- **Password and payment fields are never read or filled.**

## 7. Verify

Follow `references/verify.md`. The short version: on each main page ask about "this" and check it found the right record; ask for a free write and watch the page update; ask for a staged action and check nothing happens until Apply; sign in as a lower role and confirm the tools it lacks are refused in code; paste text that tells it to delete something and confirm it does not; type `/bug` and find the row in the admin log; hit the rate limit and read the message.

## 8. Hand over

Tell the owner, in plain words:

- Where the panel lives and how to open it.
- The tool list, by class, and how to add a tool (one registry entry).
- Where the log is read and how to triage it.
- The limits in force and where to change them.
- What it costs per turn, measured on the test conversations, not estimated.
- What was deferred.

Then suggest the review habit that makes the log worth having: read it weekly, mark each item planned, done or dismissed, and let the three most repeated requests set the next piece of work.
