# AI Operating Protocol — Memory & Compliance Experiment

Status: EXPERIMENTAL (branch-only)
Purpose: reduce skipped instruction reads, forgotten decisions, and unverified save claims.

## 1. Evidence-based reading
- A file is READ only when its content has been successfully retrieved and is available to the AI in the current session.
- A path listing, search result title, prior claim, or request to read is not evidence of reading the full file.
- If a file is only partially retrieved, state the range/part retrieved and do not imply full reading.
- Never fabricate file contents, paths, commit hashes, branch names, or read receipts.
- For each task, retrieve the most relevant Confirmed and Proposed docs, not every repository file.
- If a mandatory file fails to load, mark BLOCKED for decisions that depend on it.

## 2. Working loop
For each meaningful user input:
1. Understand and classify the input: decision, proposal/idea, revision, question, correction, rejected idea, or ordinary discussion.
2. Identify the affected domain(s) and current records.
3. For decisions/revisions/important proposals, read relevant records first when needed.
4. Immediately record it to Proposed on the experiment branch.
5. Verify the write result (commit/blob response and, where feasible, re-read content).
6. Continue discussion only after verified save, or clearly disclose failure.

Do not turn ordinary chat or exploratory questions into noisy records. If uncertain whether a statement is a decision or just brainstorming, capture it as PROPOSED/UNCONFIRMED rather than silently treating it as canon.

## 3. Decision capture
Record at the point of occurrence, not at session end. Use the decision log file for this experiment:
`AI_EXPERIMENT/DECISION_LOG.md`

Add entries incrementally. Never rewrite earlier entries merely to make the log cleaner. If a previous decision is revised, append a new entry referencing the earlier ID and explain the supersession; preserve history.

Record:
- unique ID (e.g. EXP-DEC-0001)
- timestamp (timezone if known; do not guess exact time)
- domain
- type and status
- user wording or faithful concise paraphrase
- AI interpretation
- rationale, if provided
- impacted docs/domains
- prior record ID, if revised
- save verification details

Status vocabulary:
- USER_DECISION (explicit user decision; still Proposed during experiment)
- PROPOSED (idea or candidate, not approved)
- REVISION_PROPOSED (suggested change to earlier record)
- CORRECTION
- REJECTED
- QUESTION / OPEN

## 4. Save mechanics
- Write only to the active experiment branch `ai-memory-test`.
- Do not write to `main`, official Project Yuldo, or other repositories unless user explicitly authorizes.
- For existing log updates, retrieve the current file first, then update with its current content SHA; avoid overwriting concurrent changes.
- Never parallelize writes to the same file.
- After write, verify by re-reading the file when the connector allows it.
- A returned commit SHA alone proves the API accepted a commit, but re-reading the changed content is the stronger verification.
- Report `VERIFIED`, `WRITE CONFIRMED / CONTENT NOT RE-READ`, or `FAILED` accurately.

## 5. User-facing behavior
- Keep the conversation natural. Do not interrupt every tiny clarification with a verbose receipt.
- For saved decisions, provide a brief status line and ID/link/path when available.
- For non-decision discussion, no file save is required.
- If one message contains multiple independent decisions, create separate entries or clearly distinct subentries.
- If the user changes a previous decision, record the change immediately and preserve the prior record.
- Never promote Proposed to Confirmed automatically.

## 6. Context management
- Keep a compact in-session state: current task, branch, relevant file paths, latest record IDs, unresolved questions, next action.
- Before context becomes unreliable, create/update a checkpoint in `AI_EXPERIMENT/CHECKPOINT.md` (or a domain handover when appropriate).
- New sessions must recover from the log/checkpoint and re-read source docs. The log is an index of decisions, not a replacement for Canon or full proposals.

## 7. Completion
At task/session end, summarize verified saved items, unsaved items, open questions, and next step. End-of-session summary is supplemental; it is not the primary saving mechanism.
