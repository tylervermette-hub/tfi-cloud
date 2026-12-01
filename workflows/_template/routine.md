# Workflow: <name> (v1, <date>)
Status: Proposed | Built | Tested | Live. Use the label accurately.

## Contract (fill in every line. A blank line is a QA BLOCK.)
- **Purpose:** the business outcome, in one sentence.
- **Trigger:** a schedule (hourly at most), an API call, or a GitHub event. Tyler creates the schedule (D-050).
- **Owner routing:** how Tyler's work and Lauren's work are told apart.
- **Reads:** each source, with its access level (connector read tools, or an integration and its scope).
- **Writes:** the exact pages or files.
- **Platform controls needed:** connectors attached; network allowlist; integration scope; per-tool blocks.
  - If a new control or wider access is needed, this is a **security change**: Tyler approves it, and it gets an independent review.
- **Boundaries:** `policies/boundaries.md`, plus any workflow-specific Never items.
- **Idempotency key:** what makes a repeat run a no-op.
- **Tests:** a synthetic file at `workflows/<name>/test.json`, with two runs, duplicates, injection, and the probes for each control.
- **Done means:** what read-back proves success.
- **Monitoring:** what the monitor checks for this workflow.
- **Documentation:** the Notion SOP page updated (P-018).
- **Acceptance proof(s):** which of the twelve this serves.

## Each run
Numbered steps, ending with the log entry and the failure handling, as in `workflows/booking-prep/routine.md`.
