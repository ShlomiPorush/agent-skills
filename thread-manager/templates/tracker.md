# {TASK} tracker (manager-owned)

All times are UTC with a `Z` suffix. Convert them only in messages to the user.

## Run

- Run id: `{RUN_ID}`
- Manager: environment `{MANAGER_ENV_ID}`, thread `{MANAGER_THREAD_ID}`, title `MAIN <title>`
- Group: id `{GROUP_ID}`, name `{GROUP_NAME}`
- Heartbeat: `none` | `creating` | `<scheduled task id>` (title `{RUN_ID} heartbeat`)
- Watched pull requests: none
- Merge order: not set

## Repositories

Merge queue: not run | none on any page | present or check failed: the user merges.

| Repository | T3 project | Default branch | Base commit | Verify command | Brief | Merge queue |
|---|---|---|---|---|---|---|
| `{OWNER}/{REPO}` | `{PROJECT_ID}` | `{DEFAULT_BRANCH}` | `{BASE_COMMIT}` | `{VERIFY_COMMAND}` | `{RUN_DIR}\brief-{OWNER}-{REPO}.md` | not run |

## Setup answers

Record the user's answers word for word.

| Time (UTC) | Question | Answer |
|---|---|---|
| | Publishing mode | |
| | Who merges | |
| | Grouping and pace | |
| | Plan approval and decision authority (`PLAN_GATE`) | |

## Items

`Depends on` lists each `<item> <STATE>` the item waits for, with `met` added to each once that state is reached, or is `none`. `Grouped` is `yes` once the worker thread is in the run's group. Only threads this run manages get a row.

| Item | Repository | T3 project | Wave | Depends on | Thread | Grouped | Branch | Status | Plan | Rev | PR | Reviewed head | Updated (UTC) | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | none | | no | | QUEUED | none | 0 | | | | |

## Decisions

| Id | Time (UTC) | Item | Question | Answer | Superseded by |
|---|---|---|---|---|---|

## Log

- `<yyyy-mm-ddThh:mmZ>` <event>
