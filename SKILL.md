---
name: rag-evaluation
description: "Use when evaluating, benchmarking, or auditing a retrieval-augmented generation (RAG) system or its evaluation pipeline: measuring retrieval quality (Recall@k, Precision@k, MRR, NDCG@k), building or auditing an eval dataset, evaluating answer faithfulness/relevance, designing or validating an LLM judge, tuning chunking or embeddings with evidence instead of guesses, auditing whether existing evals are trustworthy, or reviewing a RAG codebase for production readiness (scalability, reliability, security, cost). Trigger this whenever the user asks whether a RAG system's answers/evals can be trusted, wants metrics for retrieval or generation quality, is inheriting an eval pipeline and unsure if it's any good, or is about to ship a RAG feature and wants to know what's missing — even if they don't use the words \"evaluation\" or \"RAG\" explicitly."
---

# RAG Evaluation

A RAG system is nondeterministic end-to-end, so "it sounds right" is not a quality signal, and neither is a single end-to-end accuracy number. This skill is about building evidence you can actually trust: which layer failed, how you know, and whether your own evaluation tooling is measuring something real.

This is a sibling to the `rag-engineer` skill (which covers building/architecting a RAG system). Use `rag-engineer` when the question is "how should this be built or fixed"; use this skill when the question is "how do I know if it's actually working."

## Read this first: error analysis before metrics

Before *choosing* a metric, *designing* a judge, or *building* a dashboard, read real traces. See `references/error-analysis.md`. Skipping this step is the single most common reason an eval effort produces numbers that don't correspond to anything a user actually experiences.

This is a gate on **designing new evaluation**, not a tax on every use of one already built: if a validated metric and labeled dataset already exist for this question (e.g. re-running Recall@k on an established eval set after a chunking change), proceed directly — re-deriving failure categories from scratch before every routine measurement would be its own anti-pattern. Reach for error analysis when the failure modes are unknown, the existing categories look brainstormed rather than observed (see `references/error-analysis.md`), or the pipeline changed enough that old categories might no longer apply.

## Diagnose in this order

```text
error analysis (read traces)
  → separate retrieval from generation
  → measure retrieval (Recall@k / Precision@k / MRR / NDCG@k)
  → measure generation (faithfulness, relevance) only once retrieval is confirmed sound
  → validate any judge against human labels before trusting its verdicts
  → decide readiness against evaluation gates, not vibes
```

Never fix a generation-layer failure and a retrieval-layer failure with the same generic prompt tweak — they need different fixes, and conflating them wastes every iteration cycle spent chasing the wrong layer.

## References

| File | Read when… |
|---|---|
| `references/error-analysis.md` | Starting any evaluation effort, or inheriting one with no documented failure categories |
| `references/eval-dataset-construction.md` | Building ground truth: queries paired with expected sources/facts/behavior |
| `references/retrieval-metrics.md` | Measuring retrieval quality, choosing k, picking a metric for a question shape |
| `references/generation-quality.md` | Evaluating faithfulness and relevance once retrieval is confirmed sound |
| `references/chunking-optimization.md` | Tuning chunk size/overlap with a grid search instead of a guess |
| `references/judge-design-and-validation.md` | Designing an LLM judge, or deciding whether an existing one can be trusted |
| `references/eval-pipeline-audit.md` | Inheriting or reviewing someone else's eval system — is it trustworthy? |
| `references/production-readiness-audit.md` | Reviewing a RAG codebase before shipping — scalability, reliability, security, cost |

## Report format, when auditing

Both audit references (`eval-pipeline-audit.md`, `production-readiness-audit.md`) want findings tied to what was actually found in the artifacts inspected, ordered by impact, each with a concrete next action — not a generic checklist recited without inspection. Never mark an item present because it's plausible; confirm it in the actual code, config, traces, or labeled data.

## Working in this repository

`references/yt-harness-implementation.md` grounds the general methodology above in this repository's actual evaluation harness (`python/yt` — the demo corpus, `eval.py`, `chunk_lab.py`, `metadata_lab.py`). Read it when working with that harness specifically; never copy its exact file paths, question IDs, or corpus specifics into an unrelated project's evaluation setup — the general reference files above are the reusable part.
