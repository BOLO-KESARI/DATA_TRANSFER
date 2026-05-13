# Business Model Document
# Employee Performance & Development Management Platform
# ACME Inc. | Version 1.0 | 2026-05-13

---

## 1. SaaS Pricing Model (External Commercialization Potential)

Although built initially as an internal tool, the platform can be productized for external SaaS sales. Below is both the internal cost model and a potential SaaS commercialization model.

### Internal Cost Allocation Model

For ACME's internal budgeting, cost is allocated across departments based on headcount:

| Tier | Employee Count | Annual License Equivalent | Cost/Employee/Year |
|---|---|---|---|
| Pilot | 1–100 | $0 (internal beta) | $0 |
| Small Dept | 101–500 | Shared infra cost | ~$40/employee |
| Full Org | 501–2,000 | Full infra + team cost | ~$60/employee |
| Enterprise | 2,001+ | Scaled infra | ~$35/employee (scale) |

### Potential External SaaS Pricing Tiers

| Plan | Price | Features | Target |
|---|---|---|---|
| **Starter** | $8/user/month | Core reviews, goals, basic analytics | SMB (< 200 employees) |
| **Professional** | $15/user/month | + Competency management, IDPs, training tracking | Mid-market (200–1K) |
| **Enterprise** | $25/user/month | + Advanced analytics, SSO, AI features, SLA, dedicated support | Enterprise (1K+) |
| **Custom** | Negotiated | Custom integrations (Workday, SAP), on-prem option, white-label | Large enterprise |

**Billing Model**: Annual subscription (monthly option at +15% premium)  
**Volume Discounts**: 10% off for 500+, 20% off for 2,000+, 25% off for 5,000+  
**Free Trial**: 30-day free trial (full Professional features, up to 50 users)

---

## 2. AWS Infrastructure Cost Estimation

### Monthly Cost Breakdown (Production — 2,000 employees)

| Service | Configuration | Est. Monthly Cost |
|---|---|---|
| Aurora Serverless v2 | 2 ACU avg (writer + reader), 100GB storage | ~$180 |
| RDS Proxy | 1 proxy endpoint | ~$25 |
| Lambda | 500K invocations/month, 512MB, avg 300ms | ~$15 |
| API Gateway | 500K API calls/month | ~$18 |
| CloudFront | 100GB data transfer, 10M requests | ~$20 |
| S3 | 10GB storage (frontend + exports + lambda zips) | ~$5 |
| Secrets Manager | 3 secrets, 50K API calls | ~$5 |
| CloudWatch | Logs 5GB/month, 10 dashboards, 20 alarms | ~$20 |
| NAT Gateway | 50GB data processed | ~$25 |
| Data Transfer | Inter-AZ, internet egress | ~$15 |
| **Total Infrastructure** | | **~$328/month** |

### Annual Infrastructure Cost: ~$3,940/year

### Development Team Cost (One-time Build)

| Role | Duration | Est. Cost (US Market Rates) |
|---|---|---|
| Backend Engineers (2) | 26 weeks | $130,000 |
| Frontend Engineers (2) | 26 weeks | $120,000 |
| DevOps Engineer (1) | 26 weeks | $65,000 |
| QA Engineer (1) | 26 weeks | $50,000 |
| Product Manager (1) | 26 weeks | $55,000 |
| UI/UX Designer (1) | 16 weeks | $30,000 |
| **Total Build Cost** | | **~$450,000** |

### Ongoing Annual Costs (Post-Launch)

| Item | Annual Cost |
|---|---|
| AWS infrastructure | $3,940 |
| Maintenance engineering (0.5 FTE) | $60,000 |
| SendGrid email (500K emails/year) | $1,200 |
| Third-party pen test | $15,000 |
| Monitoring + tooling licenses | $3,000 |
| **Total Annual Ops** | **~$83,140** |

---

## 3. ROI Analysis

### Assumptions

| Assumption | Value |
|---|---|
| ACME employee count | 2,000 |
| Avg employee fully-loaded cost | $120,000/year |
| Current HR FTE spent on manual processes | 2.5 FTEs |
| HR FTE fully-loaded cost | $100,000/year |
| Current voluntary attrition rate | 15% |
| Target attrition reduction | 20% (3 percentage points) |
| Avg cost to replace an employee | 50% of annual salary = $60,000 |

### Cost Savings from Platform

| Benefit | Calculation | Annual Value |
|---|---|---|
| HR process efficiency | Reduce 2.5 FTE manual work by 70% → save 1.75 FTE | $175,000 |
| Attrition reduction | 2,000 employees × 3% reduction × $60,000 replacement cost | $3,600,000 |
| Faster promotion decisions | Reduce time-to-promotion by 2 months on avg × 50 promotions × $5K productivity loss | $250,000 |
| Training ROI improvement | Better targeted training → 20% reduction in wasted training spend ($500K budget) | $100,000 |
| **Total Annual Benefit** | | **$4,125,000** |

### ROI Calculation

| Metric | Value |
|---|---|
| One-time build cost | $450,000 |
| Year 1 ops cost | $83,140 |
| Year 1 total cost | $533,140 |
| Year 1 annual benefit | $4,125,000 |
| **Year 1 ROI** | **674%** |
| **Payback Period** | **< 2 months** |

