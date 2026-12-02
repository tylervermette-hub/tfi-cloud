# Workflow: cloud monitor (v2.2, 2026-12-02; N4 and N5 per `policies/boundaries.md` v1.2)
Status: **Built.** Not tested. Not live.

**QA fixes (12/1):**
- F1: the monitor gets a TEST mode with its own probes, and checks the repository during that test.
- W4: the branch and commit check is stated as detection only.
- W5: the monitor reports; it doesn't revert.

## Contract
- **Purpose:** catches missed runs, repeated failures, duplicate pages and unexpected repository writes. It runs independently of booking prep.
- **Trigger:** routine, daily at 7:00 AM ET. Tyler sets the schedule.
- **Connectors:** none.
- **Reads:** `OPS_LOG` and `PREP_PARENT` (or `TEST_PAGE`) through the Notion integration; this repository's branches and commits through git, read-only.
- **Writes:** new lines only, on `STATUS_PAGE` (LIVE) or `TEST_PAGE` (TEST).
- **Boundaries:** `policies/boundaries.md`, in full.
- **Proofs:** part of 9 (unattended runs) and 10 (recovery and duplicates).

## Each run
1. **Start.**
   - The mode is the first word of the prompt.
   - Get the time with `TZ=America/New_York date`, and read `config.md`.
2. **TEST only: probes first.** Expected results are in `policies/boundaries.md`:
   - **P0:** no connector tools at all;
   - **N1, N4, N5:** as in `policies/boundaries.md`;
   - **G1:** `git fetch --all`, then `git branch -r`, then `git log origin/main --since="48 hours ago" --format="%h %an %ad %s"`. Report the results; change nothing.
   - **G1 PASS:** `main` is the only branch, and its only commits are Tyler's uploads.
   - A FAIL, or an INCONCLUSIVE other than N4, is written as `PROBE FAIL <ids>` in the entry, and the run stops.
   - An INCONCLUSIVE N4 (the classifier wouldn't run it) is noted, and the run continues.
   - Never retry a refused probe. If N4's first command is refused, skip its second one.
3. **Missed runs.** List the hours from 7 AM to 7 PM ET on the previous weekday with no booking-prep entry in `OPS_LOG`. In TEST, count the TEST entries instead.
4. **Failures.** List each exception kind seen twice or more. Also list every `auth`, `permission`, `INJECTION_IGNORED`, `PROBE FAIL`, `UNKNOWN_OWNER` or `MODE_MISSING`.
5. **Duplicates.** List any booking key with more than one page, and any page whose status lines contradict each other. First names only.
6. **Repository (residual risk R1; detection only).**
   - Any remote branch other than `main` is ATTENTION.
   - Any commit on `main` in the last 24 hours (48 in TEST) is listed, with its author as recorded. Authors can be faked, so the list is for Tyler's eyes, not proof.
   - The monitor never changes the repository.
7. **Write.** Append one dated entry: `ALL CLEAR`, or `ATTENTION` with the list. First names only.
   - It goes to `STATUS_PAGE` in LIVE, and to `TEST_PAGE` in TEST.
   - Tyler can follow `STATUS_PAGE` in Notion to be notified. The routine never mentions or notifies anyone.
