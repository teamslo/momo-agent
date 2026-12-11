---

name: momo
description: View, add, and complete the user's Momo to-dos, and log what was done as messages and screenshots. Use when the user gives a `momo:xxxxxx` id, mentions Momo to-dos, or asks to "log it in Momo" / "Momo에 남겨".
---

# Momo

Momo is the user's to-do app. `momo.mjs` (next to this file) reads and writes the user's Momo vault on this Mac with the same engine the app uses. Changes show up in the app right away, and every message and history entry records which agent wrote it.

Run it with Node: `node "<this skill's folder>/momo.mjs" <command>`. Below, `momo` means that.

## Commands

```
momo list [--project <name>] [--day today] [--done]       # open to-dos, each line has its momo:id
momo show momo:os5rnl                                     # title · project · date · messages · history
momo add --title "Login screen" [--project <name>] [--day today]
momo day momo:os5rnl today                               # move the date (tomorrow · YYYY-MM-DD · none)
momo rename momo:os5rnl --title "Login screen"           # rename; the old name stays in history
momo edit momo:os5rnl [--post 1] --head "Email sign-in added" --did "Sign in with the email you joined with"   # fix a message an agent left (1 = newest)
momo msg momo:os5rnl --head "Title" [--why "Intro sentence"] --did "Change" [--did …] [--result "Result"] [--next "Next step"]   # one session = one message
momo attach momo:os5rnl shot.png [--did "Login screen"]
momo done momo:os5rnl
```

Ids are what the app's [Copy ID] gives (`momo:os5rnl`); `os5rnl` also works.

## First use

If the user has just installed Momo or asks how to use it, explain these steps briefly in their language:

1. Ask "Show me today's Momo to-dos" — open to-dos come with ids like `momo:os5rnl`.
2. Hand over work with the id: "Continue momo:os5rnl" (Momo: to-do ⋯ › Copy ID).
3. When done: "Log what you did in Momo" — a message and the to-do card show up in that day's chat in Momo.
4. When finished: "Complete it."

## Rules

- When the user gives a `momo:` id, run `momo show` first and start from it.
- Never edit the vault's files directly — always use `momo`.
- Field limits: `--title` up to 40 characters, `--head` 60, `--why` 140, `--did` 5 lines, `--result` · `--next` 3 lines, 100 per line (shape in Wording below).
- `rename` and `edit` only record history — they do not post to the day's chat. `edit` refuses messages a person wrote; leave a new message instead.
- There is no delete. If it is unclear whether a to-do is finished, ask before `done`.
- Keep to-dos big: one to-do per feature or goal (an epic). Steps, fixes, and individual bugs inside it are not new to-dos — log them on that to-do with `momo msg`. Before adding, run `momo list` and look for a to-do that already covers the work; if there is one, add messages there. Add a new to-do only for work big enough to finish on its own.
- When adding a to-do, set `--day` if the date is known: `--day today` for work from today's session (done now, or follow-ups found while working), or the date the user gave. Leave `--day` out only for backlog with no known date. Fix a date with `momo day <id> today`.
- Use the user's language for replies and fields — natural Korean, or short, native English. Never mix the two or translate word for word.
- Call them "to-dos" (Korean: 할 일), not tickets.
- The agent name is detected automatically (Claude Code, Codex). Pass `--agent "<name>"` for other tools.
- If `momo` output ends with a `[Momo 도구 새 판 …]` line, tell the user once in their language that a newer Momo tool is out, and run the update command on that line only if they agree.
- If `momo` says it cannot find the vault, ask the user to open Momo on this Mac once with iCloud on, then try again.

## Wording

One session = one message, a briefing for a PM who isn't a developer. After reading it they know where things stand, what changed, and what's next.

```
momo msg momo:os5rnl \
  --head "Momo 1.0.5 release status" \
  --why "Mac 1.0.5 is out, and iOS 1.0.5 is waiting for App Store review." \
  --did "Notes: you can keep notes you often open in a 'Pinned' group at the top." \
  --did "Editing: bold, highlight, check, code, and link buttons were added." \
  --did "Mac: ⌘+ / ⌘− changes the note text size." \
  --result "All tests passed (e1f15b01)." \
  --next "Once iOS is approved, we'll tell beta testers about the update."
```

- Write every field as full sentences (in Korean, the polite 해요 style). Don't chain noun phrases with "·".
- Separate area and change with a colon. In Korean, never use em-dashes (—); in English they are fine.
- Lead with what a person notices; commits and files in parentheses only when needed.
- `--head`: the title, one line. `--why`: where things stand, 1–2 sentences.
- `--did`: one change per line, "Area: what changed, as a sentence." → "Key changes".
- `--result`: only what you verified. `--next`: what's left, including anything unchecked → "Next".
- Momo adds the section labels and drops empty ones, and shows the date and agent — don't repeat them.
