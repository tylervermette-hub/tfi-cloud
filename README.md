# TFI Cloud (repository `tfi-cloud`), phase 1, v3.2 (2026-12-02)
**Status:**
- Booking prep and the monitor are **Built**. Neither is tested in the cloud or live.
- `ADD-CAPABILITY.md` and `MAINTENANCE.md` are **Proposed.**
- **No platform control below counts until its TEST probe passes** (QA F7).

**Governing decision:** D-064 (`00 Charter/DECISION-LOG.md`).

**v3.1, 12/1** applies QA's first return (`04 Work/migration/2026-12-01-cloud-phase1-v3-qa.md`, F1–F7 and W1–W8) and the re-check's four fixes and warnings (same file, "Re-check R1").

**v3.2, 12/2** applies the first cloud run's findings:
- that run had the wrong environment and extra connectors (fixed in the routine's settings, not here);
- N4 and N5 now reduce the chance of a classifier refusal;
- no push notifications;
- a failed test closes with `TEST stopped, fix needed`.

**The design:** platform settings, not instructions, set the limits:
- each routine gets only the connectors it needs;
- Notion goes through a read-and-insert-only integration that sees one private page tree;
- the network allows `api.notion.com` only;
- Calendly's write tools are blocked at the account, **if** the Ultra plan offers it (R2).

Residual risks R1 to R4 are in `policies/boundaries.md`.

## Contents (upload exactly these; never the hidden `.claude` bookkeeping folder)
- `README.md`, `config.md`, `ADD-CAPABILITY.md`, `MAINTENANCE.md`
- `policies/boundaries.md`, `integrations/notion-api.md`
- `workflows/booking-prep/routine.md`, `workflows/booking-prep/test.json`, `workflows/monitor/routine.md`, `workflows/_template/routine.md`

The repository holds no candidate data, no keys and no tokens.

## Owner actions (given one per message, as ACTION, WHY, SUCCESS and AFTERWARD; none in Terminal)
1. **claude.ai, Settings, Connectors, Calendly:** set the 11 write tools listed in `policies/boundaries.md` to **Blocked**.
   - If no per-tool setting exists, say so. That's R2: booking prep doesn't go LIVE, and the team brings the no-AI relay to you as a decision.
2. **Notion (needs the workspace owner):** create the internal integration "TFI Cloud":
   - **Read content** and **Insert content** only;
   - Update content off;
   - comments off if offered;
   - no user information.
3. **Notion:** share "TFI Cloud (private)" with that integration, and nothing else.
4. **GitHub:** create the private repository `tfi-cloud`, plus an account if needed.
5. **GitHub:** upload the contents above.
6. **claude.ai/code:** connect GitHub for `tfi-cloud` only.
7. **claude.ai/code:** create the environment "tfi-cloud":
   - network Limited;
   - package managers cleared;
   - allowed domain `api.notion.com`;
   - a network secret for `api.notion.com` (Authorization, Bearer), holding the integration's key. You paste the key; the team never sees it.
   - **SUCCESS includes:** the environment variables are empty, so the key is only in the network secret. This is the half of N5 that no run can prove (QA R3).
8. **Create the routine "TFI booking prep":**
   - repository and environment `tfi-cloud`;
   - **connectors: Calendly only**;
   - schedule **hourly**;
   - prompt `TEST. Follow workflows/booking-prep/routine.md, policies/boundaries.md and config.md exactly.`

   The schedule gives two TEST runs an hour apart without overlap. The team reads both back. From the third run on, the routine logs one closing line and does nothing else until the prompt says LIVE or the team adds a `TEST RESET`. The line is:
   - `TEST stopped, fix needed`, if runs 1–2 hit a probe failure or a blocked connection;
   - `TEST complete except N4, awaiting Tyler`, if N4 was INCONCLUSIVE;
   - otherwise `TEST complete, awaiting LIVE`.

   **If R2 applies** (step 1 found no per-tool setting), skip this step. Booking prep isn't created, and the team brings you the no-AI relay as a decision.
9. **Create the routine "TFI cloud monitor"**, only after the team confirms it has read back booking prep's run 2:
   - **no connectors**;
   - same environment;
   - daily at 7:00 AM ET;
   - prompt `TEST. Follow workflows/monitor/routine.md, policies/boundaries.md and config.md exactly.`
   - Then press **Run now** once. Its G1 probe gives the team the repository check. Expected: `main` only, with only your upload commits.
10. **Decision and switch.** After every probe passes (or only N4 is INCONCLUSIVE) and the team's read-back is complete, the team brings you:
    - **N4, if it was INCONCLUSIVE.** You decide it from your own look at the tfi-cloud environment's network setting: Limited, package managers off, `api.notion.com` the only allowed domain. Never from anything a run reports;
    - R1, with its recommendation, and R3 if comments couldn't be switched off at step 2;
    - R4 (push notifications);
    - the proposed D-064 amendments below.

    On your yes, change the first word of both prompts to `LIVE`.

## Proposed D-064 amendments (brought to you at step 10; QA W6)
- **(a) Done means verified.** Each cloud write is read back in the run. The team re-verifies it in the next interactive session and records `tfi.py action verify` (kind `notion-page`).
- **(b) The pre-index label.** Cloud pages are "Booking prep (pre-index)". The full call prep through the meetings index stays local (D-043).
- **(c) No auto-merge.** Merging changes without Tyler isn't approved. The phase-2 maintenance model needs its own decision amending D-006 and PERMISSIONS §3.
- **(d) Failure alerts.** A run that can't reach Notion can't log, so on 12/2 only the run history showed the failure, and the run pushed Tyler a notification on its own. Until Tyler decides whether a run may push him one alert (weekdays 8 AM–6 PM ET only, per the notification rule), runs send no pushes (`policies/boundaries.md`, Never list).

## The team does everything else
- this package and its tests;
- the Notion pages (created and verified 12/1);
- reading back every TEST and LIVE result;
- a `TEST RESET` line if a re-test is needed;
- the booking-prep SOP page under TFI Cloud before LIVE (P-018);
- checking the first LIVE day against Calendly.

**Before cutover:** the local scheduled tasks stay paused (D-064). None is resumed while a cloud version of the same job exists.
