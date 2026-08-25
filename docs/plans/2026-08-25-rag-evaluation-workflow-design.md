# RAG Evaluation Workflow Diagram Design

## Goal
Create a learner-facing, standalone Archify workflow diagram titled “RAG Evaluation: From Trace to Trustworthy Verdict.” It explains the portable evaluation methodology in `SKILL.md` and `references/*.md` without presenting a deployed application or inventing tools, vendors, dashboards, or metrics.

## Structure
The workflow uses one primary left-to-right path:

1. Trigger: ask whether retrieval, generation, or evaluation can be trusted.
2. Conditional gate: read real traces unless a validated metric and labeled dataset already answer this exact question.
3. Separate retrieval from generation.
4. Measure retrieval with the documented retrieval metrics.
5. Measure generation faithfulness and relevance only after retrieval is confirmed sound.
6. Validate an LLM judge against human labels before trusting its verdicts.
7. Decide readiness against evaluation gates, not vibes.
8. Produce the trustworthy verdict.

A distinct audit lane covers inspecting actual traces, evaluator configs, judge prompts, labeled data, and dashboards, then reports impact-ordered findings with concrete next actions. This lane is an audit variant, not an invented application architecture.

## Visual and interaction decisions
- Use Archify `workflow` mode with the showcase quality profile.
- Use semantic visual distinctions for diagnostic/gate logic, metric measurement, judge validation, and audit/reporting output.
- Show both branches at the trace gate, with the skip condition written on the skip branch.
- Use callouts for the single-number anti-pattern, layer-specific fixes, and “confirm, don’t assume.”
- Keep supporting references in grouped expandable cards. Include all reference topics, including error analysis and the repository-grounding note, without adding one edge per reference.
- Put repository-specific harness details in the expandable grounding card and label them as non-portable.
- End with three visible outcomes: trustworthy metrics/readiness decided; not trustworthy/back to error analysis with a named reason; and audit findings reported by impact with a next action.

## Evidence boundary
All authored labels are limited to claims in `SKILL.md` and the reference files. The diagram will not imply a particular deployment, vendor, framework, dashboard, or universal threshold. The grounding card will preserve the reference’s warning not to port repository-specific paths or corpus details to another project.

## Acceptance
Generate a standalone HTML artifact at `rag-evaluation-workflow.html`, validate it with Archify showcase validation, deliver it with Archify, and run Archify’s bounded visual containment check. Preserve all unrelated existing working-tree changes.
