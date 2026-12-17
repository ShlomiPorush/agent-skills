---
name: catch-up
description: Use only when the user explicitly invokes /catch-up or $catch-up, and never start it on your own. Checks whether an old thread's work is still needed, then either drops it (closes its own PRs and issues, cleans up, settles the thread) or continues it (rebases onto the latest base, runs focused checks, pushes, and summarizes where it stands).
disable-model-invocation: true
---

# Catch Up

Pick up a thread that has been sitting for a while. Decide whether its work still matters. If it does not, close it out cleanly. If it does, bring the branch up to date and tell the user where things stand in a few lines.

## What this request allows

Invoking this skill lets you do the following without asking again:

- Close the PRs and issues that this thread opened.
- Stop the resources that this thread started.
- Rebase this thread's branch and push it with `--force-with-lease`.
- Settle the thread in T3 Code.

It does not let you merge or close anyone else's PR. It does not let you comment on a teammate's PR until the user confirms the text (Drop, step 2). Write every GitHub comment and close reason yourself, in plain words, with no AI, model, or assistant attribution.

## Step 1: Decide

Fetch `origin`. Judge by live GitHub state and the current default branch, not by what the thread remembers:

1. Is this thread's PR already merged or closed?
2. On the default branch, does the problem still exist, or was it fixed, deleted, or made irrelevant by a redesign?
3. Did a teammate get further on the same problem, with a merged fix or a more advanced open PR?
4. Does the work still matter enough to spend the user's attention on?

Choose Drop only when the answers clearly show that the work is no longer needed. When the case is unclear, choose Continue.

## Step 2: Drop

1. **Close.** Close this thread's open PRs and the issues it opened that no longer apply, each with a one-line reason. When a teammate's open PR replaces ours, keep the shared issue open so that their PR closes it.
2. **Tell the teammate.** Only when a teammate's open PR replaces ours: write a short comment for their PR that links ours, says ours was closed in favor of theirs, and asks them to tell the user directly if theirs will not land. Show the user the exact text and post it only after they confirm. If they decline, do not post it, and go on.
3. **Clean up.** Stop only what this thread started, and only by a handle you recorded: a task ID, a PID whose command line you checked, or a database or branch name. Never match by port, process name, or pattern. Leave shared data, anything without a handle, and uncommitted user changes as they are, and list them in the receipt. In T3 Code, stop watching the PR with `unwatch_pull_request`.
4. **Settle.** The thread is done when every close went through and any teammate comment was either posted or declined by the user. A declined comment counts as done. A confirmed comment that failed to post does not. When the thread is done and you are in T3 Code, make `t3_thread_organize` with `settle` your last tool call, then give the user a short receipt. Otherwise, report what blocked you and leave the thread unsettled.

## Step 2: Continue

1. **Update the branch.**
   - Read what changed on the base since the branch forked, such as APIs, invariants, and moved or removed files. A rebase without conflicts can still leave code that no longer fits.
   - If the goal still stands but the approach no longer fits, do not push. Describe the smallest rewrite that would work in the summary.
   - Otherwise, rebase onto the freshly fetched base. If the worktree has uncommitted user changes, rebase in a separate, throwaway worktree. Compare the old and new commits with `git range-diff`, run the checks that cover the changed area, and push with `--force-with-lease` pinned to the head SHA from before the rebase.
   - If there is no PR yet, rebase only a clean local branch, and leave uncommitted changes alone.
2. **Summarize.** Leave the thread unsettled. Write a summary that the user can take in within 15 seconds, in plain words, with no commit log or walk through the diff:
   - **What it is:** the problem in one sentence, and why it still matters.
   - **Status:** links to the PR and issue, what is done, whether the rebase went through or the work needs a rewrite, and the CI and review state.
   - **What is left:** one to three items that block the work or remain to do.
   - **Next:** one concrete action or one decision for the user, with your recommendation first.
