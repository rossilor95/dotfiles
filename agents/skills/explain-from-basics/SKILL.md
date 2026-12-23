---
name: explain-from-basics
description: Explain a ticket, system, or unfamiliar concept from first principles. Use when someone asks for the basics, asks what a term means, or needs an introduction before a task. Provides brief explanations and context for pending checks in anti-surrender and guided-practice.
---

# Explain From Basics

Give the reader enough understanding to reason through one example on their own. Use [technical-writing](../technical-writing/SKILL.md) for source handling and prose. The teaching sequence and the limits of the current learning mode take precedence.

## Choose a starting point

Start with what the reader has shown they know. If a learning record exists, read `$AGENT_LEARNING_DIR/anti-surrender.md` or, when the variable is unset, `~/.agents/learning/anti-surrender.md`. Build on concepts marked as retained. Assume a newcomer’s background for other domain concepts unless the conversation establishes otherwise.

Choose the concept that unlocks the rest. If the request covers several independent concepts, teach the first one and name the others for later.

## Build the first explanation

1. **Start with an experience.** Describe something a user or caller can observe. For example, “When you open a page a second time, the browser can reuse a copy it saved earlier.”
2. **Give the experience a name.** Once the reader can picture the thing, introduce the concept. In the example, “The browser keeps that copy in a place called a cache.” If several parts interact, introduce each essential part, its job, and the states that matter in this case before tracing the interaction.
3. **Establish the problem.** Explain who needs something to change, why it matters, and which constraint makes it difficult.
4. **Work through one case.** Use the same scenario throughout. Choose small, concrete values and show the steps that produce the outcome. When two concepts or outcomes are easy to confuse, vary one condition and place the observations side by side before explaining the rule. For a cached copy valid for 60 seconds, compare otherwise identical requests at ages 59 and 61 seconds. The first finds a fresh copy. The second finds a stale one. Age determines freshness in this example.
5. **Show what the reader can now recognize.** For a ticket, describe the observable result that would mean the work is done. For a concept, return to the opening experience and explain its outcome.

Aim for one screen and at most one table on the first pass. Use at most one analogy, and keep it only if changing a condition in the analogy predicts the corresponding change in the real case. Save paths, class names, and line numbers for a follow-up code map. Before sending, walk through the example from the reader’s starting point. Fill the first gap that would force them to guess a prerequisite. If they later identify an unfamiliar term, resume from that layer.

## Coordinate with the learning skills

- **Pending-check mode.** When an anti-surrender check is pending or about to start, give only the prerequisites the reader needs to understand its questions. Inspect examples and pseudocode for answers, including predicted outcomes, failure cases, proposed fixes, and the branch an input takes. Omit any revealing detail or coordinate a different question with anti-surrender first.
- **Brief mode.** When anti-surrender or guided-practice requests missing context, explain one concept in at most five sentences with one example. For a level-two hint, choose a generic case outside the code under change. Return to the caller for its next question. If a check is pending, apply both modes.
- **Handoff.** In a standalone explanation, end with the open decision or next step if one exists. Make at most one offer. For an active task, offer an anti-surrender check. For further study, offer guided-practice and pass along the terms introduced once the reader accepts. Otherwise, offer a code map when relevant. Leave checks and learning records to the calling skill.
- **When the reader asks for practice.** In a standalone explanation, finish the worked example and pass guided-practice the terms, solved steps, and a nearby variant with the final reasoning step identified as a candidate to leave open. During an anti-surrender check, return the practice request and the context already explained to anti-surrender so it can hand off the exercise. The tutor chooses and runs the exercise.

## Sources

Teaching techniques adapted from Arty2001/feynman, NeverSight eli5, sethmblack feynman-technique, and cskwork/supertutor-skill.

- Introducing components and their states before their interactions. [Mayer, Mathias & Wetzell (2002)](https://pubmed.ncbi.nlm.nih.gov/12240927/)
- Comparing cases before explaining the distinction. [Schwartz & Bransford (1998)](https://aaalab.stanford.edu/papers/time_for_telling.pdf)
- Gradually leaving later steps to the learner during practice. [Renkl et al. (2002)](https://doi.org/10.1080/00220970209599510)
