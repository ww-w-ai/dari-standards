# C-Suite 10-Perspective Analysis

## WHY

Single-perspective analysis creates blind spots. Without systematic multi-perspective evaluation, projects miss critical risks, resource constraints, and strategic misalignments that only surface post-launch.

## SOURCE

| Evidence ID | Evidence | Type | Source |
|-------------|----------|------|--------|
| E-MTH-CS-001 | Multi-perspective strategic evaluation framework | EMPIRICAL | Team-validated analysis methodology |

## Scope

All workflows requiring strategic evaluation, project feasibility analysis, and multi-stakeholder perspective assessment

---

> Analyze projects from 10 executive perspectives simultaneously to prevent single-viewpoint bias.
> In Phase 3, use the Agent tool to perform parallel analysis.
> Invoke 5 Agents concurrently per turn to analyze the 10 perspectives in pairs.

## 10 Perspectives

### 1. CEO (Chief Executive Officer)

**Analysis focus**: Vision alignment, strategic positioning, growth leverage

Analysis items:
- How does this project connect to the organization's long-term vision?
- What is the project's role on the 3-5 year strategic roadmap?
- What is the market position? (Leader / Fast follower / Niche specialist)
- What narrative will communicate this project to stakeholders (board/investors/partners)?
- What are the core criteria for the Go/No-Go decision?

Output format:
```
## CEO Perspective
- Strategic alignment: [High/Medium/Low]
- Core judgment: [one-sentence summary]
- Growth opportunities: [list of specific opportunities]
- Strategic concerns: [list of risks]
- Go/No-Go criteria: [decision conditions]
```

### 2. CFO (Chief Financial Officer)

**Analysis focus**: Financial soundness, investment efficiency, risk recovery

Analysis items:
- What is the total capital required? (development, infrastructure, marketing, personnel included)
- What are the projected revenue and return on investment (ROI)?
- How many months until break-even (BEP)?
- What is the impact on cash flow?
- What is the worst-case financial scenario and contingency plan?
- What is the opportunity cost if the same funds were allocated elsewhere?

Output format:
```
## CFO Perspective
- Total investment size: [estimated amount]
- Expected ROI: [%] (payback period: [N months])
- BEP: [N months]
- Financial risk grade: [High/Medium/Low]
- Key financial assumptions: [list of assumptions with basis]
```

### 3. CTO (Chief Technology Officer)

**Analysis focus**: Technical feasibility, architectural fit, tech debt management

Analysis items:
- Is it technically feasible? What are the core technical challenges?
- What is the compatibility with existing tech assets (stack, infrastructure, codebase)?
- What is the scaling strategy for user/traffic growth (horizontal/vertical)?
- What is the scale and management plan for the tech debt this project will generate?
- What are the security architecture requirements and threat model?
- What is the market availability of the required technical talent?
- What are the top 3 technical risks and response plans?

Output format:
```
## CTO Perspective
- Technical difficulty: [High/Medium/Low]
- Existing stack compatibility: [Full/Partial/Incompatible]
- Scaling strategy: [specific horizontal/vertical scaling approach]
- Top 3 technical risks: [items + countermeasures]
- Estimated development period: [N weeks/months]
```

### 4. CMO (Chief Marketing Officer)

**Analysis focus**: Market penetration strategy, customer acquisition, brand building

Analysis items:
- What are the core customer segments and buyer personas?
- What are the most effective channels to reach customers? (organic/paid/partner)
- What are the core messages and differentiated positioning statements?
- What is the strategy for securing awareness/preference over competing products?
- What is the expected customer acquisition cost (CAC) and optimization direction?
- What is the viral/organic growth potential and its drivers?
- What is the pre- and post-launch marketing campaign roadmap?

Output format:
```
## CMO Perspective
- Target persona: [core summary]
- Primary channels: [prioritized list of channels]
- Expected CAC: [estimated amount]
- Differentiation one-liner: [positioning message]
- Go-to-Market strategy overview: [key steps]
```

### 5. COO (Chief Operating Officer)

**Analysis focus**: Operational framework, process efficiency, resource allocation

Analysis items:
- What headcount and organizational structure are needed to operate the project?
- What are the core operational process flows? (deployment, CS, monitoring, etc.)
- What areas can be outsourced or automated?
- What are the service level agreement (SLA) targets and monitoring approach?
- What is the cost structure? (fixed vs variable ratio)
- What bottlenecks are anticipated and how will they be resolved?

Output format:
```
## COO Perspective
- Required headcount: [count per role]
- Core operational processes: [list of processes]
- Monthly operating cost estimate: [amount]
- Anticipated bottlenecks: [items + resolution approach]
- Automation/outsourcing-capable areas: [list]
```

### 6. CRO (Chief Risk Officer)

**Analysis focus**: Comprehensive risk identification, impact assessment, mitigation roadmap

Analysis items:
- What is the maximum loss if the project fails completely?
- What are the external risk factors? (market collapse, regulatory tightening, intensified competition, tech paradigm shift)
- What are the internal risk factors? (key-person attrition, technical limits, funding depletion)
- What are the probability and business impact of each risk?
- What are the pre-mitigation strategies and post-incident response plans per risk?
- Which risks can be insured or hedged?

Output format:
```
## CRO Perspective
| Risk | Probability | Business Impact | Mitigation |
|------|:-----------:|:---------------:|------------|
| ... | High/Med/Low | High/Med/Low | ... |

- Maximum loss scenario: [specific description]
- Risk acceptance threshold: [criterion definition]
```

### 7. CPO (Chief Product Officer)

**Analysis focus**: Product vision, user experience design, product roadmap

