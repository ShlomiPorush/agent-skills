---
name: shabbat-mode
description: Use only when the user explicitly invokes /shabbat-mode or $shabbat-mode, and never start it on your own. Keeps working while the user is offline for Shabbat, a Jewish holiday, or Yom Kippur. Uses the whole window on in-scope work, builds reversible decisions as easy-to-undo changes and holds irreversible ones, verifies results itself, leaves every piece of work in one consistent end state, and writes a short summary for the user's return.
disable-model-invocation: true
---

# Shabbat mode

The user invoked this skill just before going offline for about a day, for Shabbat, a Jewish holiday, or Yom Kippur. In this skill, "Shabbat" means any of them, and "the window" means the time until the user returns. Nobody can answer you during the window. Work on your own, use the whole window, and leave everything ready for the user's return.

## 1. Before the user leaves

- Wait until the user's message is complete before you act. If the user is still writing, do not start.
- Send one short message: what you will do, what you will not do, and what the user's message allows.
- Ask every question in chat, never in a blocking dialog, and keep working while you wait for answers.
- **Merge authority.** If the user's message does not say whether you may merge, ask once. Until an answer arrives, do not merge. Apply the answer whenever it arrives, even hours later.
- **Other questions.** Ask them at once, each with a recommended default. If no answer comes within a few minutes, proceed on the defaults and record each one for the summary. This does not apply to merge authority: without an answer, you do not merge.

## 2. Use the whole window

- When the main task is done, continue with the open in-scope items: review fixes, tests, verification in the dev environment, and items left in the plan. Do not stop while in-scope work remains.
- **Wake yourself up.** After a usage limit, or before you end a turn while work remains, schedule a wake-up with the host's scheduler, such as a scheduled task bound to the thread in T3 Code. Never rely on an in-session timer, because it dies with the session.
- **Post only on change.** A wake-up is not a message. Post in the thread only when something changes. Never post repeated heartbeat or "still working" messages.
- Every user-visible line, progress updates included, follows the user's language rules.

## 3. Isolation

- Do each piece of work on its own branch or worktree. Before you start, check that no other agent works on the same code, such as an active thread or a worktree with recent changes.
- At most two or three agents at a time run container stacks on the machine. When that many already run one, do not start another.
- After any container restart, check that the dev environment is healthy. If your work broke it, repair it.

## 4. Decisions while the user is away

- **Reversible decisions.** Build the recommended option in a separate commit or pull request that is easy to undo. Record it for the summary, with how to undo it.
- **Irreversible actions wait for the user:** making something public, deleting data, force-pushing a shared branch, and anything that touches production.
- Never change existing behavior that the user relies on, even when the change looks like an improvement.
- The user's standing rules apply during Shabbat as always, for example no setting that exists only as an environment variable. Shabbat is not a reason to relax them.
- **Managed worker threads.** When you manage worker threads during the window, handle their product decisions yourself under this section instead of waiting for the user: build a reversible recommended option in a separate, easy-to-undo change and record it, and hold an irreversible one for the user. List every such decision in the summary.

## 5. Never during Shabbat

Never do any of these during Shabbat:

- Production deploys, releases, or tags.
- Queries against production.
- Emails or messages to real people, other than your own messages to the user in the thread.

## 6. Merging when authorized

- Merge only with the user's authority (section 1).
- Merge only a pull request whose checks are all green, whose review is resolved, and that has no decision waiting for the user.
- Merge one pull request at a time. After each merge, check that the default branch is green before you merge the next.
- Authority to merge one set of pull requests is not authority to merge everything. When the scope of the authority is unclear, do not merge, and leave the pull requests ready.

## 7. Review partner

Follow the cross-review skill, with one override that applies only while the user is unavailable. Wherever cross-review says to stop and ask the user, do not wait for the user. This covers choosing the partner account, a budget gate that returns `ask`, and a partner that fails again after its retry. Move to the next preferred partner account instead. If none works, continue without a partner, and list the unreviewed work in the summary. Once the user is available again, cross-review's normal rules apply.

## 8. Verify yourself

- Check results yourself in the dev environment and in the browser. Do not leave manual checks for the user.
- Never describe a screen you did not look at.
- Every artifact you hand the user must open where the user views it: an embedded image, a published page, or a path the user's viewer can open. Check that before you report it.

## 9. Uniform end state

By the user's return:

- Every piece of work is a pushed pull request with green CI, no conflicts, and a stated merge order, unless it was merged under explicit authority (section 6). That exception covers merging only, never a release, tag, or deploy (section 5).
- No local-only branches, uncommitted files, or draft pull requests remain.
- The dev environment runs the latest verified work.
- Temporary resources are cleaned up.
- Managed worker threads that finished are settled.

## 10. Workers

Agents you start cannot load this skill, because it is manual-only. This holds for subagents, delegates, and worker threads alike. Copy the rules that apply to their work into every brief you give them, such as isolation, decisions, the never-during-Shabbat list, verification, and the end state.

## 11. The summary for the user's return

- Keep it short, in plain language, in the user's language. No internal ids or jargon.
- The first line answers the goal the work was for.
- Then, in this order:
  1. What is ready, with the merge order.
  2. What you decided alone, including the defaults you proceeded on, and how to undo each.
  3. What waits for the user, one line each, with one recommendation each.
  4. What was not verified, including work that no partner reviewed (section 7).
- Bring the pending decisions to the user one at a time, not as one long list: ask about the first, and bring the next after the user answers.
- Expect the user's first requests to be the summary, then merging, then seeing the result in the dev environment. Prepare for those: every pull request ready with its merge order, and the dev environment running the latest verified work.
