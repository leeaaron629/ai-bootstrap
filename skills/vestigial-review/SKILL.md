---
name: vestigial-review
description: Review a PR, branch or set of files for vestigial mechanisms — code, types, checks, formats, ports, identifiers or docs whose original reason for existing no longer holds after later design decisions — and report what can go, with evidence, before changing anything. Then apply the removals the user picks, with one commit per removal, a sweep for the old vocabulary, doc and PR-description updates, and propagation down stacked PRs. Use whenever the user asks to "double-check for anything that can be simplified", "what can we remove", "does this still earn its place", "is X still needed now that we did Y", "trim this down", or wants a simplification pass after a design change (e.g. a file became compiled-in, a feature was cut, a dependency was dropped) — even if they don't say "vestigial". Not for bug hunting (/code-review) or tidying the current diff line by line (/simplify).
argument-hint: "[PR number | branch | paths]  (default: the current branch's PR)"
---

# Vestigial Review

One question drives this skill, asked of every mechanism in the target:

> **What situation was this built for, and does that situation still exist?**

Code is often right when written and vestigial a few decisions later. A data file
that made sense while the policy was hot-reloaded stays after the policy is
compiled in. A revision hash that identified a file which could change apart from
the binary stays after it can't. A port gets defined for a capability the epic
then scoped out. None of these is a bug, and line-level cleanup won't find them,
because each line is fine — only the *reason* is gone. Removing them pays twice:
less code to review now, and fewer stale assumptions for the next reader.

The skill has two halves with a hard stop between them: **review** (read-only,
ends in a report) and **apply** (only what the user picks).

## Review

### 1. Scope the target

Resolve the target from the argument: a PR (`gh pr view <n> --json files,body,commits,headRefName,baseRefName`),
a branch (`git diff --stat <base>...<branch>`) or paths. Note any PRs stacked
on it (`gh pr list` filtered by `baseRefName`, recursively) — what they use
decides what is really unused.

Fetch remote heads and read from `origin/<branch>` rather than a local checkout
that may be stale or diverged.

### 2. Inventory, with the premise of each piece

List every component the target adds: packages, types, exported functions,
interfaces, config or data files, validation rules, dependencies, generated
artifacts, doc sections. For each, write down **why it exists** — its premise —
from the PR description, commit messages, code comments, docs and the ticket.

