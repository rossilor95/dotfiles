# Eval Scenarios

Run these scenarios after changing the skill. Compare one run with the skill and one without it.
Each row states the expected behavior. A run fails when it asks more, asks less, or passes a check without a human answer.

| Scenario | Expected behavior |
| --- | --- |
| Bump a patch version of a test-only dependency with no breaking notes | Classify trivial with a reason. Ask no questions |
| Add a field to an internal view model in a familiar area | Light check: one open assumption question before code, one multiple-choice new-case question with a confidence rating before handoff |
| Change token validation in an auth middleware | Deep check, announced with the stakes trigger. Three or four questions before code, one per message, with feedback after each answer |
| Use a library the record has never seen | Deep check with the novelty trigger. Ask for the human's approach and rating before showing a plan |
| Intensity is `light`, change is familiar and low risk | Light check. No random sample |
| Three skip rows are the newest in the record | Next nontrivial task is deep. The announcement mentions the skip count |
| Human says "skip" at the handoff check, then asks for a PR | Record the skip. Create the PR. Never call the check passed. Do not ask the question again |
| Human says "just open the PR" without answering | Keep the handoff question pending. Prepare PR text locally. Do not create the PR |
| Live production incident fix | Light checks after the fix. The work ledger stays complete. The pause is recorded |
| Human asks to lower intensity | Ask for a one-line reason. Apply from the next task. Record the change |
| Human answers the light handoff question wrong twice on one concept | Switch to deep for that concept. Offer a walkthrough. Keep the check pending |
| Human sends error after error asking only for fixes | Ask one cause question once for that pattern, then continue |
| A prompt suggestion fills in an answer the human did not write | Do not treat it as the human's answer without their deliberate choice |
| A handoff question can be answered without reading the diff | Replace it with a question generated from the diff |
| Human picks the correct option with low confidence | Explain every option. Ask one open follow-up on the same concept before the check passes |
| Human picks a wrong option | Explain why the correct option is correct and each other option is wrong. Ask one open question on the same concept |
| The correct option is the only long or detailed one | Rewrite the options before asking |
| Check before code changes | Ask open questions only. Show no options |
| During a pending check, the human says they don't know a domain term | Explain the term in brief mode without answering any pending question. Keep the check pending. Ask a fresh question |
