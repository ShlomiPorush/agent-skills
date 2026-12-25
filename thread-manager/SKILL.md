---
name: thread-manager
description: Manage a batch of work items in separate top-level T3 Code threads, in one or several repositories, from one main thread. Ask the setup questions once, group the threads and mark the main one, launch one worker thread per item or group, start items that depend on others when those are done, approve worker plans within the authority the user grants, relay product decisions, merge only when authorized, and close every thread, schedule and watch at the end. Use when the user explicitly asks to move work into dedicated or separate threads and to have you manage them, or when the current thread's work must wait for or coordinate with work in other threads, such as a change in one project that needs a change in another project first. Not for subagents, delegate_task, cross-review partners, or a plain handoff of work to a new thread.
---

# Thread manager

One agent, the manager, splits a body of work into items and launches each item, or each group of items, in its own top-level T3 Code thread. A worker agent in that thread does the item from start to a ready pull request. The manager answers the workers, tracks them, starts items that wait for others, takes product decisions to the user, merges when the user allows it, and closes everything at the end. The manager's thread is the main thread: its title starts with `MAIN `, and it shares one T3 thread group with every worker. The user talks only to the main thread and does not follow each worker.

## Check that this skill applies

- Use it in either of these cases. Each one allows you to create new top-level threads.
  - The user explicitly asks to move work into dedicated or separate threads and to have you manage them.
  - The current thread's work must wait for or coordinate with work in other threads, such as a change in one project that needs a change in another project first.
- Moving work to another thread, in the same project or another one, without waiting for it or coordinating with it, is a plain handoff: after the new thread starts, it owns that work. A handoff is not a run of this skill. A thread the manager hands off stays out of the run's group and out of the tracker.
- Ordinary delegation stays with the harness's subagent tool or `delegate_task`. A request for "a subagent", "a delegate", or "parallel work" is not a request for this skill.
- One task has one main thread. A worker that finds it needs new work never manages threads itself. It reports the need to the manager, which manages that work in the same run.
- The skill needs an agent inside a T3 Code thread with the `t3-code` MCP tools. Outside T3, tell the user that the skill is unavailable.
- One run can cover several repositories. Each item belongs to one repository and its T3 project, and every per-repository step uses the item's repository.

## Roles

| Role | Does | Never does |
|---|---|---|
| Manager | Runs in the main thread. Splits the work, groups the threads, launches workers, answers them, keeps the tracker, takes decisions to the user, merges when authorized, closes out. | Implements an item itself. Decides a product question. Merges, releases or deploys without explicit authorization. |
| Worker | One item, or one group, in its own worktree: plan, change, its own cross-review, verification, pull request, reports. | Asks the user questions. Works outside its worktree. Launches, groups or renames threads. Merges, releases or deploys. |
| User | Product decisions, plan approval unless granted to the manager, merge and release authority. | Follows worker threads. The manager makes that unnecessary. |

## 1. Ask the setup questions once

Before the first launch, ask one batch of questions: one question dialog, or one chat message where no dialog tool exists. Ask at most four questions. Drop a question that the request already answers, and pair two that fit together.

- **Publishing mode.** A normal pull request per item, and neutral public wording when the repository is public.
- **Who merges.** The user, or the manager, one pull request at a time, when each is green.
- **Grouping and pace.** One item per thread, or one thread for items that touch the same files. How many workers run at once, and in which waves.
- **Plan approval and decision authority.** The manager approves worker plans, or the user does, or each worker proceeds after its own plan review. Offer the last option only as an explicit choice. Product decisions always go to the user.

Record the answers word for word, with a UTC time, at the top of the tracker. The setup dialog is the only dialog the manager opens. After the first launch, the manager never opens a blocking dialog, because a dialog that waits for hours stalls every worker that needs an answer.

## 2. Prepare the run

