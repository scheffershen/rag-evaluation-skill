# Error Analysis First

The single most important discipline in evaluating a RAG system: read real traces before choosing a metric. Metrics chosen without error analysis measure generic qualities ("helpfulness," "coherence," "hallucination score") instead of the failure modes actually occurring in this application. A metric that scores well on paper but never catches the bug users are hitting is worse than no metric — it manufactures false confidence.

## Table of contents
- [Why this comes first](#why-this-comes-first)
- [Open coding, then axial coding](#open-coding-then-axial-coding)
- [Observed vs. brainstormed categories](#observed-vs-brainstormed-categories)
- [How much data is enough](#how-much-data-is-enough)
- [Sampling strategies](#sampling-strategies)
- [Separate retrieval from generation from the first trace](#separate-retrieval-from-generation-from-the-first-trace)

## Why this comes first

Every other file in this skill assumes error analysis has already told you what to measure. Building a judge, a metric dashboard, or an eval dataset before this step means guessing at failure modes instead of observing them — and the guesses are almost always generic ("is this helpful," "is this coherent") rather than application-specific ("wrong client tone," "fabricated property square footage," "missing the union-required 24-hour clause"). If asked to build an evaluator and no error analysis exists yet, do the error analysis first, even if it delays the "real" ask.

## Open coding, then axial coding

1. **Open coding**: read each trace (input, retrieved context, generated output) and write a short, specific note on what's wrong, in your own words, without trying to fit it into a predefined category yet.
2. **Axial coding**: after 15-30 traces, group the open-coded notes into a small number of concrete failure categories. Let the categories emerge from what you actually saw — don't start from a textbook taxonomy.
3. Keep categories concrete and application-grounded: "cites a document from the wrong plant's collection" is useful; "poor grounding" is not specific enough to act on.

## Observed vs. brainstormed categories

A fast way to tell whether error analysis actually happened: read the failure category names.

- **Brainstormed** (usually means error analysis was skipped): generic labels borrowed from research or first principles — "hallucination," "toxicity," "coherence," "relevance."
- **Observed** (usually means error analysis happened): specific, application-grounded labels — "missing query constraints," "wrong client tone," "fabricated property features," "cites a superseded document version."

If you inherit an eval pipeline with only brainstormed-sounding categories, treat that as a signal to re-run error analysis from traces rather than trust the existing categories.

## How much data is enough

- **For error analysis / category discovery**: keep reading traces until new categories stop appearing — categories reach saturation. As a rough starting target, budget for ~100 traces before expecting diminishing returns, but stop earlier if saturation is obvious and keep going longer if the traces are unusually varied.
- **For judge validation** (see `judge-design-and-validation.md`): you need enough labeled Pass and Fail examples to measure true/false positive rates reliably — roughly 50 of each as a starting target, more if the failure category is rare or the stakes are high.

Small labeled sets produce wide, unreliable confidence intervals. Treat a failure rate computed from a handful of examples as a hypothesis, not a fact.

## Sampling strategies

Don't just read whatever traces are easiest to find. Combine strategies, and always include a random sample alongside the others so you don't miss failure modes none of your other strategies were designed to catch:

- **Random** — the baseline. Always include this to discover unknown-unknown issues.
- **Clustering** — group traces by semantic similarity (e.g. embedding-based clustering of the question or the output) and review a few representatives from each cluster, so you cover the shape of the distribution rather than just its densest region.
- **Data/statistics-driven** — look for outliers in latency, retrieved-chunk count, token count, or number of tool calls; unusual traces are disproportionately likely to reveal failure modes.
- **Classifier/model-assisted** — use an existing (even rough) evaluator, or an LLM, to flag traces that look problematic, and review those preferentially. Use with caution — a classifier used for sampling can systematically miss the same failure modes it's blind to when used for scoring.
- **Feedback-driven** — prioritize traces with explicit user signal: complaints, thumbs-down, support tickets, "this is wrong" replies.

## Separate retrieval from generation from the first trace

When reading a trace, the first question is always: **was the evidence missing, or was it present but misused?** Note this for every trace you read, even before you've settled on failure categories — it's the axis every RAG-specific failure mode sits on, and conflating the two layers is the most common way an eval effort goes generic. See `generation-quality.md`'s diagnostic table for how to read the combination of retrieval and generation signals together.
