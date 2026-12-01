# ste-prompt

Make your AI assistant write in **Simplified Technical English (STE)**.

STE is a controlled language. The aerospace industry uses it for maintenance manuals. The specification is **ASD-STE100**. STE text is short, clear, and easy to translate. Non-native English speakers read it with fewer errors.

This repo gives you a ready rule set for Claude, ChatGPT, Cursor, and other assistants.

## Before and after

**Before (typical AI reply):**

> Sure! To get this up and running, you'll want to go ahead and set up your environment variables first, and then you can kick off the build process by running the following command, which should hopefully take care of everything.

**After (STE):**

> 1. Set the environment variables.
> 2. Start the build with this command:
>
> ```
> make build
> ```

## How to use

| Tool | File |
|---|---|
| Any assistant (system prompt) | [`STE-RULES.md`](STE-RULES.md) |
| Claude Code | [`integrations/CLAUDE.md`](integrations/CLAUDE.md) — copy into your project `CLAUDE.md` |
| Claude Code (skill, on request only) | [`integrations/skills/ste/`](integrations/skills/ste/SKILL.md) — copy the `ste` folder to `~/.claude/skills/` or `.claude/skills/`, then type `/ste` or ask for STE |
| Agent-to-agent handoffs (Claude Code skill) | [`integrations/skills/ste-handoff/`](integrations/skills/ste-handoff/SKILL.md) — copy the `ste-handoff` folder to `~/.claude/skills/` or `.claude/skills/`. Claude uses it when it delegates to subagents or reports back |
| Cursor | [`integrations/cursor/ste.mdc`](integrations/cursor/ste.mdc) — copy to `.cursor/rules/` |
| ChatGPT / Claude.ai | [`integrations/custom-instructions.txt`](integrations/custom-instructions.txt) — paste into custom instructions or preferences |

## What the rules cover

- Approved, simple words. One word, one meaning.
- Active voice. Simple tenses only.
- Maximum 20 words for each procedure sentence. Maximum 25 words for each description sentence.
- One instruction in each sentence.
- Code, commands, and quotes stay unchanged.

## Limits

- This is a summary of the main rules. It is not the full specification.
- The STE dictionary is not included. The assistant uses its own knowledge of common, simple words.
- AI models sometimes break rules. Check important text.

## Official specification

ASD-STE100 is a specification of ASD (AeroSpace and Defence Industries Association of Europe). You can request the official issue at [asd-ste100.org](https://www.asd-ste100.org/).

This project is not affiliated with or endorsed by ASD.

## License

MIT
