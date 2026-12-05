# The Prompt Is 20% of the Job — evals for packaging loose prompts into a skill

> **The one line:** a prompt is not a process. To turn a knowledge worker's
> loose ChatGPT prompts into a packaged skill you can trust, you don't grade
> the prompt — you shadow the worker, freeze his corrections into a
> benchmark, and gate the package on the answer *and* the path.
>
> This is the full wiki behind the @yashumani.ai Reel "The Prompt Is 20% of
> the Job". Decoded #8/#9 were evals for agents (the self-improving loop).
> This post points the same machinery at a different problem: packaging a
> person's daily prompt work — where the data changes every day — into a
> refined, repeatable process, and *proving* the package is better than the
> loose prompt it replaces.

> *Framing, stated plainly: the scenario in this post is a hypothetical a
> friend (Rohan Kataria) posed in conversation — a worker ("Eddy") running a
> shop's back office for its owner ("Jigar"), with a manager ("Nadeem")
> ready to sign off if the value is shown. It is not a client engagement and
> not a case study. The names are the scenario's characters.*

> *Clip source: "AI Eval Concepts Explained in 15 Minutes", Hamel Husain —
> https://www.youtube.com/watch?v=3rlYBCDK0K4. The Reel uses 44.95–52.30s:
> "Let's say for e-commerce, you want to have an eval for specific tasks
> like ability to cancel orders correctly." One complete sentence, verified
> against word-level timestamps: it opens on a fresh example and closes on
> the full stop. His slide behind the sentence is the framework itself —
> foundation model benchmarks vs product-specific evals.*

---

## 1. The problem: a prompt is not a process

Eddy's workflow is the default workflow of 2026: open ChatGPT, paste a
prompt ("summarise today's sales and draft the note for Nadeem"), paste the
day's data under it, read the output, fix what is wrong, send the fixed
version. Tomorrow the data is different and the whole thing happens again
by hand.

Three things are missing, and they are the same three things missing from
most "AI adoption" stories:

- **No baseline.** Nobody has written down what "good" looks like for this
  task, so nobody can say whether a packaged version is better or worse.
- **No repeatability.** The process lives in Eddy's head and his clipboard.
  If he is away, the process is away.
- **No proof.** Nadeem is being asked to trust the package. Trust without a
  measurement is a pitch, not a rollout.

The fix is not a better prompt. It is an eval — pointed at a packaging job.

## 2. Step 1 — shadow the worker

Sit with Eddy for a week and capture four things:

1. **The prompt he pastes** — the visible 20% of the work.
2. **The data he copies in** — the inputs, in their real, messy shape.
3. **What he re-asks** — the follow-ups, where the first output fell short.
4. **What he fixes before sending** — the corrections. This is the quality
   bar he already works to, made visible.

The claim of this post is the inversion in step 4: **the benchmark does not
come from the prompt. It comes from the corrections.** Every correction is
a recorded case where the raw output was not good enough, together with
what "good enough" turned out to be. That is a labelled dataset, produced
for free by the work itself — you just have to stop throwing it away.

This is standard error-analysis practice wearing work clothes: Hamel Husain
has argued for years that you start by looking at real traces and real
failures, and the eval set grows out of what you find there — not out of
cases invented at a desk.

## 3. Step 2 — build the benchmark

Freeze the captured work into cases: input (the day's data as Eddy received
it) + expected output (the version Eddy actually sent).

- **30–50 real cases to start, growing to 100.** Real beats synthetic:
  fifty cases chosen from actual work cover the failure modes that matter;
  five hundred invented ones cover the failure modes someone imagined.
