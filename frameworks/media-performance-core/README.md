# Media Performance Core (MPC)

Framework de agentes AI especializados em midia paga, performance marketing e gestao de campanhas. Segue a arquitetura AIOX com Constitution, agentes com autoridade definida, tasks, workflows e quality gates.

## Estrutura

```
media-performance-core/
├── .mpc-core/
│   ├── constitution.md                     # 6 artigos inegociaveis
│   ├── core-config.yaml                    # Configuracao central
│   ├── data/
│   │   ├── entity-registry.yaml            # Indice de 42 entidades
│   │   ├── platform-registry.yaml          # Meta, Google, TikTok, LinkedIn
│   │   ├── benchmark-data.yaml             # Benchmarks por industria
│   │   └── audience-segments.yaml          # Segmentos reutilizaveis
│   └── development/
│       ├── agents/                         # 10 agentes + authority matrix
│       ├── tasks/                          # 9 tasks executaveis
│       ├── workflows/                      # 2 workflows (CDC + Optimization Loop)
│       ├── templates/                      # 3 templates (brief, media plan, report)
│       └── checklists/                     # 3 checklists (pre-launch, brand safety, performance)
└── squads/
    └── e-commerce/                         # Squad vertical para e-commerce
        ├── config.yaml
        └── agents/ecom-chief.md
```

## Agentes

| Agente | Persona | Escopo | Autoridade Exclusiva |
|--------|---------|--------|---------------------|
| `@strategist` | Sofia | Estrategia de canais e budget | Channel mix, KPI targets, media plan |
| `@media-buyer` | Marcus | Execucao em plataformas | Budget allocation, bids, launch/pause |
| `@analyst` | Ana | Diagnostico e reportes | Attribution, A/B test, benchmarks |
| `@creative-director` | Clara | Direcao criativa | Creative brief, A/B design |
| `@copywriter` | Carlos | Copy para ads | Headlines, CTAs, copy variations |
| `@designer` | Diana | Producao visual | Assets, formatos, asset library |
| `@compliance` | Camila | Brand safety e regulatorio | CONAR, ANVISA, LGPD, policies |
| `@seo-specialist` | Sebastian | Search (SEO + SEM) | Keywords, Quality Score, negatives |
| `@social-manager` | Sara | Organico e comunidade | Editorial calendar, content pillars |
| `@optimizer` | Otto | Otimizacao e automacao | Rules, dayparting, scaling |

## Workflows

### Campaign Development Cycle (CDC) — Principal

```
@strategist *create-brief
  → @creative-director *creative-brief
    → @copywriter *write-copy  }  paralelo
    → @designer *produce-visuals  }
  → @compliance *brand-safety-check
  → @seo-specialist *keyword-research  (se search)
  → @media-buyer *launch
  → @analyst *report
```

### Optimization Loop — Iterativo

```
@analyst *diagnose → @optimizer *optimize → @analyst *report
```

## Constitution

6 artigos que governam todas as decisoes:

| # | Artigo | Severidade |
|---|--------|-----------|
| I | Data-Driven First | NON-NEGOTIABLE |
| II | Agent Authority | NON-NEGOTIABLE |
| III | Budget Accountability | MUST |
| IV | Brand Safety | MUST |
| V | Multi-Platform Optimization | MUST |
| VI | Performance Transparency | MUST |

## Quality Gates

| Gate | Owner | Tipo | Momento |
|------|-------|------|---------|
| Pre-Launch Checklist | @media-buyer | BLOCK | Antes de lancar campanha |
| Brand Safety Checklist | @compliance | BLOCK | Antes de publicar criativos |
| Performance Gate | @analyst | BLOCK/WARN | Monitoramento continuo |

## Plataformas Suportadas

- **Meta Ads** (Facebook + Instagram): Campaigns, Ad Sets, Ads, CAPI
- **Google Ads**: Search, Display, YouTube, PMax, Shopping
- **TikTok Ads**: In-feed, TopView, Spark Ads
- **LinkedIn Ads**: Sponsored Content, Message Ads, Lead Gen

## Squads (Expansoes Verticais)

O MPC suporta squads verticais para especializar o framework por industria:

- **E-Commerce** (`squads/e-commerce/`): ROAS, catalog, Shopping, cart abandonment

Novos squads podem ser criados em `squads/{vertical}/` com `config.yaml` e agentes especializados.

## Uso Rapido

```bash
# Ativar agente
@strategist

# Criar brief de campanha
*create-brief

# Lançar campanha
@media-buyer *launch

# Gerar report
@analyst *report

# Otimizar
@optimizer *optimize
```

---

*Media Performance Core v1.1.0 — Data-Driven First*
