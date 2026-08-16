# RAG Evaluation

`rag-evaluation` is a portable skill for measuring, auditing, and trusting a retrieval-augmented generation (RAG) system. It helps an agent build evidence about *which layer failed and how you know*, instead of reaching for a single end-to-end accuracy number or trusting an inherited eval pipeline on faith.

This is the sibling of the `rag-engineer` skill. Use `rag-engineer` when the question is "how should this be built or fixed"; use this skill when the question is "how do I know if it's actually working."

## What is included

```text
SKILL.md                                        Core workflow: error analysis first, then routing
references/error-analysis.md                    Open/axial coding of real traces before choosing metrics
references/eval-dataset-construction.md         Ground truth: evidence sets, answerability, question shapes
references/retrieval-metrics.md                 Recall@k, Precision@k, MRR, NDCG@k — and choosing k
references/generation-quality.md                Faithfulness and relevance, once retrieval is confirmed sound
references/chunking-optimization.md             Chunk size/overlap as a grid search, not a guess
references/judge-design-and-validation.md       Binary LLM judges, validated against human labels
references/eval-pipeline-audit.md               Auditing whether an inherited eval pipeline is trustworthy
references/production-readiness-audit.md        Scalability, reliability, security, cost before shipping
references/yt-harness-implementation.md         Code-grounded adapter for this repo's python/yt harness
```

## Installation

Clone this repository and place the skill directory where your coding agent discovers project skills.

For Claude Code:

```text
your-project/.claude/skills/rag-evaluation/
```

For Codex:

```text
your-project/.codex/skills/rag-evaluation/
```

The directory must contain `SKILL.md` at its root. Keep the `references/` directory beside it.

## First use in a real repository

1. Read `SKILL.md`, then `references/error-analysis.md` before choosing any metric or building any dashboard.
2. This copy already includes one repository-specific adapter — `references/yt-harness-implementation.md` — grounding the general methodology in this repo's own evaluation harness (`python/yt`). Read it when working with that harness specifically.
3. When applying this skill to a different evaluation pipeline, create a new adapter at `references/<your-harness>-implementation.md` the same way: record the CLI surface, the scoring functions and what they actually match against, the dataset schema, secret/config loading behavior, and known gotchas — verified directly against source, not assumed from a README.
4. For any accuracy question, diagnose in this order:

   ```text
   error analysis (read traces)
     → separate retrieval from generation
     → measure retrieval (Recall@k / Precision@k / MRR / NDCG@k)
     → measure generation (faithfulness, relevance) only once retrieval is confirmed sound
     → validate any judge against human labels before trusting its verdicts
     → decide readiness against evaluation gates, not vibes
   ```

5. Never fix a generation-layer failure and a retrieval-layer failure with the same generic prompt tweak — confirm which layer actually failed first.

Do not put company paths, corpus specifics, or question IDs into the portable reference files. Keep those details in the implementation adapter.

## Realistic example: inheriting an eval pipeline

Imagine a teammate hands over a RAG system with a dashboard reporting "87% accuracy" and no other documentation. A safe investigation looks like this:

1. **Read traces, not the dashboard.** Pull 20-30 real query/response pairs and open-code the failures by hand before trusting any existing number (`error-analysis.md`).
2. **Check the ground truth.** Does the eval dataset separate the evidence set from answerability? Do unanswerable questions actually have no source that answers them (`eval-dataset-construction.md`)?
3. **Separate retrieval from generation.** Is the 87% a blended number, or does it break retrieval recall out from answer faithfulness? A generation score computed on top of missing evidence just re-measures a retrieval failure with extra steps (`retrieval-metrics.md`, `generation-quality.md`).
4. **Interrogate any LLM judge.** Is it binary with one failure mode, or a vague "rate the quality" prompt? Has it ever been validated against human labels with TPR/TNR (`judge-design-and-validation.md`)?
5. **Audit the pipeline itself.** Is the eval set version-pinned? Are train/dev/test slices actually separate? Would a silent regression be caught (`eval-pipeline-audit.md`)?
6. **Only then** decide whether "87%" means anything, and if not, rebuild the parts that don't.

The important checkpoint: a metric nobody has traced back to real failures is a number, not evidence. "It sounds right" and "the dashboard says 87%" fail for the same underlying reason.

## Common use cases

| Situation | Start with |
|---|---|
| Inheriting an eval pipeline with no documented failure categories | `error-analysis.md` |
| Building an eval dataset from scratch | `eval-dataset-construction.md` |
| Choosing a retrieval metric, or picking k | `retrieval-metrics.md` |
| Retrieval looks fine but answers are still wrong | `generation-quality.md` |
| Tuning chunk size/overlap | `chunking-optimization.md`, then re-measure with `retrieval-metrics.md` |
| Building or trusting an LLM-as-judge | `judge-design-and-validation.md` |
| A number looks too good (or too stable) to trust | `eval-pipeline-audit.md` |
| Preparing to ship a RAG feature | `production-readiness-audit.md` |
| Working in this repo's `python/yt` harness specifically | `yt-harness-implementation.md` |

## Useful prompts for an agent

```text
Use the rag-evaluation skill. I'm inheriting this eval pipeline and don't trust
the reported accuracy number. Read real traces first, tell me whether the
failure categories are observed or just brainstormed, and audit whether the
ground truth and judge have actually been validated.
```

```text
Use the rag-evaluation skill to design an eval dataset for this RAG system.
Cover factual, reference-lookup, multi-hop, cross-lingual, acronym, and
unanswerable question shapes, and keep the evidence set separate from
answerability.
```

```text
Use the rag-evaluation skill to review this RAG codebase for production
readiness — retrieval and generation metrics, judge validation, chunking
evidence, and the security/scalability/cost checklist.
```

## Definition of done

Before trusting a RAG evaluation effort, verify:

- failure categories came from reading real traces, not a brainstormed checklist;
- retrieval and generation are measured and reported separately;
- the eval dataset separates the evidence set from answerability, and unanswerable items have no source that actually answers them;
- question-shape metrics are reported per shape, not just averaged;
- any LLM judge is binary, checks one failure mode, and is validated against human labels (TPR/TNR, confusion matrix, PPV);
- judge few-shot examples come from a different slice than the one used to measure it;
- chunking/embedding decisions are backed by a grid search against a fixed eval set, not a guess;
- the eval dataset is version-pinned so before/after comparisons stay meaningful.

When the harness changes, update `references/<your-harness>-implementation.md` with newly verified file and line references. The portable core should remain reusable for the next codebase.

## License

MIT — see [LICENSE](LICENSE).