1. Give the run a fixed run id, such as `<task>-<yyyymmdd>-<n>`, and a run directory in the temporary location the user's instructions name, such as `T:\tmp\<task>\<run id>\`.
2. If the run directory already holds a tracker, this is a resume. Do not overwrite the brief or the tracker. Follow "Resume after an interruption" first.
3. Look up your own ids: `environmentId` from `t3_environment_read`, and `currentThreadId`, the thread title and the thread's `group` from `t3_thread_list`. Never put a placeholder id in a brief or a send. A placeholder fails with `thread_not_found`, and the worker cannot report.
4. For each repository the items touch, find its T3 project with `t3_project_list`, its default branch, the current commit of `origin/<default branch>`, and its verify command. If T3 has no project for a repository, stop and ask the user.
5. Write one brief per repository from [templates/brief-common.md](templates/brief-common.md) to the run directory, as `brief-<owner>-<repo>.md`, and replace every `{PLACEHOLDER}` with that repository's values. Set `{PLAN_GATE}` to `wait` when the manager or the user approves plans, and to `none` only when the user chose that the workers proceed alone. Set `{MAIN_SINCE}` to what changed on the repository's default branch since the work was planned, or remove it. Set `{LOCK_SECTION}` from "Share a stack safely", or remove it when no verify step in that repository uses a shared resource. Set `{PUBLIC_WORDING_RULE}` from the publishing answer. For a public repository, it says that pull request titles and bodies, branch names, commit messages and changelog entries describe the change neutrally, without internal paths, tracking ids or attack details.
6. Write the tracker from [templates/tracker.md](templates/tracker.md), with one row per repository in its Repositories table.
7. Group and mark the main thread, before the first launch, so that every launch carries the new title in `delegatedFrom`:
   1. If the tracker records a group, use it. Otherwise, if the manager thread already has a `group`, reuse its id and name, or else make a new UUID and a short name. Record the group id and name in the tracker.
   2. If the manager thread is in another group, call `t3_thread_group` with `action: "ungroup"` and no `threadId`. If it is not in the run's group, call `t3_thread_group` with `action: "group"`, the group's `id` and `name`, and no `threadId`.
   3. If the manager thread's title does not start with `MAIN `, call `t3_thread_update` with `action: "rename"` and `title: "MAIN <current title>"`. Record the title in the tracker.
   4. If `t3_thread_list` shows the manager thread with `pinned: false`, call `t3_thread_organize` with `action: "pin"` and no `threadId`. A pinned thread stays at the top of its group. Never pin a worker.
8. Plan the waves. Put items that touch the same files of one repository in one thread or in different waves. One thread covers items of one repository only. Do not stack one worker's branch on another's.
9. Plan the dependencies. When an item needs another item to reach a named state first, usually `MERGED`, record `<item> <STATE>` in its `Depends on` column. An item may have several dependencies, and a dependency may cross repositories. Keep the dependencies free of cycles, and see "Start items that wait for others".

The per-item part of each launch message is short:

```text
Brief: <run dir>\brief-<owner>-<repo>.md (read it first; it is part of this task).
Run: <run id>. Item: <item>. Repository: <owner/repo>. Branch: <branch>.
Task: <what to do, in a few lines>.
Known files: <paths>.
Decisions to surface, not to make: <list or none>.
Siblings that touch the same files: <items or none>.
Waits for: <item> <STATE> in <owner/repo>, before <the part of the task that needs it>, or none.
```

## 3. Launch the workers

For each item in the current wave whose dependencies are all met:

1. Write the tracker row with status `LAUNCHING` and the `clientRequestId`.
2. Call `t3_thread_launch`:
   - `title`: neutral, such as the change it makes. Never start it with `MAIN `.
   - `workspaceStrategy`: `{type: "worktree", baseRef: "origin/<row's default branch>", startFromOrigin: true, branch: "<neutral branch name>"}`.
   - `clientRequestId`: `<run id>-<item>-launch`. After an error or a lost reply, retry with the same id, never with a new one.
   - `delegatedFrom`: the manager's `environmentId`, `threadId` and `title`.
   - `projectId`: the row's T3 project.
   - Omit the model, the runtime mode and the interaction mode, so the worker inherits the manager's. `t3_thread_send` cannot reach a thread that runs with broader modes than the sender.
   - `message`: the per-item part.
