# Task: launch-campaign

```yaml
task: launchCampaign()
responsible: Media Buyer (@media-buyer)
execution_modes:
  - interactive    # Step-by-step setup with validation (default)
  - pre-flight     # Full validation before any platform changes

entrada:
  - media_plan: "Path to approved media plan"
    required: true
  - platform: "Target platform (meta, google, tiktok, linkedin)"
    required: true
  - creative_assets: "Approved creative assets"
    required: true

saida:
  - campaign_setup: "Campaign configured and launched in platform"
  - tracking_validated: "Conversion tracking verified"
  - status: "Campaign active with monitoring enabled"

pre_conditions:
  - "Media plan approved by @strategist"
  - "Creative assets approved (brand safety cleared)"
  - "Conversion tracking configured and tested"
  - "Budget approved and allocated"
  - "Pre-launch checklist completed"

post_conditions:
  - "Campaign live in target platform"
  - "All ad sets active with correct targeting"
  - "Conversion tracking firing correctly"
  - "Budget caps set correctly"
  - "Performance monitoring active"
```

## Execution Steps

### Step 1: Pre-Launch Validation
Execute pre-launch checklist (`pre-launch-checklist.md`):

**MANDATORY (BLOCK if not met):**
- [ ] Media plan exists and is approved
- [ ] Campaign brief exists with KPI targets
- [ ] Creative assets approved by @creative-director
- [ ] Brand safety check passed (`brand-safety-checklist.md`)
- [ ] Conversion tracking pixel/CAPI configured
- [ ] Landing page live and loading < 3s
- [ ] Budget does not exceed approved amount
- [ ] UTM parameters configured

**RECOMMENDED (WARN if not met):**
- [ ] A/B test structure defined
- [ ] Negative keywords/placements configured
- [ ] Frequency cap set
- [ ] Dayparting configured (if applicable)

### Step 2: Platform Setup

#### Meta Ads
1. Create Campaign with correct objective
2. Configure Campaign Budget Optimization (CBO) or Ad Set Budget
3. Create Ad Sets with:
   - Audience targeting (as per media plan)
   - Placement selection
   - Bid strategy
   - Budget and schedule
4. Upload Ads with:
   - Creative assets
   - Copy (primary text, headline, description)
   - CTA button
   - UTM parameters
5. Configure Conversion API (CAPI) if applicable

#### Google Ads
1. Create Campaign with correct type (Search, Shopping, Display, PMax)
2. Configure:
   - Bid strategy (tCPA, tROAS, Maximize Conversions)
   - Budget (daily)
   - Location targeting
   - Language targeting
3. Create Ad Groups with:
   - Keywords (Search) or Product Groups (Shopping)
   - Negative keywords
   - Audience targeting
4. Create Ads:
   - Responsive Search Ads (15 headlines, 4 descriptions)
   - Or Display/Video/Shopping ads
5. Verify conversion tracking

### Step 3: Tracking Verification
Before activating:
1. Test conversion pixel fires on thank-you/confirmation page
2. Verify UTM parameters pass correctly to analytics
3. Check that events match expected conversion actions
4. Confirm attribution window settings

### Step 4: Launch
1. Set campaign status to ACTIVE
2. Set initial budget (conservative — 70% of daily target for first 3 days)
3. Document launch time and initial settings

### Step 5: Post-Launch Monitoring (First 24h)
1. Check delivery status after 2 hours
2. Verify impressions are being served
3. Check for disapprovals or policy issues
4. Validate conversion tracking with real conversions
5. Monitor budget pace

### Step 6: Update Campaign Tracker
1. Update campaign status in `docs/campaigns/active/`
2. Log launch details: date, platform, initial settings
3. Set next review date (24h, 48h, 7 days)

---

## Constitutional Gates

- **Article I (Data-Driven):** KPIs MUST be set before launch — BLOCK otherwise
- **Article IV (Brand Safety):** Brand safety checklist MUST pass — BLOCK otherwise
- **Article V (Performance Gates):** Stop-loss thresholds MUST be configured
- **Article VI (Budget):** Budget MUST not exceed approved amount — BLOCK otherwise
