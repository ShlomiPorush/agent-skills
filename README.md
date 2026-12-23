# agent-skills

Personal [Agent Skills](https://code.claude.com/docs/en/skills) that work with both **Claude Code** and **Codex**. Each skill is a folder with a `SKILL.md` file (`name` + `description` frontmatter), the shared format both tools understand.

## Skills

| Skill | What it does |
|---|---|
| [`agent-access`](agent-access/SKILL.md) | Adds person-approved agent connection to a web product: AI agents such as Claude Code, Codex and MCP clients act in it for a person who approves them in the browser, through an MCP server with OAuth 2.1 and an agent skill the product serves. Distilled from n8n-ops and Comply: an ordered adoption workflow, the rules, the lessons learned, and client script templates in Node, PowerShell and sh with a contract test suite. |
| [`catch-up`](catch-up/SKILL.md) | Checks whether the work of an old thread is still needed, and runs only when invoked by name. It either drops the work, closing the thread's own PRs and issues, asking before it comments on a teammate's PR, cleaning up and settling the thread, or continues it by rebasing onto the latest base, running focused checks, pushing with `--force-with-lease`, and summarizing where it stands. |
| [`cross-review`](cross-review/SKILL.md) | Brings a partner agent from the other model provider into T3 Code to review plans and results, by risk tier. A bundled PowerShell gate reads only the usage limits from T3's cache and says whether the partner's quota allows a review. |
| [`debloat`](debloat/SKILL.md) | Finds over-engineering in a whole project, or in a change such as a branch or a pull request, only when the user asks, and replaces it with what the problem needs while the product stays the same. The plan names the excess of every mechanism that it changes. The change, or each area of the project, is simplified once, checked by a clean agent for what the simplification broke, and fixed once. When asked, it also brings the README of a project to a fixed format and moves the rest to `docs/`. |
| [`file-pr`](file-pr/SKILL.md) | Reviews the current Git branch and files a concise, review-ready pull request that follows the repository's contribution rules, without merging or deploying. |
| [`html-communication`](html-communication/SKILL.md) | Presents plans, specs, reports, and UI mock comparisons as self-contained Hebrew HTML documents with correct right-to-left layout, in one shared visual style from a bundled template. A bundled PowerShell script embeds the fonts (Onest, Noto Sans Hebrew, IBM Plex Mono, under the SIL Open Font License) and checks each document for what YAAPS would reject before it is published. |
| [`html-email`](html-email/SKILL.md) | Builds and fixes the HTML email an application sends so it reads well in light and dark mode, including dark mode in the Outlook app and Outlook on the web, keeps its direction in a right-to-left client, keeps client-made date links from turning blue, puts small charts inside an email, and verifies everything with real test sends. Backed by measurements on real clients. |
| [`project-map`](project-map/SKILL.md) | Draws and updates a self-contained Hebrew HTML map of the project: its main parts, the status of each part with evidence, blockers, progress toward the next milestone, open decisions, and the recommended next step. A bundled PowerShell script embeds the fonts and validates every map before it is reported. |
| [`session-transfer`](session-transfer/SKILL.md) | Classifies session IDs for same-platform resume and routes cross-platform moves through a safe handoff packet. For T3 IDs, its Windows resolver uses the system `winsqlite3.dll`; Python is not required. |
| [`shabbat-mode`](shabbat-mode/SKILL.md) | Keeps an agent working while the user is offline for Shabbat, a Jewish holiday or Yom Kippur, and runs only when invoked by name. It uses the whole window on in-scope work, builds reversible decisions as easy-to-undo changes and holds irreversible ones, never deploys to production, releases or messages real people, verifies results itself, leaves every piece of work as a ready pull request unless it was merged with the user's authority, and ends with a short summary that answers the goal first. |
| [`thread-manager`](thread-manager/SKILL.md) | Lets one main thread in T3 Code split work into items, launch each in its own top-level worker thread, in one or several repositories, and manage them to completion, so the user talks only to the main thread. It puts the threads in one group and marks the main one with `MAIN `, and starts an item that waits for another once that item reaches the named state. Covers one batch of setup questions, launch settings, a shared worker brief and a tracker template, push messages with a fixed status line, a fallback heartbeat, a lock for a shared verify stack, product decisions taken to the user, serial merges only when authorized, and close-out. |
| [`v3-ui-style`](v3-ui-style/SKILL.md) | Replicates the mailcow Logs Viewer v3 design system in another project: the look as tokens and component rules, and 255 behavior rules in 16 area files (dialogs and phone sheets, tables, forms, saving, search, navigation and more), with a short guide for React and Tailwind projects. The v3 frontend code the rules cite is bundled for reference. |

## Third-party skills

`install.ps1` also links a curated subset of [mattpocock/skills](https://github.com/mattpocock/skills), cloned as a **sibling** of this repo (never vendored, so upstream updates arrive with a `git pull`):

| Skill | Why it's here |
|---|---|
| `grilling` + `grill-me` | Relentless interview that closes every design branch before any code is written. |
| `diagnosing-bugs` | Disciplined debug loop with instrumentation, instead of guess-and-retry. |
| `handoff` | Compacts a long conversation into a handoff document (written to the OS temp dir). |
| `prototype` | Throwaway prototype answering one design question: a single HTML file or UI variations. |

Edit the `$externalPaths` list in `install.ps1` to change the selection.

## Install

Clone both repos as siblings, then link every skill into the agent-specific skill folders (`~/.claude/skills/` and `~/.codex/skills/`):

```powershell
git clone https://github.com/ShlomiPorush/agent-skills
git clone https://github.com/mattpocock/skills mattpocock-skills   # optional
cd agent-skills
pwsh ./install.ps1
```

The script creates a directory junction per skill (Windows, no admin rights needed), so both agents read straight from the source repos. It links only directories that contain a `SKILL.md`, so non-skill folders are ignored. On macOS/Linux, create symlinks instead:

```bash
for skill in */SKILL.md ../mattpocock-skills/skills/*/{grilling,grill-me,handoff,diagnosing-bugs,prototype}/SKILL.md; do
  [ -e "$skill" ] || continue
  dir=$(cd "$(dirname "$skill")" && pwd)
  ln -sfn "$dir" ~/.claude/skills/"$(basename "$dir")"
  ln -sfn "$dir" ~/.codex/skills/"$(basename "$dir")"
done
```

## Updating

Edit a skill here (or through the linked folder, same files), then commit and push. On other machines, `git pull` is enough. After adding a **new** skill folder, rerun the install step once to link it.

## Layout

```
agent-skills/
  <skill-name>/
    SKILL.md            # instructions + name/description frontmatter
    agents/openai.yaml  # optional Codex display metadata
  reports/              # generated HTML write-ups (git-ignored, never linked)
  install.ps1
```

## License

[MIT](LICENSE)