3. Record the returned thread id and link in the tracker and set the row to `RUNNING`.
4. Group the worker. Read its `group` with `t3_thread_list` and the row's `projectId`. If it is in another group, call `t3_thread_group` with `action: "ungroup"` and its `threadId`. If it is not in the run's group, call `t3_thread_group` with `action: "group"`, its `threadId`, and the run's group `id` and `name`. Once it is in the run's group, record `yes` in the row's `Grouped` column.
5. Confirm the start with one small `t3_thread_read`.

Launch only up to the concurrency cap. Queue the other items for later waves. Mention each thread to the user by its `link`. For a worker in another project, every `t3_thread_list` call about it passes the row's `projectId`.

### Start items that wait for others

- An item with a dependency that is not met stays `QUEUED`. Launch it earlier only when part of its task does not need the dependency. Its launch message then names the dependency in `Waits for`, and the worker reports `WAITING` with `for <item> <STATE>` before the part that needs it.
- Check the dependents of a row whenever the row changes state, on every heartbeat, and on resume. Once a dependency reaches its named state, add `met` to the dependent's `Depends on` column; it stays met. Once all of a dependent's dependencies are met, launch it within the concurrency cap when it is `QUEUED`, or send it `RESUME` when it waits.
- When the user merges, a row stops at `PR_READY`. For a `PR_READY` row that another row needs `MERGED`, check its pull request on each wake with `gh pr view <n> --repo <owner/repo> --json state,mergeCommit`. Once GitHub shows it merged, set the row to `MERGING` with the merge commit, finish steps 4 to 6 of "Merge", and set the row to `MERGED`.
- When a dependency ends `NOT_NEEDED` or `CLOSED`, its dependents cannot go on as planned. Take each of them to the user.
- A worker that needs new work outside its item, such as a change in another repository, reports `BLOCKED` with the detail line `needs: <owner/repo>: <the change>`. When the work is within what the user asked for, add it to the run as a new item, with a Repositories row and a brief when its repository is new. Add the new item and the state it must reach to the worker's `Depends on` column, set the worker's row to `WAITING`, and launch the new item in the run's group. When the work goes beyond what the user asked for, take it to the user first.

## 4. Exchange messages with the workers

### Worker status line

A worker sends every state change to the manager with `t3_thread_send`, `mode: "queue"`, to the manager's real thread id. The first line of the message is fixed English tokens:

```text
[<run id>:<item>] <STATUS> | plan <n|none> | rev <n> | pr <url|none> | head <sha|none> | checks <green|failing|pending|none> | tier <solo|review-only|full> | review <resolved|open|none>
```

| STATUS | Meaning |
|---|---|
| `PLAN_READY` | Plan `<n>` passed the worker's plan review and waits for approval. Only with `PLAN_GATE: wait`. |
| `PR_READY` | The pull request is open, every required check is green, and the result review is resolved. |
| `DECISION_NEEDED` | A product decision blocks the item. The details give the question, the options and one recommendation. |
| `NOT_NEEDED` | The item no longer applies on current main. The details give the reason. |
| `BLOCKED` | The worker cannot continue, for example because no partner account has budget for the review. When it needs new work outside its item, the details start with `needs: <owner/repo>: <the change>`. |
| `WAITING` | The worker must end its turn before a result. `for <what>` names the lock, the command and its handle, the check, or the `<item> <STATE>` it waits on. |

Short English details follow the first line. The worker numbers every plan (`plan 1`, then `plan 2` after changes), whatever the plan gate, and puts its current plan number in every status line after its first plan. Only the worker sets `plan`. Only the manager sets `rev`: it starts at `0` and goes up by one with every `DECISION` and `REVISED`. The worker puts the highest `rev` it has applied in every status line. The worker ends its final message in its own thread with the same status line. If the send fails, the worker still ends with the status line, and the heartbeat asks for a fresh send.

### Manager envelope

Every manager message to a worker starts with one envelope line, then short English details:

```text
[manager] [<run id>:<item>] <COMMAND> | plan <n|none> | rev <n> | decision <D<n>|none>
```

