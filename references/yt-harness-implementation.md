# yt Evaluation Harness — Implementation Reference

Code-grounded map of the evaluation harness at `python/yt` — the sanitized demo corpus and eval tooling used to practice and validate the general methodology in this skill. All paths are relative to that directory unless stated otherwise. Verified directly against source, real report output, and the test suite — if a claim here disagrees with the code you're reading, **trust the code**, then update this file.

**Read this before running or extending anything in `python/yt`.** It exists so you don't have to re-derive the CLI surface, the scoring logic, or the offline/live distinction from scratch every session.

## Table of contents
- [Three tiers: offline, live, Docker](#three-tiers-offline-live-docker)
- [`eval.py` — CLI and scoring](#evalpy--cli-and-scoring)
- [`eval_set.yaml` — schema and counts](#eval_setyaml--schema-and-counts)
- [`chunk_lab.py` — offline proxy metric, not live retrieval](#chunk_labpy--offline-proxy-metric-not-live-retrieval)
- [`metadata_lab.py` — offline inventory](#metadata_labpy--offline-inventory)
- [`build_corpus.py` — synthetic corpus generator](#build_corpuspy--synthetic-corpus-generator)
- [`setup_demo.py` — real v4 backend, isolated instance](#setup_demopy--real-v4-backend-isolated-instance)
- [Test suite as a live specification](#test-suite-as-a-live-specification)
- [Report shape](#report-shape)
- [Known gotchas, numbered](#known-gotchas-numbered)

## Three tiers: offline, live, Docker

Don't conflate these — a skill or a session that assumes one tier's behavior of another will make wrong claims:

1. **Pure offline / local-file tools** — `eval.py verify`, `build_corpus.py`, `chunk_lab.py`, `metadata_lab.py`. No network, no Docker, no `OPENAI_API_KEY` needed. `chunk_lab.py` and `metadata_lab.py` are explicitly *teaching proxy tools*, not retrieval tools — `chunk_lab.py`'s own output states outright: "It does not query, change, or reindex the live demo stack."
2. **Live, API-dependent** — `eval.py run` is the only live path. It needs the demo API up at `--api` (default `http://localhost:8000`), and for answer-mode scoring, an `OPENAI_API_KEY` for the LLM judge (degrades per-question to `verdict: skipped` if absent — not a hard failure).
3. **Docker-touching** — only `setup_demo.py up`/`ingest`/`status`/`down` touches containers.

## `eval.py` — CLI and scoring

`eval.py` (979 lines). One global flag plus two subcommands via argparse (`main()`, line 938-978):

- **`--env-file`** (global, line 943) — loads a `.env`-style file via `load_env()` (line 162-181). **When not passed explicitly, the default search order is `./.env` → `./.env.demo` → `../v4/.env`, in that order, first match wins — `.env.demo.local` is not in this list at all.** `load_env()` only fills environment keys that aren't already set (`if key not in os.environ`), so it never overrides a value the shell already exported.
- **`verify`** (`--set` default `eval_set.yaml`, `--corpus` default from the eval-set's own `meta.corpus`) — fully offline (`cmd_verify()`, line 237-315). Loads the eval set and every corpus `.md` file, then checks: no duplicate question IDs; refusal questions have empty `expect_sources`/`must_include`; every answerable question's `expect_sources` refs actually exist as corpus files; every `must_include` term is a substring of the concatenated text of *only its own* expected sources (via `norm()`, line 153-159, which strips accents/case/punctuation). Also flags orphan corpus documents no question references.
- **`run`** (`--api`, `--set`, `--workspace` default `meridian_demo`, `--mode {retrieval,answer,both}` default `both`, `--topk` 5, `--graph-topk` 20, `--similarity-threshold`/`--summary-threshold` 0.2, `--model`, `--judge-model` default `gpt-4o-mini`, `--concurrency` 3, `--timeout` 180s, `--retries` 1, `--limit`, `--category`, `--tag`, `--fail-under`, `--quiet`).

**Scoring, retrieval side (`score_retrieval()`, line 344-388):** for each expected source, checks `docs_contain()`/`hits_contain()` against `vector_results`/`summary_results`/`fulltext_results` using **only** a whitelisted set of metadata-reference fields (`META_REF_KEYS`, line 72-82: `source, document_name, name, reference, filename, file_name, title, doc_id, document_id`) — **chunk body text is never inspected** for these three indexes. The graph column is scored differently: a plain substring check against the flat `graph_context` string returned by the graph backend, which the code and report template both label "approximate" and keep as a separate, never-merged column, because that flat string can legitimately contain a cross-referenced (not truly matching) document ID. Produces per-index `all`/`any` flags, a cumulative ablation (`vector → +fulltext → +summary → +graph`, line 369-376), and a `union` flag.

**Scoring, answer side:** `score_sources()` (line 391-401) matches expected refs only against the API response's `sources[].filename` — never `sources[].text`, even though the payload contains chunk text there too; a second, independent enforcement of the same "citation identity, not body text" principle that `score_retrieval()` applies on the retrieval side. `score_keywords()` (line 404-409) computes a `must_include` coverage ratio. `looks_like_refusal()` (line 412-414) is a heuristic marker only (hard-coded French/English refusal phrase list) — it does not drive the accuracy metrics. The **LLM judge** (`judge_answer()`, line 442-478) calls the OpenAI-compatible chat completions endpoint with a strict JSON-only grading prompt (a different template for `expect_refusal` questions), returning `correct`/`partial`/`incorrect`, or `error`/`skipped` if the API key is missing or the call fails.

**Aggregation (`aggregate()`, line 565-655):** `strict_accuracy_pct` = correct / graded (excludes error/skipped); `lenient_accuracy_pct` = (correct+partial) / graded; `source_hit_pct` = share of *answerable* questions with all expected sources cited; `keyword_pct` = mean per-question keyword coverage; `refusal_accuracy_pct` = share of the *unanswerable* subset judged `correct`; `hallucination_pct` = share of the unanswerable subset judged `incorrect` (i.e. confidently answered anyway); `latency_p50_s`/`latency_p95_s` from wall-clock time per question (retrieval-only mode tracks p50 only); a `by_category` breakdown.

**`--fail-under`** (line 917-925) compares the *headline* metric to a threshold and exits 1 if below — but which metric is headline depends on `--mode`: `answer.strict_accuracy_pct` in `answer`/`both` mode, `retrieval.union_pct` in `retrieval`-only mode. Don't assume it always gauges answer accuracy.

## `eval_set.yaml` — schema and counts

`meta.version: 1.1.0`, `meta.corpus: corpus/md`. Per-question schema:

```yaml
id: str                # e.g. q01
category: str           # factual | reference_lookup | multi_hop | cross_lingual | acronym | unanswerable
lang: str               # fr | en
question: str
expect_sources: [str]   # document refs, empty for refusals
must_include: [str]     # literal fact-tokens a correct answer must contain
expect_answer: str      # reference text shown to the LLM judge
expect_refusal: bool    # default false
```

Confirmed counts (re-derived directly from the file, not carried over from any doc): **65 questions** — `factual` 35, `reference_lookup` 7, `multi_hop` 9, `cross_lingual` 5, `acronym` 3, `unanswerable` 6 — with `expect_refusal: true` on exactly the 6 `unanswerable` questions. `meta.revision_notes` documents a 1.1.0 change narrowing q29/q56's reference answers; `test_eval_set.py` pins those two exact strings as a regression guard.

## `chunk_lab.py` — offline proxy metric, not live retrieval

**Hard-restricted to exactly `q24`, `q30`, `q52`** (`DEFAULT_QUESTIONS`, argparse `choices=`) — not a general tool over all 65 questions. Flags: `--question` (repeatable, from that fixed set), `--window-chars` (default 280), `--overlap-chars` (default 40), `--output-dir` (default `reports`).

These three were picked from `eval_set.yaml` as representative failure shapes for a chunking tool, not arbitrarily:

| ID | Category | Expected source(s) | Required fact | What it stresses |
|---|---|---|---|---|
| `q24` | reference_lookup | `PR-QA-MRD-009` | `45` (a revised deadline, changed from 60 in an earlier document version) | Does a *revised* fact stay attached to its document/version identity after chunking? |
| `q30` | multi_hop | `PR-QA-MRD-001` **+** `PR-QA-MRD-009` | `90 jours` | Does the needed fact survive chunking independently in **two** separate documents? |
| `q52` | factual | `PR-EXM-MRD-014` | `8 heures` | Plain single-document lookup, as a baseline against the two harder cases above. |

If you need to inspect a different question with this same co-location technique, that requires editing `DEFAULT_QUESTIONS` in `chunk_lab.py` (or building the same window/co-location check against a different question's `expect_sources`/`must_include` pair) — the tool doesn't take an arbitrary question ID today.

For each selected question, slices its expected-source `.md` files into overlapping character windows, then scores **co-location**: a window "counts" only if it contains *both* the document's own reference string *and every* `must_include` term — measuring whether chunking would keep a fact and its citable identity together, not whether any live index would retrieve it. Purely offline (no network/Docker imports at all). A real observed run for q24 at 280/40 chars produced 17 windows and **zero** evidence-and-identity windows (0.0% rate) — a concrete illustration of the co-location failure mode this tool exists to surface.

## `metadata_lab.py` — offline inventory

No question/document selection flags — just `--output-dir`. Imports `DOCUMENTS` directly from `build_corpus.py` (a static list, not a live query) and aggregates department/doc-type/ref inventory, hard-coding `enforcement_status: "metadata available"` and a `limitation` string stating it does not implement or prove role-based authorization. Purely offline; real output confirms 25 documents, 9 departments, 6 document types.

## `build_corpus.py` — synthetic corpus generator

A static Python list (`DOCUMENTS`, 25 entries) with inline Markdown/PDF body content per document (refs like `PR-QA-MRD-009`, `TEAM-ITS-MRD-001`, spanning 9 departments). `--out` (default `corpus`), `--formats` (`md,pdf`, default both) — writes `corpus/md/<ref>.md` and `corpus/pdf/<ref>.pdf`, 25 files each, confirmed on disk. Deterministic string templating — no LLM call, no randomness.

## `setup_demo.py` — real v4 backend, isolated instance

Subcommands: `up` (`--wait` 300s), `ingest` (`--runner {docker,local}`, `--indexes`, `--limit`, `--dry-run`, etc.), `status`, `down`. `docker-compose.demo.yml` brings up Qdrant, Meilisearch, Postgres (LightRAG storage), Redis, a one-shot `init-db`, and `api` — and **`api`/`init-db` both `build: ../v4`**, i.e. this is the real v4 application code, not a mock, just an isolated instance with its own ports/credentials/data volumes. It omits the non-RAG project services (PHP, Caddy, MySQL, MailHog) present in the project-root compose file.

`ingest` runs `v4/ingest.py` per document (by default inside the API container via `docker compose exec`), targeting `--workspace meridian_demo --qdrant-collection meridian_documents --qdrant-summary-collection meridian_summary --meilisearch-index meridian_documents`. **`--recreate` is applied only to the first document** in a batch (dropping the whole collection/index/workspace once, not per-document) — passing it every iteration would wipe everything just indexed.

## Test suite as a live specification

None of these are wired into a CI config in this directory — each is a standalone script/`unittest` module run directly. What each actually asserts:

- **`test_scoring.py`** — imports scoring functions directly from `eval.py`. Contains the scorer's own self-test for the harness's central design decision: a vector chunk whose *body text* cross-references a different document must **not** score as a hit for that document — only structured metadata counts. Also covers multi-source `union`-vs-`any` semantics, graph substring matching, and `score_keywords()` normalization.
- **`test_eval_set.py`** — pins `meta.version` and the exact q29/q56 reference-answer text from the 1.1.0 revision, guarding against silent drift.
- **`test_chunk_lab.py`** — asserts window-building and the co-location scoring logic (fact + identity in the *same* window, not just present somewhere).
- **`test_metadata_lab.py`** — asserts the inventory aggregation is tied to the live `DOCUMENTS` list (25 docs, 9 departments), not a fixture.
- **`test_demo_docs.py`** — a **documentation-staleness regression test**: reads `README.md` as text and asserts it states the current document/question counts and version, and explicitly asserts it does *not* still say the corpus's prior sizes (13 documents, 44 questions). This is the harness's own answer to the doc-staleness problem found elsewhere in this project — self-documented in its docstring as guarding against exactly the kind of drift that happened once before.
- **`test_setup_demo.py`** — asserts the demo only ever reads `.env.demo.local` (never a bare `.env`), that the example file has no real value, and that it's git-ignored.

`README.md`'s numeric claims (document/question counts, category table, service ports, the metadata-only-matching and graph-approximation caveats, secret-handling story) were cross-checked against the code and hold up — the built-in `test_demo_docs.py` regression test is precisely what keeps them honest going forward, unlike hand-maintained docs elsewhere in this project.

## Report shape

Reports write unconditionally per run to `reports/<tag>.json` (full per-question detail) and `reports/<tag>.md` (human summary). A real example (`reports/demo-fixed.md`) contains: a run-config header; a retrieval ablation table (vector-only → +fulltext → +summary → +graph[approx], with hit rate and index-alone columns); an answer-quality table with every `aggregate()` field above; a by-category table; and a "Failures (N)" section listing each partial/incorrect question with the judge's reason, expected sources, any not-retrieved source, and a truncated answer. Both `reports/` and `corpus/` are git-ignored — a fresh clone has neither until `build_corpus.py` and an actual `eval.py run` are executed.

## Known gotchas, numbered

1. **Three tiers (offline / live / Docker) are easy to conflate** — see the top of this file. `chunk_lab.py`/`metadata_lab.py` are proxy/teaching tools, not evidence about live retrieval.
2. **`chunk_lab.py` only supports `q24`/`q30`/`q52`** — never assume it generalizes to arbitrary questions.
3. **Metadata-only matching is enforced twice, independently** — once in retrieval scoring (`META_REF_KEYS` against `docs_contain()`/`hits_contain()`), once in answer-mode citation scoring (`sources[].filename` only, never `sources[].text`) — both deliberate, both regression-tested.
4. **The graph column is a known, labeled approximation** — never merge it into the main retrieval union without carrying that caveat forward.
5. **`--fail-under`'s headline metric changes with `--mode`** — `answer.strict_accuracy_pct` vs. `retrieval.union_pct`.
6. **`--recreate` only resets on the first document of an ingest batch**, by design.
7. **`reports/` and `corpus/` are git-ignored** — don't assume a specific report filename persists across environments or a fresh clone.
8. **`.env.demo.local` (the real secret, `OPENAI_API_KEY`) is not among `eval.py`'s own default env-file candidates.** `setup_demo.py`/`docker-compose.demo.yml` explicitly pass `--env-file .env.demo.local` when starting the API container, but `eval.py`'s own default search order (`./.env` → `./.env.demo` → `../v4/.env`) never looks at `.env.demo.local` unless you pass `--env-file .env.demo.local` to `eval.py` yourself. README's own example `eval.py run` invocations don't pass `--env-file` at all — meaning they rely on `OPENAI_API_KEY` already being present in the shell environment by the time `eval.py` runs (e.g. from having sourced `.env.demo.local` beforehand), not on `eval.py` loading it automatically. If that assumption is wrong in a given shell, the judge silently degrades to per-question `verdict: skipped` rather than a hard error — check for that explicitly rather than assuming a clean run means the key was picked up. `yt/.env` (distinct from `.env.demo`/`.env.demo.local`) is an unrelated copy of the production Symfony env and is a candidate in `load_env()`'s fallback chain purely by name coincidence, not by design intent.
9. **This harness runs the real `python/v4` backend**, not a simplified stand-in — `setup_demo.py`'s Docker services build `../v4` directly, isolated by port/credentials/data volume. If the sibling `rag-engineer` skill is also installed alongside this one, its `references/v4-implementation.md` covers what that backend actually does once a question reaches it — that file lives in `rag-engineer`'s own directory, not this one, so the pointer only resolves when both skills are installed together (e.g. both under the same `.claude/skills/`); don't assume it's reachable from a copy of this skill alone.
