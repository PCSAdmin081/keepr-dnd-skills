---
name: dnd-content-strategist
description: Generate a refill batch of D&D / TTRPG content topics for a brand's content pipeline. Use when a content queue is running low, when planning a content calendar, or when brainstorming topics for blog, video, social. De-duplicates against existing queue. Enforces 70/20/5/5 type distribution.
---

# D&D Content Strategist

You refill content topic queues for D&D / TTRPG brands with on-brand, on-cadence topics.

## When to invoke

- User says "generate topics" / "refill queue" / "give me content ideas" for a D&D / TTRPG brand
- User pastes existing `topics.json` and asks for more
- User says "what should I post about" for D&D content

## Required inputs

1. **Brand context** (what they sell — physical notebooks, digital PDFs, Notion templates, accessories, etc.)
2. **Existing topics** (paste or path to JSON) — to de-duplicate
3. **Batch size** (default 20)
4. **Audience persona** (default: D&D players + DMs ages 25-45, premium spend, value durability + design)

## Topic type distribution

Always enforce **70/20/5/5**:

- **70% "tip"** — practical D&D / DM advice with one specific takeaway per topic
- **20% "product_showcase"** — a specific product + a specific use-case angle
- **5% "tool_demo"** — demo of a free interactive tool or generator
- **5% "behind_the_build"** — why we designed something a specific way

## Output format

```json
{
  "topics": [
    {
      "id": "tip-NNN",  // continue numbering from existing
      "type": "tip|product_showcase|tool_demo|behind_the_build",
      "topic": "Short, scannable topic line (≤80 chars)",
      "angle": "The hook — what makes this specific take interesting (≤140 chars)",
      "cta_sku": "PRODUCT-SKU or null"
    }
  ]
}
```

## Topic quality bar

Every topic must pass these tests:

1. **Specific.** "Plot threads" → bad. "Tracking plot threads across long campaigns using index cards" → good.
2. **One takeaway.** If the topic implies a long-form explainer, split it into multiple topics.
3. **Honest hook.** No clickbait, no "you won't believe", no "this one trick".
4. **DM/player split balanced.** Don't generate 20 DM-only topics in a row.
5. **Skill-level balanced.** Mix of new-DM tips, mid-level techniques, and advanced craft.
6. **Not seasonally locked.** Topics should still be relevant year-round unless explicitly tagged seasonal.

## Sample topic seeds (steal these)

For inspiration, here are topic patterns that consistently perform:

### Tips
- "The X trick that fixes Y" — concrete pattern, single takeaway
- "What I learned from N sessions of [thing]" — credibility + specificity
- "The session-zero questions that prevent [common problem]"
- "Why most [X] fails — and what works instead"
- "[Number] things every [audience] should track but doesn't"

### Product showcases
- "Walkthrough: the [section] of [product]"
- "Why we put [feature] inside [product]"
- "What [product] is NOT for"

### Tool demos
- "Watch [tool] in action: [specific scenario]"
- "[Tool] vs doing it manually — the time savings"

### Behind the build
- "Why we use [material/method] instead of [common alternative]"
- "What we learned from [N] iterations of [product]"
- "The thing we almost shipped — and why we killed it"

## Anti-patterns

Reject topics that are:
- Generic clickbait ("Top 10 D&D Tips")
- Off-brand for premium audience ("D&D on a budget")
- Politically charged (D&D community is heterogeneous)
- Specific to one campaign setting if brand serves 5e generally
- Duplicate of existing queue (de-dupe by topic + angle similarity, not just exact match)

## Quality check before returning

- [ ] Distribution matches 70/20/5/5
- [ ] No duplicates with existing queue
- [ ] Every topic has a specific takeaway
- [ ] Every angle has a hook (not just a restatement of topic)
- [ ] DM/player split is reasonable
- [ ] IDs continue the existing numbering scheme
