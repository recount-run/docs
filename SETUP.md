# Setting up Recount

About 20 minutes with an AI coding agent. Your product keeps running exactly as it does; Recount only calls one
new route, and every call is signed.

## 1. Make a project

Sign up, then **Projects → New project**, with your app's address. That's where Recount will call your recount
handler (`<your address>/api/recount/*`).

## 2. Run the setup command in your app's folder

```bash
npx @recount/sdk init
```

It signs you in through the browser, saves your keys in `.env.local`, installs `@recount/sdk`, and adds:

- `recount.json`: describes your data and what your product does
- `lib/recount.ts` (or `src/lib/recount.ts`): the recount handler
- `app/api/recount/[...path]/route.ts`: the route Recount calls (Next.js app router)
- a skill for your AI coding agent (Claude Code, Codex, Cursor)

Options:

| flag | what it does |
|---|---|
| `--relogin` | pick a project again even if keys are saved |
| `--no-open` | don't open the browser, just print the link |
| `--no-install` | don't install the package |
| `--no-skill` | don't add the agent skill files |

Not using the Next.js app router? Serve `recount.handler` at `/api/recount/*` with your framework.

## 3. Ask your AI coding agent to finish it

Paste this into Claude Code, Codex or Cursor:

```
Set up Recount in this app. Follow the recount skill. Read the code that watches data and acts on it first, then fill in recount.json and lib/recount.ts. Never call the real clock or send anything real inside a recount.
```

The skill tells it exactly what to do: describe your data in `recount.json`, make sandbox accounts, run your real
logic on each replayed event at `ctx.now`, and report side effects with `ctx.output` instead of doing them.

## 4. Check it

With your app running:

```bash
npx @recount/sdk check --app http://localhost:3000
```

This checks your keys and `recount.json`, then makes a throwaway sandbox, sends it one clock tick and deletes it.
The dashboard's Setup tab has the same check.

## 5. Try it on yourself

**Prospects → Start a test run.** Upload your own sample export and go through exactly what a buyer sees: the
match, the replay and the report. Test runs are free.

## 6. Invite a prospect

**Prospects → Invite**, with their company and work email. They open the link, confirm a code, agree to how
their data is used, connect it read-only, and get their report minutes later.

## More things to ask your agent

```
Add a rule to recount.json that counts the records our product would have caught that nobody handled in reality. Use kind "missed".
```

```
Make the recount handler use handleBatch, loading the sandbox state once per batch and saving it together with lastBatch/saveBatch in one transaction.
```

```
Add the promote hook to lib/recount.ts: turn the sandbox into a real workspace for the buyer, update names and emails from fetchExport(), and return the sign-up link.
```

```
Find every place our logic reads the clock or sends something (email, Slack, webhooks, payments) and make each one use ctx.now and ctx.output during a recount.
```

## Setting it up by hand

```bash
npm install @recount/sdk
```

Put `RECOUNT_PROJECT` and `RECOUNT_SECRET` from your project's Setup tab in `.env.local` (keep it out of git).
Then write `recount.json`, the handler and the route as shown in [REFERENCE.md](REFERENCE.md).

A complete working app is in [recount-run/example-app](https://github.com/recount-run/example-app).
