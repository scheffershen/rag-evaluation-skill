# Retrieval Metrics

Measure retrieval on its own, before any judge or generation-quality metric enters the picture. A generation-quality score computed on top of bad retrieval tells you generation is bad when the real problem is upstream.

## Table of contents
- [Recall@k](#recallk)
- [Precision@k](#precisionk)
- [Mean Reciprocal Rank (MRR)](#mean-reciprocal-rank-mrr)
- [NDCG@k](#ndcgk)
- [Two-hop / multi-hop recall](#two-hop--multi-hop-recall)
- [Choosing k](#choosing-k)
- [Metric selection table](#metric-selection-table)
- [Matching hits against ground truth correctly](#matching-hits-against-ground-truth-correctly)

## Recall@k

Fraction of relevant documents found in the top k results:

```
Recall@k = (relevant docs in top k) / (total relevant docs for the query)
```

Prioritize recall for first-pass retrieval. A generation step can ignore irrelevant chunks that made it into context, but it cannot generate an answer from a chunk that was never retrieved at all. When in doubt about which single metric to optimize first, optimize this one.

## Precision@k

Fraction of the top k results that are actually relevant:

```
Precision@k = (relevant docs in top k) / k
```

Use this for reranking evaluation, where the candidate set is already reasonably complete and the question is whether the best evidence is near the top (which matters for context-budget efficiency — see the sibling `rag-engineer` skill's `context-assembly-and-citations.md` for why wasted top-k slots cost real evidence-budget capacity).

## Mean Reciprocal Rank (MRR)

How early the first relevant document appears, averaged across queries:

```
MRR = (1/N) * sum(1 / rank_of_first_relevant_doc)
```

Best for single-fact lookup queries where only one key chunk is actually needed — a question with one clean answer doesn't care how many other relevant-but-redundant chunks exist, only how quickly the one that matters surfaces.

## NDCG@k (Normalized Discounted Cumulative Gain)

For graded relevance, where documents have varying degrees of usefulness rather than a binary relevant/not-relevant label:

```
DCG@k  = sum over i=1..k of: rel_i / log2(i + 1)
IDCG@k = DCG@k computed with documents sorted by decreasing true relevance
NDCG@k = DCG@k / IDCG@k
```

Rewards placing the most relevant items higher in the ranking, not just including them somewhere in the top k.

**Caveat:** an optimal ranking of several weakly-relevant documents can outscore a ranking with one highly-relevant document placed lower — NDCG can be gamed by breadth over depth. Supplement with Recall@k so a system can't improve its NDCG score by quietly dropping the single most relevant source.

## Two-hop / multi-hop recall

For queries that require combining evidence from more than one document, a per-document Recall@k hides whether the *combination* needed for the answer was actually available:

```
TwoHopRecall@k = (1/N) * sum(1 if {chunk_1, chunk_2, ...} ⊆ top_k_results else 0)
```

When this fails, classify *which* hop failed — hop 1 miss, hop 2 miss, or found-but-ranked-outside-top-k — each implies a different fix (query handling for the first, corpus/index coverage for the second, reranking or a larger k for the third).

## Choosing k

There is no single right k — it depends on the question shape:

- A precise factual lookup ("what is the closure deadline for a major nonconformity") typically only needs k=1-2; a bigger k just adds noise for these.
- A synthesis query ("summarize the trends across quarterly audits") legitimately needs broader coverage, k=5-10 or more.

Set k per question category during evaluation, not as one global constant — a single k chosen to look good on average will silently underperform on whichever category actually needs a different value.

## Metric selection table

| Query type | Primary metric |
|---|---|
| Single-fact lookup | MRR |
| Broad coverage needed | Recall@k |
| Ranked quality matters (reranking evaluation) | NDCG@k or Precision@k |
| Multi-hop reasoning | Two-hop Recall@k |

## Matching hits against ground truth correctly

A subtle scoring bug that inflates every metric above without anyone noticing: crediting a retrieved chunk as "relevant" because the expected document's identifier merely *appears somewhere in the chunk's body text* (a legitimate cross-reference to another document), rather than because the chunk's own structured source metadata identifies it as the expected document. Always match against `source`/`document_id`/`filename`-style metadata, never against arbitrary body text — see `eval-dataset-construction.md` for how this shapes ground-truth design, and test the scorer itself for this bug before trusting any of the metrics above.
