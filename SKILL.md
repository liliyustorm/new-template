---
name: new-template
version: 1.0.0
description: >
  Author and ship a new Mode 1 pre-written story template for a
  children's storybook platform. Covers the full workflow: JSON story
  structure with personalisation placeholder tokens, 13-page narrative
  arc, GPT Image illustration prompt rules (age-anchoring, heritage
  softening, no identity drift from costume changes), running the
  pre-generation script, reviewing illustration quality, wiring the
  template into the frontend picker, and running end-to-end tests.
  The template pattern — pre-written content + placeholder substitution
  at personalisation time — applies to any product that needs instant
  zero-AI-cost delivery with pre-generated assets.
author: onceuponmebooks
homepage: https://www.onceuponmebooks.com
tags: [storybook, templates, gpt-image, children, personalisation, content-generation]
---

# New Template

Add a new Mode 1 pre-written story template to the Once Upon Me template library. Mode 1 delivers instant personalization with zero AI cost at order time — the story is pre-written and the illustrations are pre-generated.

## Current templates

```
templates/
├── cartoon-girl.json   — "[CHILD_NAME] and the Rainbow Forest"
├── cartoon-boy.json    — "[CHILD_NAME] and the Pirate Map"
├── realistic-girl.json — "[CHILD_NAME]'s Journey to the Stars"
└── realistic-boy.json  — "[CHILD_NAME] and the Last Dinosaur"
```

Slots still open: `cartoon-neutral`, `realistic-neutral`, `painterly-*`, `watercolor-*`, `vintage-*`. Adding one new template = 13 illustration credits (~$0.52 GPT Image cost, one-time).

## Step 1 — Decide the template identity

A template needs:
- **`id`** — kebab-case slug (e.g. `watercolor-girl`). Must match the filename.
- **`style`** — one of: `cartoon` | `realistic` | `painterly` | `watercolor` | `vintage` | `3d`
- **`heroGender`** — `girl` | `boy` | `neutral`
- **`title`** — `[CHILD_NAME] and the ...` (keep placeholder literal)
- **`description`** — one sentence shown in the template picker (e.g. "A magical underwater adventure for little ocean lovers.")
- **`heroName`** — placeholder name used in the pre-generated illustration prompts (e.g. `Lily`, `Jack`)

## Step 2 — Write the story JSON

Create `templates/<id>.json` with this structure:

```json
{
  "id": "<id>",
  "title": "[CHILD_NAME] and the ...",
  "style": "<style>",
  "heroGender": "<girl|boy|neutral>",
  "heroName": "<placeholder_name>",
  "description": "<one sentence for the picker>",
  "illustrations": [],
  "pages": [
    {
      "page": 1,
      "text": "...[CHILD_NAME]...[PRONOUN_THEY]...[PRONOUN_THEIR]...[PRONOUN_THEM]...",
      "image_prompt": "..."
    }
    // ... 13 pages total
  ]
}
```

**Placeholder tokens** (all replaced at personalization time):
- `[CHILD_NAME]` — child's name
- `[PRONOUN_THEY]` — they/he/she
- `[PRONOUN_THEIR]` — their/his/her
- `[PRONOUN_THEM]` — them/him/her

**Story structure (13 pages):**
- Page 1: Ordinary world + inciting incident (child discovers something extraordinary)
- Pages 2-3: Enter the new world, first challenge or friend met
- Pages 4-6: Rising action — at least 2 more characters/creatures met, each with a small challenge
- Pages 7-9: Midpoint complication, stakes raised, child must use a skill or quality
- Pages 10-11: Dark moment + resource discovered (internal or external)
- Page 12: Climax — child solves the central problem
- Page 13: Resolution + return home, emotional payoff, thematic closing line

**Text per page:** 3-4 sentences, ~60-100 words. Warm, read-aloud rhythm. End most pages on mild suspense or forward momentum.

**Image prompt rules for Mode 1 templates:**
- Open with the style: e.g. "Watercolor illustration, soft washes, loose brushwork, warm pastel palette."
- Describe the scene fully — GPT Image has no memory between pages, so establish the setting and character appearance on every single page.
- DO NOT include ethnicity, race, or cultural labels — describe features (skin tone, hair colour/texture, eye shape) instead.
- NO clothing/cultural dress changes that would alter the hero's appearance — costume details are scene props only.
- Age-anchor the hero: "a 5-year-old girl with..." — never "a girl" alone (avoids adult rendering).
- Every non-hero character (animals, creatures, friends) must be described fully on their first appearance and referenced by description on subsequent pages.

**Safety check:** Every page must pass the 8-category children's content safety review (see `children-content-safety/SKILL.md`). Run `/children-content-safety` on the completed story before generating illustrations.

## Step 3 — Generate 13 illustrations

```bash
cd "/Users/liliyu/Documents/Sandbox/Book Website/storybook-api"
node scripts/generateTemplateIllustrations.js <id>
```

This script:
1. Reads `templates/<id>.json`
2. Calls GPT Image for each page using the `image_prompt` field
3. Uploads each image to Cloudinary at `onceuponme/templates/<id>/page-{1-13}.png`
4. Writes the Cloudinary URLs back into the `illustrations` array in the JSON file

Cost: ~$0.52 (13 × $0.04 per GPT Image 1 image).

**If a specific illustration looks wrong,** regenerate just that page:
```bash
node scripts/generateTemplateIllustrations.js <id> --page <N>
```

Review all 13 images in Cloudinary console (`onceuponme/templates/<id>/`) before wiring into the frontend. Common issues:
- Hero age drift (looks adult) → tighten the age anchor in the prompt
- Character appears on wrong page → check description is repeated on every page
- Style inconsistency → add explicit style keywords to the inconsistent page's prompt

## Step 4 — Wire into the frontend template picker

Open `iLanding-pro/index.html` and find the template picker section (search for `cartoon-girl`). Add a new option card:

```html
<div class="template-card" data-template-id="<id>" data-gender="<girl|boy|neutral>">
  <img src="<first_cloudinary_url_from_illustrations[0]>" alt="<description>" loading="lazy">
  <div class="template-info">
    <h4>[CHILD_NAME] and the ...</h4>
    <p><description></p>
    <span class="style-badge"><style></span>
  </div>
</div>
```

Also add the template ID to the gender filter logic if `heroGender` is `neutral` (both boy/girl filters should include it).

## Step 5 — Verify end-to-end

Run the Mode 1 test with the new template ID:

```bash
node test/test-mode1.js <id>
```

This verifies:
- Template loads from disk
- Placeholder substitution works for a sample name + gender
- The 13 illustration URLs in `illustrations[]` are all reachable (HEAD request each)

Then run the spread PDF test to confirm the new template renders correctly:

```bash
node test/test-pdf-spread.js --template <id>
```

## Step 6 — Commit and ship

Use `/shipfix`:
- Stage: `git add templates/<id>.json iLanding-pro/index.html`
- Commit message: `Add <style>-<gender> template: [CHILD_NAME] and the ...`
- Push both repos if the frontend was updated

## Guardrails

- The `illustrations` array must have exactly 13 URLs — the PDF generator expects `illustrations[0]` through `illustrations[12]` for the 13 story spreads.
- Never commit a template JSON with an empty `illustrations` array — the frontend will show broken images in the picker.
- Mode 1 templates skip the safety filter at order time (they're pre-reviewed). That means you MUST review the story manually (or via `/children-content-safety`) before generating illustrations — there's no runtime safety net.
- Template illustrations are NOT regenerated at order time; what's pre-generated is what every customer gets. Review quality before shipping.
