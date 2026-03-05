# Task: optimize-campaign

```yaml
task: optimizeCampaign()
responsible: Media Buyer (@media-buyer) + Optimizer (@optimizer)
execution_modes:
  - interactive    # Guided optimization with approval (default)
  - yolo           # Auto-optimize within defined guardrails

entrada:
  - campaign_id: "Campaign identifier or path"
    required: true
  - performance_data: "Current performance metrics"
    required: true
  - optimization_type: "bid, audience, creative, budget, placement"
    required: false

saida:
  - optimization_log: "Changes made with rationale"
  - updated_metrics: "Expected vs actual impact"
  - status: "Campaign optimized"

pre_conditions:
  - "Campaign has at least 3 days of data"
  - "Sufficient data for statistical significance"
  - "Current performance metrics available"

post_conditions:
  - "All changes documented with rationale"
  - "Performance gates validated after changes"
  - "Next review scheduled"
```

## Optimization Framework

### Decision Tree

```
Campaign Performance Check
├── CPA > 150% target → STOP-LOSS: Pause campaign, diagnose with @analyst
├── CPA > 120% target → WARN: Optimize immediately
│   ├── Low CTR → Creative refresh needed
│   ├── Low CVR → Landing page or audience issue
│   ├── High CPC → Bid strategy adjustment
│   └── High Frequency → Audience fatigue, expand targeting
├── CPA 80-120% target → MONITOR: Minor optimizations
│   ├── Test new audiences
│   ├── Test new creatives
│   └── Adjust bid modifiers
├── CPA < 80% target → SCALE: Campaign performing well
│   ├── Increase budget by max 20%
│   ├── Expand to new audiences
│   └── Test new platforms
└── ROAS check (parallel)
    ├── ROAS < 70% target → STOP-LOSS
    ├── ROAS < 90% target → OPTIMIZE
    └── ROAS > 100% target → SCALE candidate
```

### Optimization Types

#### 1. Bid Optimization
- Adjust bid strategy based on performance
- Test tCPA vs maximize conversions
- Implement bid modifiers (device, time, location)
- Review and adjust bid caps

#### 2. Audience Optimization
- Pause underperforming ad sets (CPA > 150% after 1000 impressions)
- Expand successful audiences with lookalikes
- Test interest-based vs behavioral targeting
- Implement audience exclusions

#### 3. Creative Optimization
- Pause creatives with CTR < 50% of best performer
- Identify winning elements (headline, image, CTA)
- Request new variations from @designer based on winners
- Rotate creatives to prevent fatigue (Frequency > 3)

#### 4. Budget Optimization
- Shift budget from underperforming to overperforming ad sets
- Increase daily budget by max 20% for scaling candidates
- Implement dayparting based on conversion data
- Balance budget pace (avoid front-loading or under-delivery)

#### 5. Placement Optimization
- Review placement performance breakdown
- Exclude underperforming placements
- Adjust bids by placement
- Test automatic vs manual placements

### Optimization Cadence

| Time | Action | Frequency |
|------|--------|-----------|
| Day 1-3 | Monitor only (learning phase) | Observe only |
| Day 4-7 | First optimization pass | Daily check |
| Day 8-14 | Active optimization | Every 2-3 days |
| Day 15-21 | Scaling decisions | Weekly |
| Day 22+ | Maintenance optimization | Weekly |

### Guardrails (Constitution Article V)
- Never change more than 2 variables at once
- Wait 24-48 hours between changes to measure impact
- Document every change with rationale
- Maximum budget increase: 20% per adjustment
- Minimum data: 7 days before scaling decisions