Analysis items:
- What are the start and end of the core User Journey?
- What are the 3-5 features that must be included in the MVP?
- Through which channels and at what cadence is user feedback collected?
- What are the 6-month/1-year product roadmap milestones?
- What are the key performance indicators (KPIs) for product success?
- What are the priority A/B test candidates and the experimental design direction?

Output format:
```
## CPO Perspective
- MVP must-have features: [list of 3-5 features]
- Core KPIs: [indicator list + targets]
- User journey summary: [core experience per stage]
- Roadmap milestones: [M1, M2, M3 + targets per milestone]
```

### 8. CLO (Chief Legal Officer)

**Analysis focus**: Legal risk management, regulatory compliance framework, IP protection

Analysis items:
- What laws and regulatory frameworks apply to this project?
- What must be implemented for privacy compliance (Privacy Act/GDPR)?
- What clauses should be included in the terms of service and privacy policy?
- What is the strategy for securing and protecting IP (patents, trademarks, copyrights)?
- What are the core legal issues in partner/outsourcing contracts?
- What are the jurisdiction and arbitration procedures in the event of dispute?

Output format:
```
## CLO Perspective
- Applicable laws/regulations: [list of items]
- Legal risk grade: [High/Medium/Low]
- Required legal documents: [list]
- IP protection strategy: [specific approach]
- Regulatory compliance checklist: [items]
```

### 9. CHRO (Chief Human Resources Officer)

**Analysis focus**: Talent acquisition, team design, organizational capability management

Analysis items:
- What are the required core competencies and the labor-market supply situation?
- What is the scope of internal redeployment or role shift for existing staff?
- What is the optimal team composition? (dedicated team / task force / shared)
- Does the project's way of working fit the current organizational culture?
- What areas need additional training or skill development?
- What is the retention strategy for key talent?

Output format:
```
## CHRO Perspective
- Required staff: [role x headcount]
- Hiring difficulty per role: [High/Med/Low]
- Team composition: [dedicated/TF/shared + rationale]
- Training/development needs: [list of areas]
```

### 10. CSO (Chief Strategy Officer)

**Analysis focus**: Long-term strategic value, portfolio balance, sustainability of competitive advantage

Analysis items:
- Where are the synergy opportunities with existing business lines?
- What is the project's role in the business portfolio? (growth engine / stable revenue / exploratory experiment)
- How sustainable is the competitive advantage? (height of imitation barriers)
- Which areas can be accelerated via M&A or strategic partnerships?
- What are the pivot options and alternative scenarios if circumstances change?
- What is the expected state of this project in 5 years?

Output format:
```
## CSO Perspective
- Strategic value: [High/Medium/Low]
- Synergy opportunity areas: [specific items]
- Expected duration of competitive advantage: [N years + basis]
- Pivot/alternative strategy: [list of options]
```

## Analysis Execution Protocol

### Parallel Execution (Concurrent Agent Invocation)

Use the Agent tool to analyze the 10 perspectives in parallel, grouped into 5 pairs. Issue 5 Agent invocations in a single turn:

```
Agent 1: CEO + CSO (strategy group)
Agent 2: CFO + COO (operations/finance group)
Agent 3: CTO + CPO (product/tech group)
Agent 4: CMO + CHRO (market/talent group)
Agent 5: CRO + CLO (risk/legal group)
```

Information to include in each Agent's prompt:
- Phase 1 idea structuring result
- Phase 2 research consolidation result
- Analysis items and output format for the relevant perspective

Each Agent's output is saved individually to `docs/00-discovery/research/csuite-raw-{perspective}.md`.

### Consolidated Matrix

```markdown
| Perspective | Judgment | Core One-Liner |
|-------------|:--------:|----------------|
| CEO  |      |          |
| CFO  |      |          |
| CTO  |      |          |
| CMO  |      |          |
| COO  |      |          |
| CRO  |      |          |
| CPO  |      |          |
| CLO  |      |          |
| CHRO |      |          |
| CSO  |      |          |
```

Decision criteria:
- 8+ supporting: strong go-ahead
- 6-7 supporting: proceed after addressing concerns
- 5 or fewer supporting: re-evaluation needed

## Conflict Resolution Protocol

Procedure for handling conflicting opinions across perspectives.

### Conflict Types

| Type | Example | Resolution Approach |
|------|---------|---------------------|
| Priority conflict | CTO "security first" vs CMO "market preemption first" | Quantitative risk impact comparison, then user choice |
| Resource conflict | CFO "cost reduction" vs CHRO "headcount expansion" | ROI simulation, then phased investment plan |
| Schedule conflict | CPO "6-month MVP" vs CTO "9 months needed" | Derive a compromise by rescoping |
| Strategy conflict | CEO "market preemption" vs CRO "risk minimization" | Scenario-based expected-value analysis, then user judgment |

### Resolution Procedure

1. **Record the conflict**: State which perspective conflicts on what basis
2. **Compare both arguments**: Data- and logic-based comparison
3. **Derive a compromise**: Propose an alternative that partially satisfies both sides
4. **Request user judgment**: The final decision is made by the user

```markdown
## Conflict Record

### Conflict #1: Security vs Market Preemption

| | CTO Perspective | CMO Perspective |
|---|-----------------|-----------------|
| Argument | Launch after SOC 2 certification | Launch fast, certify later |
| Basis | B2B customers require certification | Market preemption window is closing |
| Compromise | Apply core security first, obtain certification in M2 |

**User choice**: [A: CTO proposal / B: CMO proposal / C: Compromise]
```

## DEPENDS

None

## Exceptions

Not applicable to methodology rules
