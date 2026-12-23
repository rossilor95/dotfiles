# Question Guide

Use these forms with actual source locations, inputs, and expected behavior.
Choose the smallest set that covers the critical claims. A light check starts with one question. Use the sufficient-answer column to assess the reply. Ask for a missing element only on a later turn.
Rotate forms across checks and tasks. A repeated form becomes routine and gets less attention.
Use open questions about context, architecture, and technical choices. Include product reasoning when relevant.

| Form | Example | Sufficient answer |
| --- | --- | --- |
| Assumption | Under what condition should this change produce the requested result? | Name the target behavior and a real constraint, dependency, or data condition |
| Context | What would a user observe if this change solved their problem? | Connect the requested change to an observable outcome |
| Architecture | Which component owns the decision on this request path? | Identify the boundary that matters on this path |
| Technical choice | Which constraint makes this approach appropriate? | Connect the chosen mechanism to a real constraint |
| Product assumption | Which observation would challenge the need for this feature? | Identify evidence that bears on a plausible assumption |
| Predict | A request commits, but its response is lost. What happens when the caller retries? | Trace the second request, stored result, and side effects |
| Explain a condition | Which check prevents one customer from reading another customer's record? | Name the real check, execution path, and limits |
| Find a failure | Which existing caller fails if this field becomes optional? | Identify a real caller and show the failing input |
| Check a test | Which assertion would catch the loss of this protection? | Connect the assertion to the protection or identify missing coverage |
| Transfer | A second worker starts at the same time. Does your previous answer still hold? | Explain ordering and the relevant lock, constraint, or missing protection |
| Compare | Which rejected design becomes useful if this constraint changes? | Connect a real trade-off to the changed constraint |
| Debug without AI | Which log would distinguish these two failure paths? | Name a concrete observation that distinguishes the paths |
| Riskiest decision | Which assumption makes this decision risky? | Identify a condition that would break a real decision |
| Recover | The schema change is live. Can the old application version still run? | Explain compatibility, data state, and recovery limits |

## Question quality

Generate each question from the actual diff and the task, not from a generic concept list.
Before asking, try to answer the question from general knowledge alone. If that works, replace the question.
Prefer the riskiest parts of the change: logic, authorization, state, data, and contracts.
Keep questions answerable in a few lines. The cost of answering should stay low.

## Assessment

Assess each answer as sufficient, incomplete, incorrect, or unresolved.
State the exact causal claim that supports the assessment.
An answer can correctly identify that the implementation fails. Preserve that finding and fix the implementation.
Then update the questions and revision record.

Use at least one scenario that the explanation did not already solve.
Ask about intended behavior and actual behavior separately when they differ.
Use source evidence to settle disputes. Escalate important disputes to another human.
Avoid trivia, function-name recall, suggested answers, and unsupported hypothetical defects.
Avoid binary confirmation questions. Use multiple choice only for the handoff question about a new case, as the skill describes.
For product questions, accept several defensible answers. Ask for evidence and trade-offs rather than a model's preferred opinion.
Ask about recovery only when the change needs a recovery path.
For pure logic, focus on inputs, outputs, and boundary conditions.

## Practical example

Change: retry payment creation after a timeout.

Question: The provider charged the card, but the response timed out. What prevents a second charge?

Before asking, inspect the idempotency key, lifetime, storage, provider contract, and retry path.
Use verified behavior as the assessment criterion.
The human must explain the complete protection or identify where it fails.

After instruction, change the scenario: two workers retry at the same time.
Assess the new prediction using actual concurrency control.
Never insert a defect into production code merely to test the human.

Multiple-choice version at handoff: "The provider charged the card, the response timed out, and the retry sends the same idempotency key. What does the customer see?"
Options: one charge; two charges, because the key expired before the retry; an error, because the provider rejects the repeated key;
one charge but no order, because the order write failed after the charge.
Pick the correct option from verified behavior. Each wrong option must be a failure that a different implementation would really show.

## Pilot

Try the workflow on real, noncritical code changes before making it a team requirement.
Include work with and without PRs.
Track review time, gaps found, disputed assessments, skips, and unnecessary interruptions.
The random deep sample gives a rough comparison: compare gaps found in sampled deep checks with gaps found in light checks.
Do not tune the process by annoyance alone. The most effective forcing designs are often the least liked.
With participant agreement, ask one new scenario later to check retained understanding.
Use a separate human assessment to inspect a sample of model grades.
Compare similar changes and experience levels. A before-and-after comparison alone does not establish causation.
Keep learning results separate from employee performance rankings.
