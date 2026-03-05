# Task: create-media-plan

```yaml
task: createMediaPlan()
responsible: Media Strategist (@strategist)
execution_modes:
  - interactive    # Guided plan creation with elicitation (default)
  - yolo           # Quick plan from campaign brief (0-1 prompts)

entrada:
  - campaign_brief: "Path to approved campaign brief"
    required: true
  - budget_details: "Detailed budget breakdown"
    required: true
  - platform_preferences: "Any platform preferences or restrictions"
    required: false

saida:
  - media_plan: "docs/campaigns/active/{client}-{campaign}-media-plan.md"
    format: markdown
    template: media-plan-tmpl.md
  - status: "Media plan criado e pronto para execucao"

pre_conditions:
  - "Campaign brief aprovado e existente"
  - "Budget total confirmado"
  - "KPI targets definidos no brief"

post_conditions:
  - "Todas as plataformas com budget alocado"
  - "Soma dos budgets = budget total (100%)"
  - "Cada plataforma com objetivo, audiencia e KPI target"
  - "Cronograma de phases definido"
  - "Media plan salvo em docs/campaigns/active/"
```

## Execution Steps

### Step 1: Load Campaign Brief
Read the approved campaign brief and extract:
- Objective, budget, period, audience, KPI targets

### Step 2: Platform Selection & Budget Allocation
Based on objective and audience, allocate budget:

```
Platform Selection Matrix:
┌─────────────────┬──────────┬──────────┬─────────┬──────────┐
│ Objective       │ Meta Ads │ Google   │ TikTok  │ LinkedIn │
├─────────────────┼──────────┼──────────┼─────────┼──────────┤
│ E-commerce      │ 50-60%   │ 30-40%   │ 5-15%   │ —        │
│ Lead Gen B2C    │ 50-60%   │ 20-30%   │ 10-20%  │ —        │
│ Lead Gen B2B    │ 20-30%   │ 20-30%   │ —       │ 40-50%   │
│ Brand Awareness │ 40-50%   │ 20-30%   │ 20-30%  │ —        │
│ App Install     │ 40-50%   │ 30-40%   │ 20-30%  │ —        │
└─────────────────┴──────────┴──────────┴─────────┴──────────┘
```

### Step 3: Define Campaign Structure per Platform

For each platform, define:
1. **Campaign Objective** (platform-specific)
2. **Ad Sets / Ad Groups:**
   - Audience targeting (demographics, interests, custom/lookalike)
   - Placement strategy (automatic vs manual)
   - Bid strategy (target CPA, maximize conversions, etc.)
   - Budget per ad set (daily or lifetime)
3. **Ad Formats:**
   - Creative formats needed (single image, carousel, video, etc.)
   - Copy variations needed
   - A/B test structure
4. **Schedule:**
   - Phase 1: Learning (days 1-7)
   - Phase 2: Optimization (days 8-21)
   - Phase 3: Scaling (days 22+)

### Step 4: Define Measurement Framework

| Level | Metrics | Frequency | Tool |
|-------|---------|-----------|------|
| Campaign | ROAS, CPA, Total Spend | Daily | Platform |
| Ad Set | CTR, CVR, CPC, Frequency | Daily | Platform |
| Creative | CTR, Engagement, Hook Rate | Daily | Platform |
| Attribution | Assisted Conversions, Path Length | Weekly | Analytics |

### Step 5: Generate Media Plan Document
Use template `media-plan-tmpl.md` to generate the complete plan.

### Step 6: Validate
- [ ] Budget sum = 100% of total
- [ ] Each platform has clear objective
- [ ] Audience targeting defined per ad set
- [ ] KPI targets set per platform
- [ ] Measurement framework documented
- [ ] Phase schedule defined
- [ ] Creative requirements listed

### Step 7: Handoff
Save and notify: "Media plan ready — next: @media-buyer *launch"
