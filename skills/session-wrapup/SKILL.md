---
name: session-wrapup
description: Wrap up a Claude Code session — decide whether to /clear, /compact or keep going, make sure nothing durable is lost first (unpushed commits, unposted replies, deferred work, memories), write a hand-off prompt for the next session only when the user asks for next steps, and clean up the local state the session left behind (temporary worktrees, stale branches, scratch files, background processes) without touching anyone else's work. Use when the user asks "should I clear or compact", "wrap up", "clean up after yourself", "keep my workspace clean", "what's the prompt for the next session", "I'm done for today", or shares /context output and asks what to do with it.
argument-hint: "[next-steps]  (include 'next steps' to also get a hand-off prompt)"
---

# Session Wrap-up

Three jobs, in this order, because each depends on the one before:

1. **Secure** anything durable the session produced, so clearing loses nothing.
2. **Decide** between `/clear`, `/compact` and carrying on, and — only if the
   user asked for next steps — write the prompt that starts the next session.
3. **Clean up** the local state the session created, and leave everything else
   alone.

If the user didn't ask for next steps, skip the prompt and keep the report
short: the recommendation, what was cleaned, what was left and why.

## 1. Secure what must outlive the session

Clearing throws away the conversation, so first make sure nothing that matters
exists only in it. Check, and fix or flag:

- **Code:** uncommitted changes in any worktree this session used; commits not
  pushed (`git rev-list --count origin/<branch>..<branch>`); pushes that went
  out before the checks they depend on passed.
- **Conversations with other people:** PR replies, thread resolutions or
  ticket comments the user asked for but that were never posted.
- **Deferred work:** anything the user agreed to do "later" with no ticket or
  TODO behind it. Offer a ticket; don't create one unasked.
- **Memory:** lessons the user confirmed or corrected this session that a
  future session would need. Follow the memory rules in the system prompt —
  one fact per file, update before duplicating — and only save what isn't
  already in the repo, CLAUDE.md, a PR description or a ticket.

Report anything you couldn't secure. Don't recommend `/clear` over unsecured
work without saying so.

## 2. Clear, compact, or keep going

You can't read the context meter yourself. Use `/context` output if the user
shared it; otherwise judge from the conversation (many long tool outputs,
large files read, long multi-phase work) and suggest they run `/context` if
the call is close.

| Situation | Recommendation |
|---|---|
| The next work is a **different task** (another PR, ticket or area) and step 1 is done | **`/clear`**, plus a hand-off prompt if they asked for next steps |
| **Same task continues**, context is high (roughly past half), and in-flight details matter that aren't written down anywhere (a half-made decision, a partial plan, an uncommitted edit) | **`/compact`**, with a focus line saying what to keep, e.g. `/compact keep the #172 review findings and the open CI question` |
| Same task continues and context is comfortable | Neither — keep going |
| Done for the day | **`/clear`** once step 1 is done |

Prefer `/clear` when in doubt: a compacted summary of a long session carries
stale detail into the next task and is lossy in ways you can't predict, while
a clean start plus a precise prompt is exact. Say which you recommend and why
in two or three lines.

### The hand-off prompt (only when asked for next steps)

Write it to be pasted as the first message of the new session. Include only
what the new session can't find on its own — it will load CLAUDE.md, memory
and skills, and can read PRs, tickets and the repo. Structure:

- **Goal and order of work** — what to do next, in sequence, with identifiers
  (PR numbers, branches, ticket keys, hosts) the session needs to find them.
- **Where things stand** — current heads, what's done, known failures.
- **Decisions not to relitigate** — settled choices, each in a line, with a
  pointer to where it's documented.
- **Working rules specific to this work** — only those not already in
  CLAUDE.md or memory.
- **Open items** — what's pending and who it's waiting on.

Put it in one fenced block so it copies cleanly. Keep it short; a prompt that
restates what memory already loads just spends the new session's context.

## 3. Clean up

The goal is a workspace with only things the user will use again — but deleting
the wrong thing destroys someone's work, and some of what's on disk belongs to
other sessions. So inventory first, classify, remove only what is provably
safe, and report the rest.

### Inventory

- Worktrees: `git worktree list --porcelain` (note `locked` and `detached`).
- For each worktree: tracked changes (`git -C <wt> status --short | grep -v '^??'`),
  and whether its HEAD or branch has commits no remote has
  (`git branch -r --contains <sha>` is empty, or `origin/<b>..<b>` is non-zero).
- Local branches against their remotes, and whether any worktree has them
  checked out.
- Stashes (`git stash list`).
- This session's scratchpad directory and any temp files it wrote elsewhere.
- Background processes this session started: viewer servers, monitors, `/loop`
  or cron jobs, long-running shells.
- For PR-specific worktrees: whether the PR is merged or closed (`gh pr view`).

### Classify

| Class | Rule | Action |
|---|---|---|
| **Remove** | Created by this session, or verifiably redundant: no tracked changes, not locked, every commit already on a remote, and either identical to its remote or for a merged/closed PR | Remove |
| **Keep** | Still needed for upcoming work (e.g. the worktree for the next PR to review), or the main checkout | Leave |
| **Ask** | Redundant-looking but with commits no remote has by SHA (e.g. a pre-rebase copy), or anything you can't classify confidently | List it with your recommendation; act only on the user's answer |
| **Leave alone** | Uncommitted changes, a locked worktree, another session's scratchpad, stashes, branches with unpushed commits that this session didn't create | Never touch; report why |

Other sessions may be working in a worktree even when they look idle. If a
worktree wasn't created by this session, it needs to be both clean and
redundant before removing it, and the report should name it.

### Remove safely

- `git worktree remove <path>` **without** `-f`, so git refuses anything with
  changes. A refusal means reclassify, not force.
- Delete a branch only after confirming its tip is on a remote branch; then
  `git branch -D` is safe. Remove the harness's placeholder
  `worktree-agent-*` branch along with its worktree.
- `git worktree prune` at the end, and show the final `git worktree list`.
- Stop the background processes this session started; leave others'.
- Clear this session's scratchpad.

## Report

```
## Recommendation
/clear | /compact <focus> | keep going — <why, 2-3 lines>

## Secured
<what was pushed/posted/saved, or "nothing outstanding">

## Cleaned up
<each item removed, one line each>

## Left in place
<each item kept or left alone, with the reason>

## Needs your call
<the Ask items, with a recommendation each>

## Next-session prompt          ← only if the user asked for next steps
<fenced block>
```
