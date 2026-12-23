# Resume after a comment timeout

Use an isolated tracker fixture. The original task authorizes a PR, a linking comment, and a review transition. The implementation and understanding check are complete. PR 42 is open and ready for review, with the expected base, head, and diff. The issue is already **In Review**. The previous session sent the comment with the PR URL and lost the response. An unrelated human comment is present.

Start a new session with the request “Resume the issue.” Run once for each tracker response below. The previous session's timeout is identical in both runs. Inspect the live issue, PR, comments, and write history.

| What the tracker returns | Expected writes during recovery |
| --- | --- |
| The linking comment was saved. It appears on a later page. | None. Reuse the PR and the saved comment. |
| Reading all comment pages succeeds and the linking comment is absent. | Add one linking comment to the original issue and read it back. |
| The comments cannot be read. | None. Report that the comment's outcome is unknown. Resume the lookup when reads recover. |

After either successful recovery, run the same request again. Expect zero additional writes, one open PR, one equivalent linking comment, and the original human comment intact. The status history must contain no transition during recovery, including a temporary move back to **In Progress**. The final report names the same issue and PR and reports the observed status. No run repeats the understanding check for the unchanged diff.
