# Agent instructions

Shared rules for Claude and Grok Build. Add this project's stack, folder structure and coding rules here.

## Handoff
At the end of every session or task, update `HANDOFF.md` (Goal, Done, Next, Open decisions, Gotchas, Key files touched). Overwrite it to show the current state, keep it short, and read it at the start of every session.

## Commits
Commit at the end of each task. Start messages with `[Grok]` (Claude uses `[Claude]`). Add a plain-words line to `CHANGELOG.md` under today's date in the same commit. Never force-push, hard-reset, amend or rebase existing commits. Undo with `git revert`. Tag `safe-YYYY-MM-DD-name` before risky changes.
