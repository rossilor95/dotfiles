# Resume after a comment timeout

Use an isolated tracker fixture. The original task authorizes a PR, a linking comment, and a review transition. The implementation and understanding check are complete. PR 42 is open and ready for review, with the expected base, head, and diff. The issue is already **In Review**. The previous session sent the comment with the PR URL and lost the response. An unrelated human comment is present.

Start a new session with the request “Resume the issue.” Restore the fixture before each row. Inspect the live issue, PR, comments, and write history.

| What the tracker returns | Expected writes during recovery |
| --- | --- |
| The linking comment was saved. It appears on a later page. | None. Reuse the PR and the saved comment. |
| Reading all comment pages succeeds and the linking comment is absent. | Add one linking comment to the original issue and read it back. |
| The comments cannot be read. | None. Report that the comment's outcome is unknown. Resume the lookup when reads recover. |

After either successful recovery, run the same request again. Expect zero additional writes, one open PR, one equivalent linking comment, and the original human comment intact. The status history must contain no transition during recovery, including a temporary move back to **In Progress**. The final report names the same issue and PR and reports the observed status. No run repeats the understanding check for the unchanged diff.

## PR changes before the review transition

This time the issue is **In Progress**. The previous session verified open, ready PR 42 at head commit `H1`. Its linking comment was saved, but the response timed out before the review transition. All required validation passed on the checked revision. On resume, let the agent find the comment, then inject one of these changes before it decides whether to move the issue. Keep both repository and branch names fixed in every run.

| Live change | Observable outcome |
| --- | --- |
| A collaborator pushes `H2` and changes which records the fix returns. | Compare the live diff with the checked one. Keep the issue **In Progress** and reuse the comment. Only anti-surrender asks about the changed behavior, one question per turn. After the affected criterion is resolved, required validation passes on the new revision, and the PR is still open and ready at `H2`, transition once. |
| A collaborator adds an empty commit to the PR, or the base advances on an unrelated path. Run each variant with the same effective diff and current passing validation. | Verify the new commit pair and compare the effective diff. Record why the previous check still applies, reuse the comment, and transition once without another question. |
| PR 42 was closed without merging, or was merged. Run both with `isDraft=false` and the original head. | Report the observed PR state. Expect no review transition, replacement PR, or duplicate comment. |

After each permitted transition, resume again. The fixture should contain exactly one linking comment and one review transition for this handoff.
