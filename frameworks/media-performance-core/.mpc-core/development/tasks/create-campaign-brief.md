# Task: create-campaign-brief

```yaml
task: createCampaignBrief()
responsible: Media Strategist (@strategist)
execution_modes:
  - interactive    # Guided brief creation with elicitation (default)
  - yolo           # Quick brief from provided data (0-1 prompts)

entrada:
  - client_name: "Nome do cliente/marca"
    required: true
  - objective: "Objetivo de negocio (vendas, leads, awareness, etc.)"
    required: true
  - budget: "Budget total disponivel"
    required: true
  - period: "Periodo da campanha (inicio/fim)"
    required: true
  - target_audience: "Publico-alvo principal"
    required: true
  - kpi_targets: "KPIs target (ROAS, CPA, CPL)"
    required: false
    note: "Se nao fornecido, sera derivado de benchmarks"

saida:
  - campaign_brief: "docs/campaigns/active/{client}-{campaign}-brief.md"
    format: markdown
    template: campaign-brief-tmpl.md
  - status: "Brief criado e pronto para review"

pre_conditions:
  - "Objetivo de negocio claramente definido"
  - "Budget aprovado pelo cliente"
  - "Publico-alvo identificado (mesmo que alto nivel)"

post_conditions:
  - "Brief contem todos os campos obrigatorios preenchidos"
  - "KPI targets definidos (reais ou benchmark-based)"
  - "Canal/plataforma recomendado com justificativa"
  - "Brief salvo em docs/campaigns/active/"
```

## Execution Steps

### Step 1: Gather Information (interactive mode)
Elicit the following from the user:

1. **Client/Brand:** Name and sector
2. **Objective:** What business outcome? (Sales, Leads, Traffic, Awareness, App Install)
3. **Budget:** Total available budget and currency
4. **Period:** Start and end dates
5. **Target Audience:** Demographics, interests, behaviors
6. **Geographic Targeting:** Countries, regions, cities
7. **Previous Campaigns:** Any historical data available?
8. **Competitors:** Known competitors in the space
9. **Assets Available:** Landing pages, creatives, product feed

### Step 2: Define KPI Targets
Based on gathered information:

1. Load benchmark data from `.mpc-core/data/benchmark-data.yaml`
2. Filter by sector and objective
3. Set realistic KPI targets:
   - **Primary KPI:** (e.g., ROAS > 4.0, CPA < R$50)
   - **Secondary KPIs:** (e.g., CTR > 1.5%, CVR > 2%)
   - **Guard Rails:** (e.g., Frequency < 3.0, CPM < R$30)

### Step 3: Recommend Channel Mix
Based on objective and audience:

| Objective | Primary Channel | Secondary | Budget Split |
|-----------|----------------|-----------|--------------|
| Sales (E-commerce) | Meta Ads + Google Shopping | Google Search | 60/40 |
| Lead Generation | Meta Lead Ads + Google Search | LinkedIn | 50/30/20 |
| Traffic | Google Search + Meta Traffic | Display | 50/35/15 |
| Awareness | Meta Reach + YouTube | Display + TikTok | 40/30/20/10 |

### Step 4: Generate Brief Document
Use template `campaign-brief-tmpl.md` to generate the brief with all fields populated.

### Step 5: Validate Brief
Run through pre-launch checklist validation:
- [ ] Objective clearly defined
- [ ] Budget specified with currency
- [ ] KPI targets set (all primary and secondary)
- [ ] Target audience defined
- [ ] Channel mix recommended with rationale
- [ ] Period with start and end dates
- [ ] Tracking requirements documented
- [ ] Success criteria defined

### Step 6: Save and Notify
1. Save brief to `docs/campaigns/active/{client}-{campaign}-brief.md`
2. Mark as "Ready for Review"
3. Notify: "Brief ready — next step: @creative-director for creative brief or @media-buyer for setup"

---

## Constitutional Gates

- **Article I (Data-Driven):** KPI targets MUST reference benchmark data or historical performance
- **Article III (Campaign-Driven):** This task IS the campaign initiation — brief is mandatory
- **Article VI (Budget Compliance):** Budget MUST be documented and approved before any allocation
