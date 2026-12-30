# Page context

The assistant should know what the user is looking at without being told. Send a little from the browser, and resolve the rest on the server.

## What the client collects

Collected at send time, with every message, so the history records where the user was at each turn.

```ts
function readPage() {
  const main = document.querySelector("main");
  const inView = (el: Element) => {
    const r = el.getBoundingClientRect();
    return r.bottom > 0 && r.top < window.innerHeight && r.width > 0;
  };
  const sections = [...(main?.querySelectorAll("h2, details[open] > summary") ?? [])]
    .filter(inView)
    .map((el) => el.textContent ?? "");
  return {
    path: window.location.pathname + window.location.search,
    title: main?.querySelector("h1")?.textContent ?? "",
    sections: sections.slice(0, 8).map((s) => s.slice(0, 200)),
    selection: (window.getSelection()?.toString() ?? "").slice(0, 2000),
  };
}
```

Validate the shape on the server and cap every string.

## What the server does with it

1. Parse `path` into a typed reference: which kind of page, which id, which filters.
2. Look the record up in the database **with the user's permissions**. If they cannot see it, the context says only which kind of page it is.
3. Write a short block and put it in front of that user message, not in the system prompt.

```ts
export const clean = (s: string, max: number) =>
  s.replace(/[<>]/g, " ").replace(/\s+/g, " ").trim().slice(0, max);

// after the lookup
lines.push(
  `The user has a contact's page open: ${name} at ${company} (contact id ${id}).` +
  ` "This person", "them" or "here" means this contact.`
);
if (page.sections.length) lines.push(`Sections in view, as the browser reports them: ${page.sections.map((s) => clean(s, 200)).join("; ")}`);
if (page.selection) lines.push(`Selected text, as the browser reports it: ${clean(page.selection, 2000)}`);
return `<page_context>\n${lines.join("\n")}\n</page_context>`;
```

Why the user message and not the system prompt: the system prompt stays identical across turns and pages, so it can be cached, and the history shows the right page for each earlier turn.

Hide the block when showing the user their own message.

## Tell the model how to use it

One paragraph in the system prompt is enough:

> Each message may start with a page_context block describing the page the user has open. Use it to resolve "this", "here", "these" and "them". Use the ids in it directly instead of searching. Do not mention the block. If a request is clearly about the whole account, the page does not narrow it.

## Show the user what it sees

Put one line in the panel: "On: Acme Corp". It removes the doubt about whether "this" will work, and it shows at once when the context is wrong.

## List pages

For a list with filters, pass the filters and the count, not the rows. Give the assistant a tool that runs the same query, so "these" means the filtered set.

## The richer option: a page snapshot

Some products need the assistant to see the form the user is filling in. Then add a snapshot:

- Clone `main`, drop scripts, styles and anything marked `data-ai-ignore`.
- Write live field values inline as `[field "name" = value]`.
- **Never include** password fields, payment fields or anything with `autocomplete` set to a credential or card value.
- Cap it (8,000 characters is plenty) and label it as reported by the browser.

Put visible ids on cards and rows when the assistant will need to act on them, or include them as data attributes that the snapshot keeps.

## Let a page speak for itself

Give pages a way to override the default:

```ts
window.assistantContext = () => "Comparing plan A and plan B for the March launch";
```

The panel calls it if present. It is the cheapest way to make a complex screen legible.
