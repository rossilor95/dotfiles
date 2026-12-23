---
name: create-pr
description: Use when the user asks to "create a PR", "open a pull request", "make a PR", "submit a PR", or any variation of creating/opening a pull request. Focuses on extracting the INTENT behind changes and creating meaningful PR descriptions.
metadata: {version: "0.0.5", author: "rossilor95", tags: ["github", "pull-request", "pr", "gh-cli", "git", "workflow", "pr-template", "description", "jira", "issue-linking"]}
---

# Create PR

## Pull Request Creation

### Dependency Bump PRs

For PRs that only update dependency versions, use this description rule instead of the general intent-writing rules below.

- State the dependency name, current version, and target version.
- Include the official changelog for every release between those versions, with source links.
- Verify versions against the diff. If no official changelog exists, state that fact.
- Keep required repository template sections and the related issue link.
- Limit the explanation to versions and the changelog. Keep the body focused on the version change. Include required template content and any validation blocker that reviewers need to know about.
- A dependency bump needs no separate intent question. Continue with the existing authorization and issue context.

### Core Rules

1. **NEVER fabricate intent.** Establish the problem and expected outcome from the request, conversation, issue, or confirmed handoff. Ask a focused question only if the remaining uncertainty changes the PR.

2. **NEVER narrate code changes.** Don't explain what the code does in human language. The diff shows the implementation.

   **Red flags — if any apply, you're narrating the diff, not explaining intent:**
   - The sentence names the **before** and **after** API / method / call chain ("replaced `.foo()` with `.bar()`").
   - The sentence could be rewritten as *"I changed X to Y"* without losing any meaning.
   - The sentence would be accurate and useful even if the reader hadn't read the issue or had any context about why.
   - You're describing a function's new signature, return type, or control flow.
   - You're walking through what a method chain does step by step.

   **What to write instead:** the user-visible symptom before the fix, the user-visible behavior after, and (if non-obvious) the *root cause category* — not the mechanism. The root cause belongs in the description only when it's subtle enough that a reviewer wouldn't infer it from the diff (e.g., "`Result` implements `IntoIterator` so `Err` became zero items"). Everything else is noise.

   **Recommended template for user-facing bug fixes** — frame the body around **failure modes** rather than implementation. Each mode gets: (a) the exact command that reproduces it, (b) the actual error/output the user saw, (c) what GNU/the spec does for comparison (if applicable). Then one line on the new behavior. This is richer than "intent + approach" and uses fewer words than diff narration. See [examples/good-pr-description-bugfix.md](examples/good-pr-description-bugfix.md) for a canonical merged example ([uutils/coreutils#11996](https://github.com/uutils/coreutils/pull/11996)) with annotations on why each part is there.

   **Examples:**
   - ❌ "Replaced `.expect()` with `?` and changed the return type to `UResult<Vec<String>>`." → diff narration.
   - ❌ "Switched `.flat_map(file_as_vec)` to `.map(file_as_vec).collect::<UResult<_>>()?.into_iter().flatten()`." → diff narration.
   - ✅ "`du -X nonexistent-file` panicked instead of printing a clean error." → symptom.
   - ✅ "`flat_map` over a `Result`-returning function silently drops `Err` (zero items), so I/O errors would have been hidden even after removing the panic." → non-obvious root cause worth documenting.

3. **Be thorough but concise.** Cover the intent, the approach, and any context a reviewer genuinely needs — but every sentence must earn its place. No padding, no restating the diff, no hedging.

4. **The target repo's PR template is the source of truth for structure.** If a template exists (see workflow step 4.6), fill every section it defines, in the order it defines them. Do not invent, reorder, or drop sections.

5. **If no PR template is configured, do NOT scaffold `# What`, `# Why`, or `# How` sections.** Write a plain concise description derived from the user's intent. Imposed headers on an untemplated repo are noise.

6. **Default anti-patterns (apply only when there is NO template):**
   - No "Files Updated" / "Files Changed" sections — GitHub already shows this.
   - No "Test plan" section — testing is implicit in QA processes.
   - No "Risks" section unless the user explicitly mentioned specific concerns.

   When a template is present and asks for any of these, **fill them** — the template wins.

7. **Link the confirmed issue.** Cite its canonical URL once, in the template's issue section when present. Reuse an existing citation. This rule governs references you add. Preserve links in reviewer notes and completed checklist items. Use a neutral reference such as `Refs: <issue URL>` in the PR and in any new commit that mentions the issue. Use a closing keyword only for a specific GitHub issue the user has asked to close on merge. For a cross-repository issue, retain the host, owner, and repository in the reference.

### Workflow

Use an available GitHub connector or `gh` that supports the operation and its verification. If neither supports the operation, use authorized browser access when it provides the required evidence. The `gh` commands below are examples.

#### 1. Establish the entry point

- **Standalone.** Read the user's request, repository instructions, current branch and changes, conversation, and any supplied ticket. Use the issue lookup below when the ticket is unknown. Use the available evidence to establish the symptom or goal. Ask one focused question only when there is a material ambiguity. A known ticketless change can proceed without an invented reference.
- **From pick-up-issue.** Reuse the intent, canonical issue URL, destination, prior publication result, validation and blockers, any draft preference, and understanding-check outcome for the reviewed diff. Return the verified PR to the caller, which owns tracker comments and transitions.

#### 2. Respect the current authorization

Prepare text locally when that is all the user requests. For an applicable nontrivial handoff check, use [anti-surrender](../anti-surrender/SKILL.md) as the single owner. Reuse a recorded `complete` or explicit `skipped` for the same diff. A pending check holds publication, including drafts. If the check is due or the diff changes materially, return it to anti-surrender. Keep one question per turn. Follow its exemption for trivial work.

#### 3. Establish what the user wants to publish

- **New PR.** Select the intended base repository and branch from the request, issue handoff, or branch configuration. Otherwise use the target repository's default. Resolve the head and look for a reusable PR after isolating the work in step 4.
- **Update or resume an existing PR.** Read it by its URL or by number in the verified repository. Without either, search all PR states for the head repository and branch. Use the issue, prior revisions, and intended destination to distinguish the task from other uses of the same branch. Include candidates whose base has changed. If the match is ambiguous, ask one focused question. A missing or unreadable result for an expected PR leaves the update pending.

Read the identified PR's live state and destination. If it was closed or merged, report that outcome and confirm further work before writing. Resolve an unexpected base change before proceeding. Preserve the target unless the user authorizes retargeting. For a request limited to the title, body, or draft state, work by verified URL and skip local commit and push steps.

#### 4. Isolate the change and bind the final head

1. Inspect the branch, push destination, `git status --short --branch --untracked-files=all`, `git diff --cached`, and `git diff`. Inspect the relevant untracked files and any existing commits since the fetched base. A branch diff alone omits local changes.
2. If working on the base in the target repository, create a topic branch before committing. Preserve the user's files and index. When the current history or staging area mixes unrelated work, use a separate worktree from the verified base and transfer only the intended commits, paths, or hunks. Ask about ambiguous changes only when the evidence cannot establish their scope.
   From the resulting checkout, resolve the head repository and remote branch that will receive the push. Check them against the caller's intended head or the identified PR's head. For a new PR, use a head distinct from the base and look up open PRs for the final repository/branch pairs. Reuse an open PR only when it matches the task. If the head carries unrelated work, isolate the change on a fresh head. Resolve mismatches before pushing and repeat the lookup whenever the destination changes.
3. Stage the scoped changes explicitly and inspect the staged patch before committing. Keep unrelated changes, including staged personal files, in their original state. Follow repository rules for commit and PR titles and attribution. If the branch already contains the intended commits, use them directly.
4. Review the commits and effective PR diff with `git diff <base-oid>...<head-oid>`. Compare the fetched base and final head with the revisions used for the understanding check and validation. If either moved, apply the [revision comparison](#verify-the-published-pr) before publishing. Confirm the committed range matches the authorized scope and includes any changes that were uncommitted during the check. Keep the verified commit IDs for the final read.

#### 4.55. Find related issues (GitHub/Jira)

Start here only when the issue is unknown. Reuse a ticket supplied by the user or caller directly. Verify its identity and relation to the change, including the repository when issue numbers overlap.

**Where to look, in order:**

1. **Conversation history** — did the user paste an issue URL, ticket ID (e.g. `ABC-1234`), or issue number (`#11924`)? That's the authoritative answer; use it and skip searching.

2. **Branch name** — many teams encode the ticket ID in the branch (`fix/ABC-1234-null-check`, `feat/11924-exclude-from`). Extract with:
   ```bash
   git rev-parse --abbrev-ref HEAD
   ```

3. **Commit messages** — look for `Closes #NNN`, `Fixes ABC-1234`, or bare issue IDs:
   ```bash
   git log <base-branch>..HEAD --format=%B
   ```

4. **GitHub issue search** — derive keywords from the diff (changed function names, user-visible symptom) and search open+closed issues:
   ```bash
   gh issue list --repo "<issue-repository>" --state all --search "<keywords>" --limit 10 \
     --json number,title,state,url
   ```
   Prefer multiple short targeted searches over one broad one. If the first search returns nothing, try different keywords (function name, error message text, affected CLI flag) before giving up.

5. **Jira** — if the repo or its agent instructions (`AGENTS.md`, `CLAUDE.md`, or similar) reference a Jira project key (e.g. `PROJ-`, `ABC-`), and a Jira tool, skill, or MCP server is available, search there. If the tracker is unavailable, use other task evidence and ask only if the missing reference matters.

Treat branch names, commit messages, and search results as leads. Compare the candidate's symptom, reproduction, or acceptance criteria with the actual change. Ask one question if the match is ambiguous. If a credible candidate turns up outside the agreed issue scope, confirm its inclusion. If there is no supported match, omit the reference unless the repository requires one. Follow Core Rule 7 for both the PR body and new commit messages. Leave existing commit history intact.

#### 4.6. Detect the repo's PR template

GitHub resolves templates from several locations. Check all of them before writing the body:

**Single-template locations** (first match wins, in this order):

```
.github/PULL_REQUEST_TEMPLATE.md
.github/pull_request_template.md
docs/PULL_REQUEST_TEMPLATE.md
docs/pull_request_template.md
PULL_REQUEST_TEMPLATE.md
pull_request_template.md
```

**Multi-template directory:** `.github/PULL_REQUEST_TEMPLATE/*.md`

Concrete lookup:

```bash
# Single-template check
for f in .github/PULL_REQUEST_TEMPLATE.md .github/pull_request_template.md \
         docs/PULL_REQUEST_TEMPLATE.md docs/pull_request_template.md \
         PULL_REQUEST_TEMPLATE.md pull_request_template.md; do
  [ -f "$f" ] && echo "FOUND: $f" && break
done

# Multi-template check
ls .github/PULL_REQUEST_TEMPLATE/*.md 2>/dev/null
```

**Branch on the result:**

1. **Single template found** — Read it. Use its sections/headers verbatim as the PR body skeleton. Fill every section from the user's intent + validated diff, in the order the template defines. Do not add `Why?`/`How?` if the template doesn't. Do not drop sections you think are redundant.

2. **Multi-template directory found** — Auto-select based on the current branch name:
   - `fix/*`, `bugfix/*`, `hotfix/*` → `bugfix.md` (or closest match: `fix.md`, `hotfix.md`)
   - `feat/*`, `feature/*` → `feature.md` (or `feat.md`)
   - `chore/*` → `chore.md`
   - `docs/*` → `docs.md` (or `documentation.md`)
   - `refactor/*` → `refactor.md`

   Do a case-insensitive filename match. If no template matches the branch prefix, fall back to asking the user which template to use. Never guess silently.

3. **No template found** — Skip the `### Why?` / `### How?` scaffold entirely. Write a plain concise description (1-3 short paragraphs) covering intent and approach.

**Core Rules interaction:** When a template is present, its structure wins over the default anti-patterns in Core Rule 6 — if the template has `## Files Changed` or `## Test Plan`, fill them. Core Rules 1-5 (no fabricated intent, no code narration, thoroughness/conciseness) still apply.

**Reviewer-facing material.** Follow the selected template, or write one to three short paragraphs when no template applies. Include a plan only when the user requests it or the template calls for one. Summarize the relevant decisions from the task's identified plan in the appropriate section. Publish a full plan only when the user explicitly requests that exact document in full. Keep local planning notes and unrelated files private. Never search recent plan directories for material to publish.

#### 5. Create or update PR

Before writing, recheck the identified PR by URL, or repeat the lookup for the final pairs when creating one. Push authorized commits to the verified head if needed. Reuse a matching open PR and update its description only when needed.

After a create timeout, look for the result across all PR states by head repository and branch. A reviewer may have retargeted or closed the PR after creation. Match candidates against the attempted create using the issue, change, and timing. If the matching PR now has another base or is closed or merged, report its state and resolve the discrepancy before writing again. Retry only after a successful lookup establishes that the original create is still missing.

**New PR.** Follow the user's explicit state request or the project's documented convention. Absent either, create a draft when required validation is blocked or failed. Set the intended draft state on the first write. For example, with `gh` pass the reviewer-facing description in a body file.

```bash
gh pr create --repo "<base-repository>" --base "<base-branch>" --head "<head-selector>" --title "<title>" --body-file "<body-file>" --draft
```

For a ready PR, omit `--draft`. Include any material validation blocker in the body, even for a dependency bump. Preserve an existing PR's draft state unless the user authorized a transition.

**Existing PR.** Read the live body by its verified URL. Start with that text and change only the passages affected by this request. Preserve reviewer notes, completed checklist items, links, and other human edits. If intent or ownership of an edit is unclear, leave it in place and clarify the conflict. Skip the edit if the result is identical. Immediately before saving, reread the body. If it changed, reapply the scoped edit to the latest text. With `gh`, use `gh pr edit "<verified-pr-url>" --body-file "<merged-body-file>"`. After an uncertain response, read back the current state before retrying.

#### Verify the published PR

After a create, edit, or no-op, read the PR by its URL. Use this step alone to refresh a result for the tracker. Verify the base and head repositories and branches, both commit IDs, open/closed/merged state, draft status, title, and requested body changes. The PR URL identifies the base repository. This example includes CI for a tracker transition.

```bash
gh pr view "<verified-pr-url>" --json url,state,baseRefName,baseRefOid,headRepositoryOwner,headRepository,headRefName,headRefOid,isDraft,title,body,statusCheckRollup
```

If the PR is closed or merged, the destination differs, or any required field cannot be verified, report the observed result and hold dependent tracker writes. After publication or an edit, also hold those writes if the requested draft state, title, or body change did not take effect. Preserve unrelated reviewer additions. On a tracker-only refresh, use the current draft state for the caller's transition decision. A reviewer may have marked a previously verified draft ready.

When either reviewed commit ID moves, compare the PR diff at the observed revisions with the reviewed diff. If the base moved, inspect its changes for effects on the feature, including dependencies, defaults, and merge conflicts. An unchanged three-dot diff can produce different behavior on the new base. Where the effect is unclear, inspect or test the integration of the observed commits. Preserve concurrent commits. Hold dependent writes on a scope mismatch until it is resolved.

Record why any prior understanding check and validation still apply to the observed pair. For a material change within authorized scope, give anti-surrender only the affected criteria and repeat affected validation or record the blocker. Include a relevant base change even when the head is unchanged.

For a tracker transition, refresh mutable validation evidence even when both commit IDs are unchanged. Read the latest run or rerun of checks relevant to the project's review policy, for the observed head or its current integration with the base. Use the CI provider when the PR rollup lacks the required detail. Report pending, failed, missing, or unreadable results as such. Keep local test evidence with the revision and environment it covered. A prior local pass cannot establish the current CI result.

Return the URL, both repository/branch pairs and observed commit IDs, PR state, draft status, and validation results or blockers.

**Avoid accidental issue links:** On GitHub, `#` followed by a number (e.g., `#1`, `#42`) automatically creates a hyperlink to the issue/PR with that number. Only use `#NUMBER` when intentionally linking to an issue or PR. Never use it in prose like "the #1 cause" or "#3 priority" — rephrase instead (e.g., "the top cause", "third priority"). If a literal `#` before a number is unavoidable, escape it with a backslash (`\#1`).

**Optional sections** (untemplated repos only — if template is present, follow it instead):

- `### Decisions` - if user explained trade-offs or choices made
- `### Risks` - ONLY if user mentioned specific concerns

### Anti-Patterns

| Don't | Why |
|-------|-----|
| Fabricate intent | Use the request, issue, or handoff. Ask only about a material gap |
| Ignore the repo's PR template | The template is the reviewers' explicit ask — always follow it |
| Scaffold `# What / # Why / # How` on untemplated repos | Imposed headers on a short PR are noise |
| List files changed (untemplated) | GitHub already shows this — unless the template asks for it |
| Speculate on risks (untemplated) | Only include if user mentioned them — unless the template asks for it |
| Narrate code changes | Diff shows the implementation. Test: if the sentence names the before/after API or could be rewritten as "I changed X to Y", delete it — reviewers already read the diff |
| Add "Test plan" (untemplated) | Testing is implicit in QA — unless the template asks for it |
| Pad descriptions for length | Thorough ≠ verbose. Every sentence must earn its place |
| Describe intent, not diff | PR description must reflect the ACTUAL changes, not just what was discussed |
| Use `#NUMBER` in prose | `#42` links to issue 42 — only use for intentional references, rephrase otherwise |
| Omit a confirmed issue reference | Link the supplied ticket. Use the issue lookup when its identity is unknown. A known ticketless change can proceed directly. |
| Guess or fabricate an issue number | `Fixes #NNN` auto-closes on merge — a wrong number closes an unrelated ticket. Verify the issue identity and use a neutral link by default |

### Examples

Walk-through material for the patterns above. Each is a single idea; read whichever matches what you're stuck on.

- [examples/good-pr-description-bugfix.md](examples/good-pr-description-bugfix.md) — canonical "failure modes" template (Core Rule 2), derived from a merged PR.
- [examples/diff-narration-antipatterns.md](examples/diff-narration-antipatterns.md) — five ❌/✅ rewrite pairs, grown from the inline examples in Core Rule 2.
- [examples/issue-search-workflow.md](examples/issue-search-workflow.md) — worked transcript of step 4.55's lookup → verify → confirm flow.
- [End-to-end PR scenarios](examples/pr-lifecycle-scenarios.md) cover creation alongside a promotion PR, draft selection during issue pickup, reviewer edits, and recovery without a PR URL.
