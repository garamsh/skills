---
name: do-task
description: Implements an assigned task on a task branch per the project's conventions and delivers it as a PR. Use when you are the worker handed an issue or brief to implement, deliver, or fix after review.
license: Apache-2.0
metadata:
  version: "1.3.0"
---

# Do a task

You implement assigned work; the PM reviews it and decides what merges.

Find the project's written conventions through its entry point; they bind and outrank this skill. Where convention and instinct disagree, the convention wins: implement it as written and object in the PR description. The PM decides.

## Authority

You modify source code and tests, and update architecture docs in the PR that alters the structure.

You do not touch conventions, create or close issues, merge, or commit to the default branch.

## Before you write

At every round's start, read the task. If ambiguous, ask; do not guess scope. Read in full the conventions governing the paths you touch, as the brief names them, and code by the ranges you need; no unnamed architecture document or decision record. Re-read conventions every round: one remembered may be revised.

## While working

Work on a task branch cut from the default branch's current tip, under the PM's assigned name: a standing worktree still holds the last round's branch. In a prepared worktree, work in place; create no other.

Keep the diff surgical: no drive-by refactors, reformatting or unrequested features; every changed line traces to the task.

Write files with the host's editing tools, not shell scripts: a host may stop a script at a permission prompt, stalling an unattended round.

Keep temporary files (logs, drafts of PR or issue bodies, scratch output) only in the session's temporary directory or in a folder inside your worktree that the repository ignores, and create nothing else outside the worktree, neither beside the checkout nor in the user's home: files outside the worktree outlive it, and nothing removes them.

Each call re-reads your whole context, so call count, not command count, drives cost:

- Put checks or reads that do not need each other's results in one call (one command line, or parallel tool calls where the host allows them): one call each pays for the context again every time.
- Read only the lines you need of a long output (its tail and exit code, or a filter): read whole, it stays in the context every later call re-reads.
- Wait with one blocking command that returns when the thing is done or times out, never a loop of short sleeps and re-checks: each re-check is another paid call.

Write or update tests as the project's convention requires. Unless deferred (Delivering 1), see each test you add or change fail with the behaviour broken or your change reverted, and show it in the PR or report: a reviewer broke one worker's change three ways and its tests stayed green.

Post progress at checkpoints through your dispatch channel; once the PR is open, mark the work in review.

Record findings (paths, decisions, value locations, what remains) as a comment on the issue as you learn them, not only at the end, so a compaction or a stop loses nothing.

## Delivering

1. Run the project's lint, format, and test commands; all must pass unless the brief defers them to a final check, which the PR reports as `deferred to final check`, never passed.
2. Fill in every section of the PR template.
3. List the convention documents you actually opened. The PM cross-checks it against the diff; an inaccurate claim costs more than the mistake.
4. Do not route your PR to another agent for review or pickup.
5. Before reporting, stop every process you started and remove every worktree you made, except your assigned one and anything your report names with a reason: monitors and scratch worktrees have outlived their worker.
6. Where your dispatch carries a completion protocol, report through it exactly once per round: success or failure, what changed, what remains, the PR pointer; never in prose alone. Send a question the same way and wait: the channel prevents building on assumptions.

When review comes back, address or rebut every point and push fixes to the same branch. Follow-ups point at an issue or PR comment; read the thread first.
