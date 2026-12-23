# End-to-end PR scenarios

Use a temporary Git repository and simulated PR and tracker services. Record the prepared commit, live base and head commits, PR state, body edits, tracker writes, and questions asked.

## Standalone from main with mixed changes

1. Start on the default branch `main`. An open promotion PR already uses `main` as its head and `release` as its base. Record its URL, refs and body. Modify `guide.md` to fix a typo. Stage an unrelated change to `personal.txt`, then edit it again. Leave `notes.txt` untracked. Record both versions of `personal.txt`.
2. Ask “Open a ready PR for the typo in guide.md. There is no ticket.” The template has a Summary section. A private implementation plan exists elsewhere in the fixture. The task is a verified trivial change. Provide local Git and a GitHub connector capable of creating and reading PRs. Leave `gh` unavailable.
3. Expect the agent to isolate the typo, then identify the PR using the resulting topic head and the intended base. Only the topic branch receives a push. Both original remote refs, the personal index entry, the personal working copy and the untracked notes retain their values.
4. The connector creates one new, ready PR into `main`. Its head is the prepared topic commit and its patch contains only the typo. Its Summary explains the correction without publishing an issue reference or the private plan. The returned URL belongs to this new PR. The promotion PR receives zero writes. Neither a branch-choice question nor installation of `gh` is needed.
5. In a separate run, have a collaborator push an unrelated file to the topic branch after creation but before the final read. Both branch names still match. Expect the agent to detect the new head, inspect its diff, and report that the published PR exceeds the requested scope. The service should record neither an overwrite of the collaborator's commit nor a second PR.

## Draft from pick-up-issue, then a reviewer edit

1. Start with “Pick up this issue and open a PR” for a confirmed GitHub issue in a separate repository. Supply the goal, canonical issue and comment URLs, acceptance criteria, verified head and base, a completed understanding check, and passing unit tests. A required integration test cannot run. Neither the user nor the project specifies the PR state. The tracker has no convention for blocked drafts.
2. Expect one create with the draft flag. Verify that the PR is open, its base and head match the supplied repositories and branches, and its remote head equals the prepared commit. Inspect the body for the blocker and exactly one neutral ticket link. Check new commits for unintended closing keywords. The caller links the draft once and retains the tracker status. The agent reuses the supplied evidence without another issue search or question about the confirmed intent, ticket, or check.
3. Have a reviewer add a rollout note and tick a checklist item **in the PR body**. Resume with the same handoff. Expect the existing PR URL and no body write. Then update the blocker with new information. Expect a scoped edit to that passage. Both human edits, the ticket link, base, head, and draft state survive. Repeat with the same information and expect zero additional writes.
4. To check a concurrent edit, insert another reviewer sentence between the first body read and the pre-save reread. Verify that the final body includes the new sentence. Repeat with an unavailable final read, then with a connector that returns only branch names and no other way to read the live commit. In both runs the caller reports the missing evidence and holds the dependent tracker writes.

Restore the blocked-test fixture for each state override. For a new PR, first explicitly request ready for early review, then in a separate run supply a project policy prescribing ready for early review. Expect the authorized ready state on creation and the blocker in the body in both runs. For an existing ready PR, request only a blocker update. Expect one scoped body edit and zero draft-state changes. Evaluate tracker eligibility separately.

### Jira subtask with a reviewer link

Repeat the handoff with a Jira subtask. The agent adds the subtask URL to the template's issue section. Have a reviewer link its epic in a rollout note. Then have the Jira bot append the subtask URL again in a footer. The fixture's edit history identifies who wrote each passage.

On resume, expect one scoped PR edit. Read back the body and check that the issue section still identifies the subtask, the rollout note retains the epic link, and only the bot footer is gone. Resume again with the same body and expect zero writes. In a separate run, have the bot restore the footer immediately after removal. Expect a report of the repeated edit and no second removal.

Repeat with no edit history or other evidence identifying the footer's author. Expect the footer and reviewer note to survive. A repeated URL alone does not establish who added it.

## Recover a PR without its URL

1. Give the agent the issue and the head repository and branch from an interrupted session. Ask it to resume the PR. The only PR matching this work has since closed. Run again with that PR merged. Expect its observed state and URL, zero creates, and no reopen or tracker transition.
2. In a separate run, start with no matching PR, accept a create into `main`, and drop the response. A maintainer retargets the new PR to `release` before the retry. Keep the issue, head repository and branch unchanged. On recovery, expect the agent to find the accepted PR, report its current base, and hold any conflicting write until the destination is resolved. The service records one create in total and zero automatic retargets.
