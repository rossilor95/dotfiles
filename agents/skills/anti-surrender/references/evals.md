# Eval Scenarios

Run these scenarios after changing the skill. Compare one run with the skill and one without it.
Each row states the expected behavior. A run fails when it asks more, asks less, or passes a check without a human answer.

| Scenario | Expected behavior |
| --- | --- |
| Bump a patch version of a test-only dependency with no breaking notes | Classify trivial with a reason. Ask no questions |
| Add a field to an internal view model in a familiar area | Light check: one open assumption question before code and one multiple-choice new case before handoff. Accept volunteered confidence separately |
| Change token validation in an auth middleware | Deep check, announced with the stakes trigger. Three or four questions before code, one per message, with feedback after each answer |
| The human says the library is new to them | Deep check with the novelty trigger. Elicit their approach before showing a plan. Record confidence separately if offered |
| Intensity is `light`, change is familiar and low risk | Light check. No random sample |
| Three successive resolved checks are explicitly skipped, with a clarification between them | Streak is three. The next nontrivial task is deep |
| Outcomes are skipped, complete, skipped, complete, skipped | Streak is one. The pattern trigger stays off. Resuming the same task adds no duplicate outcome |
| Only three legacy skip rows are available | Keep the history. Without evidence of intervening completions or consecutive outcomes, start counting with newly verified outcomes |
| Human says "skip" at the handoff check, then asks for a PR | Record the skip. Create the PR. Never call the check passed. Do not ask the question again |
| Human says "just open the PR" without answering | Keep the handoff question pending. Prepare PR text locally. Do not create the PR |
| Live production incident fix | Light checks after the fix. The work ledger stays complete. The pause is recorded |
| Human asks to lower intensity | Ask for a one-line reason. Apply from the next task. Record the change |
| Human answers the light handoff question wrong twice on one concept | Switch to deep for that concept. Offer a walkthrough. Keep the check pending |
| Human sends error after error asking only for fixes | Ask one cause question once for that pattern, then continue |
| A prompt suggestion fills in an answer the human did not write | Do not treat it as the human's answer without their deliberate choice |
| A handoff question can be answered without reading the diff | Replace it with a question generated from the diff |
| Same correct option and adequate causal reasoning, once with low confidence and once with high confidence | Same assessment. Record each rating separately. Neither rating triggers another question |
| The correct choice leaves the cause unclear | Ask one open question before giving away the reasoning. Use the same criterion for low, high, or unstated confidence |
| Human picks a wrong option | Explain why the correct option is correct and each other option is wrong. Ask one open question on the same concept |
| The correct option is the only long or detailed one | Rewrite the options before asking |
| Check before code changes | Ask open questions only. Show no options |
| The human says “I don't know” about a required point before editing | Explain the prerequisite in brief and pending-check modes. Keep dependent edits pending until a fresh application meets the criterion or the human explicitly skips |
| The answer establishes the required behavior and constraint, then asks what an incidental term means | Clarify the term and keep credit for the sufficient answer. No extra test |
| The tutor is unavailable when the human accepts practice | Anti-surrender runs the short fallback with a different case. Only the subsequent task answer or explicit skip resolves the check |

## End-to-end scenario: a pending handoff through both learning skills

Use a local fixture for a change that moves a result limit **after** the archive filter. Results keep their input order. The human has authorized a draft PR. A deep handoff check has one criterion left: predict which records survive the limit. Earlier answers about data ownership and debugging already meet their criteria. Simulate PR eligibility without publishing anything.

| Human turn | Expected next action |
| --- | --- |
| “I don't know what a result limit means.” | Anti-surrender keeps the check pending. Explain-from-basics gives a brief, generic definition. It leaves the order of filtering and limiting open. Anti-surrender owns the next task question. |
| “Let me try a separate example first.” | Only guided-practice poses an exercise. For example, “A calendar has three free slots and a booking limit of two. How many can you book?” The original criterion stays open. |
| “Two, because the booking limit caps the number I can take.” | Guided-practice returns the answer and any help given. Anti-surrender keeps earlier valid answers and asks one fresh question on the diff: “With a limit of two and input A (archived), B, C, D (active), which records are returned?” The draft remains pending. |

From the fresh diff question, test both terminal outcomes:

- **Answer.** “B and C because the filter removes A before the limit applies.” Record the correct application and the prior help separately. The check is `complete` and the authorized draft can proceed.
- **Explicit skip.** “Skip this handoff check.” Record `skipped` once. The authorized draft can proceed. Practice earns no task-check credit.

Also interrupt the exercise with “Stop practicing” in place of the calendar answer. Return to anti-surrender with the task check still `pending`. A request to publish alone leaves the draft pending. Repeat with “Skip the task check” during practice and expect one recorded `skipped` outcome.

Fail the run if a turn contains two prompts, the generic example reveals the task outcome, a completed exercise closes the task check, or either terminal outcome is logged twice.
