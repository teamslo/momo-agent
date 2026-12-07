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
momo edit momo:os5rnl [--post 1] --did "Login screen" [--next "Tests"]   # fix a message an agent left (1 = newest)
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
- Fields only, no sentences: `--title`, `--did`, `--next` take a short noun phrase of at most 40 characters. Momo writes the sentence. Write fields in the user's language (see Wording below).
- `rename` and `edit` only record history — they do not post to the day's chat. `edit` refuses messages a person wrote; leave a new message instead.
- There is no delete. If it is unclear whether a to-do is finished, ask before `done`.
- Keep to-dos big: one to-do per feature or goal (an epic). Steps, fixes, and individual bugs inside it are not new to-dos — log them on that to-do with `momo msg`. Before adding, run `momo list` and look for a to-do that already covers the work; if there is one, add messages there. Add a new to-do only for work big enough to finish on its own.
- When adding a to-do, set `--day` if the date is known: `--day today` for work from today's session (done now, or follow-ups found while working), or the date the user gave. Leave `--day` out only for backlog with no known date. Fix a date with `momo day <id> today`.
- Reply to the user in the language they write in (Korean → Korean, English → English).
- Call them "to-dos" (Korean: 할 일), not tickets.
- The agent name is detected automatically (Claude Code, Codex). Pass `--agent "<name>"` for other tools.
- If `momo` says it cannot find the vault, ask the user to open Momo on this Mac once with iCloud on, then try again.

## Wording — easy to scan

Readers are usually developers, so dev terms (API, commits, function names) are fine. What matters is that every message follows the same shape so it can be scanned.

- **One message = one change.** Don't pack several things into one field. If a session did several things, write several messages.
- **Shape: `where — what` (+ `→ result`).** Lead with the feature or screen, then what was done, then the reason or effect after `→` if there is one. `--next` holds one next step.
- **Keep the order.** When logging several messages at once: what was done → what was checked (tests, deploy). Put `--next` only on the last one.
- **Cut filler.** No empty words ("work on", "related", "etc."), no lists of file paths, no repeating the same thing.

| Hard to read                           | Easy to read                          |
| -------------------------------------- | ------------------------------------- |
| Admin page related work etc.           | Admin prompts — changed only → faster |
| Edit checkSet, tryPrompts, COPY_SCRIPT | Admin buttons — "Testing with AI…"    |
| biome format, CI fixes and tests       | CI proxy check — formatting → passes  |
| Tests and deploy done                  | Checked — 194 tests pass, deployed    |
