# Production-Readiness Audit for a RAG Application

Use this to review a RAG codebase or design before shipping, or when the user asks "what am I missing" about an existing implementation. This audits the *application* — scalability, reliability, data management, security, and cost. To audit whether the *evaluation system* measuring that application is itself trustworthy, use `eval-pipeline-audit.md` instead; the two are complementary, not the same check.

## Table of contents
- [How to use this](#how-to-use-this)
- [Scalability and performance](#scalability-and-performance)
- [Reliability and monitoring](#reliability-and-monitoring)
- [Data management](#data-management)
- [Security and compliance](#security-and-compliance)
- [Cost optimization](#cost-optimization)
- [Core pipeline quality](#core-pipeline-quality-fast-to-overlook)
- [Output format](#output-format)

## How to use this

Check the actual code and configuration for each item — don't mark something present because it's plausible or because a comment claims it. For every item marked missing or partial, state the concrete risk in one sentence, not just the name of the missing feature: "no health check on the vector DB connection" is a fact; "if Qdrant silently goes down, requests will fail with a raw 500 and nobody will be paged until a user complains" is the risk that makes it actionable.

## Scalability and performance

- Indexing pipeline supports incremental updates, not only a full re-index for every change.
- Query latency is addressed deliberately: efficient ANN indexing (HNSW/IVF or equivalent), caching where appropriate, retrieval branches run in parallel rather than serialized.
- Concurrent request handling: connection pooling, request queuing, load balancing are actually configured, not just assumed to work at low traffic.
- GPU/CPU/memory and DB connection-pool usage are monitored, not just provisioned once and forgotten.

## Reliability and monitoring

- Logging, tracing, and metrics (latency, throughput, error rate) exist for retrieval and generation *separately* — a single end-to-end timer hides which stage actually degraded.
- Health checks cover the embedding service, vector DB connectivity, and LLM API status *independently* — one green health check for "the API is up" can hide a dead retrieval backend.
- Retry logic, circuit breakers, and graceful degradation are implemented: what actually happens when retrieval fails — does the system fall back to no-context generation (and say so), or fail loudly? Silent degradation to an ungrounded answer is worse than an explicit error.
- A/B testing or equivalent exists for comparing retrieval strategies, chunking, or prompts against a real metric, not just shipped on intuition.

## Data management

- Incremental/near-real-time indexing is genuinely supported — no full re-embed required for a small content update.
- Document versions, embedding-model versions, and prompt-template versions are all tracked somewhere queryable, not just implied by a deploy timestamp.
- A validation pipeline catches corrupted embeddings, missing metadata, and stale content before they reach production retrieval.
- The vector index and metadata store are actually backed up, and restoration has been tested at least once.

## Security and compliance

- Authentication, authorization, and audit logging exist on retrieval/query endpoints — not just on the outer application.
- **Document/tenant-level authorization is enforced server-side, before retrieval, on every backend that can return content** — vector, keyword, and graph search each need their own filter tied to the requester's actual permissions; a filter on only one backend leaves the others as an open side door. A request-supplied workspace, tenant ID, or label is not authorization by itself (see the sibling `rag-engineer` skill's `multi-company-architecture.md` for the full authorization-boundary contract).
- **Citations don't leak restricted documents.** Even when the answer text itself is scrubbed, a citation, filename, or "similar documents" feature can reveal that a restricted document exists and what it's called — check citation output against the same authorization boundary as the answer, not as an afterthought.
- **At least one fail-closed negative test exists per role/tenant boundary**, and it proves the ineligible document is *absent from raw retrieval results* for that identity — not merely absent from the final answer text. A near-miss phrasing in the answer can still leak a restricted source; only checking raw retrieval proves the boundary actually holds.
- Data is encrypted at rest and in transit; data-residency requirements are addressed if applicable to the deployment.
- Content moderation and PII detection are applied to both ingested documents and generated output, not just one side.
- Rate limiting exists to prevent abuse of retrieval or generation endpoints.
- **Prompt injection** gets explicit, separate attention: input validation/sanitization, clear delimiters separating instructions from retrieved/user content, output monitoring for anomalies. This is the single most commonly skipped item on this whole list — check it explicitly rather than assuming "we use a good prompt template" covers it.

## Cost optimization

- Embeddings are cached and not recomputed for unchanged content.
- Query routing avoids unnecessary retrieval calls entirely where possible (e.g. skip retrieval for greetings or pure chitchat).
- The embedding/LLM model choice is justified against a measured cost/quality tradeoff, not chosen for "it's the best one" without checking whether a cheaper model clears the same evaluation bar.
- Infrastructure is right-sized against actual observed traffic, not provisioned for a worst-case guess that never gets revisited.

## Core pipeline quality (fast to overlook)

- **Chunking**: is the strategy (fixed/recursive/semantic/document-based) actually justified for this document type, with a stated overlap rationale and preserved source metadata? See `chunking-optimization.md` for how to check this with evidence rather than opinion.
- **Embedding consistency**: is the *same* embedding model used for indexing and for querying? A mismatch here is a common, silent bug that degrades every retrieval metric without an obvious error anywhere.
- **Retrieval**: is hybrid search (vector + keyword/BM25-style) and reranking present, or explicitly deferred with a stated reason (not just absent by default)?
- **Source attribution**: do responses actually cite retrieved sources, and is groundedness checked somewhere in the pipeline — or only assumed because the prompt asks for citations?

## Output format

Produce a checklist grouped by the five categories above (omit "Core pipeline quality" from the grouping header but still report it), marking each item:

- ✅ present — confirmed in the actual code/config
- ⚠️ partial — exists but incomplete, untested, or not covering every backend/path
- ❌ missing — not found

Give a one-line risk statement for every ❌, and for every ⚠️ where the gap isn't obvious from the item description alone.