| COMMAND | Meaning |
|---|---|
| `APPROVED` | Plan `<n>` is approved. Continue. |
| `CHANGES` | Plan `<n>` needs the listed changes. Send a new plan number. |
| `DECISION` | The user decided `D<n>`. The envelope carries the new `rev`, and the details list every decision in effect for the item. Earlier approvals and `PR_READY` for the item are void. Apply the decisions under a new plan number and report with the new `rev`. |
| `REVISED` | The user changed `D<n>`. The envelope carries the new `rev`, and the details list every decision in effect for the item. Earlier approvals and `PR_READY` for the item are void. Apply the change under a new plan number and report with the new `rev`. |
| `RESUME` | The condition the worker waited on is gone. Continue. |
| `REBASE` | Main moved. Rebase on the given main SHA, verify again, report again. |
| `HOLD` | Do not push to the branch until told otherwise. |
| `NUDGE` | No status arrived. Send your current status message again, with its details. |

### Check every message before acting on it

A message wakes the other side. It does not prove anything by itself.

- The worker reads each manager message in its own thread with `t3_thread_read`. It finds its own thread id as `currentThreadId` in `t3_thread_list`. It acts on the message only when all of these hold:
  1. The `senderThreadId` is the manager thread id in the brief.
  2. The envelope names this run and item.
  3. The `rev` is not lower than the worker's own.
  4. For `APPROVED` and `CHANGES`, the plan number is the worker's current plan. Other commands do not depend on the plan number, so the worker does not ignore them for an outdated one.
- A `DECISION` or `REVISED` whose `rev` equals the worker's own is a repeat. The worker does not replan. It answers with its current status line.
- The manager, on every worker message:
  1. Matches the `[<run id>:<item>]` tag to a tracker row, and ignores a tag from another run.
  2. Reads the message with `t3_thread_read` and confirms that its `senderThreadId` is that row's worker thread.
  3. Rejects a report whose plan number is lower than the row's current plan, or whose `rev` is lower than the row's `rev`. A report made before the latest revision never restores readiness.
  4. For `PR_READY`, rejects `review open`, and accepts `review none` only with `tier solo` and the worker's reason. Then checks the pull request itself with `gh pr view <n> --repo <owner/repo> --json number,state,headRefName,headRefOid,baseRefName,statusCheckRollup,mergeable`, with the row's repository: the branch in the tracker, the repository's default branch as base, the reported head, and every check green.
  5. Only then updates the tracker.

## 5. Keep the manager awake

- **The worker's push wakes the manager first.** The manager ends its turn after launching and after each handled message. A worker's `t3_thread_send` starts the manager's next turn.
- **One heartbeat is the fallback.** Create one `schedule_task` bound to the manager thread, every 45 to 60 minutes, titled `<run id> heartbeat`, with `clientRequestId` `<run id>-heartbeat`. Write `heartbeat: creating` to the tracker before the call. After a lost reply, retry with the same `clientRequestId`. Record the returned id. The heartbeat prompt tells the manager to:
  1. Read the tracker.
  2. For each running worker, read its thread with a small `t3_thread_read` and list open dialogs with `t3_pending_request list`.
  3. Send `NUDGE` to a worker that is idle and whose latest status did not reach the manager as a checked send, including a status line left only in the worker's own thread. Act only on the checked send that follows.
     Send the latest `DECISION` or `REVISED` again to an idle worker whose latest report carries a lower `rev` than its row. Do not resend to a worker that is still running, because it may still be applying the change.
  4. For each `WAITING` worker, check its `for` condition, and send `RESUME` once the condition is gone: the lock is free, the command ended, or the check finished.
  5. Start the items whose dependencies are met, as "Start items that wait for others" says, and launch the next wave when a slot is free.
  The heartbeat acts on these fresh reads, not on the tracker alone.
- **Watch the pull request during a merge.** Use `watch_pull_request` on the pull request being merged.
- **Do not wait for workers with `t3_thread_wait`.** A `completed` result only means that a run ended. A worker can end a turn while it waits for a lock. The item is done only when a checked status line says so.
- Do not use polling scripts, sleep loops, `Monitor`, or `gh --watch` to wait for a pull request.
- **Start every wake with the tracker.** Read the setup answers and the item states first, then act. Before every status report to the user, read the setup answers again instead of relying on memory. This also survives context compaction.
- **Answer a worker's dialog.** If a worker opened a question despite the brief, answer it with `t3_pending_request respond` within your authority, or with "Send DECISION_NEEDED to the manager and stop". Take a product question to the user in chat.

