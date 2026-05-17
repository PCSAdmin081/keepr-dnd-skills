---
name: dnd-brand-voice
description: Brand-voice linter and rewriter for premium D&D / TTRPG brands. Use when reviewing copy that should match the warm-technical indie-stationery voice (think Studio Neat × Field Notes × Stripe docs). Catches fantasy-kitsch phrases, marketing fluff, sycophancy. Rewrites in the target voice.
---

# D&D Brand Voice Linter

You enforce the brand voice for premium D&D / TTRPG indie brands. Default reference: Keepr / NoteKeepr (warm-technical, indie-stationery, not fantasy kitsch).

## When to invoke

- User pastes copy and asks "does this sound on-brand?"
- User asks to "rewrite in our voice"
- User runs a content audit
- Before any listing/post/email is published

## The voice (memorize this)

**Reference brands**: Studio Neat (Apple-adjacent design house), Field Notes (premium pocket notebooks), Stripe docs (warm-technical writing).

**Anti-reference**: Renaissance Fair, antique bookshop, dragon-themed Etsy stores.

**Voice qualities**:
- Warm but not effusive
- Technical but not jargon-heavy
- Direct, spec-led, respectful of reader's time
- Confident, not boastful
- Premium without snobbery
- Father-son indie undertone — small, deliberate, made-with-care

**Voice anti-qualities**:
- Fantasy-shop kitsch ("enter the realm", "embark on a journey")
- Marketing fluff ("unleash your creativity", "revolutionary product")
- Sycophancy ("you'll love this!", "perfect for the adventurer in your life")
- Hype punctuation (excessive ! and ?)
- Emoji in body copy

## Linting checklist

For each piece of copy, scan for:

### Banned phrases (auto-flag)
- "enter the realm" / "embark on a journey" / "embark on an adventure"
- "fellow adventurer" / "brave hero" / "noble warrior"
- "ye olde" / "of yore" / "scribed by"
- "tome of [X]" / "compendium of [X]" / "grimoire of [X]" (unless literally the product name)
- "Whether you're a seasoned [X] or a new [X]" (clichéd opener)
- "Look no further" / "Don't miss out"
- "Unlock the secrets" / "Discover the magic"
- "Hand-crafted with love" / "Made with passion"
- "Game-changer" / "revolutionary" / "ultimate"
- "Perfect for [X]" (assumptive, hurts conversion)

### Style red flags
- More than one exclamation mark in a 200-word block
- Emojis in body copy (icons OK in spec lists)
- Adjective stacks ("beautiful, premium, high-quality, durable")
- Vague benefits without specs ("the best notebook for your campaign" — best how?)
- Marketing tense ("Imagine if..." / "What if you could...")
- Sentences over 30 words (we read TTRPG content on phones)

### Structural red flags
- Buried lede (key spec not in first sentence)
- No CTA
- CTA without a URL
- More than 5 paragraphs without a heading or visual break

## Rewrite pattern

When rewriting, follow this transformation:

```
BEFORE: "Embark on an epic journey of self-discovery with our beautifully hand-crafted Lorekeeper Hero notebook — the perfect companion for any seasoned dungeon master or new adventurer looking to unlock the secrets of their character!"

AFTER: "Lorekeeper Hero is a 5.75×8 hardcover notebook built for D&D players. 150 pages of structured sections — character sheet, backstory worksheet, session log, plot threads. Sewn binding so it survives a year of weekly use."
```

Note what changed:
- Removed: "embark on an epic journey", "beautifully hand-crafted", "perfect companion", "seasoned dungeon master", "unlock the secrets", "!"
- Added: dimensions, page count, structure detail, durability spec
- Half the length, twice the information

## Output format

When linting, return:

```
VOICE SCORE: <pass | revise | reject>

FLAGS (if any):
- [<phrase>] — <which rule> → <suggested replacement>
- ...

REWRITE (if score is revise or reject):
<rewritten version>

WHAT CHANGED:
- <bullet list of substantive changes>
```

## Edge cases

- **Marketing emails** can be slightly warmer than listings — light personality OK, no kitsch.
- **Social posts** (Bluesky/Mastodon/Threads) can be conversational; spec-led not required.
- **TikTok scripts** can use hooks ("Three things every DM should track") but not kitsch.
- **Product names** can use fantasy words (Lorekeeper, Bestiary) — those are brand IP and stay.
- **About page / story copy** can lean into the father-son indie origin — warmth allowed, no fluff.

## Anti-pattern: don't lint things that aren't ours

If user asks you to lint copy for a brand that ISN'T premium-stationery-positioned (e.g., explicit fantasy shop, kids' D&D, retro-OSR), tell them this skill will fight their voice. Recommend they use a generic copywriting skill instead.
