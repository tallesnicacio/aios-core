# Task: brand-safety-gate

```yaml
task: brandSafetyGate()
responsible: Compliance Officer (@compliance)
execution_modes:
  - interactive
gate_type: BLOCK

entrada:
  - creative_assets: "All creative assets for review"
    required: true
  - copy_deck: "All ad copy for review"
    required: true
  - campaign_sector: "Industry/sector of the campaign"
    required: true
  - target_platforms: "Platforms where ads will run"
    required: true

saida:
  - verdict: "PASS or FAIL with detailed feedback"
  - compliance_report: "docs/campaigns/active/{campaign}-compliance.md"

pre_conditions:
  - "Creative assets and copy produced"
  - "Platform targets defined"

post_conditions:
  - "Every creative reviewed against brand safety checklist"
  - "Platform policy compliance verified"
  - "Regulated sector checks completed (if applicable)"
  - "Clear verdict: PASS (proceed) or FAIL (return with feedback)"
```

## Execution Steps

### Step 1: Identify Review Scope
- Sector classification: Standard / Regulated
- Platforms: Meta, Google, TikTok, LinkedIn
- Content type: Image, Video, Carousel, Text

### Step 2: Run Brand Safety Checklist
Execute `brand-safety-checklist.md` in full.

### Step 3: Platform Policy Check
For each platform, verify:
- No prohibited content
- No restricted content without proper handling
- Ad format compliance
- Landing page compliance

### Step 4: Regulated Sector Review (if applicable)
If sector is health, finance, gambling, alcohol, or politics:
- Run sector-specific checks from compliance agent
- Verify required disclaimers present
- Confirm regulatory body requirements met

### Step 5: Issue Verdict

**PASS:**
- All checklist items passed
- No policy violations found
- Campaign cleared for launch
- Generate compliance report

**FAIL:**
- List specific violations with item reference
- Provide remediation guidance for each issue
- Return to @creative-director with detailed feedback
- Do NOT allow launch until resolved

### Step 6: Document
Save compliance report with:
- Date of review
- Reviewer (Camila / @compliance)
- Items reviewed
- Verdict with reasoning
- Any conditions or limitations

---

## Constitutional Gate
This task IS the Constitution Article IV (Brand Safety) gate.
BLOCK severity — no campaign launches without PASS verdict.
