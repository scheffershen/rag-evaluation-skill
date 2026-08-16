# LLM Judge Design and Validation

An LLM judge is itself a piece of software with its own failure modes. Treat it with the same skepticism you'd apply to the system it's grading — an unvalidated judge is not a source of truth, it's an unverified claim.

## Table of contents
- [Binary, not Likert](#binary-not-likert)
- [One specific failure mode per judge](#one-specific-failure-mode-per-judge)
- [Prefer code over an LLM judge when you can](#prefer-code-over-an-llm-judge-when-you-can)
- [Validate against human labels — TPR/TNR, not accuracy](#validate-against-human-labels--tprtnr-not-accuracy)
- [Train / dev / test split](#train--dev--test-split)
- [Re-validate after pipeline changes](#re-validate-after-pipeline-changes)

## Binary, not Likert

Design judges as binary pass/fail with an explicit definition of what "pass" means, not a 1-5 Likert scale, letter grade, or unstructured numeric score.

Likert scales are hard to calibrate: two reasonable annotators routinely disagree on the difference between a 3 and a 4, and an LLM judge trained or prompted against that noisy signal inherits the same instability. A binary judge with a crisp definition ("does the answer state a fact not present in any retrieved chunk — yes/no") is something both a human and a model can apply consistently.

(The one legitimate exception in this skill family is realism scoring for synthetic dataset curation — see `eval-dataset-construction.md` — where the goal is fuzzy ranking for triage, not a pass/fail verdict driving a downstream decision.)

## One specific failure mode per judge

A judge that asks "is this response helpful?" or "rate the quality of this output" produces a verdict nobody can act on — what would change if the score went from 6 to 7? Each judge should check exactly one failure mode discovered through error analysis, with an explicit pass/fail definition and a few concrete examples of each.

Write one judge per failure mode rather than one judge that tries to catch everything — a single "quality" judge is a symptom of skipped error analysis, not a shortcut.

## Prefer code over an LLM judge when you can

Anything objectively checkable with code should be checked with code, not an LLM call: output format/schema conformance, required-field presence, keyword or citation-tag presence, numeric range checks, whether a generated `[Source: ...]` tag actually corresponds to a document the system retrieved. Reserve LLM judges for criteria that genuinely require interpretation (does this response misrepresent what the source said, is this tone appropriate for this audience). An LLM judge is slower, costs money, and adds its own noise — don't pay that cost for something a regex or a schema validator already does perfectly.

## Validate against human labels — TPR/TNR, not accuracy

Before trusting a judge's verdicts, measure its agreement with human-labeled examples using **true positive rate** and **true negative rate**, not raw accuracy or Cohen's Kappa as the headline number.

Raw accuracy is misleading under class imbalance: a judge that always says "Pass" scores 90% accuracy on a dataset where 90% of traces genuinely pass, while catching exactly zero real failures. TPR and TNR expose this directly — a "always pass" judge has TNR near 0% even though its accuracy looks fine — and they map cleanly onto how you'd correct for the judge's bias later (e.g. adjusting an aggregate failure-rate estimate using known TPR/TNR rather than trusting the raw pass rate).

TPR/TNR aren't the whole picture, though — report them alongside:

- **The full confusion matrix**, not just the two rates derived from it — it's the actual data, and costs nothing extra to show once you have it.
- **Precision / PPV** (of the traces the judge flagged Fail, how many were actually failures) — this matters most when a "Fail" verdict triggers an automated action (blocking a deploy, filing a ticket), since that's the number that tells you how often that action fires on a false alarm.
- **Human inter-rater agreement**, as a ceiling on what the judge can be expected to hit. If two human labelers only agree with each other 85% of the time on this failure mode, a judge validated against one of them isn't meaningfully worse just for also landing around 85% — the ground truth itself is noisy, and a judge can't be validated more tightly than its labels deserve.

Sample size for a reliable estimate depends on the confidence you need and how rare the failure class is, not a single flat number — treat ~50 labeled Pass and ~50 labeled Fail as a rough floor for a first read (at n=50 per class, a measured rate near 90% still carries roughly a ±8-point 95% confidence interval), and grow the labeled set for anything higher-stakes: a rare failure mode, a judge gating an irreversible action, or a reported metric someone downstream will treat as precise.

## Train / dev / test split

If the judge prompt includes few-shot examples, verify those examples come from a different slice of data than the one used to measure the judge's performance. Using the same examples for both is data leakage — it inflates the measured alignment score and hides real judge failures that would show up on genuinely unseen cases.

Split labeled data into three slices:
- **Train** — source for few-shot examples in the judge prompt.
- **Dev** — for iterating on the judge prompt/instructions.
- **Test** — held out, touched only for the final TPR/TNR measurement.

## Re-validate after pipeline changes

A judge validated against last quarter's failure distribution can silently stop meaning anything after a model swap, a prompt rewrite, or a new feature — the failure modes it was tuned to catch may no longer be the ones actually occurring. Re-run error analysis and re-validate judges after any significant pipeline change, and treat "we validated this once, a while ago" as equivalent to "unvalidated" for anything currently in production. See `eval-pipeline-audit.md` for how to systematically check whether this maintenance has actually been happening.
