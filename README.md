# LLM Triage — Experiment Observatory

Interactive dashboard for the completed six-seed real-backend admission study.

**Site:** https://hennyi-yin.github.io/llm-triage-dashboard/

- Compare all six seeds and the attainment/latency trade-off at 1x and 8x.
- Play, pause and scrub 24 recorded queue traces. No live inference is started.
- Inspect 164 switching transitions, defer/drop decisions and late admissions.
- Download results, replay counters and decision diagnostics as CSV.

## Source and evidence

Built from [llm-request-triage](https://github.com/xfgao210/llm-request-triage),
with [source code](https://github.com/xfgao210/llm-request-triage/tree/codex/local-results-dashboard/dashboard)
and [final six-seed results](https://github.com/xfgao210/llm-request-triage/tree/codex/real-llm-backend/results/real-training-six-seeds-20261130).
The data snapshot is December 2, 2026. The source experiment serves frozen
Qwen2.5-0.5B-Instruct weights with vLLM on a V100. Synthetic token prompts
preserve trace lengths; output quality is not evaluated. One inspected cohort
and sequential replays do not establish a stable production advantage.

This repository contains only the standalone demo and aggregate data. Full
request logs, prompt text, credentials and cloud configuration are not included.

## Run or validate

Node.js 18+; no dependencies or package installation:

```bash
node validate.mjs
node server.mjs
```

Open http://127.0.0.1:4173. GitHub Actions validates the dataset and publishes
only index.html, styles.css, app.js and data.json to GitHub Pages on each main push.
The original project contains the dataset generator, protocol, and full documentation.
