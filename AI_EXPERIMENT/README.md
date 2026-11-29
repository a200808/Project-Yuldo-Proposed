# AI Memory & Compliance Experiment

- Branch: `ai-memory-test`
- Base: `main`
- Status: EXPERIMENTAL — not official workflow
- Goal: test whether AI reliably reads required files, captures decisions immediately, and verifies GitHub writes.

## Entry point
Start every new AI session by sending the contents/instruction in `BOOTSTRAP.md`. The AI must retrieve the required files itself and report READY or BLOCKED with evidence.

## Experimental structure
- `BOOTSTRAP.md`: session entry and read-verification gate.
- `OPERATING_PROTOCOL.md`: working behavior, decision capture, save verification, conflict handling.
- `DECISION_LOG_TEMPLATE.md`: consistent decision record format.
- `TEST_PLAN.md`: user-led test scenarios and pass criteria.

## Operating principle
Do not rely on conversational memory. Treat repository files as durable project state. Do not claim a read or write occurred without the tool result confirming it.

## Important limitation
This is a prompt-and-workflow experiment, not a technical enforcement mechanism. The AI may still fail to follow it. The test should measure actual behavior, not trust self-reports.
