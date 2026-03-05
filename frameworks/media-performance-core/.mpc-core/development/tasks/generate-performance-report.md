# Task: generate-performance-report

```yaml
task: generatePerformanceReport()
responsible: Performance Analyst (@analyst)
execution_modes:
  - interactive    # Guided report with custom analysis (default)
  - yolo           # Auto-generate standard report

entrada:
  - campaign_id: "Campaign identifier or path"
    required: true
  - period: "Reporting period (last 7 days, last 30 days, custom)"
    required: true
  - report_type: "standard, executive, deep-dive"
    required: false
    default: standard

saida:
  - report: "docs/reports/{client}-{campaign}-{date}-report.md"
    format: markdown
    template: performance-report-tmpl.md
  - status: "Report generated"

pre_conditions:
  - "Campaign has performance data for the requested period"
  - "Platform access configured"

post_conditions:
  - "Report contains all mandatory sections"
  - "Data is accurate and verified"
  - "Recommendations included with priority"
  - "Report saved in docs/reports/"
```

## Report Structure

### Standard Report Sections

#### 1. Executive Summary
- Campaign name, period, objective
- Overall verdict: ON_TRACK / NEEDS_ATTENTION / CRITICAL
- Top 3 highlights
- Top 3 concerns
- Budget utilization (spent vs planned)

#### 2. KPI Dashboard

| KPI | Target | Actual | vs Target | Trend |
|-----|--------|--------|-----------|-------|
| ROAS | X.X | X.X | +/-% | up/down/stable |
| CPA | R$X | R$X | +/-% | up/down/stable |
| CTR | X.X% | X.X% | +/-% | up/down/stable |
| CVR | X.X% | X.X% | +/-% | up/down/stable |
| Impressions | X | X | +/-% | up/down/stable |
| Clicks | X | X | +/-% | up/down/stable |
| Conversions | X | X | +/-% | up/down/stable |
| Spend | R$X | R$X | +/-% | — |

#### 3. Channel Breakdown

Per platform analysis:
- Budget spent vs allocated
- Key metrics (CPA, ROAS, CTR)
- Top performing ad sets/campaigns
- Underperforming elements
- Platform-specific insights

#### 4. Creative Performance

| Creative | Impressions | CTR | CVR | CPA | Status |
|----------|-------------|-----|-----|-----|--------|
| Creative A | X | X% | X% | R$X | Winner |
| Creative B | X | X% | X% | R$X | Testing |
| Creative C | X | X% | X% | R$X | Pause |

Analysis:
- Winning creative elements (hook, visual, CTA)
- Creative fatigue indicators (declining CTR, rising frequency)
- Recommendations for new creative angles

#### 5. Audience Insights

- Best performing audience segments
- Demographic breakdown of converters
- Geographic performance
- Device performance
- Time-of-day / day-of-week patterns

#### 6. Budget Tracking

| Channel | Planned | Spent | Remaining | Pace |
|---------|---------|-------|-----------|------|
| Meta Ads | R$X | R$X | R$X | On/Over/Under |
| Google Ads | R$X | R$X | R$X | On/Over/Under |
| Total | R$X | R$X | R$X | On/Over/Under |

#### 7. Recommendations

Prioritized by impact:

1. **HIGH IMPACT:** [Action] — [Expected result] — [Owner: @agent]
2. **MEDIUM IMPACT:** [Action] — [Expected result] — [Owner: @agent]
3. **LOW IMPACT:** [Action] — [Expected result] — [Owner: @agent]

#### 8. Next Steps & Timeline

| Action | Responsible | Deadline | Priority |
|--------|-------------|----------|----------|
| Action 1 | @agent | Date | High |
| Action 2 | @agent | Date | Medium |

---

### Verdict Logic

```
IF all primary KPIs within 90-110% of target → ON_TRACK
IF any primary KPI between 70-90% of target → NEEDS_ATTENTION
IF any primary KPI below 70% of target → CRITICAL
IF budget pace > 120% → NEEDS_ATTENTION
IF budget pace > 150% → CRITICAL
```

### Constitutional Gates

- **Article I (Data-Driven):** All numbers MUST come from platform data — NEVER estimated
- **Article V (Performance Gates):** Report MUST flag violations of performance thresholds
