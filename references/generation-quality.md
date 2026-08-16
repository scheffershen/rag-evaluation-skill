# Generation Quality: Faithfulness and Relevance

Only evaluate generation quality after retrieval has been checked separately (`retrieval-metrics.md`). A generation score computed on top of missing evidence just re-measures the retrieval failure with extra steps.

## Table of contents
- [Two independent dimensions](#two-independent-dimensions)
- [Diagnosing failures by metric pattern](#diagnosing-failures-by-metric-pattern)
- [Ground failure categories in error analysis, not a checklist](#ground-failure-categories-in-error-analysis-not-a-checklist)
- [Anti-pattern: similarity metrics as primary evaluation](#anti-pattern-similarity-metrics-as-primary-evaluation)

## Two independent dimensions

**Answer faithfulness** — does the output accurately reflect the retrieved context? Watch for three distinct failure shapes, since they imply different fixes:
- **Hallucination** — information absent from the source documents. In RAG specifically, even a fact that happens to be *true* by the model's own general knowledge counts as a hallucination if it isn't supported by the retrieved evidence — the system's job is grounded answers, not merely correct-sounding ones.
- **Omission** — relevant information present in the context but dropped from the output.
- **Misinterpretation** — context information represented inaccurately (a number transcribed wrong, a condition reversed, a scope over-generalized).

**Answer relevance** — does the output actually address what was asked? A faithful answer can still fail this: it can be perfectly grounded in the retrieved context and still not answer the user's actual question (e.g. answering a related-but-different question the retrieved chunk happened to cover).

These two axes are independent — measure and report them separately, the same way retrieval and generation are kept separate from each other.

## Diagnosing failures by metric pattern

Reading faithfulness and relevance together (alongside a context-relevance signal from the retrieval layer) narrows down where to look next:

| Context relevance | Faithfulness | Answer relevance | Diagnosis |
|---|---|---|---|
| High | High | Low | Generation attended to the wrong section of an otherwise-correct document |
| High | Low | — | Hallucination or misinterpretation of retrieved content |
| Low | — | — | Retrieval problem — fix chunking, embeddings, or query handling, not the prompt |

## Ground failure categories in error analysis, not a checklist

The three faithfulness sub-types and the relevance/faithfulness split above are a starting vocabulary, not the final list for any given application. Use error analysis (`error-analysis.md`) to discover the *specific* manifestations in this pipeline — which kind of fact gets hallucinated, which constraint category gets dropped most often, which question phrasing reliably triggers a wrong-section answer. Generic faithfulness/relevance labels are a floor to build from, not a substitute for looking at real traces.

## Anti-pattern: similarity metrics as primary evaluation

Don't confuse two different comparisons that happen to both be called "similarity":

- **Embedding/cosine similarity between a query and a passage** is a legitimate *retrieval*-ranking signal — it's literally the mechanism vector search uses, and it belongs in `retrieval-metrics.md`'s territory, not here.
- **ROUGE, BERTScore, and other reference-based text-overlap metrics** compare a *generated answer* against a *reference answer*'s wording. They have no natural retrieval-ranking role at all (there's no "reference passage" to rank candidates against), and as a *generation*-quality signal they're weak: a hallucinated answer can be lexically close to the reference and score well, while a correct answer phrased differently can score poorly. They're only defensible as a cheap, bulk, better-than-nothing proxy in high-volume automated pipelines — never as the primary signal a real quality decision rests on.

Prefer binary evaluators built from what error analysis actually found — see `judge-design-and-validation.md` for how to build one that drives real decisions instead of a vanity number.
