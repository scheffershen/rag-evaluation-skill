# Auditing Whether an Eval Pipeline Is Trustworthy

Use this when inheriting someone else's eval system, when you're unsure whether existing evals can be trusted, or as the starting point when a project has no eval infrastructure at all. This audits the *evaluation system itself* — not the RAG application it evaluates (for that, see `production-readiness-audit.md`).

## Table of contents
- [Gather artifacts first](#gather-artifacts-first)
- [Six diagnostic areas](#six-diagnostic-areas)
- [If there's no eval infrastructure yet](#if-theres-no-eval-infrastructure-yet)
- [Report format](#report-format)

## Gather artifacts first

Before checking anything, collect what exists: traces, evaluator configs, judge prompts, labeled data, metric dashboards. If there's an observability platform connected (a tracing/eval tool), pull from it directly; otherwise ask for local exports — CSVs, JSON trace dumps, notebooks, evaluation scripts. If genuinely nothing exists, skip straight to [If there's no eval infrastructure yet](#if-theres-no-eval-infrastructure-yet).

Inspect actual artifacts for every check below — this audit is only meaningful when grounded in what's really there, not a generic checklist applied without looking.

## Six diagnostic areas

### 1. Error analysis
Has anyone read real or synthetic traces systematically? Look for labeled trace datasets, documented failure categories, or notes from trace review. Evaluators that exist without any documented failure-category rationale are a strong sign error analysis was skipped — see `error-analysis.md` for what should exist instead, and treat brainstormed-sounding category names (see that file's "observed vs. brainstormed" section) as evidence the categories weren't actually derived from traces.

### 2. Evaluator design
Are evaluators binary pass/fail, or Likert/letter-grade/unstructured-numeric? Do judge prompts target one specific, named failure mode, or ask something holistic ("is this good")? Are code-based checks used for anything objectively checkable (format, schema, keyword presence), or is an LLM judge being used even where code would be faster and more reliable? Is a similarity metric (ROUGE/BERTScore/cosine similarity) the *primary* generation-quality signal? Each "yes" to a problem pattern here is a finding — see `judge-design-and-validation.md` and `generation-quality.md` for the fixes.

### 3. Judge validation
Are LLM judges validated against human labels at all? If so, is the reported alignment metric TPR/TNR, or raw accuracy/agreement (which is misleading under class imbalance)? Do the judge prompt's few-shot examples come from a different data slice than the one used to measure its performance, or is there leakage? An unvalidated judge in production is a critical finding on its own — see `judge-design-and-validation.md`.

### 4. Human review process
Who actually reviews traces — a domain expert, or general-purpose annotators with no domain background? General annotators catch formatting problems but miss domain-specific errors (a wrong dosage, an incorrect citation, a mismatched technical spec) that only someone who knows the domain would notice. Are reviewers shown the full trace (input, retrieved context, intermediate steps, final output), or only the final output — reviewing outputs alone hides exactly where in the pipeline something broke. Is trace data presented in a readable, rendered form, or as raw JSON/unformatted text/spreadsheet cells that make reviewers spend their effort parsing instead of judging?

### 5. Labeled data
Is there enough labeled data for the claims being made? Roughly ~100 traces is a reasonable saturation target for error-analysis category discovery, but judge-validation sample size is not a fixed 50/50 rule: size it against the desired confidence interval, class prevalence, and decision risk. Treat ~50 Pass and ~50 Fail as a rough first-read floor, and collect more for rare failure modes, high-stakes gates, or precise reported metrics (see `error-analysis.md` and `judge-design-and-validation.md`). If data is sparse, check whether it was collected using a deliberate sampling strategy (random, clustering, outlier-driven, feedback-driven — see `error-analysis.md`) or just whatever was easiest to grab.

### 6. Pipeline hygiene
Was error analysis re-run after the last significant change — a model swap, a prompt rewrite, a new feature, a production incident? Are judges periodically re-validated against fresh labels, or were they validated once and never revisited? Both are common ways a once-good eval system quietly stops meaning anything.

## If there's no eval infrastructure yet

1. Start with error analysis (`error-analysis.md`) on a sample of real traces.
2. If there's no production traffic yet, generate synthetic test inputs, run them through the pipeline to produce traces, then apply error analysis to those.
3. Resist the temptation to jump straight to building evaluators, judges, or dashboards before error analysis is done — that's precisely the sequencing mistake this whole audit exists to catch.

## Report format

Order findings by impact on the product, not by which of the six areas they came from. For each finding:

```
### [Problem title]
**Status:** Problem exists / OK / Cannot determine
[1-2 sentences on the specific problem actually found — not a generic description]
**Fix:** [Concrete next action, pointing at the relevant reference file in this skill]
```

Group findings under their diagnostic area, but omit an area entirely if nothing was found wrong in it — a report padded with "OK" sections is harder to act on than a short one.

## Anti-patterns

- Running this as a checklist without inspecting the actual artifacts.
- Reporting generic advice disconnected from what was actually found in this pipeline.
- Recommending new evaluators before error analysis is confirmed complete.
- Recommending an LLM judge for something a code-based check already handles or could easily handle.
- Treating this as a one-time audit — re-run it after significant pipeline changes, the same way error analysis and judge validation need re-running (see area 6 above).
