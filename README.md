# new-template — Claude Code Skill

> v1.0.0 · `storybook ` `templates ` `gpt-image ` `children ` `personalisation ` `content-generation`

## What it does

Author and ship a new Mode 1 pre-written story template for a children's storybook platform. Covers the full workflow: JSON story structure with personalisation placeholder tokens, 13-page narrative arc, GPT Image illustration prompt rules (age-anchoring, heritage softening, no identity drift from costume changes), running the pre-generation script, reviewing illustration quality, wiring the template into the frontend picker, and running end-to-end tests. The template pattern — pre-written content + placeholder substitution at personalisation time — applies to any product that needs instant zero-AI-cost delivery with pre-generated assets.

## Install

```bash
curl -sL https://raw.githubusercontent.com/liliyustorm/new-template/main/SKILL.md \
  > ~/.claude/skills/new-template.md
```

Or copy the raw `SKILL.md` contents to `~/.claude/skills/new-template.md`.

## Use

Once installed, invoke with:

```
/new-template
```

Or describe what you want:

> "Run /new-template"

See `SKILL.md` for the full prompt and context the skill loads.

## Homepage

https://www.onceuponmebooks.com