- **The ~50% rule.** Tune the set so a decent run passes about half. If the
  packaged skill passes 80%+ immediately, the set is too easy — it cannot
  tell a better version from a worse one, which is the entire point of
  having it. (The rule and its reasoning are Decoded #9's, from Marius
  Buleandra's talk; the +9%/6% anecdote attached to it there is the
  speaker's story, flagged as such in that wiki.)
- **Hold out unseen days.** The data changes daily, so keep some days out
  of the tuning set entirely. A package that only passes on days it was
  tuned against has memorised the week, not learned the job.

What you have built has a name. In the clip in this post, Hamel Husain
draws the line between *foundation model benchmarks* (general tests, the
same for everyone) and *product-specific evals* — tests built from your own
task, like whether the system can cancel an order correctly in *your*
store. A benchmark built from Eddy's corrections is a product-specific eval
for a team of one.

## 4. Step 3 — package it as a skill

Turn the loose prompt into a versioned skill (Claude / Codex): the
instructions, the input shape, the output format, the checks — written down
once, run the same way every day. Skills over MCP for this job: what is
being packaged is a *process*, not a tool connection.

The data changes daily. The process should not. That sentence is the whole
argument for packaging: variance belongs in the input, not in the method.

## 5. Step 4 — the eval gate: answer AND path

Grade every run twice:

**Answer eval** — is the output right?
- Numbers match the source data.
- Nothing invented — no figure that is not in the input.
- Missing data is flagged, never filled in silently.
- The format is complete — the note Nadeem receives is the note that was
  asked for.

**Path eval** — did it get there the right way?
- Right source: the figures came from today's data, not yesterday's.
- Right steps: the operations the task actually requires, in order.
- No peeking, no shortcut: a right answer reached by a wrong route is a
  **fail**, because the wrong route breaks the day the data changes shape.

The demo in this post is the one from Decoded #9, re-run for this build
(`eval_demo.py`, in the post's working files — stdlib only, no model
calls). Six word problems, scored on answer and path:

```
$ python3 eval_demo.py --bad     # the peeking agent
SCOREBOARD: answer 6/6  path 0/6  full pass 0/6
The answer-only dashboard said 100%. The path check caught it.
GATE: FAIL — no deploy.

$ python3 eval_demo.py           # the honest single-step agent
SCOREBOARD: answer 3/6  path 3/6  full pass 3/6   (50% — the sweet spot)
GATE: PASS — ship it.
```

The peeking agent reads the answer key: perfect answers, no work. An
answer-only dashboard calls it flawless. The path check calls it what it
is. This is the process-supervision vs outcome-supervision distinction
(OpenAI's "Let's Verify Step by Step", 2023: grading the steps beats
grading only the result) shrunk to six lines of output — and it is why a
gate for packaged work needs both scores.

## 6. Step 5 — the self-improving loop

Every failed run becomes a transcript; every transcript becomes a new case
in the set; fix the skill; re-run the **full** set. A model swap re-runs
the same set before the swap is accepted. No green, no deploy — the gate
plugs into the routine like a CI check (Decoded #9, step 5).

The set is the asset. Prompts are disposable; a benchmark built from a
worker's real corrections compounds.

## 7. Step 6 — adoption: run it like a worker

Only after the gate is green does the package earn autonomy: the skill
runs proactively overnight, while the shop's systems are shut, and Eddy
arrives to a draft instead of a blank prompt box. His morning edits are
not overhead — they feed straight back into the loop as new corrections,
which is to say, new benchmark material.

Traceability is what makes this auditable rather than vibes: every run
logged, scored, and repeatable. The stack named in the scenario — suggested
by Rohan, recorded here as his suggestion, not our endorsement — is
**Langfuse** for traces and **Braintrust** for evals; any harness works
(Claude, Codex), because the discipline lives in the set and the gate, not
in the tooling.

The trust metric is behavioural, and it is the one Nadeem should watch:
**Eddy sends it as-is.** Edit time down, time saved up, corrections per run
falling. When the worker stops fixing the output, the package has earned
its place — and the eval set is the evidence that the trust is warranted,
not just felt.

## 8. The checklist

1. **Shadow the worker, not the prompt** — his corrections are the
   benchmark; capture them first.
2. **Freeze real cases** — 30–50 to start, grow to 100; ~50% pass is
   healthy, 80%+ is too easy; hold out unseen days.
3. **Package it as a skill** — versioned, repeatable; the data changes
   daily, the process should not.
4. **Grade the answer and the path** — right answer, wrong path is a fail.
5. **Every failure becomes a new case** — the set grows, the package earns
   trust, then it runs on its own.

## Sources

- Hamel Husain, "AI Eval Concepts Explained in 15 Minutes" (the clip) —
  https://www.youtube.com/watch?v=3rlYBCDK0K4
- Decoded #9 — Self-improving evals, the fix (the loop, the 50% rule, the
  demo's origin): https://github.com/yashumani/yashumani-ai/blob/main/09-self-improving-evals-solution/README.md
- Decoded #8 — Self-improving evals, the problem:
  https://github.com/yashumani/yashumani-ai/blob/main/08-self-improving-evals/README.md
- Marius Buleandra (Anthropic), Arize Observe 2026 — the talk behind
  #8/#9: https://www.youtube.com/watch?v=ijlrqKiYYM4
- OpenAI, "Let's Verify Step by Step" (2023) — process vs outcome
  supervision.
- The scenario: a hypothetical posed by Rohan Kataria, 2026-12-05.
  Langfuse / Braintrust named as his suggested stack.