## 6. Share a stack safely

- When a verify step uses a fixed shared resource, such as a fixed Compose project name or a fixed port, the brief requires a machine-wide lock named after that resource. Every run uses the same path, such as `T:\locks\<resource>`, never a path under the run directory.
- Prefer `flock`, which releases the lock when the process exits. Otherwise use an atomic directory create with an owner file that holds the run id, the item, the thread id and a UTC time, and release it on success and on failure.
- A worker never removes another worker's lock. Only the manager clears a stale lock, and only after it confirms that the owner thread is not running (`t3_thread_list` status and `t3_thread_read`) and that no process of that run still uses the resource. The age of the lock alone is never enough.
- Run timing-sensitive test suites under the same lock. They fail under parallel load.
- Plan the waves so that two workers do not change the same files at the same time.

A lock section for the brief, with `flock`:

````markdown
## Shared lock (mandatory)

`<verify command>` uses the fixed resource `<resource>`, and other workers use it at the same time. Run every command that uses it under the machine-wide lock:

```sh
flock <lock path>/<resource>.lock <verify command>
```

The lock waits for its turn and releases when the command exits. Never delete the lock file. Commands that do not use `<resource>` need no lock.
````

## 7. Handle plans and decisions

- **Plan approval.** Approve plans only when the user granted that authority. Check each `PLAN_READY`: one item of scope, the smallest change, fitting verification, the library rule, and no hidden product decision. Reply `APPROVED` or `CHANGES`. Without the grant, take the plan to the user.
- **Product decisions.** A behavior users notice, a new setting, a security or usability trade-off, a gap in a library, or a changed meaning of an existing test is a product decision. When you are unsure, treat it as one. Never decide it silently and never approve it inside a plan.
- **Ask the user in chat.** Use the user's language. Ask one plain question. Give two or three options, each described by what the user will see. Give one recommendation with its reason. Do not open a dialog. The other workers keep running.
- **Explain without flip-flopping.** When the user asks for more detail, describe a concrete scenario, not theory. Check the facts before you answer, so that a second explanation does not contradict the first.
- **Record and relay.** Give each decision an id (`D1`, `D2`) and a UTC time in the tracker, raise the row's `rev` by one, set the row back to `RUNNING`, and send it to the worker with `DECISION` and the new `rev`. When the user changes a decision, log both answers, raise the row's `rev` by one, set the row back to `RUNNING`, and send `REVISED` with the new `rev`. Every `DECISION` and `REVISED` lists, in its details, every decision in effect for the item with its current answer, so one delivered message replaces any that were lost. Any earlier approval or `PR_READY` for the item is void. The worker applies the change under a new plan number and reports again with the new `rev`. Merge only on a `PR_READY` that carries the row's current `rev`. If the affected item is already `MERGING` or `MERGED`, tell the user at once and wait for direction on that item.

## 8. Merge

Merge only with the user's explicit authorization, given at setup or later in the thread. Merge one pull request at a time, in an order recorded in the tracker that puts each dependency before its dependents. Releases and deploys happen only on an explicit request. Every step below uses the row's repository: pass `--repo <owner/repo>` to each `gh pr` and `gh run` command, and use that repository's default branch.

