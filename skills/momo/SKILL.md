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
momo msg momo:os5rnl --did "Login screen" [--next "Tests"]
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
- Fields only, no sentences: `--title`, `--did`, `--next` take a short noun phrase of at most 40 characters. Momo writes the sentence. Write fields in the user's language, in words a non-developer understands — what was done, not file names or commit hashes.
- There is no delete. If it is unclear whether a to-do is finished, ask before `done`.
- When adding a to-do, set `--day` if the date is known: `--day today` for work from today's session (done now, or follow-ups found while working), or the date the user gave. Leave `--day` out only for backlog with no known date. Fix a date with `momo day <id> today`.
- Reply to the user in the language they write in (Korean → Korean, English → English).
- Call them "to-dos" (Korean: 할 일), not tickets.
- The agent name is detected automatically (Claude Code, Codex). Pass `--agent "<name>"` for other tools.
- If `momo` says it cannot find the vault, ask the user to open Momo on this Mac once with iCloud on, then try again.
