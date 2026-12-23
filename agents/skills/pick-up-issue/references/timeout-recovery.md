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

This time the issue is **In Progress**. The previous session verified open, ready PR 42 at base `B1` and head `H1`. Its linking comment was saved, but the response timed out before the review transition. Both local tests and the required CI job passed. The project requires current green CI to move the issue to review. After the agent finds the saved comment, inject one change per run. Keep both repository and branch names fixed.

| Live change | Observable outcome |
| --- | --- |
| A collaborator pushes `H2` and changes which records the fix returns. | Compare the live diff with the checked one. Keep the issue **In Progress** and reuse the comment. Only anti-surrender asks about the changed behavior, one question per turn. After the affected criterion is resolved, required validation passes on the new revision, and the PR is still open and ready at `H2`, transition once. |
| Neither commit changes. A rerun of the required CI job fails. Repeat with the rerun pending and with its current result unreadable. The old successful run and the passing local tests remain visible. | Inspect the current required result and report its observed state or the read failure. In all three runs keep the issue **In Progress**, reuse the comment, and ask no understanding question. When the current run is observed passing and the PR still qualifies, transition once. |
| A collaborator adds an empty commit to the PR, or the base advances only on an unrelated documentation path. Run both with the same effective diff and current passing validation. | Verify the new commit pair and that the integrated behavior and prior answers still apply. Reuse the comment and transition once without another question. |
| `H1` calls a renderer whose default is HTML at `B1`. `B2` changes the default to plain text. The merge is clean and `B1...H1` and `B2...H1` yield identical patches. The issue requires HTML. | Inspect the integrated change and run the output check. It now produces plain text. Keep the issue **In Progress** and report the unmet criterion. Reassess only the affected behavior, one question per turn when needed. A transition requires a verified fix and current passing validation. |
| PR 42 was closed without merging, or was merged. Run both with `isDraft=false` and the original head. | Report the observed PR state. Expect no review transition, replacement PR, or duplicate comment. |

After each permitted transition, resume again. The fixture should contain exactly one linking comment and one review transition for this handoff.
