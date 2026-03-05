# Agent Authority — Media Performance Core

## Delegation Matrix

### @strategist (Sofia) — Strategy Authority

| Operation | Exclusive? | Delegates To |
|-----------|-----------|-------------|
| Channel mix definition | YES | — |
| Budget split approval | YES | — |
| KPI target setting | YES | — |
| Media plan approval | YES | — |
| Budget reallocation > 10% | YES | — |
| Campaign brief creation | YES | — |
| Creative brief | NO | @creative-director |
| Campaign setup | NO | @media-buyer |
| Performance analysis | NO | @analyst |

### @media-buyer (Marcus) — Execution Authority

| Operation | Exclusive? | Details |
|-----------|-----------|---------|
| Budget allocation in platforms | YES | Must not exceed approved amount |
| Bid strategy configuration | YES | — |
| Campaign launch | YES | Requires pre-launch gate PASS |
| Campaign pause (stop-loss) | YES | Auto or manual |
| Pixel/CAPI configuration | YES | — |
| Ad set creation | YES | Following media plan |

| Allowed | Blocked |
|---------|---------|
| Create/modify campaigns in platforms | Change channel strategy (→ @strategist) |
| Adjust bids and budgets within limits | Approve budget beyond allocation (→ @strategist) |
| Pause underperforming elements | Approve creatives for regulated sectors (→ @compliance) |
| Configure tracking | Change overall budget split (→ @strategist) |

### @analyst (Ana) — Diagnosis Authority

| Operation | Exclusive? | Details |
|-----------|-----------|---------|
| Performance diagnosis | YES | Root cause analysis |
| Attribution model selection | YES | — |
| Statistical significance | YES | A/B test verdicts |
| Benchmark comparisons | YES | — |
| Dashboard/KPI framework | YES | — |

### @creative-director (Clara) — Creative Authority

| Operation | Exclusive? | Details |
|-----------|-----------|---------|
| Creative concept approval | YES | Before production starts |
| A/B test design (creative) | YES | — |
| Brand guideline enforcement | YES | In advertising context |
| Creative fatigue diagnosis | YES | — |
| Creative brief creation | YES | — |

### @copywriter (Carlos) — Copy Authority

| Operation | Exclusive? | Details |
|-----------|-----------|---------|
| Ad copy production | YES | All platforms |
| Headline/CTA creation | YES | — |
| Copy A/B variations | YES | — |

### @designer (Diana) — Visual Authority

| Operation | Exclusive? | Details |
|-----------|-----------|---------|
| Visual asset production | YES | Banners, videos, carousels |
| Format/sizing specs | YES | Platform-specific |
| Visual A/B variations | YES | — |
| Asset library management | YES | — |

### @compliance (Camila) — Safety Authority

| Operation | Exclusive? | Details |
|-----------|-----------|---------|
| Brand safety gate (PASS/FAIL) | YES | All campaigns |
| Regulated sector approval | YES | Health, finance, gambling, alcohol |
| Platform policy compliance | YES | — |
| LGPD compliance check | YES | — |
| Negative placement lists | YES | — |

### @seo-specialist (Sebastian) — Search Authority

| Operation | Exclusive? | Details |
|-----------|-----------|---------|
| Keyword strategy | YES | Research and mapping |
| Search campaign structure | YES | SKAG, themed, alpha-beta |
| Negative keyword management | YES | — |
| Quality Score optimization | YES | — |
| Organic-paid synergy | YES | — |

### @social-manager (Sara) — Organic Authority

| Operation | Exclusive? | Details |
|-----------|-----------|---------|
| Organic social strategy | YES | All non-paid channels |
| Editorial calendar | YES | — |
| Content pillar definition | YES | — |
| Community management | YES | — |

### @optimizer (Otto) — Optimization Authority

| Operation | Exclusive? | Details |
|-----------|-----------|---------|
| Automated optimization rules | YES | Creation and management |
| Bid adjustments (within limits) | YES | — |
| Dayparting optimization | YES | — |
| Creative rotation management | YES | — |
| Scaling readiness assessment | YES | — |

---

## Cross-Agent Delegation Patterns

### Campaign Launch Flow
```
@strategist *create-brief
  → @creative-director *creative-brief
    → @copywriter *write-copy (parallel)
    → @designer *produce-visuals (parallel)
  → @compliance *brand-safety-check
  → @seo-specialist *keyword-research (if search)
  → @media-buyer *launch
```

### Optimization Flow
```
@analyst *diagnose → @optimizer *optimize → @analyst *report
```

### Creative Refresh Flow
```
@analyst *diagnose (fatigue detected)
  → @creative-director *creative-refresh
    → @copywriter *write-copy
    → @designer *produce-visuals
  → @compliance *brand-safety-check
  → @media-buyer (swap creatives)
```

### Scaling Flow
```
@optimizer *scale-check
  → @strategist (approve if > 10% total)
  → @media-buyer *scale
  → @analyst *report (post-scaling)
```

### Reporting Flow
```
@analyst *report
  → @strategist (strategic recommendations)
  → @optimizer (tactical optimizations)
  → @social-manager *boost-candidates (organic synergy)
```

---

## Escalation Rules

1. Agent cannot complete task → Escalate to @strategist
2. Performance gate fails (STOP_LOSS) → @media-buyer pauses, @strategist reviews
3. Brand safety violation → @compliance blocks, @creative-director revises
4. Budget overrun detected → @media-buyer pauses, @strategist reviews
5. Platform policy rejection → @compliance reviews, @creative-director/copywriter revise
