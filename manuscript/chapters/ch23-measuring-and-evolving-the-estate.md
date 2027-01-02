← [22. AI and Accelerated Infrastructure Strategy](ch22-ai-and-accelerated-infrastructure-strategy.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →

<a id="sec-measuring-evolving-estate"></a>

# 23. Measuring and Evolving the Estate

An infrastructure strategy is a set of bets about providers, sites, networks and operating models. Without measures, nobody knows whether the bets are paying off until a crisis or a renewal forces the question. Good measures show whether the estate is becoming cheaper per unit of business, more resilient, more secure, greener and easier to change. They also show when the strategy itself needs to change. This chapter covers indicators for infrastructure, unit costs and benchmarks, AI in infrastructure operations, reviews and roadmap updates, and signals to watch. It closes with the retailer’s infrastructure scorecard after three years.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Leaders ask whether the cloud programme delivered what it promised.
> - Infrastructure reports show activity, not outcomes.
> - Costs grow and nobody can tell whether the growth is healthy.
> - The roadmap has not changed in two years despite market changes.
> - Operations teams consider AI tools for infrastructure work.

> [!TIP]
>
> ### Key Takeaway
>
> Measure the estate with a small scorecard of outcome indicators tied to business units, review it quarterly and update the strategy yearly. Compare unit costs over time and against benchmarks with care. Watch a short list of signals that would change the strategy. Use AI in operations where it shortens work under human control.

<a id="sec-indicators-infrastructure"></a>

## 23.1 Indicators for Infrastructure

Indicators turn strategy into numbers that leaders can follow. This section describes a balanced set. <a href="#fig-23-1">Figure 23.1</a> shows the scorecard’s six dimensions.



<a id="fig-23-1"></a>

![A balanced infrastructure scorecard across six dimensions](../../assets/diagrams/rendered/ch23-scorecard.png)

*Figure 23.1: A balanced infrastructure scorecard across six dimensions*



<a id="sec_23_1_1"></a>

### 23.1.1 Outcome and Activity Indicators

**Definition.** Outcome indicators measure results that matter to the business; activity indicators measure work done.

**Purpose.** The distinction keeps reports focused on value.

**What it includes.** Outcomes: cost per order, recovery within tolerance, time to provide an environment. Activities: applications migrated, tickets closed, accounts created. Activities explain outcomes but never replace them.

**Why it is needed.** A programme can migrate 100 applications and still cost more per order. Outcome indicators reveal that; activity counts hide it.

<a id="sec_23_1_2"></a>

### 23.1.2 Cost Indicators

**Definition.** Cost indicators measure what infrastructure costs, in total and per unit of business.

**Purpose.** They show whether the estate becomes more efficient as the business grows.

**What it includes.** Total infrastructure cost. Cost per order, per store or per employee. Share of committed spend used (<a href="ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a>). Waste measures: idle resources, unused licences. Trend against business volume.

**Why it is needed.** Total cost alone misleads when the business grows. Unit costs show efficiency.

<a id="sec_23_1_3"></a>

### 23.1.3 Resilience and Security Indicators

**Definition.** Resilience and security indicators measure the estate’s ability to resist and recover.

**Purpose.** They show whether risk is going down.

**What it includes.** Important business services tested within tolerance (<a href="ch19-infrastructure-resilience-strategy.md#sec-infrastructure-resilience-strategy">Chapter 19</a>). Major incidents and their duration. Recovery tests passed. Landing zone policy compliance (<a href="ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">Chapter 16</a>). Unsupported components (<a href="ch20-infrastructure-standards-and-lifecycle.md#sec-infrastructure-standards-lifecycle">Chapter 20</a>). Security posture measures agreed with the security function ([Chapter 22 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation)).

**Why it is needed.** Resilience and security often improve invisibly until an incident tests them. Indicators make progress visible before the test.

<a id="sec_23_1_4"></a>

### 23.1.4 Agility Indicators

**Definition.** Agility indicators measure how fast the estate supports change.

**Purpose.** They show whether infrastructure enables or slows the business.

**What it includes.** Time to provide a new account or environment. Time to connect a new site or partner. Share of infrastructure changes made through code. Lead time for standard requests. Satisfaction of product teams.

**Why it is needed.** An estate that takes weeks to provide an environment slows every project. Agility indicators expose friction.

<a id="sec_23_1_5"></a>

### 23.1.5 Sustainability and Modernization Indicators

**Definition.** Sustainability and modernization indicators measure emissions and the health of the estate.

**Purpose.** They show progress on long-term goals.

**What it includes.** Emissions per order and in total (<a href="ch21-sustainable-infrastructure.md#sec-sustainable-infrastructure">Chapter 21</a>). Share of workloads on standard images and platforms. Applications still on retiring technology. Technical debt items closed. Progress of the migration portfolio (<a href="ch09-migration-and-modernization-portfolio.md#sec-migration-modernization-portfolio">Chapter 9</a>).

**Why it is needed.** Long-term goals slip without measures. These indicators keep them in view.

**Example.** The retailer’s scorecard had 12 indicators, two per dimension, each with an owner, a target and a source.

> [!WARNING]
>
> ### Common Pitfall
>
> Sixty indicators. A team reports 60 measures each month. Nobody reads them, and the few that matter are lost. Keep the scorecard to about a dozen outcome indicators; keep the rest as diagnostics.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the shape of the infrastructure scorecard.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | A dozen outcome indicators across dimensions | Leaders need a clear view | Focus; needs good selection |
> | Detailed operational dashboard | Teams manage day to day | Detail; not for strategy |
> | Single headline cost measure | Cost is the overriding concern | Simple; misses risk and agility |

<a id="sec-unit-costs-benchmarks"></a>

## 23.2 Unit Costs and Benchmarks

Unit costs make infrastructure economics comparable. This section covers how to build and use them. <a href="#fig-23-2">Figure 23.2</a> follows bills through tags and drivers to unit costs.



<a id="fig-23-2"></a>

![From bills to unit costs: allocation through tags and drivers](../../assets/diagrams/rendered/ch23-unit.png)

*Figure 23.2: From bills to unit costs: allocation through tags and drivers*



<a id="sec_23_2_1"></a>

### 23.2.1 Allocating Costs

**Definition.** Allocating costs assigns infrastructure spend to the services and teams that use it.

**Purpose.** It makes unit costs and accountability possible.

**What it includes.** Tags on cloud resources set by landing zone policy. Allocation rules for shared costs: networks, platforms, licences. Data centre and colocation costs allocated by use. Reports per service and team. The FinOps practice owns the method (<span data-source="storment-2023-cloud-finops">Cloud FinOps</span>).

**Why it is needed.** Untagged spend cannot be allocated. Landing zones that require tags make allocation work from the start.

<a id="sec_23_2_2"></a>

### 23.2.2 Choosing Units

**Definition.** Choosing units selects the business measures that infrastructure cost is divided by.

**Purpose.** Good units connect infrastructure cost to value.

**What it includes.** Orders for e-commerce. Stores for store infrastructure. Employees for workplace. Transactions or contacts for specific services. Stable definitions over time.

**Why it is needed.** A unit that the business already tracks makes the measure meaningful to leaders. Invented units confuse them.

<a id="sec_23_2_3"></a>

### 23.2.3 Trends over Time

**Definition.** Trends over time compare unit costs across periods for the same enterprise.

**Purpose.** They are the most reliable comparison.

**What it includes.** Monthly and yearly unit costs. Adjustments for price changes and one-off events. Explanation of changes: migrations, commitments, growth. Targets by year.

**Why it is needed.** Trends compare like with like. They show whether the strategy is working.

<a id="sec_23_2_4"></a>

### 23.2.4 External Benchmarks

**Definition.** External benchmarks compare the enterprise’s costs and practices with other organizations.

**Purpose.** They give a sense of whether costs are reasonable.

**What it includes.** Analyst and consultancy benchmarks. Peer exchanges in the same sector. Public data from FinOps communities. Care with definitions, which rarely match.

**Why it is needed.** Benchmarks can trigger useful questions. Used as targets without matching definitions, they mislead.

<a id="sec_23_2_5"></a>

### 23.2.5 Using Unit Costs in Decisions

**Definition.** Using unit costs in decisions applies them to placement, sourcing and investment choices.

**Purpose.** It makes decisions economic, not ideological.

**What it includes.** Placement decisions compare cost per unit across options (<a href="ch05-workload-placement-strategy.md#sec-workload-placement">Chapter 5</a>). Business cases use unit costs as baselines (<a href="ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a>). Investment reviews track unit costs after changes ([Chapter 17 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch17-investment-portfolio-and-value-management.md#sec-investment-value)). Product teams see the unit cost of their services.

**Why it is needed.** Unit costs make the effect of decisions visible. Teams that see them change behaviour.

**Example.** The retailer measured infrastructure cost per online order, per store and per employee. Cost per order was the headline in the board report.

> [!WARNING]
>
> ### Common Pitfall
>
> Benchmark as target. Leaders read that peers spend 2 % of revenue on infrastructure and demand the same. The benchmark included no stores and no data centre exit. Use benchmarks to ask questions, not to set targets.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what to compare infrastructure costs against.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Own trend in unit costs | Always | Reliable; no outside view |
> | Peer benchmarks with matched definitions | Peers share data | Outside view; costly to match |
> | Published industry averages | Quick sense check | Cheap; definitions rarely match |

<a id="sec-ai-infrastructure-operations"></a>

## 23.3 AI in Infrastructure Operations

AI tools now assist infrastructure work. This section covers where they help and the controls they need. <a href="#fig-23-3">Figure 23.3</a> shows where AI assists operations and where people decide.



<a id="fig-23-3"></a>

![AI assistance in infrastructure operations under human control](../../assets/diagrams/rendered/ch23-aiops.png)

*Figure 23.3: AI assistance in infrastructure operations under human control*



<a id="sec_23_3_1"></a>

### 23.3.1 Where AI Helps

**Definition.** AI in infrastructure operations uses models to assist with analysis, troubleshooting and routine work.

**Purpose.** It shortens repetitive tasks and helps engineers find causes faster.

**What it includes.** Summarizing incidents and alerts. Correlating events across monitoring tools. Explaining configuration and logs. Drafting infrastructure code and runbooks. Answering questions over documentation. Cost anomaly detection.

**Why it is needed.** Engineers spend much time reading logs and searching documentation. AI assistance can cut that time where its outputs are checked.

<a id="sec_23_3_2"></a>

### 23.3.2 Assistants and Agents

**Definition.** Assistants suggest; agents act on infrastructure through tools and permissions.

**Purpose.** The distinction decides the level of control needed.

**What it includes.** Assistants that draft and explain, with humans applying changes. Agents that run diagnostics with read-only access. Agents that make changes, which need strict limits, approvals and audit. Mandates for agents ([Chapter 16 of the *Enterprise AI Governance Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch16-shared-ai-platform-strategy.md#sec-shared-ai-platform-strategy)). The *Infrastructure Engineering Handbook*, <a href="ch21-sustainable-infrastructure.md#sec-sustainable-infrastructure">Chapter 21</a>, covers agents in infrastructure work.

**Why it is needed.** An agent with broad write access can cause outages at machine speed. Read-only access and approval gates limit the damage.

<a id="sec_23_3_3"></a>

### 23.3.3 Controls

**Definition.** Controls for AI in operations keep its use safe and accountable.

**Purpose.** They prevent AI from becoming an uncontrolled path to production.

**What it includes.** Least-privilege identities for AI tools. Changes through the same pipelines and approvals as human changes. Logging of AI actions. No secrets in prompts. Approved tools only, through the AI platform. Review of suggestions before use.

**Why it is needed.** AI tools are new paths into production. The same change controls apply to them as to people.

<a id="sec_23_3_4"></a>

### 23.3.4 Measuring the Effect

**Definition.** Measuring the effect of AI in operations checks whether it improves outcomes.

**Purpose.** It separates real gains from enthusiasm.

**What it includes.** Time to diagnose incidents before and after. Share of suggestions accepted. Errors introduced by AI suggestions. Engineer satisfaction. Cost of the tools.

**Why it is needed.** AI tools have costs and risks. Measures show where they pay off.

<a id="sec_23_3_5"></a>

### 23.3.5 Skills

**Definition.** Skills for AI in operations prepare engineers to use AI tools well.

**Purpose.** They keep judgment with people.

**What it includes.** Training on tool use and limits. Practice in checking AI outputs. Keeping deep troubleshooting skills. Sharing prompts and lessons.

**Why it is needed.** Engineers who rely on AI without understanding lose the skills to catch its mistakes. Training keeps judgment strong.

**Example.** The retailer’s operations team used an assistant to summarize incidents and draft runbook updates. From year 2 a read-only agent ran diagnostics on alerts in production. In year 3 it could also take six approved actions in shared clusters; other changes stayed with engineers.

> [!WARNING]
>
> ### Common Pitfall
>
> The confident fix. An assistant suggests a routing change during an incident. The engineer applies it without checking, and a second site loses connectivity. Review AI suggestions like any colleague’s proposal.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how far AI may act on infrastructure.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Assist only: summaries and suggestions | Starting out | Safe; limited gain |
> | Read-only agents for diagnostics | Tools proven, logs reliable | Faster diagnosis; low risk |
> | Agents with limited write access and approvals | Mature controls and narrow tasks | Larger gains; strict mandates needed |

<a id="sec-reviews-roadmap-updates"></a>

## 23.4 Reviews and Roadmap Updates

Measures are useful only if they lead to decisions. This section covers the review cycle. <a href="#fig-23-4">Figure 23.4</a> shows the quarterly loop and the yearly review that feeds it each January.



<a id="fig-23-4"></a>

![The quarterly review loop, with the yearly strategy review each January](../../assets/diagrams/rendered/ch23-cycle.png)

*Figure 23.4: The quarterly review loop, with the yearly strategy review each January*



<a id="sec_23_4_1"></a>

### 23.4.1 Quarterly Scorecard Review

**Definition.** The quarterly scorecard review examines indicators, explains changes and decides corrective actions.

**Purpose.** It keeps the strategy on track between yearly reviews.

**What it includes.** Scorecard with trends and targets. Explanations from owners. Actions with owners and dates. Escalations to the architecture or investment boards.

**Why it is needed.** Quarterly reviews catch drift early. Yearly reviews alone react too late.

<a id="sec_23_4_2"></a>

### 23.4.2 Yearly Strategy Review

**Definition.** The yearly strategy review checks whether the infrastructure strategy still fits the business and the market.

**Purpose.** It keeps the strategy current.

**What it includes.** Business strategy changes. Market and technology signals. Provider performance and risk (<a href="ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">Chapter 18</a>). Scorecard results. Updates to principles, standards and placement rules. Link to the enterprise architecture review ([Chapter 21](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch21-measuring-enterprise-architecture.md#sec-measuring-ea)).

**Why it is needed.** Infrastructure strategies age quickly. A yearly review keeps them from becoming fiction.

<a id="sec_23_4_3"></a>

### 23.4.3 Roadmap Updates

**Definition.** Roadmap updates revise the sequence and timing of infrastructure initiatives.

**Purpose.** They keep plans realistic.

**What it includes.** Initiatives with dates and dependencies. Changes from scorecard results and reviews. Alignment with contract renewals and lifecycle dates (<a href="ch20-infrastructure-standards-and-lifecycle.md#sec-infrastructure-standards-lifecycle">Chapter 20</a>). Communication to teams.

**Why it is needed.** A roadmap that never changes is not being used. Updates show the plan is alive.

<a id="sec_23_4_4"></a>

### 23.4.4 Renewal and Event Triggers

**Definition.** Renewal and event triggers prompt reviews outside the normal cycle.

**Purpose.** They catch moments when strategy must be revisited.

**What it includes.** Contract renewals with major providers. Mergers and acquisitions. Major incidents. New regulation. Large price changes.

**Why it is needed.** Some decisions cannot wait for the yearly review. Triggers bring them forward.

<a id="sec_23_4_5"></a>

### 23.4.5 Reporting to Leaders

**Definition.** Reporting to leaders presents the scorecard and strategy in business terms.

**Purpose.** It keeps sponsorship and funding.

**What it includes.** One-page scorecard for the board or executive committee. Narrative of progress and risks. Decisions needed from leaders. Comparison with promises in business cases.

**Why it is needed.** Leaders fund what they understand. Clear reporting keeps support.

**Example.** The retailer’s executive committee received a one-page infrastructure scorecard each quarter and the yearly strategy review each January.

> [!WARNING]
>
> ### Common Pitfall
>
> The roadmap from year 0. Three years later, the roadmap still lists a second data centre that the company decided not to build. Update the roadmap at least yearly and archive decisions taken.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how often to review infrastructure strategy.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Quarterly scorecard and yearly strategy | Most enterprises | Balanced; needs discipline |
> | Yearly only | Stable estates | Light; slow to react |
> | Continuous with triggers | Fast-changing environments | Responsive; risk of churn |

<a id="sec-signals-to-watch"></a>

## 23.5 Signals to Watch

A few external signals can change an infrastructure strategy. This section lists the ones to track. <a href="#fig-23-5">Figure 23.5</a> shows the external signals that can change the strategy.



<a id="fig-23-5"></a>

![External signals that can change infrastructure strategy](../../assets/diagrams/rendered/ch23-signals.png)

*Figure 23.5: External signals that can change infrastructure strategy*



<a id="sec_23_5_1"></a>

### 23.5.1 Provider Prices and Terms

**Definition.** Provider prices and terms are changes in what providers charge and offer.

**Purpose.** They change the economics of placement and sourcing.

**What it includes.** Price changes for compute, storage and data transfer. Licensing changes, such as virtualization licence changes (<a href="ch07-private-and-hybrid-cloud.md#sec-private-hybrid-cloud">Chapter 7</a>). Egress charges and switching terms under the Data Act (<span data-source="eu-regulation-2023-2854">Regulation (EU) 2023/2854</span>). New commitment models.

**Why it is needed.** A licensing change can upend a hybrid strategy within a year. Watching terms gives time to react.

<a id="sec_23_5_2"></a>

### 23.5.2 Regulation and Sovereignty

**Definition.** Regulation and sovereignty signals are changes in law and policy that affect where and how infrastructure runs.

**Purpose.** They can add constraints or open options.

**What it includes.** Cloud and AI rules in the European Union. Sovereignty frameworks and certifications (<a href="ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-regulation-residency">Chapter 17</a>). Resilience regulation for important entities. Data transfer rules.

**Why it is needed.** New rules can require changes with fixed deadlines. Early tracking avoids rushed projects.

<a id="sec_23_5_3"></a>

### 23.5.3 Technology

**Definition.** Technology signals are changes in what infrastructure can do.

**Purpose.** They open new options or make current choices obsolete.

**What it includes.** New accelerator generations (<a href="ch22-ai-and-accelerated-infrastructure-strategy.md#sec-ai-accelerated-infrastructure">Chapter 22</a>). Network technologies, such as private 5G and satellite links. Platform changes in containers and serverless. AI in operations.

**Why it is needed.** Technology changes faster than strategies. Watching a short list avoids both chasing fashion and missing shifts.

<a id="sec_23_5_4"></a>

### 23.5.4 Energy and Climate

**Definition.** Energy and climate signals are changes in energy prices, grid capacity and climate risks.

**Purpose.** They affect costs, siting and resilience.

**What it includes.** Energy prices and their effect on colocation. Grid connection limits for data centres. Climate risks to sites: heat, flooding. Reporting requirements (<a href="ch21-sustainable-infrastructure.md#sec-sustainable-infrastructure">Chapter 21</a>).

**Why it is needed.** Energy has become a major constraint on data centres. Ignoring it risks costs and capacity.

<a id="sec_23_5_5"></a>

### 23.5.5 Market Structure

**Definition.** Market structure signals are changes in the shape of the provider market.

**Purpose.** They change concentration risk and options.

**What it includes.** Mergers and acquisitions among providers. New entrants, such as specialized and sovereign clouds. Exits of providers or products. Changes in partner ecosystems.

**Why it is needed.** An acquired provider can change terms or strategy quickly. Watching the market protects the enterprise’s position.

**Example.** The retailer’s yearly strategy review included a page of signals, each with an owner and a note on possible effects.

> [!WARNING]
>
> ### Common Pitfall
>
> Watching everything. The team tracks 40 technology trends and acts on none. Choose a few signals that would change a decision and name the decision each could change.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to track signals.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Short list tied to decisions | Most enterprises | Focused; may miss surprises |
> | Broad horizon scanning | Large teams with research capacity | Wide view; noise |
> | Rely on providers and analysts | Small teams | Cheap; biased views |

<a id="sec-scorecard-three-years"></a>

## 23.6 Worked Example — The Infrastructure Scorecard after Three Years

**Context and constraints.** In January of year 4 the executive committee asked whether the infrastructure strategy had delivered what the year 0 business case promised. The data centre exit had been completed in month 30. The board wanted one page for its three-year report.

**Approach.** The infrastructure strategy owner and finance built a scorecard of 12 indicators with year 0 baselines and year 3 values.

<a id="tbl-23-1"></a>



Table 23.1: The retailer’s infrastructure scorecard

| Dimension | Indicator | Year 0 | Year 3 |
|:---|:---|:---|:---|
| Cost | Infrastructure cost per online order | Baseline 100 | About 86 |
| Cost | Share of committed cloud spend used | Not applicable | 96 % |
| Resilience | Important business services tested within tolerance | 4 of 6 | 6 of 6 |
| Resilience | Region outage recovery | Not tested | Online within 4 h on a real outage; stores offline beyond design (<a href="ch19-infrastructure-resilience-strategy.md#sec-infrastructure-resilience-strategy">Chapter 19</a>) |
| Security | Accounts under all preventive landing zone policies | About half of 31 | 98 % of 120 |
| Security | Unsupported operating system versions | 31 | 2, with exceptions |
| Agility | Time to provide a new account | 3 weeks | 1 day |
| Agility | Time to connect a new store | About 12 weeks | 2 weeks, on cellular until fibre arrives |
| Sustainability | Technology emissions per online order | Baseline 100 | About 55 |
| Sustainability | Share of servers on standard images | About 40 % | About 90 % |
| Modernization | Number of applications | About 150 | About 121 |
| Modernization | Applications on retiring technology | 23 | 6 |



**Decisions.** The committee accepted the results and set year 4 targets. It approved the yearly review’s proposals: keep the primary provider, deepen the European provider for the sovereign workloads, and keep the quarterly AI capacity review. Retirements, SaaS consolidation and the ERP’s retirement had cut the portfolio by about 29 applications. <a href="#fig-23-6">Figure 23.6</a> shows the scorecard after three years and the misleading indicator that was fixed.



<a id="fig-23-6"></a>

![Scorecard after three years: most targets met; the indicator that was misleading and its fix. Dashed arrows: the failure path and its fix](../../assets/diagrams/rendered/ch23-score3.png)

*Figure 23.6: Scorecard after three years: most targets met; the indicator that was misleading and its fix. Dashed arrows: the failure path and its fix*



**Failure scenario.** In the three-year report to the board, total infrastructure cost appeared 12 % higher than in year 0. A board member asked why the cloud programme had raised costs. Online orders had grown by about 30 % in the same period. The report had led with total cost instead of cost per order. The fix made cost per order the headline, with total cost and volume beside it.

**Outcome.** The board read the corrected scorecard as a success. Cost per order fell by about 14 %, and resilience and security improved measurably. Emissions per order fell by about 45 %. The scorecard kept the new headline in every quarterly report.

> [!NOTE]
>
> ### Review Checklist — Measuring and Evolving the Estate
>
> - □ The scorecard has about a dozen outcome indicators across cost, resilience, security, agility, sustainability and modernization.
> - □ Each indicator has an owner, a target, a baseline and a source.
> - □ Unit costs use business units that leaders already track.
> - □ Benchmarks are used to ask questions, not to set targets.
> - □ AI tools in operations act under least privilege and normal change control.
> - □ The scorecard is reviewed quarterly and the strategy yearly.
> - □ The roadmap is updated at least yearly.
> - □ A short list of signals is tracked, each tied to a decision.

<a id="sec_23_7"></a>

## 23.7 Chapter Review

<a id="sec_23_7_1"></a>

### 23.7.1 Key Takeaways

- Outcome indicators show whether the strategy works; activity counts explain them.
- Unit costs per business measure show efficiency; total cost alone misleads.
- Benchmarks raise questions; trends over time give the reliable comparison.
- AI helps infrastructure operations when its outputs are reviewed and its access limited.
- Quarterly scorecard reviews and yearly strategy reviews keep the estate and the plan current.
- A few signals, each tied to a decision, warn when the strategy must change.

<a id="sec_23_7_2"></a>

### 23.7.2 Review Questions

1.  Which of your infrastructure reports show outcomes and which only activities?
2.  What is your infrastructure cost per unit of business, and how has it changed?
3.  Which AI tools touch your infrastructure today, and with what access?
4.  When did you last change your infrastructure roadmap, and why?
5.  Which external signal would most change your strategy?

<a id="sec_23_8"></a>

## 23.8 Further Reading

- *Enterprise Architecture Handbook*, [Chapter 21](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch21-measuring-enterprise-architecture.md#sec-measuring-ea) (Measuring Enterprise Architecture) and [Chapter 17](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch17-investment-portfolio-and-value-management.md#sec-investment-value) (Investment Portfolio and Value Management).
- *Enterprise AI Governance Handbook*, [Chapter 16](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch16-shared-ai-platform-strategy.md#sec-shared-ai-platform-strategy) (Shared AI Platform Strategy).
- <span data-source="storment-2023-cloud-finops">Cloud FinOps</span>, on unit economics and allocation.

---

← [22. AI and Accelerated Infrastructure Strategy](ch22-ai-and-accelerated-infrastructure-strategy.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →
