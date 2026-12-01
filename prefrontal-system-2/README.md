# Prefrontal — the System 2 context layer

> **The one line:** when an agent answers from context nobody approved, whose answer is it really?
>
> **The idea:** the agent thinks fast — System 1. Prefrontal is the deliberate layer beside it — System 2: the authority on what the agent is allowed to know. Context enters as untrusted proposals, humans approve exact versions, a release publishes one immutable bundle, and at question time policy checks decide what may be served, what must be clarified, and what gets withheld. Missing, stale or unapproved — the agent stops.
>
> This is the full wiki behind the @yashumani.ai Prefrontal Reel. Prefrontal is Yashu Sharma's own build — this post decodes his work, not a creator teardown.

*Case study: [Prefrontal: A System 2 Context Layer](https://yashumani.github.io/projects/prefrontal-context-layer.html) · Code and pilot evidence: [github.com/yashumani/Prefrontal-LLM-ASD-STE100](https://github.com/yashumani/Prefrontal-LLM-ASD-STE100) · First posted on [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7533588520498561024) (2026-12-01).*

---

## 1. The problem it answers

A semantic layer that hands an agent a pack of definitions still leaves the agent to decide which slices, comparisons, and conclusions are justified. Those decisions should be reviewed and inspectable — made by people, in advance, on the record — not improvised by the model at question time.

Most agent failures are not model failures. The model was given the wrong context, or context nobody had ever verified. Prefrontal governs the context, not the model.

## 2. System 1 / System 2 — the framing

- **System 1 — the agent.** Fast, generative. It answers from whatever context it is handed, checked or not.
- **System 2 — Prefrontal.** Deliberate, governed. It decides what the agent is allowed to know, and it can stop the agent.

Same model on both sides. The difference is who checked the context first. (The System 1 / System 2 split is the framing for the design — a way to name the division of labour, fast generation beside deliberate governance.)

## 3. The six layers

Every piece of context lives in one of six layers. Builders draft records across them; governance and release apply per layer.

| Layer | What it holds |
|---|---|
| **L1 — Data** | The source records context is drafted from — a table, a report, a question. |
| **L2 — Metric** | Metric definitions, drafted by domain builders as untrusted proposals. |
| **L3 — Taxonomy** | The released dimension members a slice may use. If a member is not released, the slice is withheld — unavailable is not a count of zero. |
| **L4 — Ontology** | The catalog: how metrics relate to each other. |
| **L5 — Interpretation** | The rules for what a comparison means. No released Interpretation rule, no comparison — even after review. |
| **L6 — Consumption** | The delivery boundary: where approved context reaches a dashboard, chatbot, or workflow. It does not replace the release gate. |

Six-layer design in one line: build untrusted drafts, govern exact versions, serve through policy, and send gaps back for review.

## 4. The ten-step walkthrough

The walkthrough on the case study page, from proposal to release to feedback:

1. **Build — the input.** A table, a report, a question.
2. **The orchestrator.** The Prefrontal Context Agent coordinates the work.
3. **Domain builders.** It spawns a Finance builder, a Sales builder, an Operations builder — one per domain, not per table.
4. **The six layers.** Builders draft across Data · Metric · Taxonomy · Ontology · Interpretation · Consumption (L1–L6).
5. **Draft trust: untrusted.** Nothing drafted is servable. Every proposal starts untrusted.
6. **Govern — humans only.** Proposals go through review: validate (schema · references), classify the change (who must approve), and owners approve — exact-version review, never a moving draft.
7. **Release.** The approved context is published as one release bundle — immutable, hashed.
8. **Serve — the request.** A query arrives; the Context Agent routes by namespace to the finance, sales, or operations agent.
9. **Policy checks, then consumption.** Requests resolve only the needed released records; policy checks cover access and freshness. A comparison needs both the relationship (Ontology) and its Interpretation rule. Consumption then decides: **serve** the approved cut, **clarify** the missing detail, or **withhold**. Unresolved cases route to an owner.
10. **Learn.** The decision log and gap proposals feed back: gaps become proposals for review, and are drafted again — never self-certified. The system learns only through people.

Four phases hold the ten steps: **Build → Govern → Serve → Learn.**

## 5. The demo: a slice is not a comparison

The case study page replays the synthetic pilot. Four outcomes show the policy working:

- **2 completed orders.** The released Taxonomy permits Online and Postpaid for September 2026, so the slice is served and the fixture returns a count of 2.
- **Store slice withheld.** The raw facts contain a matching Store order, but Store is not a released dimension member. Context is unavailable for this slice — that is not a count of zero.
- **Side-by-side comparison permitted.** The catalog permits a side-by-side description of completed-order count and distinct active channels on the same approved slice — with the caveat that these counts don't establish causation. The check authorizes no execution and returns no cross-metric values.
- **Comparison withheld: rule missing.** The catalog has the metric relationship, but its Interpretation rule is missing. Prefrontal withholds the comparison even after review. Only publication of the corrected catalog resolves the gap.

It is a replay of the synthetic pilot: one native single-metric result and a separate comparison-policy check. The browser graphic does not query a source.

## 6. What it costs — the measured timings

Measured on a synthetic six-order fixture (AMD Ryzen 5 5600H, Windows x64, Python 3.9.21, SQLite 3.45.3; serial runs in one warmed Python process; OS cache not controlled):

| Path measured | Median | p95 |
|---|---|---|
| Approved slice: context + native count (60 runs) | 215 ms | 274 ms |
| Cross-metric policy decision, metadata only (60 runs) | 246 ms | 307 ms |
| Automated two-release replay (35 runs) | 1.31 s | 1.78 s |

What these numbers include: validation and the native count on the slice path; fixture setup, drafting, simulated review, two releases, and verification on the replay. What they do **not** include: real human review, queue time, platform setup, model calls, or warehouse and network latency. No time-savings or production latency claim is made from them.

## 7. The honest scope

- This is the six-layer architecture. **The public pilot validates the first five layers through a local release registry.**
- Consumption describes the delivery boundary and consumer responsibilities. The pilot demonstrates checked delivery, but does not implement Consumption as a sixth versioned record type.
- The public comparison path checks policy and returns caveats; it does not execute a combined calculation.
- The timings are measured on a synthetic fixture. The older decision-engine results on the case study page are historical, not measurements of this six-layer architecture.
- A design and a pilot — **not a production claim.**

## 8. The five rules (from the Reel)

1. Context enters as an **untrusted** proposal.
2. A human approves the **exact version**.
3. Release = **one immutable bundle**.
4. Missing, stale or unapproved → **the agent stops**.
5. Every gap goes **back through review**.

## Links

- Case study (the six layers, the walkthrough, the timings): https://yashumani.github.io/projects/prefrontal-context-layer.html
- Code and pilot evidence: https://github.com/yashumani/Prefrontal-LLM-ASD-STE100
- The original LinkedIn post (2026-12-01): https://www.linkedin.com/feed/update/urn:li:activity:7533588520498561024
