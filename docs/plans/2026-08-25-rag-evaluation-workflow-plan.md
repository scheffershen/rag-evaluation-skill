# RAG Evaluation Workflow Diagram Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build and validate a standalone Archify workflow diagram teaching the repository’s portable RAG evaluation methodology from trace inspection to a defensible verdict.

**Architecture:** Author one fresh Archify `workflow` JSON specification with a clear main rail, a conditional trace gate, a separate audit lane, grouped expandable reference cards, callouts, and terminal outcomes. Deliver that specification through Archify into a self-contained HTML file, then run the bounded visual containment check without modifying the delivered artifact.

**Tech Stack:** JSON, Archify CLI, inline-SVG standalone HTML, Node.js, Chrome/Chromium visual check.

---

### Task 1: Author the workflow specification

**Files:**
- Create: `rag-evaluation-workflow.json`

**Step 1: Read the matching Archify schema and workflow example**

Run:
```bash
node -e "console.log('Use the checked-in Archify workflow schema and example before authoring.')"
```

Expected: The schema and example are inspected for field shape; no repository facts are copied from the example.

**Step 2: Write the candidate JSON**

Include stable IDs for the trigger, conditional trace gate, both gate branches, layer separation, retrieval measurement, generation measurement, judge validation, readiness decision, audit lane, callouts, grouped supporting cards, and terminal outcomes. Keep labels concise and ground every metric or file name in the inspected skill files.

**Step 3: Validate the candidate**

Run:
```bash
node /home/yishen/.agents/skills/archify/bin/archify.mjs validate workflow rag-evaluation-workflow.json --quality showcase --json
```

Expected: Showcase validation reports all artifact checks, zero composition errors, and zero warnings.

---

### Task 2: Deliver the standalone HTML

**Files:**
- Create: `rag-evaluation-workflow.html`

**Step 1: Deliver the validated specification**

Run:
```bash
node /home/yishen/.agents/skills/archify/bin/archify.mjs deliver workflow rag-evaluation-workflow.json rag-evaluation-workflow.html --quality showcase --json
```

Expected: Exit 0 with specification and artifact hashes/byte counts.

**Step 2: Confirm the artifact exists**

Run:
```bash
wc -c rag-evaluation-workflow.json rag-evaluation-workflow.html
```

Expected: Both files exist and have non-zero byte counts.

---

### Task 3: Run bounded visual verification

**Files:**
- Read-only verification of: `rag-evaluation-workflow.html`

**Step 1: Run Archify visual containment checks**

Run:
```bash
node /home/yishen/.agents/skills/archify/bin/archify.mjs visual-check rag-evaluation-workflow.html --json
```

Expected: Exit 0 if Chrome/Chromium is available and all checked desktop viewports contain the artifact; otherwise report the exact skipped or failing condition without claiming visual success.

**Step 2: Inspect the generated receipt**

Check the reported containment sizes and screenshot/contact-sheet paths. Do not edit the delivered HTML after delivery; if composition repair is needed, return to Task 1, change only the diagnosed specification issue, revalidate, redeliver, and rerun visual verification.
