# The feature, bug and insight log

Every conversation is a user telling you what they wanted. The log makes sure you hear it.

## The table

```sql
create table assistant_reports (
  id           bigint generated always as identity primary key,
  created_at   timestamptz not null default now(),
  kind         text not null check (kind in ('feature','bug','insight')),
  title        text not null,
  body         text not null,
  verbatim     text,                 -- the user's own words, if any
  on_behalf_of text not null default 'user' check (on_behalf_of in ('user','agent')),
  user_id      bigint,               -- filled by the server
  page         text,                 -- filled by the server
  record_ref   text,                 -- filled by the server
  chat_id      bigint,               -- filled by the server
  priority     text,
  status       text not null default 'new' check (status in ('new','planned','done','dismissed')),
  admin_notes  text
);
```

The model supplies kind, title, body and the quote. The server supplies who, where and which conversation. Never trust the model for those.

## The tool

```ts
{ name: "log_report",
  description:
    "File a report for the team who build this product. Use it when the user asks for something you cannot do, " +
    "reports something broken or confusing, or when you notice something worth knowing about how the product is used. " +
    "kind: feature (a missing ability), bug (something wrong), insight (an observation). " +
    "Write a title and one paragraph with enough detail to act on. Put the user's own words in verbatim. " +
    "Set on_behalf_of to agent for your own observations. Never invent a report.",
  schema: z.object({
    kind: z.enum(["feature", "bug", "insight"]),
    title: z.string().max(120),
    body: z.string().max(2000),
    verbatim: z.string().max(1000).optional(),
    on_behalf_of: z.enum(["user", "agent"]).default("user"),
  }),
  label: "Passing that to the team",
  run: async (input, ctx) => {
    const dupe = await findSimilarOpenReport(input.title, input.kind);
    if (dupe) { await addVote(dupe.id, ctx.user.id); return { logged: true, merged_with: dupe.id }; }
    const id = await db.reports.insert({ ...input, userId: ctx.user.id, page: ctx.page?.path, recordRef: ctx.page?.ref, chatId: ctx.chatId });
    return { logged: true, id };
  } }
```

- **Duplicates.** Compare the title with open reports of the same kind (word overlap above about 0.6 is enough). Add a vote instead of a new row. Repetition is the signal you want.
- **Three kinds are enough.** More categories mean the model guesses and you re-sort.

## Slash commands

The panel treats a message that starts with `/bug`, `/feature` or `/insight` as a direct report: it files the row itself, attaches the page, and replies "Logged. Thank you." No model call is needed, and it works when the model is down.

Show the three commands in the panel's hint text. Most users will never type them, and the ones who do are your best testers.

## Telling the user

- The user's own request or complaint: say so in one line. "I can't export to CSV yet. I have passed that to the team."
- The assistant's own observation: log it quietly.

Do not promise a date or that it will be built.

## A passive net

Some needs are never stated as requests. After each turn, optionally run a cheap check: a keyword gate first ("can't", "wish", "why doesn't", "broken", "confusing"), then a small model that classifies the exchange and writes a row with `on_behalf_of: agent`. It must never delay or block the reply.

## Reading it

A simple admin page:

- Filter by kind and status; sort by votes, then date.
- Each row: title, body, the quote, the page, a link to the conversation, a status control and a notes box.
- Only admins. An agent token must not be able to read everyone's reports.

Then make it a habit:

- **Daily or weekly digest** to the builder: new items, grouped, with counts.
- **A weekly review** that marks each item planned, done or dismissed.
- **Give your coding agent access.** Expose the open reports through your MCP connector or a small endpoint, so "build the top three requests" is a sentence you can say.

## Privacy

- Reports can contain what a user typed. Keep them as carefully as support tickets.
- If the product has anonymous visitors, store no identity and keep quotes short.
- Say in your privacy notes that the assistant can pass feedback to the team.
