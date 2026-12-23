---
name: pick-up-issue
description: "Pick up a Jira or GitHub issue: read it, check human understanding, assign it, implement it, and open a PR. Update the issue for review using its existing workflow. Use for issue implementation requests, not lookup or planning alone."
---

# Pick up Issue

Complete this sequence for the issue the user selects:
read it, check understanding, assign it, start work, implement, open a PR, and comment with its URL.
Then apply the project's review convention to the PR's actual state.
Delegate task understanding checks to `anti-surrender`.

## Scope and access

- Apply the user's current limits before these defaults. A lookup or planning request permits no Jira or GitHub writes.
- This skill supplies a procedure, not new permissions. Ask before a write if the user's intent is unclear.
- Use available Jira tools and GitHub tools or `gh`. Use browser control when the required operation has no supported tool.
- Keep existing authentication and security controls. Stop at an access blocker; do not change credentials or access policy.
- Leave merging, closing issues, and production deployment outside this procedure unless the user requests them.

## 1. Resolve the issue and repository

Identify the tracker from the issue URL or explicit user context.
Accept a Jira key, GitHub issue URL, or GitHub number when its repository is known.
Resolve a bare issue number against a verified repository. Ask if its repository is ambiguous.
For GitHub, retain the exact hostname, owner, repository, and issue number for every operation.
Confirm that the selected item is an issue rather than a pull request.
The issue repository can differ from the implementation repository; verify both when needed.

Read the issue, acceptance checks, comments, assignee, status, and linked PRs.
For GitHub, also inspect linked Projects and relevant existing status fields when accessible.
Resolve an implied issue from recent context only when there is one clear match.
Ask when the issue, repository, or required scope is unclear.

Read the repository instructions. Confirm the repository through its remote URL, not its folder name.
Use the issue and user context to establish intent before writing a PR description.

Check for an existing branch, worktree, or PR for this issue. Resume suitable work instead of creating duplicates.
If the issue is closed or its PR is merged, confirm that further work is needed before changing state.

Resolve the PR destination once. For an existing PR, read its URL, base repository and branch, and head repository and branch. For new work, use the requested base or the implementation repository's default, and choose a separate issue branch. Carry both repository/branch pairs through implementation, diff review, and PR creation, including when the head is on a fork. If a requested destination conflicts with an existing PR, resolve the conflict before changing its target.

### Resume from the first missing result

On retry, read the current branch and diff, the matching PR and its draft state, and the issue's assignee, workflow status, and comments. Compare these with the last verified result and the work still requested. Enter the workflow at the first missing result. If only tracker updates remain, go straight to section 5. Preserve later workflow stages and existing review work.

After a write times out, reconcile that specific operation. Read the assignment or status, look up the PR by its verified head and base, or search the issue's comments for the canonical PR URL, including later pages. Reuse an equivalent result. Retry an authorized write only after a successful read establishes that it is still missing. If the read fails or the result remains uncertain, report the unresolved step and hold its dependent writes.

### Check understanding before code changes

Give [anti-surrender](../anti-surrender/SKILL.md) the acceptance criteria, constraints, relevant code, prior check state, and any urgency. It owns classification, questions, learning handoffs, and the decision about which actions can proceed. Follow its trivial-change exemption or incident deferral when applicable. During a live incident, a deferred check can permit the fix while the check remains outstanding.
While a check is active, leave the next question to its owner. Keep one question per turn across the skills. On resume, pass changed requirements or code to anti-surrender so it can reuse valid answers.
If `anti-surrender` is unavailable, report the missing skill and pause nontrivial code changes and PR creation.

## 2. Start the issue

For nontrivial work, keep assignment and status changes pending while the first check is pending.
Resolve the authenticated account for the selected tracker when the user says "me".
Do not assume the Git author, Jira account, and GitHub account are the same person.
Assign the issue to that account, unless the user names another assignee.
For GitHub, preserve other assignees unless the user requests their removal.
Verify assignment after the change. Skip assignment when it is already correct.

### Jira

When beginning implementation, discover the workflow transitions and move the issue to In Progress if it is still in a pre-work state.
Use the project's equivalent status when its meaning is clear; otherwise ask.
Verify the resulting status. Skip a transition already complete.

### GitHub

Keep the issue open while work proceeds.
Use the existing Project Status field when the issue belongs to a known workflow.
When beginning implementation from a pre-work state, select an existing In Progress option or a clearly equivalent option. Verify the saved value.
When several Projects apply, use the one established by repository rules or user context.
Ask only when the choice changes a required workflow action and remains unclear.
If no Project or suitable option exists, continue with assignment and the open issue.
Report an inaccessible Project status as unchanged; continue work that does not depend on that update.
Create no Projects, fields, status options, labels, or memberships merely to imitate Jira.

