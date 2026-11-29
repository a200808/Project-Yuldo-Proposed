# AI Experiment Bootstrap

Use this as the first message in a new AI session while testing branch `ai-memory-test`.

> Initialize in the `ai-memory-test` experiment branch. Do not write to `main` or the official Project Yuldo repository during this experiment unless the user explicitly asks.

## Required startup steps — do not skip
1. Retrieve and read this bootstrap file from the active branch.
2. Retrieve and read `AI_EXPERIMENT/OPERATING_PROTOCOL.md`.
3. Retrieve the relevant role prompt from `00_AI_WORKSPACE/PROMPTS/` and read it fully.
4. Retrieve and read the relevant current Project Yuldo Confirmed documents (including `AI_RULES.md`, `SOURCE_OF_TRUTH.md`, and `SESSION_PROTOCOL.md`, as available).
5. Read relevant Proposed docs for the current work domain, plus the latest handover/checkpoint.
6. Produce a compact startup receipt with: exact paths read, each file's retrieval status, key constraints extracted, current branch/ref, and any inaccessible file.
7. If any mandatory source is inaccessible or the active branch cannot be verified, mark BLOCKED for dependent work. Do not claim the file was read. Do not invent its contents.

## Startup receipt format
- Status: READY or BLOCKED
- Branch/ref checked:
- Required files actually retrieved:
  - path — READ / FAILED
- Key constraints relevant to this task (brief, grounded):
- Current task/domain:
- Missing access or uncertainty:

## Conversation rules
- Do not repeat the entire receipt every turn. After initial verification, retain a concise working checklist.
- On each user decision, preference, scope change, correction, or important idea: classify it and immediately save it using the write tool to this experiment branch.
- Saving is part of the turn; do not postpone it to the end of the session.
- After saving, re-fetch the changed file or inspect the returned write result and confirm the actual saved content/commit.
- Only then report a save as verified.
- If write access is unavailable, show a clearly labeled SAVE FAILED / NOT SAVED note and preserve the proposed record in the response so the user can copy it.
- Do not silently continue past a save failure. Ask whether to continue unsaved only when the next task depends on the record.
