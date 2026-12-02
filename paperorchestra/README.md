# PaperOrchestra: five agents write the paper — decoded

**The one-line version:** PaperOrchestra is a multi-agent framework from
Google Cloud AI Research that turns pre-writing materials — an idea
summary and an experimental log — into a complete LaTeX manuscript. Five
specialized agents work in sequence (two of them in parallel), handing
each other files. Its two best ideas are a citation check that can block
and a refinement loop that can only move up. Its own evaluation grades
the output below the human papers it started from.

## The pipeline

Inputs: an **Idea Summary**, an **Experimental Log**, a **LaTeX
Template**, and **Conference Guidelines** (figures optional). The five
steps (Figure 1 of the paper; the diagram in the post is redrawn from
it):

1. **Outline Agent** — emits a JSON outline (`outline.json`): a
   visualization plan, a literature search strategy with a citation
   map, and a section-level writing plan with citation hints.
2. **Plotting Agent** — generates plots and conceptual diagrams via
   PaperBanana, a module with a VLM critic that scores each render and
   loops until visual artifacts resolve. *(Runs in parallel with
   Step 3.)*
3. **Literature Review Agent** — finds candidate papers with an LLM +
   web search, then **verifies each one exists through the Semantic
   Scholar API** before it can enter the citation registry — deduped
   by Semantic Scholar ID, temporal cutoffs enforced, BibTeX
   auto-generated — and drafts the Introduction and Related Work from
   the verified set. *(Runs in parallel with Step 2.)*
4. **Section Writing Agent** — drafts the remaining sections, building
   tables from the experimental log's numbers.
5. **Content Refinement Agent** — revises against simulated peer
   review (AgentReview): a revision is accepted only if the overall
   score rises (or ties with non-negative sub-axis gains); any score
   drop reverts to the previous version and halts.

Output: `.tex` + a compiled PDF. The repo ships CVPR 2025 and ICLR 2025
templates, a Streamlit demo, and the paper's automated raters.

The seams are the design: each stage's output is a file with a shape —
a JSON outline, a citation registry, a `.tex` draft — inspectable
before the next stage spends anything.

## The citation gate

The literature agent puts a **deterministic existence check inside an
LLM pipeline**. An LLM proposes candidate papers (found by web search);
before any of them can enter the manuscript, the Semantic Scholar API
must confirm the paper exists. Unverified citations cannot enter the
registry.

That is the guardrail instinct applied to the exact failure this genre
of tool is famous for — hallucinated references. The worker proposes;
the database disposes.

## The refinement ratchet

The final stage is an evaluator-optimizer with the strictest acceptance
rule in the pattern family: simulated-review scores may only move up.
A revision that scores lower is not kept and argued with — it is
reverted, and the loop stops. The standing tension applies: a system
with a ratchet optimizes toward whatever its checker rewards, and here
the checker is a simulated reviewer's taste, calibrated against nothing
human inside the loop.

## The scoreboard — the authors' own tables

PaperWritingBench, the paper's benchmark, takes 200 accepted papers
(100 CVPR 2025, 100 ICLR 2025) and has an LLM reconstruct the "raw
materials" from the published PDFs — anonymized, with citations, URLs
and figure references stripped — then measures how well each system
rebuilds a manuscript from them.

Under the AI Scientist-v2 simulated reviewer, sparse-idea setting:

| | PaperOrchestra | Human ground-truth papers |
|---|---|---|
| **CVPR — overall score** | 5.12 | 5.95 |
| **CVPR — simulated acceptance** | 48% | 71% |
| **ICLR — overall score** | 4.10 | 5.81 |
| **ICLR — simulated acceptance** | 22% | 63% |

The abstract's headline margins — an absolute win-rate margin of
50%–68% in literature review quality and 14%–38% in overall manuscript
quality — are human side-by-side win rates **against two autonomous
baselines** (a single-agent pipeline and AI Scientist-v2), not against
human authors.

"Submission-ready" is the authors' word for the output's format and
completeness. The same document that coins it tabulates a clear gap to
the human manuscripts. Read it as "formatted and complete," not
"acceptable" — whether the manuscripts would survive real peer review,
nobody knows; the only proxies are the authors' simulated reviewers.

## What it proves — and what it doesn't

**It proves:**

- Multi-agent orchestration composes end to end in one shipped system:
  an orchestrator whose workers are specialists, two stages in
  parallel, an evaluator-optimizer as the final stage.
- A deterministic check inside an LLM pipeline can block — verified
  citations only — pointed at the failure mode (fabricated references)
  that made earlier AI writing systems unusable.
- Refinement can be run as a ratchet, not a vibe: rise, or revert and
  halt.

**It doesn't prove:**

- That the writing has caught up. On the paper's own tables, the system
  scores below the human papers on every overall measure reported.
- Reproducibility. The PaperWritingBench dataset is **not in the
  repo** — the README states it will be released separately at a later
  date, so the headline evaluation cannot be reproduced from what is
  public today.
- A free pipeline. The code is Apache-2.0, but running it needs a
  Semantic Scholar key and Gemini (API key or Vertex AI project) or
  OpenAI keys — frontier-class models by default. Third-party hands-ons
  put a run at roughly 60–70 model calls per paper. The code is free;
  the writing is not.

One more framing note: the paper is from April 2026 and the repo from
May 2026. The November 2026 coverage wave (a GitHub Trending spike)
presented it as a fresh open-sourcing. It is a research code release —
the README carries the standard google-research disclaimer, "This is
not an officially supported Google product" — not a product launch.

## Sources

- The paper — Song, Song, Pfister & Yoon, *PaperOrchestra: A
  Multi-Agent Framework for Automated AI Research Paper Writing*,
  arXiv:2604.05018 (submitted April 6, 2026):
  https://arxiv.org/abs/2604.05018
- The code — google-research/paper-orchestra (Apache-2.0):
  https://github.com/google-research/paper-orchestra
- Project page: https://yiwen-song.github.io/paper_orchestra/

*From the Decoded Series on
[@yashumani.ai](https://www.instagram.com/yashumani.ai) — AI, decoded,
with evidence.*
