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
- Write fields in the user's language: `--title` up to 40 characters, `--head` 60, `--why` 140, `--did` 5 lines, `--result` · `--next` 3 lines, 80 per line (shape in Wording below).
- `rename` and `edit` only record history — they do not post to the day's chat. `edit` refuses messages a person wrote; leave a new message instead.
- There is no delete. If it is unclear whether a to-do is finished, ask before `done`.
- Keep to-dos big: one to-do per feature or goal (an epic). Steps, fixes, and individual bugs inside it are not new to-dos — log them on that to-do with `momo msg`. Before adding, run `momo list` and look for a to-do that already covers the work; if there is one, add messages there. Add a new to-do only for work big enough to finish on its own.
- When adding a to-do, set `--day` if the date is known: `--day today` for work from today's session (done now, or follow-ups found while working), or the date the user gave. Leave `--day` out only for backlog with no known date. Fix a date with `momo day <id> today`.
- Reply to the user in the language they write in (Korean → Korean, English → English).
- Call them "to-dos" (Korean: 할 일), not tickets.
- The agent name is detected automatically (Claude Code, Codex). Pass `--agent "<name>"` for other tools.
- If `momo` says it cannot find the vault, ask the user to open Momo on this Mac once with iCloud on, then try again.

## Wording

One session = one message, a briefing for someone who isn't a developer. After reading it they know what changed, why, where things stand, and what's next.

```
momo msg momo:os5rnl \
  --head "New messages are easier to spot" \
  --why "A small dot now marks new messages instead of a number." \
  --did "iPhone: accent dot on the agent icon" \
  --did "Mac: dots by the momo label and sidebar button" \
  --did "App icon and push: number kept" \
  --result "Tests passed, merged to main (e1f15b01)" \
  --next "Check the dot on iPhone and Mac"
```

- Momo adds the section labels (What changed · Result · Next steps) and drops empty ones. Date and agent name are shown by the app — don't repeat them.
- Write in the user's language, natively — Korean as natural Korean, English as short, direct English. Never translate word for word, never mix the two.
- `--head`: the change a person notices, in one line; any number at the end. `--why`: one or two sentences on what and why.
- `--did`: one idea per line, "Area: what changed".
- `--result`: only what you verified (tests, release, commit). Anything unchecked goes in `--next` as "check on …".
- Plain words first; technical ids (commits, files) in parentheses. No decorative emoji.