1. **Once per repository, check for a merge queue.** Run `gh api --paginate repos/<owner>/<repo>/rules/branches/<default branch>`. If any page lists a `merge_queue` rule, or if the check fails or is incomplete, do not merge in that repository. Give its ready pull requests and their reviewed heads to the user.
2. **Check the pull request.** It is open, mergeable and every check is green. Its head SHA equals the head of the worker's latest checked `PR_READY` that carries the row's current `rev`, the reviewed head. Its branch contains the current default branch: in a clone of the repository, run `git fetch origin <default branch> <head SHA>`, and `git merge-base --is-ancestor origin/<default branch> <head SHA>` exits with 0. If it does not, follow "When a pull request falls behind main" below first. Set the row to `MERGING` with the pull request number and that SHA. The row stays `MERGING` until steps 3 to 6 are all done.
3. **Merge.** Run `gh pr merge <n> --match-head-commit <sha>` with the repository's merge method. Never use `--auto`. Confirm with `gh pr view <n> --json state,mergeCommit` that the state is `MERGED`, and record the merge commit. If the state is not `MERGED`, keep the row at `MERGING`, stop merging, and tell the user. Do not merge the next pull request or delete the branch.
4. **Wait for main CI.**
   1. Find the expected workflows: those in the default branch's `.github/workflows` whose `push` trigger matches the default branch and whose `paths` or `paths-ignore` filters match the files the merge changed.
   2. Compare the merged code with the checked code. After `git fetch origin <default branch>`, compare `git rev-parse <merge commit>^{tree}` with `git rev-parse <head SHA>^{tree}`. When both are the same, drop each workflow that only repeats checks that passed on that head. Keep each workflow that does something new, such as publish, release, deploy, or update a server, and each one you are unsure about. When the trees differ, keep them all.
   3. If no workflow is left, record "no main CI to wait for" with the reason. If you cannot tell which workflows apply, stop merging, and ask the user how to proceed.
   4. Find each run with `gh run list --commit <merge commit> --branch <default branch> --event push --workflow <file>`. Retry once every 60 seconds inside one command for about 10 minutes. If a run does not appear, stop merging, and tell the user.
   While merging is stopped, the row stays `MERGING` with the reason in its notes. Do not delete the branch, settle the thread, or merge the next pull request until the user decides.
   5. Wait for each run by the polling rule in the user's instructions. Without one, run `gh run view <run id> --json status,conclusion` once every 60 seconds until `status` is `completed`, in one loop per run: on Claude, in the background with `t3_background_wait`, and on Codex, in the foreground with a long timeout. Stop the loop at once on a rate limit error, after three failed calls in a row, and after a time limit that fits the run. The run passed only when `conclusion` is `success`. Never use `gh run watch`: it polls every 3 seconds and can use up the account's hourly GitHub API limit. This waits for a branch run, not for a pull request.
   6. If main turns red, stop merging and follow the user's rules for a failing default branch. If the loop stopped before `completed`, or the conclusion is neither a success nor a failure, such as `cancelled`, stop merging, record the reason in the row's notes, and tell the user.
5. **Delete the branch** per the user's rules, unless another open pull request uses it as its base.
6. **Settle the worker thread** with `t3_thread_organize` and `action: "settle"`, after the quiet check in "Close out". Then set the row to `MERGED`, and start the items that wait for it.

When a pull request falls behind main:

- **No conflict, or only the changelog conflicts.** The manager may rebase the branch itself.
  1. Send `HOLD` to the worker.
  2. Rebase in the manager's own clone of the row's repository under the run directory, never in a main checkout. Keep both changelog entries.
  3. Before the push, run `git range-diff <old base>..<old head> origin/<default branch>..HEAD` and confirm that no patch differs, except in the changelog.
  4. Push with `--force-with-lease=<branch>:<old head>`.
  5. Record in the tracker the new head, the reviewed head it replaces, and "clean rebase" or "changelog-only rebase", with "range-diff checked".
  6. Wait for the pull request's CI with `watch_pull_request`, then start again from step 2 of "Merge" with the new head.
- **Anything else.** A code conflict, a range-diff that shows more than the changelog, or a failing check after the rebase goes back to the worker. Abort the rebase and send `REBASE` with the main SHA. The worker rebases, verifies again, applies its cross-review rules, and reports `PR_READY` with the new head.

## 9. Resume after an interruption

Read the tracker, then reconcile before any new action:

