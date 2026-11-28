
# Weekly Open-Source Roundup — week ending Sunday 29 November 2026

> **The one line:** five projects climbed this week, and each one teaches a single, usable lesson — about diagrams, web data, learning, small models, and research.
>
> This is the full wiki behind the @yashumani.ai Weekly Open-Source Roundup Reel for 29 November 2026. Sources: Yashu's Open Source Trends Rankings tracker (briefings 22–28 November 2026), cross-checked against live GitHub and Hugging Face trending on 28 November 2026. Numbers change fast — check the live repo before quoting one.

---

## 1. diagram-design — diagram quality is a style system

- **What:** Editorial diagram design for coding agents (Claude Code, Codex, Copilot, Cursor and others): 52 diagram types, self-contained HTML + SVG, no shadows.
- **Traction:** Tracker, 26 Nov: 1,141 stars in a day, GitHub Trending #9. Live cross-check 28 Nov: ~74.5k stars total, +725 that day; Week 48 list: +4.1k stars.
- **Who should care:** anyone who ships architecture or data-flow diagrams from an agent.
- **The check:** styling does not validate architecture. Generate a diagram of a system you know, then verify every label and arrow against the source.
- **Link:** https://github.com/cathrynlavery/diagram-design

## 2. Firecrawl — clean the page before the agent reads it

- **What:** Web extraction that converts pages into clean, agent-ready data.
- **Traction:** Tracker, 22 Nov: 1,006 stars in a day, GitHub daily #6. Live cross-check 28 Nov: still in the GitHub Trending top 10.
- **Who should care:** anyone building agents that search, scrape or cite the web.
- **The check:** extract a version and a date from a public release note and compare with the source page. Note: the cloud Alexandria index is not included in the self-hosted server.
- **Link:** https://github.com/firecrawl/firecrawl

## 3. MiniMind — learn training by building tiny, end to end

- **What:** A walkthrough that trains a 64M-parameter language model from scratch in about 2 hours, in native PyTorch — pre-training through alignment stages.
- **Traction:** Tracker, 27 Nov: 667 stars in a day, GitHub Trending #4. Live cross-check 28 Nov: ~72.4k stars total, +660 that day, #3–4 on Python trending all week.
- **Who should care:** learners who want to understand training stages, not just call an API.
- **The check:** published runtime depends on hardware. Run one stage first and time it on your machine before planning around the 2-hour figure.
- **Link:** https://github.com/jingyaogong/minimind

## 4. OCRia-nano-1 (LlamaIndex) — a small model distilled for one job

- **What:** An 8.1M-parameter document-parsing pipeline (detector–recogniser OCR + layout) that runs inside LiteParse, locally on CPU — distilled from a 4B document model. Reported: 59.2 on ParseBench-2 and 27.8 pages/sec on 16 vCPUs (author-reported).
- **Traction:** Tracker: 95 likes on 24 Nov → 248 likes on 26 Nov. Live cross-check 28 Nov: ~373 likes, #8 on Hugging Face trending, #1 for image-to-text.
- **Who should care:** anyone parsing documents, scans or dashboard screenshots locally, without sending them to a cloud API.
- **The check:** the weights are the files LiteParse runs — there is no standalone runner — and the model licence has separate use restrictions. Test exact digits on your own documents against ground truth.
- **Link:** https://huggingface.co/llamaindex/OCRia-nano-1

## 5. last30days-skill — recent research must show its sources

- **What:** An agent skill that researches a topic across recent public discussion (Reddit, X, YouTube, Hacker News, the web and more) and synthesises a grounded summary of the last 30 days.
- **Traction:** Tracker: 560 stars on 22 Nov, then 675 stars again on 28 Nov (v4.8.1 improves topic matching and source parsing) — it trended twice in one week. Live cross-check 28 Nov: #10 on GitHub Trending.
- **Who should care:** anyone doing fast topic research who needs recency, not just relevance.
- **The check:** access varies by tooling and credentials, and popularity is not accuracy. Pick one claim from a summary and trace it to the original source before you use it.
- **Link:** https://github.com/mvanhorn/last30days-skill

---

## Near misses (checked, not picked)

- **Harness Leaderboard** — still trending (559 likes, 26 Nov) but already covered as a full Decoded post; excluded by the prefer-uncovered rule.
- **DepthPro2 / Depth Pro 2 (Apple)** — ~1.33k likes, trending #14, but research-only weights and estimates-are-not-measurements limits its teaching use this week.
- **Superpowers** (883 stars, 22 Nov) and **MarkItDown** (459 stars, 23 Nov) — strong traction; held for a future week if they keep climbing.
