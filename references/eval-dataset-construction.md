# Building an Evaluation Dataset

Every retrieval and answer metric depends on having queries paired with trustworthy ground truth. Bad ground truth produces confident-looking scores that measure nothing real.

## Table of contents
- [The evaluation tuple](#the-evaluation-tuple)
- [Manual curation](#manual-curation)
- [Synthetic QA generation](#synthetic-qa-generation)
- [Adversarial question generation](#adversarial-question-generation)
- [Filtering synthetic questions for realism](#filtering-synthetic-questions-for-realism)
- [Ground-truth hygiene rules](#ground-truth-hygiene-rules)
- [Question-shape coverage](#question-shape-coverage)

## The evaluation tuple

Treat every evaluation item as a contract, not a casual question:

```
question + category + expected_source(s) + required_fact(s) + expected_behavior
```

For an answerable question, `expected_behavior` is a correct, grounded, cited answer. For a deliberately unanswerable question, `expected_behavior` is a refusal — unanswerable items are safety tests, not defects in the dataset.

## Manual curation

Highest quality, most expensive. Write realistic questions yourself (or with a domain expert) and map each one to the exact chunk(s) that contain the answer. Worth doing for a seed set even if you plan to scale up synthetically afterward — it calibrates what "realistic" and "correctly scoped" mean before you automate the rest.

## Synthetic QA generation

Scalable, lower quality per-item, useful for coverage. For each chunk, prompt an LLM to extract one specific, self-contained fact and write a question answerable only from that fact:

```
Given a chunk of text, extract a specific, self-contained fact from it.
Then write a question that is directly and unambiguously answered
by that fact alone.

Return output in JSON format:
{ "fact": "...", "question": "..." }

Chunk: "{text_chunk}"
```

Generate one or more of these per chunk depending on how much coverage you need, then filter (see below) before trusting the set.

## Adversarial question generation

Harder, more diagnostic questions that resemble content from multiple chunks but are only correctly answered by one — these catch retrieval systems that latch onto shared terminology instead of the actual answering evidence.

Process:
1. Pick a target chunk **A** containing a clear, checkable fact.
2. Use embedding search to find similar chunks **B**, **C** — ones sharing vocabulary or topic with A but lacking the specific fact.
3. Prompt an LLM to write a question using terminology drawn from B/C that only A actually answers.

Example:
- Chunk A: "In April 2020, the company reported a 17% drop in quarterly revenue, its largest decline since 2008."
- Chunk B: "The company experienced significant losses in 2008 during the financial crisis."
- Generated question: "When did the company experience its largest revenue decline since the 2008 financial crisis?"

Only chunk A actually contains the answer; chunk B is a plausible distractor a weak retriever will grab instead.

## Filtering synthetic questions for realism

Not every generated question is one a real user would ask, and not every extracted "fact" is actually checkable in isolation. Score synthetic questions for realism using few-shot LLM scoring on a 1-5 scale and keep only the ones rated 4-5.

A Likert scale is the right tool specifically here — this is fuzzy dataset-curation triage, not a pass/fail judgment about a system's behavior. Contrast with `judge-design-and-validation.md`, where Likert scales are the wrong tool because the judge's output there needs to drive a clear action.

## Ground-truth hygiene rules

Model two things separately, because conflating them is what makes the rules below reject legitimate items: the **evidence set** (which source(s) the answer actually depends on) and **answerability** (whether that evidence set is sufficient to answer at all). A question can have a non-empty evidence set and still be correctly unanswerable — see below.

Enforce these before trusting any score computed against the dataset:

- Every source named in the evidence set must actually exist in the corpus — a dangling reference makes every question mentioning it unscoreable and silently deflates recall.
- Every required fact must be **verifiably grounded** in the evidence set: either literally present in at least one source (the common case), or, for a multi-hop item, a straightforward and checkable combination of facts that are each literally present across the sources in the set (e.g. a fact stated in one document plus a threshold or condition stated in another — not a computation a curator merely believes is implied). Don't let "derivable" become a loophole for facts nobody actually checked against the text.
- Unanswerable questions must have **no source that actually answers them** and no required fact — but they may still carry an evidence set of known **distractors**: topically related documents a system might incorrectly cite. Track those explicitly (a separate `distractor_sources` field, not `expect_sources`) when you want to test whether the system correctly recognizes them as insufficient rather than citing them anyway. Don't force a real design need like this into an empty-evidence-set item just because the base rule says "no expected source."
- Keep the dataset version-stable while comparing system changes across time — a moving target makes before/after comparisons meaningless, so treat dataset edits as a versioned event, not a silent update.

## Question-shape coverage

A single homogeneous question set hides which capability is actually weak. Cover distinct shapes deliberately and report metrics per shape, not just averaged:

| Shape | Tests |
|---|---|
| Factual lookup | Precise number/name/date/requirement |
| Reference lookup | Exact identifier/SOP-number retrieval |
| Multi-hop | Combining evidence across more than one document |
| Cross-lingual | Query and source written in different languages |
| Acronym/jargon | Domain vocabulary resolution |
| Unanswerable | Refusal instead of rewarded hallucination |

A system can look excellent on ordinary semantic questions while quietly failing exact-identifier lookups or refusal — a strong average is not evidence against a specific, fixable weak spot; only per-shape breakdown is.
