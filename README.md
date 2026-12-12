# Information Genealogy

**Trace a claim back to where it started, and see how it changed on the way.**

Paste a claim or an article URL. Information Genealogy searches the web with [Exa](https://exa.ai), has a Grok model quote every page and link it to the earlier source it came from, and plays the result back as a 3D timeline with a plain-language finding.

![A traced claim: the earliest source, the page that changed the wording, and the 3D source timeline](docs/screenshots/ui-run.png)

The example above traces *"85% of Facebook videos are watched without sound"*. The tool finds the original Digiday report ("as much as 85 percent of video views happen with the sound off, according to multiple publishers") and shows the moment later pages turned it into a Facebook-wide statistic.

## What it does

- **Finds the earliest source** it can reach, and says what that source actually claimed.
- **Shows how the wording changed.** Side-by-side quotes mark where a number, a scope or an attribution drifted.
- **Links pages to the sources they cite** with citation, quote, correction and "possible derivation" edges, each backed by a quote.
- **Writes a finding** (supported, contradicted, mixed or unresolved) and lists what is still unknown.
- **Takes a claim or an article URL.** For a URL, Exa reads the page and Grok extracts the claim to trace.
- **Saves every run** so a finished investigation reopens instantly, with no extra cost.

## How it works

```mermaid
flowchart LR
  input[Claim or article URL] --> plan[Query plan]
  plan --> exa[Exa search: main, recent and origin windows]
  exa --> select[Pick up to 40 pages]
  select --> grok[Grok: quote, link and judge each page]
  grok --> playback[InvestigationPlayback JSON]
  playback --> ui[3D timeline UI]
```

1. **Plan** (`pipeline/ai/ai_layer/plan.py`): turns the input into Exa search calls.
2. **Search** (`exa_client.py`, `exa_flow.py`): runs three searches. The origin window is bounded by the earliest page the main search found.
3. **Judge** (`engine.py`, `grok_client.py`): Grok copies the claim sentence from each page, picks each page's earlier parent, and labels the link. Rules reject impossible links, such as a parent dated after its child. Without a Grok key, a rule-based judge is used.
4. **Conclude**: Grok writes the finding from the quotes only.
5. **Play back** (`frontend/`): the timeline reveals sources in date order.

Everything the UI shows is one JSON document, `InvestigationPlayback`, defined in [`contracts/playback-contract.ts`](contracts/playback-contract.ts).

## Quick start

You need Node 22+, Python 3.11+, an [Exa API key](https://dashboard.exa.ai) and an [xAI API key](https://console.x.ai).

```bash
git clone https://github.com/Louis-de-Bontin/information-genealogy.git
cd information-genealogy

cp .env.example .env            # then add EXA_API_KEY and XAI_API_KEY

npm ci
(cd frontend && npm ci)
python3 -m venv backend/.venv
backend/.venv/bin/pip install -e backend -e "pipeline/ai[live]"

npm run dev                      # API on :8000, UI on :5173
```

Open http://127.0.0.1:5173 and paste a claim. The first run of a claim takes 1 to 2 minutes and costs roughly $0.08 to $0.13 of Exa credit plus Grok tokens. Runs are saved to `data/cache/runs/`, and repeats of the same input are free.

`npm run dev` writes logs to `.dev-logs/`. `/status` on the UI shows the API health check.

### Configuration

| Variable | Purpose |
|---|---|
| `EXA_API_KEY` | Live web search. Required. Without it the API answers 503 and the header says so. |
| `XAI_API_KEY` or `GROK_API_KEY` | Grok judge, finding and article-claim extraction. Optional. A rule-based judge runs without it. |
| `VITE_API_URL` | API base for the UI. Defaults to `http://127.0.0.1:8000`. |
| `CONVEX_DEPLOYMENT`, `VITE_CONVEX_URL`, `WORKER_SECRET` | Optional live streaming through [Convex](https://convex.dev). Without them the API returns the whole result in one response. |

Keep keys in `.env` (git-ignored). Never put a secret in a `VITE_*` variable, because Vite ships those to the browser.

## Project layout

```
frontend/   React, Vite and Three.js viewer
backend/    FastAPI: /investigate, /runs, /health
pipeline/
  ai/       query plan, Exa client, Grok judge, playback builder
  exa/      cached Exa wrapper
contracts/  playback and Exa-layer contracts, fixtures, type checks
convex/     optional streaming backend
data/       generated caches (Exa responses, saved runs)
docs/       plan, research notes, demo script, screenshots
```

See [`frontend/README.md`](frontend/README.md) and [`backend/README.md`](backend/README.md) for each part.

## API

| Route | What it does |
|---|---|
| `GET /health` | Whether Exa is configured and which judge will run. |
| `POST /investigate` | `{"input": "...", "refresh": false}`. Runs the pipeline and returns `{playback, judge, stats, warnings}`. |
| `GET /runs` and `GET /runs/{id}` | Saved runs, newest first. |

Interactive docs are at http://127.0.0.1:8000/docs while the API runs.

## Checks

```bash
cd contracts && npm ci && npm run validate                 # contract and fixture types
cd frontend  && npx tsc --noEmit && npx vite build         # frontend
cd pipeline/ai && ../../backend/.venv/bin/python -m pytest # AI layer, no network needed
```

CI runs the contract check on every push and pull request.

## Known limits

- **x.com and some social posts cannot be read by Exa.** Paste the claim as text instead.
- **Dates come from search metadata.** A page with a missing or suspect date stays off the timeline.
- **Links are model judgments.** Each one shows its supporting quote, but read the quotes before you rely on a link.
- **A fresh run is slow and costs credits.** Open a saved run when you can.

## Contributing

Pull requests and issues are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md). Design decisions are logged in [DECISIONS.md](DECISIONS.md).

## Background

Built for the Grok Bot Hackathon in Chiang Mai (12 December 2026), using Exa, Grok and Convex.

## License

No license has been chosen yet. Until one is added, all rights are reserved by the authors.
