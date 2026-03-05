# Performance Gate Checklist

> **Gate Type:** BLOCK/WARN (continuous during campaign)
> **Owner:** @analyst
> **Constitution:** Article V (Performance Gates)

---

## Primary KPI Check

- [ ] CPA within 120% of target (WARN if exceeded)
- [ ] CPA within 150% of target (BLOCK/STOP-LOSS if exceeded)
- [ ] ROAS above 90% of target (WARN if below)
- [ ] ROAS above 70% of target (BLOCK/STOP-LOSS if below)

## Secondary KPI Check

- [ ] CTR above 50% of benchmark (WARN if below)
- [ ] CTR above 30% of benchmark (BLOCK if below)
- [ ] CVR within acceptable range for funnel stage
- [ ] CPM not exceeding 2x benchmark

## Delivery Health

- [ ] Impressions being delivered (no zero-delivery)
- [ ] Budget pace within 80-120% of daily target
- [ ] Frequency below 3.0 (WARN above 3.0, BLOCK above 5.0)
- [ ] No ad disapprovals or policy violations
- [ ] Learning phase completed (if applicable)

## Conversion Tracking

- [ ] Conversions being recorded
- [ ] Conversion delay within normal range
- [ ] No conversion tracking discrepancies > 20% vs analytics
- [ ] Attribution window correctly configured

## Budget Compliance

- [ ] Spend within approved budget
- [ ] Daily spend within 120% of daily target (WARN if exceeded)
- [ ] Projected spend within budget for remaining period
- [ ] No unauthorized budget changes

## Scaling Criteria (before any budget increase)

- [ ] Minimum 7 days of consistent data
- [ ] CPA/ROAS stable or improving trend
- [ ] Maximum 20% budget increase per adjustment
- [ ] Minimum 24h between scaling adjustments
- [ ] @strategist approval for increases > 10% of total budget

---

## Verdict Logic

```
ALL primary KPIs within 90-110% of target → HEALTHY
ANY primary KPI between warning and block threshold → NEEDS_OPTIMIZATION
ANY primary KPI beyond block threshold → STOP_LOSS
Budget pace beyond 150% → STOP_LOSS
```

| Verdict | Action |
|---------|--------|
| **HEALTHY** | Continue monitoring, next check in 24-48h |
| **NEEDS_OPTIMIZATION** | Trigger optimization loop (@optimizer) |
| **STOP_LOSS** | Pause campaign, escalate to @strategist |

---

*Media Performance Core v1.0.0 — Performance Gate*
