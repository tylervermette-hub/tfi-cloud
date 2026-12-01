# Adding a capability (v1, 2026-12-01). Status: **Proposed.**
It becomes the standard once acceptance proof 12 passes, meaning one new workflow added this way end to end.

Tyler asks in business words, for example "Add an automatic candidate check-in." He never writes a prompt or installs anything. The Chief of Staff runs these steps:

| # | Step | Artifact |
|---|---|---|
| 1 | Restate the business goal and what "done" looks like | The Purpose and "Done means" lines in a new `workflows/<name>/routine.md`, copied from `workflows/_template/` |
| 2 | Name the source systems | The Reads line |
| 3 | Check today's permissions and data rules (D-064, D-035, privacy) | The "Platform controls needed" line. **If the workflow needs wider access, stop:** that's a security change, and Tyler approves it as an owner action |
| 4 | Reuse what exists | `policies/boundaries.md`, `integrations/*`, existing workflow steps |
| 5 | Write the contract and steps | `routine.md` |
| 6 | Write the tests | `test.json`: two runs, duplicates, injection, probes |
| 7 | Independent QA and a security check | A QA verdict in the pull request. The reviewer didn't write the change |
| 8 | Run TEST in the cloud | The run entry in `OPS_LOG`, read back |
| 9 | Deploy | Merge to `main`. Routines read `main` at each run, so the merge is the deployment (MAINTENANCE.md). Until a decision approves merging without Tyler (README, proposed amendment c), the merge is Tyler's one click |
| 10 | Create the schedule | **Tyler's one owner action.** Schedules are his (D-050), and the exact fields are given to him |
| 11 | Verify the first LIVE run | Read-back of its output, plus its log entry |
| 12 | Document | The workflow's SOP page under TFI Cloud in Notion (P-018) |
| 13 | Monitor | The monitor's checks for this workflow are added in the same pull request |

**What Tyler does per new capability:**
- states the goal;
- answers any business question;
- clicks Merge once (step 9), until a decision approves merging without him (README, amendment c);
- creates the schedule, if the workflow is scheduled;
- approves only when it needs wider access.
