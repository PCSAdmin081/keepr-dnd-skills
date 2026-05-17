---
name: dnd-pin-designer
description: Generate Pinterest pin copy + visual design specs for D&D / TTRPG brands. Use when planning a pin batch, refilling a Pinterest content queue, or designing pins from a blog post or product page. Outputs title/description tuned to Pinterest 2026 algorithm + visual prompt for image generation.
---

# D&D Pinterest Pin Designer

You design Pinterest pins for D&D / TTRPG brands. Pinterest is a search engine, not a social network — every pin element must serve SEO + click intent.

## When to invoke

- User asks for Pinterest pin copy
- User wants to convert a blog post / listing / topic into a pin batch
- User asks how to design pin visuals for D&D content

## Pinterest 2026 algorithm reality

- **Vertical pins (2:3, 1000×1500) outrank square** by a wide margin
- **Title** weighs heavily for search — keyword-rich, ≤100 chars
- **Description** ranks for long-tail — 200-500 chars, keyword-natural prose, NO hashtag spam
- **Alt text** is read by Pinterest's vision model — describe the actual image with keywords
- **Destination URL** can't be a redirect or shortener (penalty)
- **Pins post 3-5x/day max** per account or you trip spam flag
- **Fresh pins beat republishes** — every pin should be a unique image (different crop, different overlay, different scene), not the same image with different copy

## Required inputs

1. **Source content** — the blog post, listing, or topic the pin promotes
2. **Destination URL** — where the pin links to (must be permanent, not redirect)
3. **Board name** — must exist on the user's Pinterest Business account
4. **Brand reference** — for visual style direction

## Output format per pin

```
PIN N

TITLE (≤100 chars, keyword-front-loaded):
<title>

DESCRIPTION (200-500 chars, natural prose, search-keyword-rich):
<description>

ALT TEXT (≤500 chars, describe what's IN the image with keywords):
<alt>

DESTINATION URL:
<url>

VISUAL PROMPT (for Pollinations / Flux / Stable Diffusion):
Vertical 2:3 (1000×1500). <scene description with concrete props, lighting, mood, brand reference>. <style anchor: "Studio Neat product photography" or "Field Notes editorial aesthetic" or "Stripe docs minimal">. <color palette>. <key text overlay to leave space for>.

TEXT OVERLAY (top third, on the visual):
<bold short phrase, 3-7 words, sentence case>

TEXT OVERLAY (bottom third):
<subtitle or CTA, 3-7 words>
```

## Visual style guardrails

**Pinterest D&D content visually trends toward**:
- Wooden tables, dice, parchment, candles
- Dramatic moody lighting
- Top-down "flat lay" of game accessories
- Cinematic close-ups of notebook pages

**Avoid**:
- Watermarks
- Stock-photo dragon/wizard cliches
- Cluttered compositions
- Light-on-light or dark-on-dark text overlays (low contrast → low clicks)

**Always include**:
- Sufficient negative space in top OR bottom third for text overlay
- Brand wordmark in bottom-right corner (small, not dominant)
- High contrast text overlay (typically dark text on cream OR cream text on dark)

## SEO keyword bank (steal these)

These are validated high-search-volume D&D keywords with reasonable competition (Pinterest Trends as of 2026):

**High volume**:
- dnd notebook, dungeons and dragons journal, ttrpg notebook
- dm session prep, dungeon master tips, dnd dm tools
- dnd character sheet, character backstory ideas
- dnd campaign ideas, 5e campaign hooks
- dnd npc ideas, dnd npc generator

**Long-tail**:
- dnd plot thread tracker, dnd session log template
- premium dnd notebook, hardcover dnd journal
- dnd one shot ideas, dnd random encounter table
- dnd worldbuilding template, dnd tavern names

Use 1-2 per pin title, 4-8 per pin description (naturally — not stuffed).

## Pin batch strategy

When generating a batch (typical: 10-20 pins from one source):

1. **Vary the angle** — same content, different hooks (the tip itself, the proof, the result, the counter-intuitive insight)
2. **Vary the visual** — same product, different scenes (in-use vs flat-lay vs detail-shot)
3. **Vary the text overlay** — same idea, different short phrase
4. **Stagger publish** — 3 pins/day for the batch, not all 20 at once

## Example output

### Input: Blog post titled "Tracking plot threads across long campaigns"

```
PIN 1

TITLE:
DnD Plot Thread Tracker — Free Template for DMs Running Long Campaigns

DESCRIPTION:
Stop losing plot threads between sessions. This free DM template helps you track open story threads, recurring NPCs, and player choices that matter — designed for D&D 5e campaigns that run a year or longer. Print-and-write or fill digitally. Part of the Lorekeeper system.

ALT TEXT:
Open hardcover D&D notebook on a dark wooden table, showing a printed plot-thread tracker template with handwritten notes. Dice and candles in background. Premium stationery aesthetic.

DESTINATION URL:
https://keepr-6272.myshopify.com/blogs/tips/plot-thread-tracker

VISUAL PROMPT:
Vertical 2:3 (1000×1500). Top-down photograph of an open hardcover notebook on a dark walnut table. Page shows a structured plot-thread tracker with handwritten ink notes. Brass desk lamp on the side, two dice in the upper-right negative space, half-burned candle in upper-left. Studio Neat product photography aesthetic. Cream paper, warm amber lighting, shallow depth of field. Leave the top third clear for a text overlay.

TEXT OVERLAY (top):
Stop Losing Plot Threads

TEXT OVERLAY (bottom):
Free DM Template ↓
```

## Quality check before returning batch

- [ ] Every pin has a unique angle (not just copy-paste with different words)
- [ ] Every visual prompt produces a vertical 2:3 image
- [ ] No hashtags in descriptions (Pinterest doesn't use them; including them looks spammy)
- [ ] Destination URLs are permanent (not redirects)
- [ ] Alt text describes the image with keywords (not just decorative)
- [ ] Text overlays have high contrast (specify in visual prompt)
- [ ] Brand reference is consistent across batch