---

## 4. Enterprise Licensing Model (External SaaS)

### Revenue Projections (External SaaS Scenario)

| Year | Customers | Avg Users/Customer | MRR | ARR |
|---|---|---|---|---|
| Y1 | 5 | 500 | $37,500 | $450,000 |
| Y2 | 20 | 750 | $225,000 | $2,700,000 |
| Y3 | 60 | 1,000 | $900,000 | $10,800,000 |

**Pricing used**: Professional plan at $15/user/month  
**NRR target**: 115% (net revenue retention — upsell and expansion)  
**CAC**: $50,000 per enterprise customer (Year 1 heavy sales motion)  
**LTV**: $450,000 per customer (3-year avg contract × $150K ARR)  
**LTV:CAC ratio**: 9:1

---

## 5. Go-to-Market Strategy (External SaaS)

### Target Market

**Primary ICP (Ideal Customer Profile):**
- Mid-market to enterprise companies: 500–5,000 employees
- Industries: Technology, Financial Services, Healthcare, Professional Services
- HR maturity: Moving away from spreadsheets; have basic HRIS but no performance system
- Budget owner: CHRO / VP People Operations

### GTM Phases

**Phase 1 (Year 1): Founder-led Sales**
- Reference customer: ACME Inc. (internal case study with ROI data)
- Channel: Direct outbound + HR conferences (SHRM, HR Tech)
- First 5 customers from founder network
- Focus: Product-market fit validation

**Phase 2 (Year 2): Inbound + Channel**
- Content marketing: HR analytics blog, ROI calculator tool, benchmarking reports
- Partnerships: HR consultancies, Workday SI partners
- Free trial → paid conversion funnel
- Target 20 customers

**Phase 3 (Year 3): Scale**
- Hire sales team (AEs, SDRs)
- Launch partner program
- Expand to EMEA market
- Target 60 customers

### Competitive Positioning

| Competitor | Weakness | Our Advantage |
|---|---|---|
| Lattice | Expensive ($11–$15/user), complex setup | Easier to implement; AWS serverless cost advantage |
| 15Five | Limited analytics, no skill matrix | Deeper competency + gap analysis |
| Workday Performance | Very expensive ($50+/user), over-engineered | 3× cheaper; purpose-built for performance |
| Culture Amp | Strong on surveys; weak on skill/IDP | Full development planning + training integration |
| Spreadsheets | Manual, error-prone, no insights | Any modern platform wins this comparison |

---

## 6. Risk Analysis

### Business Risks

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| Low internal adoption | Medium | High | Exec sponsorship, change management, UX-first design |
| Data migration failure | Medium | High | Phased migration, CSV import tool, HR data steward |
| Competitor releases similar product | Medium | Medium | Differentiate via AI roadmap; vertical depth |
| AWS cost overrun | Low | Medium | Auto-scaling caps, CloudWatch cost alarms, budget alerts |
| GDPR / data privacy legal challenge | Low | Critical | Legal review, DPA agreements, data residency options |
| Key engineer departure during build | Medium | High | Documentation culture, code reviews, cross-training |
| Customer churn (SaaS scenario) | Medium | High | Strong onboarding, QBRs, customer success team |

### Technical Risks

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| Aurora Serverless cold start latency | Low | Medium | RDS Proxy keeps connections warm; Lambda SnapStart |
| Lambda timeout on complex analytics | Medium | Medium | Async computation + cache; increase timeout to 30s |
| PII data breach | Low | Critical | Encryption, RBAC, audit logs, pen testing |
| Schema migration failure in prod | Low | Critical | Alembic with rollback; staging pre-validation; backups |

---

## 7. Funding & Budget Summary

### Phase 1 Budget Request (Internal)

| Category | Budget |
|---|---|
| Engineering team (26 weeks) | $420,000 |
| Design | $30,000 |
| AWS infrastructure (dev + staging + prod, Year 1) | $12,000 |
| Third-party services (SendGrid, pen test, tooling) | $20,000 |
| Contingency (15%) | $72,000 |
| **Total Phase 1 Budget** | **$554,000** |

### Phase 2 Budget (AI + SSO, Q4 FY26)

| Category | Budget |
|---|---|
| Engineering (3 months additional) | $150,000 |
| AWS Bedrock (AI features) | $5,000 |
| MLflow + SageMaker (ML infra) | $8,000 |
| **Total Phase 2 Budget** | **$163,000** |

### 3-Year Total Cost of Ownership

| Year | Cost | Cumulative |
|---|---|---|
| Year 1 (Build + Ops) | $554,000 + $83,140 | $637,140 |
| Year 2 (Phase 2 + Ops) | $163,000 + $90,000 | $890,140 |
| Year 3 (Maintenance + Ops) | $80,000 + $95,000 | $1,065,140 |

### 3-Year NPV (Internal)

Assuming $4.1M annual benefit and 10% discount rate:  
**NPV ≈ $9.2M** over 3 years  
**IRR ≈ 625%**

---

*Document Owner: CHRO / VP People Operations + Engineering Lead*  
*Review: Finance, Legal, IT Security*  
*Approval Required: CFO, CHRO*
