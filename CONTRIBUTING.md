# Contributing

Thanks for helping. This project traces how a claim spread and changed, so accuracy and honest uncertainty matter more than polish.

## Set up

Follow the [Quick start](README.md#quick-start). You need an Exa key to run a live search. You can work on the UI, the contracts and most of the AI layer without one, because saved runs and the test suite run offline.

## Where things live

| Area | Folder | Good first changes |
|---|---|---|
| UI and 3D timeline | `frontend/` | Layout, accessibility, new evidence views |
| API | `backend/` | New routes, error messages, run storage |
| Query plan, judge, playback | `pipeline/ai/` | Better quote picking, new edge rules, tests |
| Exa caching | `pipeline/exa/` | Cache handling, cost tracking |
| Data shapes | `contracts/` | Fixtures, validators (see below) |
| Optional streaming | `convex/` | Schema and batch publishing |

## Workflow

1. Fork the repo and branch from `master`: `fe/...`, `ai/...`, `data/...` or `docs/...`.
2. Keep each pull request small and focused, with a short description of what changed and why.
3. Run the checks below before you push.
4. Open the pull request early. Say if it is a draft.

`master` should always be demo-able: a saved run must still open and play.

## Checks before you open a PR

```bash
cd contracts && npm ci && npm run validate
cd ../frontend && npm ci && npx tsc --noEmit && npx vite build
cd ../pipeline/ai && ../../backend/.venv/bin/python -m pytest
```

Add or update a test when you change how the AI layer judges or builds a graph. Tests must not call the network or spend credits.

## Contract changes

`contracts/playback-contract.ts` is shared by the UI, the API and Convex. A change to it goes in one pull request that also updates:

- the validators (`contracts/playback-validators.ts`) and the Python checks (`pipeline/ai/ai_layer/checks.py`),
- the fixtures in `contracts/fixtures/`,
- a dated entry in [`DECISIONS.md`](DECISIONS.md) (never rewrite an old entry, add a new one that replaces it).

The same applies to `contracts/exa_layer_contract.json` and [`docs/exa-layer.md`](docs/exa-layer.md).

## Rules that keep the project honest

- **No mock data in the live path.** User requests go to real Exa. If a key is missing, show a clear error rather than substituting sample results.
- **Show uncertainty.** If a date is missing or a link is a guess, say so in the output. Do not present a guess as a finding.
- **Quote, don't paraphrase,** in evidence. A quote shown to a user must appear in the source passage.
- **Mind the cost.** A fresh run spends Exa credits. Use saved runs and the offline tests while developing.
- **Secrets stay server-side.** Keys live in `.env`. Never commit one, never log one, and never expose one through a `VITE_*` variable.
- **Don't commit generated data** such as `data/cache/exa/` or `data/cache/runs/` unless the maintainers ask for it.

## Reporting bugs

Open an issue with the claim or URL you tried, what you expected, what you saw, and any warning the UI showed. If a result looks wrong, include the saved run id (the `?run=` value in the address bar) so it can be reproduced without another search.

## Presentation and demos

Demos replay saved runs. Do not rely on a live Exa or Grok call during a timed talk, because a fresh run takes one to two minutes.
