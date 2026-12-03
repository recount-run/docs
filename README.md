<img src="https://raw.githubusercontent.com/recount-run/brand/main/cover.png" alt="Recount: Proof on your own data, before you buy.">

# Recount docs

[Website](https://recount.run) · [SDK](https://github.com/recount-run/sdk) · [Engine](https://github.com/recount-run/engine) · [Example app](https://github.com/recount-run/example-app) · [X](https://x.com/recountdotrun)

With [Recount](https://recount.run), a prospect connects their real data (read-only) from the tool they use today.
Their history is replayed, in time order, through your product's real logic in a sandbox account. What your
product would have done becomes a report where every number is backed by their own records. Then it keeps running
on their new data for the live days, and one click turns it into a real account.

These are the docs as plain files. The same pages, with copy buttons, are in the Recount dashboard under
Setup and Docs.

| page | for |
|---|---|
| [SETUP.md](SETUP.md) | Adding Recount to your app step by step, with the exact prompts to give your AI coding agent. |
| [REFERENCE.md](REFERENCE.md) | `recount.json`, rules and estimates, the handler, the three rules, connectors, the match, the report, live days, privacy and the protocol. |

## Quick start

In your app's folder:

```bash
npx @recount/sdk init
```

Then ask your AI coding agent:

> Set up Recount in this app. Follow the recount skill.

And check it with your app running:

```bash
npx @recount/sdk check --app http://localhost:3000
```

## Who it fits

Products that act on a stream of business data: invoice chasing, sales follow-up, support routing and SLAs,
inventory and reorders, scheduling, fraud and risk flags, churn alerts, recruiting pipelines. If your product
watches data and does something about it, its value can be replayed. Design tools, chat apps and pure editors
aren't a fit.

## License

MIT, © 2026 Recount LLC. See [LICENSE.md](LICENSE.md).
