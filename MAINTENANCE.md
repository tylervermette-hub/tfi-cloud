# Self-maintenance model (v1, 2026-12-01). Status: **Proposed, phase 2.**
It is not working yet. Acceptance proof 11 requires one routine enhancement to go through it end to end. Each line marked *verify* gets tested before the pipeline is relied on.

## Principle
- **The repository holds behaviour** (instructions, tests, documentation).
- **The platform settings hold power** (connectors, network, Notion scope, account blocks).

The AI team can change behaviour through the pipeline below. Only Tyler can change power, and that's rare: an owner action with an independent review. So no agent can modify its own security controls, and none of those controls is in the repository.

## The path for a routine change (Tyler's only part is the Merge click in step 6, until amendment c is decided)
1. **Request.** A request is recorded on a "Requests" page under TFI Cloud. It comes from Tyler's words or from the monitor (a failure that needs a fix).
2. **Engineering.**
   - An engineering routine, with **no connectors** and network limited to `api.notion.com`, writes the change on a `claude/` branch.
   - It opens a pull request through GitHub's REST API. That needs GitHub's API host in that routine's own environment, which is an owner action named when the routine is designed. GraphQL isn't available in cloud sessions, so `gh pr` can't be used. *Verify that the Claude GitHub App's access allows this.*
3. **Checks (GitHub Actions).**
   - Structure and contract completeness.
   - A privacy and secret scan: no candidate data, keys or tokens.
   - JSON validity.
   - Cost on GitHub Free: GitHub's docs describe a monthly Actions compute allowance for private repositories (*verify the current figure before relying on it*). These checks are short.
4. **Behaviour test.** The changed workflow runs in TEST mode against its synthetic file. *Verify how a routine runs a pull-request branch.*
5. **Independent review.** A separate review routine, which didn't write the change, checks it against its contract and `policies/boundaries.md`.
6. **Deploy.** When the checks, the TEST run and the review all pass, the pull request is merged. Routines read `main` at each run, so the merge is the deployment, and nothing is installed.
   - **Who merges without Tyler isn't approved yet.** Merging without him needs its own decision amending D-006 and PERMISSIONS §3 (README, proposed amendment c).
   - Until that decision, Tyler's one click on "Merge" is the deployment step.
7. **Verify, roll back and document.**
   - The workflow's next LIVE run is read back as a smoke test.
   - The monitor watches the following days and reports failures. The engineering routine then prepares a revert pull request through the same path. The monitor itself never changes anything.
   - The workflow's Notion SOP page is updated in the same change.

## What still goes to Tyler
- Wider access or a new control: a new connector, host, integration scope or account setting.
- A new schedule.
- An expired sign-in.
- Spending.
- Consequential business decisions.
- Until amendment (c) is decided: the one Merge click per change (step 6).

**Never:** writing or reviewing routine code, templates, documentation or bug fixes. Once amendment (c) is decided, not even the Merge click.

## Honest limits on GitHub Free
- **No branch protection on a private repository**, so GitHub itself won't stop a misbehaving run from pushing to `main`.
- **Mitigations:**
  - the power isn't in the repository;
  - the monitor lists every commit on `main`, for review. Authors can be faked, so the list isn't proof. A revert is prepared through the normal path.
- **GitHub Pro (protected branches)** would turn that detection into prevention. It's optional. It would come to Tyler as a spending decision with its price checked at that time, never assumed.
- **Connectors:** routines include every connector by default (documented), Gmail and Slack among them. How interactive cloud sessions handle connectors isn't verified. Engineering therefore runs as routines with their connectors removed, and each removal is checked by a P0 probe.
