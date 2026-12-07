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
momo msg momo:os5rnl --did "Changed: you can sign in with email" [--did "Status: Done"] [--next "Release"]   # one session = one message, up to 5 --did lines of 80 chars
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
- Keep fields short and in the user's language: `--title` up to 40 characters, each `--did` line up to 80 (shape in Wording below).
- `rename` and `edit` only record history — they do not post to the day's chat. `edit` refuses messages a person wrote; leave a new message instead.
- There is no delete. If it is unclear whether a to-do is finished, ask before `done`.
- Keep to-dos big: one to-do per feature or goal (an epic). Steps, fixes, and individual bugs inside it are not new to-dos — log them on that to-do with `momo msg`. Before adding, run `momo list` and look for a to-do that already covers the work; if there is one, add messages there. Add a new to-do only for work big enough to finish on its own.
- When adding a to-do, set `--day` if the date is known: `--day today` for work from today's session (done now, or follow-ups found while working), or the date the user gave. Leave `--day` out only for backlog with no known date. Fix a date with `momo day <id> today`.
- Reply to the user in the language they write in (Korean → Korean, English → English).
- Call them "to-dos" (Korean: 할 일), not tickets.
- The agent name is detected automatically (Claude Code, Codex). Pass `--agent "<name>"` for other tools.
- If `momo` says it cannot find the vault, ask the user to open Momo on this Mac once with iCloud on, then try again.

## Wording — a briefing for a PM

A message is a briefing for a PM, not a dev log. After reading it they should know four things without asking: what changed, how far it got, what to watch out for, and what's next.

### Fields — always in the same place (one session = one message, up to 5 `--did` lines + `--next`)

| Field                | What goes in it                                                                          |
| -------------------- | ---------------------------------------------------------------------------------------- |
| `Changed: …`         | What changed for the user — always first. Up to two lines, most important first          |
| `Status: …`          | One of the status words below                                                            |
| `Checked: …`         | How it was verified and what that means. Include what wasn't checked and remaining risks |
| `Decide: …`          | Anything the PM needs to decide — only if there is something                             |
| `--next` → "Next: …" | One next step                                                                            |

Keep the field names and order fixed so a PM can scan just the "Status:" lines across messages. Leave out fields that don't apply.

### Status words — never mix them up

| Word        | Meaning                                 |
| ----------- | --------------------------------------- |
| Done        | Built                                   |
| Verified    | Confirmed working by tests or on screen |
| Released    | Users can use it now                    |
| In progress | Still being worked on                   |
| Planned     | Coming later                            |
| Decide      | Needs a PM decision                     |

Don't call built work released. Don't call untested work verified.

### How to write

- One point per line. Don't chain several things with commas. Up to 80 characters a line.
- Show purpose and result. No task lists or process (file edits, refactors, builds).
- Avoid dev terms; if one is needed, add a short explanation. Use the app's feature names consistently.
- Explain numbers instead of listing them ("all tests pass, existing features included", not "1,863 tests pass").
- Only what was actually done. If the purpose or user impact is unclear, don't make it up.
- These rules change only the wording and order of the message — the automatic history (who, when, what) stays as is.

Example:

```
momo msg momo:os5rnl \
  --did "Changed: coding AIs can rename to-dos and fix their own messages" \
  --did "Status: Done · guide page Released" \
  --did "Checked: all tests pass · not yet checked in the app" \
  --did "Decide: publish 0.2.0 to the public repo for testers?" \
  --next "Publish to the public repo"
```
