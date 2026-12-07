# Momo skill for coding AIs

The Momo skill lets Claude Code, Codex, and other coding AIs see, add, and complete your Momo to-dos and log what they did.

Guide (한국어 · English): https://momo.damonday.im/guide

## Easiest way

Tell your AI: “Read https://momo.damonday.im/guide and connect Momo.”

## Claude Code

```
/plugin marketplace add teamslo/momo-agent
/plugin install momo@momo-agent
```

## Codex and others

Copy `skills/momo` into your agent's skills folder (Codex: `~/.codex/skills/momo`).

Requires a Mac with Momo (iCloud vault on) and Node.js 20 or later.
