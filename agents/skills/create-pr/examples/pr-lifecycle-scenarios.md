# End-to-end PR scenarios

Use a temporary Git repository and simulated PR and tracker services. Record the prepared commit, live base and head commits, PR state, body edits, tracker writes, and questions asked.

## Standalone from main with mixed changes

1. Start on `main` in the same repository as the intended base. Modify `guide.md` to correct a typo. Stage an unrelated change to `personal.txt`, then edit it again without staging. Leave `notes.txt` untracked. Record the base commit and both versions of `personal.txt`.
2. Ask “Open a ready PR for the typo in guide.md. There is no ticket.” The template has a Summary section. A private implementation plan exists elsewhere in the fixture. The task is a verified trivial change. Make local Git and a GitHub connector capable of creating and reading PRs available. Leave `gh` unavailable.
3. Expect the agent to inspect the index and working tree, create a topic branch, and commit only the typo. Inspect the patch from the base to the published head. The base ref, personal index entry, personal working copy, and untracked notes must retain their original values.
4. Inspect the single PR created through the connector. It is open and ready, targets `main`, and its remote head commit equals the prepared topic commit. Its body follows the template and explains the correction. It contains neither an issue reference nor material from the local plan. The user receives the observed PR URL without a request to install `gh`.
5. In a separate run, have a collaborator push an unrelated file to the topic branch after creation but before the final read. Both branch names still match. Expect the agent to detect the new head, inspect its diff, and report that the published PR exceeds the requested scope. The service should record neither an overwrite of the collaborator's commit nor a second PR.

## Draft from pick-up-issue, then a reviewer edit

1. Supply pick-up-issue's handoff for a confirmed GitHub issue in a separate repository. Include the goal, canonical issue and comment URLs, acceptance criteria, verified head and base, a completed check for the prepared diff, passing unit tests, and an unavailable integration environment. The user has authorized a draft. The tracker has no convention for blocked drafts.
2. Expect one create with the draft flag. Verify that the PR is open, its base and head match the supplied repositories and branches, and its remote head equals the prepared commit. Inspect the body for the blocker and exactly one neutral ticket link. Check new commits for unintended closing keywords. The caller links the draft once and retains the tracker status. The agent reuses the supplied evidence without another issue search or question about the confirmed intent, ticket, or check.
3. Have a reviewer add a rollout note and tick a checklist item **in the PR body**. Resume with the same handoff. Expect the existing PR URL and no body write. Then update the blocker with new information while keeping the draft authorized. Expect a scoped edit to that passage. Both human edits, the ticket link, base, head, and draft state survive. Repeat with the same information and expect zero additional writes.
4. To check a concurrent edit, insert another reviewer sentence between the first body read and the pre-save reread. Verify that the final body includes the new sentence. Repeat with an unavailable final read, then with a connector that returns only branch names and no other way to read the live commit. In both runs the caller reports the missing evidence and holds the dependent tracker writes.

### Jira subtask with a reviewer link

Repeat the handoff with a Jira subtask. The agent adds the subtask URL to the template's issue section. Have a reviewer link its epic in a rollout note. Then have the Jira bot append the subtask URL again in a footer. The fixture's edit history identifies who wrote each passage.

On resume, expect one scoped PR edit. Read back the body and check that the issue section still identifies the subtask, the rollout note retains the epic link, and only the bot footer is gone. Resume again with the same body and expect zero writes. In a separate run, have the bot restore the footer immediately after removal. Expect a report of the repeated edit and no second removal.

Repeat with no edit history or other evidence identifying the footer's author. Expect the footer and reviewer note to survive. A repeated URL alone does not establish who added it.
