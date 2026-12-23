# Humanizer Skill (EN / ZH)

Stop telling Claude to *"humanize your writing."* Give it the actual [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) checklist as a reusable Skill.

Built from WikiProject AI Cleanup's documented patterns (26 English AI-writing patterns across Categories A–F) plus 7 Chinese AI-tell categories, with strict factual guardrails so edits never distort numbers, quotes, or meaning.

---

## Same Prompt: Before vs. After

**Before (Plain Claude — *"Make this sound human"*)**
> We're thrilled to unveil our reimagined onboarding — a pivotal step as we delve into a richer tapestry of user experience. It's not just a feature, it's a testament to seamless, intuitive, and vibrant journeys.

**After (With `humanizer` Skill ON)**
> We shipped a new onboarding flow today. New users now set up their workspace in three steps instead of eight.

---

## Quick Start

### Option 1: Claude Code / Cursor / Codex / Local Agent Skills
Clone straight into your skills directory:

```bash
git clone https://github.com/Nicolechan-stack/humanizer-skill.git ~/.claude/skills/humanizer
```

Then ask Claude:
> *"Use the humanizer skill to clean up this draft."*

### Option 2: Claude.ai (2-Step Setup)
1. Download [`SKILL.md`](./SKILL.md) and [`references/patterns-en-wikipedia.md`](./references/patterns-en-wikipedia.md) (and [`references/patterns-zh-ai-tells.md`](./references/patterns-zh-ai-tells.md) if you also edit Chinese text).
2. In Claude, upload them or run `/skill-creator` to save them as your reusable `humanizer` skill.

---

## What's Inside

- [`SKILL.md`](./SKILL.md) — Core editing workflow, 5 strict factual-protection guardrails, voice calibration rules, and output modes.
- [`references/patterns-en-wikipedia.md`](./references/patterns-en-wikipedia.md) — 26 English AI-writing patterns (Categories A–F) distilled from `Wikipedia:Signs of AI writing`.
- [`references/patterns-zh-ai-tells.md`](./references/patterns-zh-ai-tells.md) — 7 Chinese AI-writing pattern categories with concrete rewrites.

---

## Credits & License

- Based on [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (WikiProject AI Cleanup) and MIT-licensed [`blader/humanizer`](https://github.com/blader/humanizer) v5.0.2, extended with Chinese AI-tell patterns and stricter factual guardrails.
- Licensed under the [MIT License](./LICENSE).
