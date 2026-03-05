# Task: produce-copy

```yaml
task: produceCopy()
responsible: Copywriter (@copywriter)
execution_modes:
  - interactive
  - yolo

entrada:
  - creative_brief: "Approved creative brief"
    required: true
  - platform: "Target platform (meta, google, tiktok, linkedin)"
    required: true
  - variations_needed: "Number of copy variations"
    required: false
    default: 3

saida:
  - copy_deck: "docs/campaigns/active/{campaign}-copy-deck.md"
  - status: "Copy produced and ready for review"

pre_conditions:
  - "Creative brief approved by @creative-director"
  - "Key message and CTA defined"

post_conditions:
  - "All variations produced per platform specs"
  - "Headlines, body, and CTAs complete"
  - "Character limits respected"
  - "Variations test different angles (not just word swaps)"
```

## Execution Steps

### Step 1: Extract Key Message
From creative brief:
- SMIT (Single Most Important Thing)
- RTB (Reason to Believe)
- Target audience pain points
- CTA objective

### Step 2: Develop Copy Angles
Create 3-5 distinct angles:

| Angle | Hook Type | Example |
|-------|-----------|---------|
| Pain Point | Problem-focused | "Tired of {problem}?" |
| Benefit | Result-focused | "Get {result} in {time}" |
| Social Proof | Trust-focused | "{X} customers already..." |
| Curiosity | Question-focused | "What if you could {desire}?" |
| Urgency | Time-focused | "Last chance to {opportunity}" |

### Step 3: Write Platform-Specific Copy

#### Meta Ads
For each angle, produce:
- **Primary Text:** Hook (1 line) → Body (2-3 lines) → CTA (1 line)
  - Visible: 125 chars | Max: 2200 chars
- **Headline:** 40 chars max — benefit-driven
- **Description:** 30 chars max — supporting detail
- **CTA Button:** Shop Now / Learn More / Sign Up / Get Offer

#### Google Search (RSA)
- **Headlines (15):** 30 chars each
  - Include keyword in H1
  - Include CTA in H2-H3
  - Use numbers and specificity
  - Include brand name in one
- **Descriptions (4):** 90 chars each
  - Expand on benefits
  - Include differentiators
  - Add social proof

#### TikTok
- **Ad Text:** 100 chars max — conversational, native tone
- **Caption:** Short, punchy, with relevant hashtags

#### LinkedIn
- **Introductory Text:** 150 chars visible, 600 max
  - Professional but conversational
  - Lead with insight or statistic

### Step 4: Quality Check
- [ ] All char limits respected
- [ ] No spelling/grammar errors
- [ ] Brand voice consistent
- [ ] CTAs clear and actionable
- [ ] Variations test genuinely different angles
- [ ] No prohibited language (platform policies)

### Step 5: Deliver Copy Deck
Format as structured document with platform sections and variation labels.

---

## Constitutional Gates
- **Article IV (Brand Safety):** Copy must not contain misleading claims
- **Article II (Authority):** @compliance reviews if regulated sector
