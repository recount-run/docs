# Recount reference

- [How a recount works](#how-a-recount-works)
- [recount.json](#recountjson)
- [Rules and estimates](#rules-and-estimates)
- [The handler](#the-handler)
- [The three rules of a recount](#the-three-rules-of-a-recount)
- [The command line](#the-command-line)
- [Connecting the buyer's data](#connecting-the-buyers-data)
- [The match](#the-match)
- [The report](#the-report)
- [Live days and making it real](#live-days-and-making-it-real)
- [Privacy](#privacy)
- [Security and the protocol](#security-and-the-protocol)

## How a recount works

You invite a prospect. They connect their data read-only from the tool they use today. Recount matches it to your
data model, turns it into events in time order, and replays them through your product's real logic in a sandbox
account your app makes. Your product reports what it would have done. Code compares that with what really happened
and builds a report where every number opens the records behind it. Then it keeps running on new data for the live
days, and the buyer can make it real with one click.

## recount.json

Describes your data and what your product does. Your app serves it at `GET /api/recount/manifest` (the SDK does
this for you), and it's checked before anything runs.

```json
{
  "version": 1,
  "product": "Ledgerly",
  "pitch": "Chases late invoices for you",
  "entities": {
    "invoice": { "label": "Invoices", "fields": {
      "customer_id": { "type": "string" },
      "amount":      { "type": "money" },
      "due_at":      { "type": "date", "planned": true },
      "paid_at":     { "type": "date", "optional": true }
    } },
    "customer": { "label": "Customers", "fields": {
      "name":  { "type": "string", "personal": true },
      "email": { "type": "email",  "personal": true }
    } }
  },
  "events":  [ { "type": "invoice.created", "entity": "invoice", "description": "An invoice was sent" },
               { "type": "invoice.paid",    "entity": "invoice", "description": "The customer paid" } ],
  "outputs": [ { "type": "reminder.sent", "entity": "invoice", "description": "A reminder went out" } ],
  "tick": "1d",
  "rules": [],
  "estimates": []
}
```

| key | what it is |
|---|---|
| `version` | always `1` |
| `product`, `pitch` | your product's name and one line on what it does |
| `entities` | the kinds of records your logic needs, each with a `label` and only the `fields` it uses |
| `events` | things that happen to a record, written `entity.happened` (like `invoice.paid`), with a `description` |
| `outputs` | things your product does, written `thing.done` (like `reminder.sent`), with a `description` |
| `tick` | `"1d"` or `"1h"` sends clock ticks so time-based logic runs on quiet days; `"none"` sends none |
| `rules` | how a win is counted (at least one) |
| `estimates` | optional guesses built on a rule's number |

Names of entities, fields, rules and estimates use lowercase letters, digits and `_`.

Field options:

| option | meaning |
|---|---|
| `type` | `string`, `number`, `money`, `date`, `datetime`, `email` or `boolean` |
| `optional` | the field can be empty |
| `label` | a friendlier name to show |
| `personal` | names, emails, phones, addresses. Masked by default for the buyer (email fields are too) |
| `planned` | a date set in advance on purpose (a due date). Only for dates. Any other date later than its event is treated as a leak of the future and stops the match |

## Rules and estimates

How a win is counted. Computed by code from what really happened (events) and what your product said it would
have done (outputs).

| kind | counts |
|---|---|
| `lead_time` | your product acted on a record (first `output`) before the real world did (first `actual` event). Counts, average days earlier, total money |
| `missed` | your product acted on a record that, in reality, nobody handled (no `actual` event on it) |
| `automated` | how many times your product did something a person would otherwise do |

```json
{ "id": "never_chased", "kind": "missed", "label": "Overdue invoices nobody chased",
  "entity": "invoice", "output": "reminder.sent", "actual": "reminder.logged", "money": "amount" }
```

`lead_time` and `missed` need `entity`, `output` and `actual`; `money` is optional and must be a money or number
field of that entity. `automated` needs only `id`, `label` and `output`.

Estimates are a fact times an assumption you state. They're always labeled as estimates, show their formula, and
the buyer can change the assumption on their report.

```json
{ "id": "hours_saved", "label": "Time saved writing reminders", "from": "reminders_written",
  "metric": "count", "op": "times", "result": "hours",
  "assumption": { "name": "Minutes per reminder", "unit": "min", "default": 6, "min": 1, "max": 30 } }
```

| key | values |
|---|---|
| `from` | the id of the rule it starts from |
| `metric` | `count`, `money` (rule needs a money field) or `avgLeadDays` (only on a `lead_time` rule) |
| `op` | `percent` (metric × value / 100) or `times` (metric × value) |
| `result` | `money`, `days`, `hours` (a value in minutes is turned into hours) or `count` |
| `assumption` | `name`, `unit`, and `min <= default <= max` |

## The handler

```ts
import { recountHandler } from "@recount/sdk/server";
import manifest from "../recount.json";

export const recount = recountHandler({
  manifest,
  start: async ({ runId, buyer }) => ({ sandboxId: await createSandbox(runId, buyer.company) }),
  handleBatch: async (ctx, events) => {
    const state = await loadSandbox(ctx.sandboxId);
    for (const e of ctx.walk(events)) applyEvent(state, e, ctx.now, {
      remind: (inv) => ctx.output("reminder.sent", { entity: "invoice", id: inv.id }),
    });
    pending.set(ctx.sandboxId, state);
  },
  lastBatch: (sandboxId) => db.lastBatch(sandboxId),
  saveBatch: (sandboxId, batch) => db.saveStateAndBatch(sandboxId, pending.get(sandboxId), batch),
  destroy: ({ sandboxId }) => deleteSandbox(sandboxId),
  promote: async ({ sandboxId, buyer, fetchExport }) => ({ accountUrl: await makeReal(sandboxId, buyer, await fetchExport()) }),
  onWebhook: (e) => console.log(e.event),
});
```

```ts
// app/api/recount/[...path]/route.ts
export const { GET, POST } = recount.handler;
```

Options:

| option | required | what it does |
|---|---|---|
| `manifest` | yes | your `recount.json` |
| `start({ runId, test, buyer })` | yes | make a sandbox account and return `{ sandboxId }` |
| `handle(ctx, event)` | one of these two | called once per event, with `ctx.now` already set |
| `handleBatch(ctx, events)` | one of these two | called once per batch, so you can load your state once; walk the events with `ctx.walk(events)`, which moves `ctx.now` as you go |
| `destroy({ runId, sandboxId })` | yes | delete the sandbox and everything in it |
| `finish({ runId, sandboxId })` | no | called after the replay of history, and again when the live days end |
| `lastBatch(sandboxId)`, `saveBatch(sandboxId, batch)` | no | store the last batch with the sandbox (ideally in the same transaction as the batch's changes) so a retried batch is answered without running twice. Without them an in-memory store is used, which only works while your server runs as one process |
| `promote({ runId, sandboxId, buyer, exportUrl, fetchExport })` | no | "make it real": turn the sandbox into a real account and return `{ accountUrl }` |
| `onWebhook(event)` | no | things Recount tells your app about, like `{ event: "run.converted", runId, company, email, accountUrl }` |
| `secret` | no | your project secret; defaults to `RECOUNT_SECRET` |

`ctx` (what your handler gets):

| field | what it is |
|---|---|
| `ctx.recount` | always `true` during a recount |
| `ctx.phase` | `"replay"` while history is replayed, `"live"` during the live days |
| `ctx.seq` | this batch's number (1, 2, 3...) |
| `ctx.now` | the replay time. Use this, never `Date.now()` |
| `ctx.output(type, record?, data?)` | report something your product would have done, at `ctx.now` |
| `ctx.walk(events)` | for `handleBatch`: walks the events in order and moves `ctx.now` to each one |
| `ctx.runId`, `ctx.sandboxId` | which run and sandbox this is |

An event is `{ type, at, entity?, id?, data? }`. `data` holds only the fields that were known at `at`; masked
fields arrive as stable tokens like `"tok_3f9a…"`. Clock ticks come as `{ type: "clock.tick", at }` with no record.

`fetchExport()` returns `{ entities: { [entity]: [{ id, fields }] } }`: each record with its latest known fields.

Types are exported from `@recount/sdk/types` (and `@recount/sdk/server`). `checkManifest(manifest)` from `@recount/sdk/server` returns problems in plain words (empty
when it's fine).

## The three rules of a recount

1. **Use `ctx.now`, never the real clock.** Your product may only know what was known at that moment.
2. **Never act for real.** No emails, payments or calls to other systems: call `ctx.output(type, record, data)`.
   Outputs not listed in `recount.json` are refused, and outputs timed outside their batch are refused.
3. **Stay in the sandbox** made by `start`, and delete it in `destroy`.

## The command line

```
npx @recount/sdk init     sign in, save the keys, install, add recount.json, the route and the AI agent skill
npx @recount/sdk check    check the keys, the running app's manifest, and run a tiny test replay
```

`check --app <url>` says where your app runs (default `http://localhost:3000`). Both take `--url <url>` for a
different Recount address.

## Connecting the buyer's data

Buyers can upload CSV, Excel or JSON exports, or connect Google Sheets (a view-only link), Stripe (a restricted
read key), HubSpot (a private app token with read scopes) or any REST API (address, one key header, and the paths
to read).

Every connector goes through one fetch function that only makes GET requests, only to that connector's hosts,
never to private or local addresses, with timeouts, size caps and row caps per plan. Paging (page numbers, cursors,
next links) is followed.

## The match

Code profiles the buyer's tables (types, date formats, decimal marks, keys, links between tables). The AI sees that
profile and a few sample rows with personal data swapped for made-up values, and writes a mapping spec from a small
set of steps. Code runs the spec on every row, checks it (columns exist, dates state their format, no date from the
future rides along early), and sends problems back to the AI for up to two fixes. The buyer reviews real rows next
to the events they became, and picks per field: send, mask or keep back.

## The report

Facts come from your rules and open their records. Estimates show their formula. Patterns are suggested by the AI
and kept only if code finds them true. The summary is written by the AI from the computed findings; any sentence
with a number code didn't compute is removed. The method section says what was replayed, what was hidden and why,
and what wasn't counted.

## Live days and making it real

After the replay, the run keeps going for your live days (Settings → Runs): connected sources are pulled every
hour, new events and the daily ticks go to your sandbox, and the report updates. Uploaded files can be replaced with
a newer export.

"Make it real" calls your `promote` hook with a signed export link (10 minutes, this run only) holding the buyer's
current records, unmasked, because they asked for it. Return the address of their new account. Recount also posts a
signed `run.converted` webhook to `/api/recount/webhook`.

## Privacy

- The buyer agrees to a plain consent text before anything is connected; the exact text is kept with a hash.
- Raw rows, events, outputs and source keys are stored encrypted (AES-256-GCM).
- The AI never sees real names, emails, phones or addresses, and never sees all rows.
- Masked fields reach your product as stable tokens; kept-back fields never leave Recount.
- Data is deleted your retention days after a run ends (max 30), or right away when the buyer presses Delete
  everything.
- You see counts and the report, never the buyer's raw rows.

## Security and the protocol

Every call between Recount and your app is signed both ways with your project secret (HMAC-SHA256 over timestamp
and body, 5-minute window).

```
GET  /api/recount/manifest
POST /api/recount/start    { runId, test, buyer: { company } }              → { sandboxId }
POST /api/recount/events   { runId, sandboxId, seq, phase, events[] }        → { seq, outputs[] }
POST /api/recount/finish   { runId, sandboxId }                              → { ok }
POST /api/recount/promote  { runId, sandboxId, buyer, exportUrl }           → { accountUrl }
POST /api/recount/destroy  { runId, sandboxId }                              → { ok }
POST /api/recount/webhook  { event, ... }                                    → { ok }
Headers: X-Recount-Timestamp, X-Recount-Signature = hex HMAC-SHA256("<timestamp>.<body>", secret)
```

A repeated batch (same `seq`) gets the same answer without running twice; a batch out of order is refused.
