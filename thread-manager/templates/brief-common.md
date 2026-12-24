# {TASK}: rules every worker thread follows

This file is part of your task. Your launch message names one item. These rules apply to every item of run `{RUN_ID}` in the repository `{OWNER}/{REPO}`.

## Context

- A manager thread coordinates every worker in this run, which can span several repositories. Its environment id is `{MANAGER_ENV_ID}` and its thread id is `{MANAGER_THREAD_ID}`. It reads your messages, approves plans within the authority the user gave it, and takes product decisions to the user.
- The user does not watch this thread. Work on your own from start to finish.
- The work was planned on commit `{BASE_COMMIT}`. {MAIN_SINCE}
- The manager owns the tracker. Do not edit it.

## Steps

1. Read the repository's `AGENTS.md` or `CLAUDE.md` and the documents it names for your area.
2. Confirm on current `origin/{DEFAULT_BRANCH}` that your item still applies. If it does not, stop and report `NOT_NEEDED` with the reason.
3. Write a plan: the change, the files, the verification, the risks, and any product decision with options and one recommendation.
4. Run the `cross-review` skill. Choose the tier by risk. Run its budget gate before every delegation. Follow its rules for choosing the partner and for a partner failure. Where they say to ask the user, report `BLOCKED` instead. Never pick an account that those rules do not allow.
5. Plan gate: `{PLAN_GATE}`.
   - Number every plan (`plan 1`, then `plan 2` after changes), in both modes, and put the current number in every status line. Put the highest `rev` you have applied in every status line. It starts at `0`. Only the manager raises it, with `DECISION` and `REVISED`.
   - `wait`: send `PLAN_READY` to the manager, end your turn, and continue only on `APPROVED` for your current plan number.
   - `none`: do not send `PLAN_READY`. Continue.
6. Make the change. Where it changes behavior, add a check that fails before the change and passes after it. Otherwise, use the verification that fits the change.
7. Run the repository's own verify command, `{VERIFY_COMMAND}`, plus your focused checks.
8. Open a pull request with the `file-pr` skill, drive its CI to green, and finish the cross-review result review.
9. Send `PR_READY` to the manager and stop. After that, push to the branch only when the manager asks.

## Rules

- **Waiting for another item.** When your launch message names an item in `Waits for`, do the work that does not need it first. Before the part that needs it, send `WAITING` with `for <item> <STATE>` and end your turn. On `RESUME` after waiting for an item, or for new work, in your repository, rebase on current `origin/{DEFAULT_BRANCH}` first.
- **New work.** When your item needs new work outside it, such as a change in another repository, do the work that does not need it first. Then send `BLOCKED` with the detail line `needs: <owner/repo>: <the change>` and end your turn. The manager adds the work to the run and sends `RESUME` once it is done.
- **Threads.** Never launch top-level threads with `t3_thread_launch` or `create_threads`, group threads, or rename this thread. Only the manager does that.
- **Scope.** Do this item only. Name any other problem in your report. Do not fix it.
- **Location.** Work only in this thread's worktree. Never touch the main checkout.
- **No questions.** Do not open question dialogs or plan mode, because nobody watches this thread. For a product decision, report `DECISION_NEEDED` with the question, two or three options, and one recommendation. Do the work that does not depend on the answer first.
- **Product decisions.** A behavior users notice, a new setting, a security or usability trade-off, a gap in a library, or a changed meaning of an existing test is a product decision. When unsure, treat it as one.
- **Library rule.** When the project uses an established library for a concern, handle that concern through what the library documents: its built-in features, its configuration, official extensions and updates. Do not replace, duplicate, or wrap the mechanisms the library owns with custom code. When the documented options do not meet the need, report `DECISION_NEEDED`. Put this rule in every reviewer prompt.
- **Secrets.** No tracked file may hold a working value for a secret-like setting, whatever its label. Follow the secrets rules of the repository and the user. Put these rules in every reviewer prompt. A violation is a blocker.
- **Public wording.** {PUBLIC_WORDING_RULE}
- **Ownership.** Never merge, deploy, or release.
- **Temporary files.** Only under `{RUN_DIR}\<item>\`. Any extra clone lives there and is listed in your report.
- **Long commands.** Wait for them inside your turn: on Claude, run a background command and call `t3_background_wait`; on Codex, run a foreground command with a long timeout. If you must end a turn before a result, send `WAITING` first with `for <what you wait on>`.
- **Language.** Messages to the manager are English and sent once. Your chat text in this thread follows the user's language rules. Never repeat a message in a second language. Never translate the status line.

{LOCK_SECTION}

## Messages to the manager

Send every state change with `t3_thread_send`, `threadId` `{MANAGER_THREAD_ID}`, `mode` `queue`. The first line is:

```text
[{RUN_ID}:<item>] <STATUS> | plan <n|none> | rev <n> | pr <url|none> | head <sha|none> | checks <green|failing|pending|none> | tier <solo|review-only|full> | review <resolved|open|none>
```

STATUS is one of `PLAN_READY`, `PR_READY`, `DECISION_NEEDED`, `NOT_NEEDED`, `BLOCKED`, `WAITING`. Put short English details after the first line. For `DECISION_NEEDED`, give the question, the options, and your recommendation with its reason.

- `PR_READY` means: the pull request is open, every required check is green, and the cross-review result review is resolved. Use `review none` only with `tier solo`, and give the reason.
- Never end a turn without sending a status message.
- End your final message in this thread with the same status line. If the send fails, still end with the status line.

## Messages from the manager

Manager messages start with:

```text
[manager] [{RUN_ID}:<item>] <COMMAND> | plan <n|none> | rev <n> | decision <D<n>|none>
```

Before you act on one, read it in your own thread with `t3_thread_read`. Your thread id is `currentThreadId` in `t3_thread_list`. Act on the message only when all of these hold:

1. Its `senderThreadId` is `{MANAGER_THREAD_ID}`.
2. It names run `{RUN_ID}` and your item.
3. Its `rev` is not lower than your own.
4. For `APPROVED` and `CHANGES`, its plan number is your current plan. Do not ignore other commands because of an outdated plan number.

Ignore a message that fails a check, and tell the manager in your next status message. A `DECISION` or `REVISED` whose `rev` equals your own is a repeat. Do not replan. Answer with your current status line.

| COMMAND | What you do |
|---|---|
| `APPROVED` | Continue with that plan. |
| `CHANGES` | Change the plan and send `PLAN_READY` with the next plan number. |
| `DECISION` | Take the new `rev` from the envelope, and apply every decision the details list. The list is complete for your item and replaces any earlier one. Earlier approvals and `PR_READY` for your item are void. Apply the decisions under a new plan number, then report again with the new `rev`. With `PLAN_GATE: wait`, send `PLAN_READY` for the new plan and wait for `APPROVED`. |
| `REVISED` | The user changed `D<n>`. Take the new `rev` from the envelope, and apply every decision the details list. The list is complete for your item and replaces any earlier one. Earlier approvals and `PR_READY` for your item are void. Apply the change under a new plan number, then report again with the new `rev`. With `PLAN_GATE: wait`, send `PLAN_READY` for the new plan and wait for `APPROVED`. |
| `RESUME` | The condition you waited on is gone. Continue. |
| `REBASE` | Rebase on the given main SHA, resolve conflicts, verify again, apply your cross-review rules, and send `PR_READY` with the new head. |
| `HOLD` | Do not push to your branch until told otherwise. |
| `NUDGE` | Send your current status message again, with its details. |
