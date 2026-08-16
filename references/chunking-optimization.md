# Evaluating and Optimizing Chunking

Chunking is a tunable hyperparameter, not a one-time architectural decision. Retrieval metrics can swing significantly with the same embedding model and retriever, just from changing chunk size or overlap. This file covers how to *measure* chunking decisions; for the underlying strategies themselves (structure-aware, semantic, hierarchical), see the sibling `rag-engineer` skill's `chunking-strategies.md`.

## Table of contents
- [Treat it as a grid search](#treat-it-as-a-grid-search)
- [Worked example](#worked-example)
- [Content-aware chunking as a response to a measured problem](#content-aware-chunking-as-a-response-to-a-measured-problem)
- [What not to do](#what-not-to-do)

## Treat it as a grid search

1. Fix everything else (embedding model, retriever, evaluation dataset).
2. Choose a small grid of chunk-size/overlap combinations to test.
3. Re-index the corpus for each configuration.
4. Run the same retrieval evaluation (`retrieval-metrics.md`) against the same question set for each configuration.
5. Compare Recall@k and NDCG@k (or whichever metrics matter for your question shapes) across the grid — don't just eyeball one metric on one configuration and call it done.

## Worked example

| Chunk size | Overlap | Recall@5 | NDCG@5 |
|---|---|---|---|
| 128 tokens | 0 | 0.82 | 0.69 |
| 128 tokens | 64 | 0.88 | 0.75 |
| 256 tokens | 0 | 0.86 | 0.74 |
| 256 tokens | 128 | 0.89 | 0.77 |
| 512 tokens | 0 | 0.80 | 0.72 |
| 512 tokens | 256 | 0.83 | 0.74 |

Read a table like this by row *and* by column: overlap consistently helps at every chunk size here (compare each 0-overlap row to its counterpart), and 256 tokens is the sweet spot for this corpus specifically — not a fact that generalizes to a different document type without re-running the grid.

## Content-aware chunking as a response to a measured problem

If the grid search shows fixed-size chunks splitting related information (a fact separated from the document identity or heading that makes it citable, a table cut mid-row), that's the trigger to move to content-aware chunking rather than tuning the fixed-size grid further:

- Split on natural document boundaries (sections, paragraphs, numbered steps) instead of a raw character/token count.
- Prepend document title and section heading to each chunk's text before embedding, so the embedding — and the eventual citation — carries the identity context even after the chunk is retrieved in isolation.

Re-run the same evaluation dataset after switching strategies; a content-aware chunker is not automatically better; it's a different hypothesis that still needs measuring.

## What not to do

- Don't pick a chunk size from a blog post or another company's numbers — the sweet spot is corpus- and question-shape-dependent, which is exactly what the grid search measures for *this* corpus.
- Don't tune chunking on a handful of eyeballed examples — use the full evaluation dataset (`eval-dataset-construction.md`) so the comparison is a real measurement, not an anecdote.
- Don't declare a chunking change a win from a single re-indexed run without also checking source-survival and citation metrics downstream — a chunking change that improves raw retrieval recall can still hurt the final answer if it interacts badly with context-budget truncation (see the sibling `rag-engineer` skill's `context-assembly-and-citations.md`).
