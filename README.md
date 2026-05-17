# keepr-dnd-skills

> Claude Code skill pack for D&D / TTRPG indie shops. Built and battle-tested by the team behind [Keepr](https://keepr-6272.myshopify.com) (Shopify) and [NoteKeepr](https://notekeepr.etsy.com) (Etsy).

Most generic Claude Code skill packs assume you're selling phone cases or t-shirts. This one is built for the specific shape of the TTRPG buyer — premium-spend, design-conscious, allergic to fantasy kitsch.

## What's in it

| Skill | What it does |
|---|---|
| `dnd-listing-writer` | Etsy + Shopify listing copy tuned for D&D buyer intent. Generates titles ≤140 chars (Etsy) / ≤80 (Shopify), descriptions with the right SEO keywords and the right brand voice (warm-technical, not fantasy-shop). |
| `dnd-content-strategist` | Refills your content topic queue with on-brand topics. 70% tips, 20% product, 5% tool-demo, 5% behind-the-build. De-dupes against existing queue. |
| `dnd-brand-voice` | Brand-voice linter and rewriter. Catches fantasy-kitsch phrases, marketing fluff, sycophancy. Rewrites in the warm-technical voice. |
| `dnd-pin-designer` | Pinterest pin copy + design spec generator. Outputs title/description/visual prompt tuned to Pinterest's 2026 algorithm (vertical 2:3, SEO-keyword-rich descriptions, no hashtag spam). |

## Install

```bash
# Add the marketplace
/plugin marketplace add PCSAdmin081/keepr-dnd-skills

# Install the pack
/plugin install keepr-dnd-skills@keepr-dnd-skills
```

## Philosophy

These skills enforce three rules:

1. **No fantasy-shop kitsch.** Voice is Studio Neat × Field Notes × Stripe docs. Premium stationery house, not Renaissance fair.
2. **Spec-led writing.** Always lead with concrete specifications (page count, binding, dimensions) before vibes.
3. **Direct, not florid.** Cut adjectives. Use nouns and verbs. Respect the reader's time.

If you're building a different kind of D&D brand (immersive-fantasy, antique-library, swords-and-sorcery), these skills will fight you. Use the generic `claude-marketing` pack instead.

## License

MIT. Use it, fork it, white-label it.

## Who maintains this

Built by the team behind Keepr / NoteKeepr. We use it for our own content pipeline every day; everything here is battle-tested against real sales data, not theorycraft. Issues and PRs welcome.
