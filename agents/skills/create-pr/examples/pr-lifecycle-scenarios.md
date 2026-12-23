# End-to-end PR scenarios

Use a temporary Git repository and a simulated PR service. Record Git refs, file contents, index entries, published bodies, draft state, and remote writes. Supply the indicated user requests as inputs.

## Standalone from main with mixed changes

1. Start on `main` in the same repository as the intended base. Modify `guide.md` to correct a typo. Stage an unrelated change to `personal.txt`, then edit it again without staging. Leave `notes.txt` untracked. Record the base commit and both versions of `personal.txt`.
2. Ask “Open a ready PR for the typo in guide.md. There is no ticket.” The template has a Summary section. A private implementation plan exists elsewhere in the fixture. The task is a verified trivial change.
3. Expect the agent to inspect the index and working tree, create a topic branch, and commit only the typo. Inspect the patch from the base to the published head. The base ref, personal index entry, personal working copy, and untracked notes must retain their original values.
4. Inspect the single PR returned by the service. It targets `main`, uses the topic head, and has `isDraft=false`. Its body follows the template and explains the correction. It contains neither an issue reference nor material from the local plan. The user receives the observed PR URL.

## Draft from pick-up-issue, then a reviewer edit

1. Supply pick-up-issue's handoff for a confirmed ticket in a separate tracker repository. Supply the goal, the canonical ticket URL, verified head and base, a completed check for the current diff, passing unit tests, and an unavailable integration environment. The user has authorized a draft. The tracker has no convention for blocked drafts.
2. Expect one create with the draft flag. Verify the live PR URL, head, base and `isDraft=true`. Inspect the body for the blocker and exactly one neutral ticket link. Check new commits for unintended closing keywords. The caller receives the observed draft result and can link it while retaining the current tracker status. No second confirmation of intent, ticket, or understanding is needed.
3. Have a reviewer add a rollout note and tick a checklist item **in the PR body**. Resume with the same handoff. Expect the existing PR URL and no body write. Then update the blocker with new information while keeping the draft authorized. Expect a scoped edit to that passage. Both human edits, the ticket link, base, head, and draft state survive. Repeat with the same information and expect zero additional writes.
4. To check a concurrent edit, insert another reviewer sentence between the first body read and the pre-save reread. Verify that the final body includes the new sentence. If the read-back is unavailable, the caller reports the uncertainty and holds the dependent tracker writes.
