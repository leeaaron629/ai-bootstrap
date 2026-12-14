---
title: PR Hygiene Rules
harnesses: [claude, cursor]
cursor-always-apply: true
---

## PR Hygiene Rules

- Before marking a PR ready for review, verify that docs, configs, and tooling references reflect the actual state of the code.
- When a reviewer (human or bot) flags a stale reference or mutable dependency, fix it in the same PR rather than deferring to a follow-up.
- After pushing a fix for PR feedback, reply in the PR thread summarizing what was changed and why.
- Never mark a test-plan item done, or write "passes in CI", unless you have confirmed the CI job actually ran that target — from the workflow's target pattern and path filters, or the job's logs. A green check with a plausible name is not evidence that it covered the code in question.
- Any number that goes into a PR, standard, commit message, comment or shared report (a count, a total, an "N of M" ratio) must come from script output in the session, never from mental arithmetic. Re-derive it after the underlying data changes.