## 3. Implement and check

For new work, fetch the verified base from its remote and branch from that revision.
Reuse a suitable checkout or worktree. Create a new worktree when requested or needed to protect existing changes.
Keep unrelated user changes outside this PR.

Implement the issue's scope. Run the repository's required checks and focused tests.
For dependency removal, check runtime registration, transitive consumers, and security constraints as well as source references.
Record which checks passed, failed, were skipped, or could not run. Preserve any user-approved test limits.

If implementation cannot continue, report the blocker and completed work. Do not claim completion or advance to review.

## 4. Commit and open the PR

For nontrivial work, give anti-surrender the finished diff, verification results, and prior answers. Follow its handoff decision before creating any PR.
Use the recorded outcome for the current diff. `pending` holds PR creation. `complete` or an explicit, recorded `skipped` permits an already authorized PR, including a draft. Report a skip as a skip.
Local tests, local commits, and PR text preparation may continue within existing authorization.
Before creating the PR, confirm that the current diff still matches the checked result.
Return material changes to anti-surrender for reassessment.

Before every commit, check the attribution rules from the repository, the user, and the agent harness.
When these rules require an agent co-author trailer, add the specified trailer once to every agent-created commit.
Preserve existing trailers. Put one blank line before the trailer block.
Leave human commits and existing history unchanged. Verify the final commit message before pushing.

Give [create-pr](../create-pr/SKILL.md) the confirmed intent and canonical issue URL, verified head and base repository/branch pairs, and existing PR URL if known. Include validation results and blockers, the requested or authorized draft state, and anti-surrender's outcome (or trivial exemption) with the revision and any working-tree changes it covered. Follow the repository's PR template.
Explain the issue's intent and material review decisions. Include an accurate check summary.
Use the selected issue as the confirmed reference; avoid asking the user to confirm it again.
For Jira, include exactly one Jira link in the description: this issue's link.
For a subtask, use the subtask link. Omit parent, epic, and other Jira links and keys.
For GitHub, include the selected issue's canonical URL once in the description.
Use a plain reference such as `Refs: <issue URL>` by default.
Use closing keywords or a link that closes the issue on merge only when that behavior is requested.
Apply the same linking rule to new commit messages.

Use create-pr's verified result for the next tracker step. If publication is still pending or verification failed, keep dependent tracker writes pending. When publishing directly, follow the same rules for draft state, live body edits, and read-back.
If required validation is blocked, apply the same check outcomes before creating an authorized draft PR.
State what remains unverified. A draft is not proof that the issue's acceptance checks passed.
Attach the PR to the current chat when the app supports PR attachments.
Verify the PR URL, base, title, description, and draft state after creation.
For Jira, check for an automatic duplicate Jira footer. Remove it once if needed.
Report repeated bot changes instead of retrying indefinitely.

## 5. Comment and prepare review

On the selected issue, look for an equivalent comment containing the verified PR URL. If one is missing, start the new comment with that URL.
Add a short result, draft state, and any pending checks.
If an equivalent PR comment already exists, reuse it or update your own comment when needed.
If there are no comments, this becomes the first comment. Preserve existing comments.
Verify that the saved comment links to the correct PR.

Read the live draft state and validation result before deciding on a transition. Follow the project's documented convention for drafts, including any distinction between drafts open for early review and drafts blocked on validation. Without a convention, keep a draft's current tracker status and record the draft state and blocker, if any, in the linking comment. When the PR becomes ready, resume here, reuse the link, and apply the review transition once.

### Jira

When the PR qualifies for review and its linking comment is verified, move the issue to In Review or the project's equivalent if it has not already reached that stage.
Discover the transition instead of using a stored status ID. Verify the resulting status and assignee.

### GitHub

Keep the issue open; a PR awaiting review does not mean the issue is complete.
When the PR qualifies for review and its linking comment is verified, use an existing In Review Project option if the item has not already reached that stage.
Apply the same Project selection rules used when starting work. Verify the saved value.
If no review option exists, leave the Project status unchanged and report that no review status applies.
Report access failures without inventing a successful transition. Preserve the completed PR and comment.

Disclose any draft state and validation blocker in the comment and final response.

## Completion report

Return the issue link, tracker, assignee, and PR link. State whether the PR is a draft.
Report Jira status, or GitHub issue state and any Project status changed. Include check limits.
If a step failed, name it and stop dependent steps. Use [the timeout recovery scenario](references/timeout-recovery.md) to check the resume behavior.
For a pending understanding check, return the remaining question and completed work; keep PR creation and the tracker review update pending.