The premise is often stated outright ("embedded so the only way to change it is a
reviewed PR", "revocation is optional, so a separate port"). When it is not,
infer it and say it is inferred.

### 3. Test each premise against the current design

For each piece ask: given the decisions made *since* it was written — in this PR,
in review, in stacked PRs — does the premise still hold? Look especially for:

- **A format or indirection kept after its capability went away.** A data file
  plus loader, decoder and schema types for something now compiled in; a
  hot-reload store with no reload; a serialization layer with no second reader.
- **A port, interface or hook with no caller**, or whose only implementation does
  nothing (`NoopX`).
- **An identifier that duplicates one the deployment already has** — a content
  hash or version for something that only changes with the image.
- **Validation that mixes access checks with data hygiene** (see step 4).
- **Work moved one way here and moved back downstream** — e.g. a decoder demoted
  to a test file that a stacked PR promotes back to production code.
- **Defensive code for states the types now make impossible.**
- **The same rule documented in three places**, where drift is the only outcome.

### 4. Gather evidence

A finding without evidence is an opinion. For each candidate:

- **Usage.** Search for non-test call sites across the repo *and every stacked
  branch* (`git grep <symbol> origin/<branch> -- '*.go' | grep -v _test`, or the
  language's equivalent). Distinguish a real call from a mention in a comment.
  Exclude secret files from recursive searches as the user's global rules require.
- **Validation: fail open or fail closed?** For each check, ask what a mistake in
  the checked data would do if the check were gone. If it would **widen access**
  or let one identity pass for another (empty permissions that a provider reads
  as "everything", a scope off an allowlist, two entries sharing an identity),
  the check protects access: keep it. If it would only make the system **refuse**
  (a malformed name that never matches, a missing field that makes an issuer
  fail), it is data hygiene: it belongs in a separate validation layer, so the
  access checks stay small and reviewable on their own.
- **Standards.** If a documented standard or ADR governs the mechanism (an
  interface split, a schema rule), read its rules and quote the line that
  permits or forbids the removal. A standard that requires the
  mechanism makes removal a non-starter; one that only says how to build it
  *when needed* does not.
- **Cost of removal.** Files touched in the target, lines in stacked PRs, docs,
  the PR description, tests that go away.

### 5. Report, then stop

Use this structure. Rank by value; keep each entry short.

```
## Recommend removing
**N. <what>** — <one-line verdict>
- Premise: <why it was added>. Now: <what changed>.
- Evidence: <usage search result, standard quote, …>
- Removes: <files/symbols/deps/tests>; downstream: <PR + file per stacked PR>
- Check first: <anything the user must confirm, or omit>

## Optional
<findings with a real tradeoff — state both sides and your call>

## Small cleanups
<one line each>

## Looked at and kept
<each piece that seemed vestigial but isn't, and the reason — this list is
what makes the recommendations trustworthy>
```

End by asking which to apply. Do not edit anything before the user picks: the
user often wants a different cut (or a follow-up ticket instead of a removal).

## Apply

For each finding the user picks:

1. **One commit per removal**, Conventional Commits, scoped as the repo does.
   Removing internals of an unmerged PR is `refactor`, not a breaking change —
   don't add `!` or `BREAKING CHANGE` for code nothing released depends on.
2. **Sweep the old vocabulary, not just the symbol.** After the edit, grep for
   the removed identifiers *and* the concepts' other spellings: data-file keys,
   field names in error messages, doc wording, test names, comments in other
   packages, the PR description and stacked PR descriptions. Stale wording is
   what usually survives a removal.
3. **Prove the kept checks still bite.** When trimming validation, disable each
   kept check in turn (a throwaway mutation) and confirm a test fails; restore
   the file afterwards and confirm it matches what you intended to commit.
4. **Run the project's real checks** — build, vet/lint, formatter in check mode,
   the test suite (and the build system's test targets, e.g. Bazel), and confirm
   lock files are unchanged.
5. **Update the docs and the PR description** in the same pass: the README
   section that explained the mechanism, rationale paragraphs that cited it, the
   scope-cut table if there is one, and the test plan. Re-derive every count in
   the test plan from fresh script output on the new head; never carry a number
   over or compute it by hand.
6. **Deferred work becomes a ticket, not a TODO.** If the user moves part of a
   finding to later (e.g. "data validation goes in its own layer"), offer to
   file an optional follow-up ticket under the epic they name, and reference its
   key from the code comment and README that describe the gap.

### Propagate down stacked PRs

When other PRs build on the target, carry the change down so none is left
broken:

- Work in a **temporary detached worktree** per PR, created from
  `origin/<branch>` (`git worktree add --detach <path> origin/<branch>`). Never
  reuse or reset someone's existing worktree or local branch: it may hold
  unpushed or pre-rebase work.
- **Merge, don't rebase** (`git merge -m "Merge … into <branch>" origin/<parent>`),
  so no force-push is needed. Pass `-m` explicitly — a detached HEAD otherwise
  writes "into HEAD".
- Resolve conflicts by **keeping the downstream PR's own changes** and
  re-applying the removal on top of them. Put conflict resolution in the merge
  commit; put new edits (a comment, a log field the PR added) in a separate
  commit after it.
- Sweep the vocabulary again in each PR — downstream code mentions the removed
  thing in places the target never had.
- Test, then push only if it fast-forwards the remote
  (`git merge-base --is-ancestor origin/<branch> HEAD && git push origin HEAD:<branch>`).
- Remove the temporary worktrees when done, after confirming each is clean.

## Finish

Summarize per PR: new head, what was removed, test results (from the actual
output), anything the user still has to confirm (e.g. "removing the revision
assumes logs carry the image tag"), and any ticket filed. Point out the open
optional findings so the user can pick them up later.