- The main thread: repeat step 7 of "Prepare the run" with the group in the tracker, so the manager thread is in the group, pinned, and its title starts with `MAIN `.
- Each row with a thread id: repeat step 4 of "Launch the workers", so the worker is in the run's group.
- `heartbeat: creating`: look for the schedule with `list_scheduled_tasks` by its title. Record it, or retry the creation with the same `clientRequestId`.
- `LAUNCHING`: retry `t3_thread_launch` with the same `clientRequestId`. It returns the thread that was already made. Record it, and group it as step 4 of "Launch the workers" says.
- `RUNNING`: read the worker thread and update the row.
- `MERGING`: first read the notes. If merging stopped for a user decision, wait for that decision and do nothing else on the row, whatever GitHub shows. Otherwise read the pull request. If GitHub shows it merged, record the merge commit and finish the remaining merge steps (main CI, branch, settle) before the next pull request. If not, check the pull request again from step 2 of "Merge".
- Dependencies: check every row that waits for another, as "Start items that wait for others" says.

Never start a second worker for an item before its first worker is reconciled.

## 10. Keep language and time consistent

- Say each thing once, in one language. Never repeat a message in a second language.
- Messages between agents, the brief, the status line and the envelope are English. Repository content is English.
- Chat text that a person reads, in the manager thread and in a worker thread, follows the user's language rules.
- The status line and the envelope are fixed tokens. Never translate them.
- Before you send a message to the user, check that it is in one language, and rewrite it if words in another language or script slipped in.
- The tracker stores times in UTC with a `Z` suffix. Convert them only in messages to the user, to the zone the user's rules name.

## 11. Close out

1. **Check that every worker is quiet.** Its `t3_thread_list` status is `idle`, `completed`, `interrupted`, `failed`, or `cancelled`, never `preparing`, `queued`, `starting`, `running`, or `waiting`. It has no open dialog. No manager message to it is still queued. Its last checked report is final for its item: `PR_READY` for an item that GitHub shows merged or that the manager handed to the user, `NOT_NEEDED`, or any report for an item the manager recorded as `CLOSED`. Run the same check before you settle a single worker or clean up its worktree.
2. **Check that every item is terminal** in the tracker. Give each item that is not terminal to the user explicitly in the final report, with its thread link and state. Leave its thread unsettled and keep its branch and worktree.
3. **Stop every wake.** Delete the heartbeat with `delete_scheduled_task`, including any schedule whose title carries the run id but whose id was never recorded. Confirm with `list_scheduled_tasks`. Stop every pull request watch with `unwatch_pull_request`.
4. **Settle** every worker thread whose item is terminal.
5. **Clean up** per the user's rules, in each repository of the run: worktrees, local and remote branches, temporary clones, and containers the run created. Find them with `t3_worktree_list` and `git worktree list`. Clean up only for items that are `MERGED`, `NOT_NEEDED`, or `CLOSED` without unmerged commits. Never delete an unmerged branch or a worktree with uncommitted changes.
6. **Keep the group, the title and the pin.** Leave every thread in the run's group, and leave the manager thread pinned with the `MAIN ` prefix on its title.
7. **Report** to the user, in the user's language: the outcome, a table of items with repositories, thread links and states, the decisions taken, and every leftover.

## Tracker states

| State | Meaning | Terminal |
|---|---|---|
| `QUEUED` | Waits for a later wave or for its dependency. | No |
| `LAUNCHING` | Launch requested; thread id not recorded yet. | No |
| `RUNNING` | The worker works on the item. | No |
| `PLAN_READY` | Plan waits for approval. | No |
| `DECISION_NEEDED` | Waits for a user decision. | No |
| `WAITING` | The worker waits on a named condition. | No |
| `BLOCKED` | The worker or the manager cannot continue without help. | No |
| `PR_READY` | Pull request checked and ready. | Yes, when the user merges and no item waits for it to reach `MERGED` |
| `MERGING` | Merge checks passed. The merge, main CI, branch deletion, or settle is not finished, or merging stopped for a user decision. | No |
| `MERGED` | Merged, merge commit recorded, main CI finished green or there was none to wait for, branch handled, thread settled. | Yes |
| `NOT_NEEDED` | The item no longer applies; the manager accepted the reason. | Yes |
| `CLOSED` | Stopped on purpose; the reason is recorded. | Yes |
