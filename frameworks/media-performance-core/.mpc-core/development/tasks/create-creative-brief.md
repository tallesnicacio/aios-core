# Task: create-creative-brief

```yaml
task: createCreativeBrief()
responsible: Creative Director (@creative-director)
execution_modes:
  - interactive
  - yolo

entrada:
  - campaign_brief: "Approved campaign brief"
    required: true
  - brand_guidelines: "Brand visual/verbal guidelines"
    required: false
  - competitor_references: "Competitor creative examples"
    required: false

saida:
  - creative_brief: "docs/campaigns/active/{campaign}-creative-brief.md"
  - status: "Creative brief ready for production"

pre_conditions:
  - "Campaign brief approved by @strategist"
  - "KPI targets defined"
  - "Target audience identified"

post_conditions:
  - "Key message defined"
  - "Visual direction established"
  - "Ad formats and specs listed"
  - "A/B test plan included"
  - "Copy and design briefs extractable"
```

## Execution Steps

### Step 1: Extract Campaign Context
From campaign brief:
- Objective and KPI targets
- Target audience profile
- Platform(s) and placements
- Budget allocation (informs production scope)

### Step 2: Define Creative Strategy

**Key Message Framework:**
1. **Single Most Important Thing (SMIT):** One message per ad
2. **Reason to Believe (RTB):** Why should they trust this?
3. **Emotional Hook:** What feeling should it evoke?
4. **Call to Action:** What's the desired next step?

### Step 3: Define Visual Direction
- Mood and tone references
- Color palette guidelines
- Typography direction
- Photography/illustration style
- Platform-specific considerations

### Step 4: Specify Ad Formats Needed

| Platform | Format | Quantity | Variations |
|----------|--------|----------|------------|
| {platform} | {format} | {qty} | {A/B vars} |

### Step 5: Design A/B Test Plan

| Test # | Variable | Control | Variant | Hypothesis |
|--------|----------|---------|---------|------------|
| 1 | {var} | {A} | {B} | {hypothesis} |

### Step 6: Production Assignments
- @copywriter: Copy variations needed
- @designer: Visual assets needed
- Deadline per deliverable
- Review milestones

### Step 7: Save and Notify
Save creative brief and notify @copywriter + @designer to begin production.
