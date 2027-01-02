← [17. Sovereignty, Regulation and Data Residency](ch17-sovereignty-regulation-and-data-residency.md) · [Contents](../../README.md) · [19. Infrastructure Resilience Strategy](ch19-infrastructure-resilience-strategy.md) →

<a id="sec-concentration-exit-provider-risk"></a>

# 18. Concentration, Exit and Provider Risk

The more an enterprise relies on one provider, the more that provider’s failures, price changes and decisions become the enterprise’s own risks. A regional outage, a retired service, a sanction, a dispute or a sharp price rise can all force change at the worst time. Regulators in finance already require firms to manage this concentration and to hold exit strategies; supervisors in other sectors and boards everywhere are asking similar questions. This chapter covers concentration risk, third-party risk for infrastructure providers, exit strategies and exit plans, portability in practice and testing an exit. It closes with the retailer writing an exit plan that its auditors accepted.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Most important business services will depend on one cloud provider after a migration.
> - The board, auditors or a supervisor ask how the enterprise would leave its primary provider.
> - A provider retires a service, changes prices sharply or suffers a long outage.
> - Third-party risk assessments of infrastructure providers are outdated or missing.
> - Contracts are renewed and exit terms can still be negotiated.

> [!TIP]
>
> ### Key Takeaway
>
> Concentration is measured from business services down to providers, regions and services, and accepted explicitly. Infrastructure providers are managed as third parties with assessments, contracts and monitoring. Important services have exit plans with a trigger, a target, a data path and a time, and those plans are tested. Portability is applied where exit risk justifies its cost.

<a id="sec-concentration-risk"></a>

## 18.1 Concentration Risk

Concentration risk is the exposure from many important services depending on one provider, region or service. This section shows how to measure and treat it. <a href="#fig-18-1">Figure 18.1</a> maps business services to the providers, regions and services they depend on.



<a id="fig-18-1"></a>

![Mapping concentration: from business services to providers, regions and services](../../assets/diagrams/rendered/ch18-conc.png)

*Figure 18.1: Mapping concentration: from business services to providers, regions and services*



<a id="sec_18_1_1"></a>

### 18.1.1 Measuring Concentration

**Definition.** Measuring concentration maps important business services to the providers, regions and managed services they depend on.

**Purpose.** It shows how much of the business a single failure or decision could affect.

**What it includes.** The list of important business services and their applications. Dependencies from the inventory (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>). Providers, regions and managed services for each application. SaaS suppliers and where they host (<a href="ch03-sourcing-models-and-provider-selection.md#sec-sourcing-provider-selection">Chapter 3</a>). A matrix showing which services share which dependencies.

**Why it is needed.** Concentration is invisible in application-by-application views. A service-to-provider map shows where one failure would stop several services at once.

<a id="sec_18_1_2"></a>

### 18.1.2 Kinds of Concentration

**Definition.** Kinds of concentration distinguish dependence on a provider, a region, a single managed service and a supply chain.

**Purpose.** They match treatments to the kind of exposure.

**What it includes.** Provider concentration: many services on one provider. Regional concentration: many services in one region. Service concentration: many applications on one managed service, such as an identity or messaging service. Supply chain concentration: several SaaS suppliers on the same provider and region.

**Why it is needed.** Treatments differ: a second region addresses regional concentration but not provider failure. Naming the kind avoids the wrong fix.

<a id="sec_18_1_3"></a>

### 18.1.3 Scenarios

**Definition.** Concentration scenarios describe events that would exercise concentration, with their likelihood and impact.

**Purpose.** They make abstract risk concrete for decision makers.

**What it includes.** Regional outage of hours to days. Global failure of a managed service. Account suspension or dispute. Sharp price change or service retirement. Sanctions or legal orders. Provider insolvency or acquisition. Impact on each important service against its tolerance.

**Why it is needed.** Boards understand scenarios better than risk scores. Scenarios also guide which treatments matter most.

<a id="sec_18_1_4"></a>

### 18.1.4 Treatments

**Definition.** Treatments are the measures that reduce concentration or its impact.

**Purpose.** They bring residual risk within appetite.

**What it includes.** Multi-region designs for regional outages (<a href="ch19-infrastructure-resilience-strategy.md#sec-infrastructure-resilience-strategy">Chapter 19</a>). Alternative providers or offline modes for critical functions. Exit plans for longer-term events. Contract terms on notice and assistance (<a href="ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a>). Diversified SaaS hosting where possible. Acceptance where treatment costs exceed benefit.

**Why it is needed.** Not all concentration must be removed. Treatments chosen by scenario and tolerance spend money where it matters.

<a id="sec_18_1_5"></a>

### 18.1.5 Reporting and Acceptance

**Definition.** Reporting and acceptance present concentration to the board and record the decision to accept residual risk.

**Purpose.** They make concentration a governed decision.

**What it includes.** A yearly concentration report: map, scenarios, treatments, residual risk. Formal acceptance by the risk committee. Triggers for re-assessment, such as a new major workload. Links to the enterprise risk register.

**Why it is needed.** Concentration accepted implicitly is a surprise when it materializes. Explicit acceptance protects the enterprise and its leaders.

**Example.** After the data centre exit, 19 of the retailer’s 23 important-service applications depended on its primary provider ([Chapter 14 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy)). Its identity service and two SaaS suppliers ran on the same provider region.

> [!WARNING]
>
> ### Common Pitfall
>
> Measuring by spend. The risk report shows the share of spend with each provider. The provider with 5 % of spend hosts the identity service that every application uses. Measure concentration by business services, not by money.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to treat concentration on the primary provider.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Accept with exit plans and multi-region designs | Most enterprises, risk appetite allows | Proportionate; residual provider risk |
> | Alternative provider for critical functions | A few services must survive provider failure | Strong protection; cost and complexity for those services |
> | Spread workloads across providers | Regulation or appetite demands low concentration | Lower concentration; higher cost and weaker skills per provider |

<a id="sec-third-party-risk-providers"></a>

## 18.2 Third-Party Risk for Infrastructure Providers

Infrastructure providers are third parties whose risks the enterprise inherits. This section covers managing them. <a href="#fig-18-2">Figure 18.2</a> shows the third-party risk lifecycle for a provider.



<a id="fig-18-2"></a>

![The third-party risk lifecycle for infrastructure providers](../../assets/diagrams/rendered/ch18-tpr.png)

*Figure 18.2: The third-party risk lifecycle for infrastructure providers*



<a id="sec_18_2_1"></a>

### 18.2.1 Provider Tiers

**Definition.** Provider tiers grade infrastructure providers by how important the services they support are.

**Purpose.** They decide the depth of assessment and monitoring.

**What it includes.** Tier 1: providers supporting important business services, such as the primary cloud, colocation and WAN. Tier 2: providers of significant but not critical services. Tier 3: minor providers. Criteria from business service mapping. Different requirements per tier.

**Why it is needed.** Assessing all providers in depth wastes effort; assessing none leaves critical ones unknown. Tiers focus attention.

<a id="sec_18_2_2"></a>

### 18.2.2 Assessment

**Definition.** Provider assessment evaluates security, resilience, financial health, compliance and concentration before and during the contract.

**Purpose.** It finds risks while the enterprise can still act on them.

**What it includes.** Certifications and attestation reports. Standard questionnaires, such as the <span data-source="cloud-security-alliance-cloud-controls-matrix">Cloud Controls Matrix</span>. Resilience and outage history. Financial reports. Sub-processors and their locations. Guidance from the <span data-source="iso-iec-27036-series">ISO/IEC 27036</span> series on supplier relationships. The *Security Architecture Handbook*, [Chapter 19](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem), covers supplier security.

**Why it is needed.** Providers change: new sub-processors, new owners, new outages. Assessment at signing alone misses these.

<a id="sec_18_2_3"></a>

### 18.2.3 Contract Requirements

**Definition.** Contract requirements are the terms the enterprise requires from providers by tier.

**Purpose.** They give the enterprise rights it can use when risks materialize.

**What it includes.** The clause list of <a href="ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a>: service levels, data location, notice of change, exit, audit. For financial entities, the contract requirements of DORA. Incident notification times. Sub-processor approval. Business continuity commitments.

**Why it is needed.** Rights not written into contracts cannot be used. Tier 1 providers need the full list.

<a id="sec_18_2_4"></a>

### 18.2.4 Monitoring

**Definition.** Provider monitoring tracks performance, incidents, changes and risk signals during the relationship.

**Purpose.** It detects deterioration early.

**What it includes.** Service level performance. Incidents and post-incident reports. Changes to services, terms and sub-processors. Financial and ownership news. Regulatory actions. Yearly reassessment for tier 1.

**Why it is needed.** Signals of trouble often appear months before an exit is needed. Monitoring gives time to prepare.

<a id="sec_18_2_5"></a>

### 18.2.5 Register of Arrangements

**Definition.** A register of arrangements lists every infrastructure provider contract with its tier, services, business services supported and key terms.

**Purpose.** It gives one view of third-party exposure.

**What it includes.** Provider, contract, services, tier, business services, data, locations, exit plan reference, review dates. Kept with the inventory (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>). DORA requires such registers for financial entities; others use them as good practice.

**Why it is needed.** When a provider fails or a supervisor asks, the register answers in hours rather than weeks.

**Example.** The retailer’s register listed 63 infrastructure contracts (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>), of which 7 were tier 1. They were the primary and second clouds, two colocation operators, the WAN provider, the security service edge provider and the identity service.

> [!WARNING]
>
> ### Common Pitfall
>
> Assessment by questionnaire only. The provider answers 300 questions positively. A year later it suffers a long outage caused by a single control system that the questionnaire never asked about. Combine questionnaires with outage history, architecture reviews and tests.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how deeply to assess the primary cloud provider.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Certifications and reports only | Tier 2 or 3 provider | Low effort; limited insight |
> | Reports, questionnaire and outage review | Tier 1 provider of a non-financial enterprise | Balanced; yearly effort |
> | Full assessment with audits | Financial entity or supervisor requirement | Thorough; costly and needs contract rights |

<a id="sec-exit-strategies-plans"></a>

## 18.3 Exit Strategies and Exit Plans

An exit strategy states how the enterprise would leave a provider; an exit plan makes it executable. This section covers both. <a href="#fig-18-3">Figure 18.3</a> sets out an exit plan’s trigger, target, data path, steps and time.



<a id="fig-18-3"></a>

![An exit plan: trigger, target, data path, steps and time](../../assets/diagrams/rendered/ch18-exit.png)

*Figure 18.3: An exit plan: trigger, target, data path, steps and time*



<a id="sec_18_3_1"></a>

### 18.3.1 Exit Strategy

**Definition.** An exit strategy states, for a provider, the conditions under which the enterprise would leave and the general approach.

**Purpose.** It shows that leaving has been considered and is possible.

**What it includes.** Triggers: service failure, contract breach, price change, legal order, strategic change. Approach: alternative provider, regional provider, on premises, SaaS. Expected duration and cost. Owner. Review cycle.

**Why it is needed.** Without a strategy, exit is improvised under pressure. With one, the enterprise negotiates and decides from a position of knowledge.

<a id="sec_18_3_2"></a>

### 18.3.2 Exit Plans for Important Services

**Definition.** An exit plan describes, for one important service, the steps to move it off a provider within a target time.

**Purpose.** It makes the exit strategy executable where it matters most.

**What it includes.** The service and its applications. The target environment and its readiness. Data export in open formats, transfer routes and restore procedures. Rebuild of infrastructure from code. Order of steps and owners. Target time, often measured in weeks or months. Dependencies, such as identity and network.

**Why it is needed.** Exiting all services at once is unrealistic. Plans for the important services cover what the business cannot lose.

<a id="sec_18_3_3"></a>

### 18.3.3 Stressed and Planned Exits

**Definition.** A stressed exit happens under pressure, such as a provider failure; a planned exit happens by decision, with time.

**Purpose.** They need different plans.

**What it includes.** Stressed exit: restore critical functions quickly, maybe in degraded form, from backups and exports. Planned exit: migrate fully over months, using provider assistance and Data Act switching rights. Different targets and timelines for each.

**Why it is needed.** A plan written only for planned exit does not help when a provider fails suddenly. Both kinds are needed for important services.

<a id="sec_18_3_4"></a>

### 18.3.4 Data for Exit

**Definition.** Data for exit are the exports, backups and formats that let data leave a provider in usable form.

**Purpose.** They are the part of exit that cannot be improvised.

**What it includes.** Regular exports of important data in open formats. Backups held outside the provider, or in a separate account with separate credentials. Schema and metadata exports. Volume and transfer time estimates. Restore procedures tested.

**Why it is needed.** Applications can be rebuilt; data cannot be recreated. Exit plans start with the data.

<a id="sec_18_3_5"></a>

### 18.3.5 Keeping Plans Current

**Definition.** Keeping plans current updates exit plans as services, providers and the estate change.

**Purpose.** It prevents plans from describing systems that no longer exist.

**What it includes.** Owners for each plan. Updates after major changes. Yearly review. Tests that reveal outdated steps. Links to the register and inventory.

**Why it is needed.** Exit plans written for an audit and then filed decay within a year. Ownership and tests keep them alive.

**Example.** The retailer wrote exit plans for its 19 important-service applications on the primary provider. Order, stock and payment-related services were containerized and their data exported daily in open formats ([Chapter 14 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy)).

> [!WARNING]
>
> ### Common Pitfall
>
> Exit plan without data. The plan describes redeploying containers elsewhere. Nobody exported the managed database, whose proprietary format needs the provider’s tools. Export data regularly in formats the target can read.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the target environment for stressed exit of important services.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Another hyperscaler | Services use common managed services | Feature parity; another large dependency |
> | Regional provider with containers and open databases | Services are portable | Sovereignty and independence; more design work |
> | Colocation with standby hardware | Few critical services, strict independence | Full control; idle capacity cost |

<a id="sec-portability-practice"></a>

## 18.4 Portability in Practice

Portability makes exit and placement changes affordable. This section covers where and how to apply it. <a href="#fig-18-4">Figure 18.4</a> stacks the portability layers, from data to operations.



<a id="fig-18-4"></a>

![Portability layers, from data to operations](../../assets/diagrams/rendered/ch18-port.png)

*Figure 18.4: Portability layers, from data to operations*



<a id="sec_18_4_1"></a>

### 18.4.1 Where Portability Pays

**Definition.** Portability pays where exit risk is high and the cost of portable designs is moderate.

**Purpose.** It focuses portability on the services that need it.

**What it includes.** Important services with long tolerances for exit. Services where managed alternatives exist elsewhere. New services designed with exit in mind. Not services that gain most from unique managed services.

**Why it is needed.** Portability everywhere gives up cloud benefits ([Chapter 14 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy)). Portability where it matters is affordable insurance.

<a id="sec_18_4_2"></a>

### 18.4.2 Data Portability

**Definition.** Data portability keeps data in formats and structures that other platforms can use.

**Purpose.** It makes data the easiest part to move.

**What it includes.** Open table and file formats. Standard database engines or export tools. Documented schemas. Regular exports. Avoiding proprietary features where portability matters.

**Why it is needed.** Data in open formats can be loaded elsewhere in hours or days. Data locked in proprietary formats may take months.

<a id="sec_18_4_3"></a>

### 18.4.3 Compute Portability

**Definition.** Compute portability packages workloads so that they run on several platforms.

**Purpose.** It makes applications movable with little change.

**What it includes.** Containers and Kubernetes. Standard operating system images. Avoiding provider-specific runtime features in portable services. Abstractions for storage and messaging where practical.

**Why it is needed.** Containers move compute easily, but applications also depend on managed services around them. Portability must include those.

<a id="sec_18_4_4"></a>

### 18.4.4 Infrastructure as Code Portability

**Definition.** Infrastructure as code portability defines environments in code that can target more than one provider.

**Purpose.** It lets the enterprise rebuild environments elsewhere quickly.

**What it includes.** Tools that support several providers. Modules per provider behind common interfaces. Network, identity and security configured as code. Tests that build a minimal environment on the alternative target. The *Infrastructure Engineering Handbook* covers infrastructure code.

**Why it is needed.** Rebuilding an environment by hand in a crisis takes weeks. Code that can target an alternative cuts that to days.

<a id="sec_18_4_5"></a>

### 18.4.5 Operational Portability

**Definition.** Operational portability keeps identity, observability, security tooling and runbooks usable across providers.

**Purpose.** It lets the enterprise operate services after moving them.

**What it includes.** Enterprise identity federated to any provider. Observability with open standards. Security tooling that supports several providers. Runbooks written for the target too.

**Why it is needed.** A service moved to a new provider without monitoring and access is not running, only present. Operations must move with it.

**Example.** The retailer’s portable services used Kubernetes, an open-source relational database engine and open table formats for analytics data. Other services used managed services freely.

> [!WARNING]
>
> ### Common Pitfall
>
> Portable in theory. The services run in containers, but their messaging, secrets and identity are provider-specific. A test move shows three months of rework. Include surrounding services in portability designs and test them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the portability requirement for a new important service.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Portable data and compute | Exit risk is high and alternatives exist | Moderate cost; strong exit option |
> | Portable data only | Compute can be rebuilt, data is the asset | Low cost; longer exit time |
> | No portability requirement | Service gains much from unique managed services | Full cloud benefit; exit relies on rebuild |

<a id="sec-testing-exit"></a>

## 18.5 Testing an Exit

An exit plan is only credible if tested. This section covers how. <a href="#fig-18-5">Figure 18.5</a> orders the exit tests from paper exercise to full move.



<a id="fig-18-5"></a>

![Kinds of exit test, from paper to full move](../../assets/diagrams/rendered/ch18-test.png)

*Figure 18.5: Kinds of exit test, from paper to full move*



<a id="sec_18_5_1"></a>

### 18.5.1 Tabletop Tests

**Definition.** A tabletop test walks through an exit plan with its owners, step by step, without moving anything.

**Purpose.** It finds gaps in plans cheaply.

**What it includes.** A scenario, such as a provider service ending in 90 days. Participants from platform, application, security, legal and procurement. Questions at each step. Gaps and actions recorded.

**Why it is needed.** Tabletop tests reveal missing owners, unknown dependencies and contract gaps at low cost.

<a id="sec_18_5_2"></a>

### 18.5.2 Data Restore Tests

**Definition.** A data restore test exports important data and restores it in the alternative environment.

**Purpose.** It proves the hardest part of exit.

**What it includes.** Exports and backups from the provider. Transfer to the target. Restore and validation of completeness. Measured times. Yearly frequency for important services.

**Why it is needed.** Restores often fail on formats, sizes or missing metadata. Testing finds these before a real exit.

<a id="sec_18_5_3"></a>

### 18.5.3 Service Rebuild Tests

**Definition.** A service rebuild test redeploys an important service in the alternative environment and runs smoke tests.

**Purpose.** It proves that applications, not only data, can move.

**What it includes.** Infrastructure from code on the target. Deployment of containers or images. Connection to restored data. Smoke tests of key functions. Identity and monitoring in place. Torn down afterwards.

**Why it is needed.** Rebuild tests reveal hidden dependencies on provider services. They also train teams for the real event.

<a id="sec_18_5_4"></a>

### 18.5.4 Measuring Exit Readiness

**Definition.** Measuring exit readiness tracks which important services have plans, tests and achieved times.

**Purpose.** It shows the board how credible the exit position is.

**What it includes.** Plans per service. Date and result of last test. Measured restore and rebuild times against targets. Open actions. Reported yearly with the concentration report.

**Why it is needed.** A list of plans says little; measured times say much. Boards and auditors trust results.

<a id="sec_18_5_5"></a>

### 18.5.5 Learning from Tests

**Definition.** Learning from tests turns findings into changes to plans, designs and contracts.

**Purpose.** It improves exit readiness over time.

**What it includes.** Findings tracked to closure. Changes to portability designs. Contract renegotiation where terms prove weak. Updated targets.

**Why it is needed.** Tests that do not change anything are rituals. Tracking findings makes each test improve the position.

**Example.** The retailer tested a data restore in an alternative environment once a year ([Chapter 14 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy)). Its first test took 31 hours for the order data, against a target of 24.

> [!WARNING]
>
> ### Common Pitfall
>
> Testing only the easy service. The yearly exit test always uses the same small, portable service. The order platform, with the largest data, is never tested. Rotate tests across important services.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the depth of yearly exit tests.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Data restore for all important services | Data is the main exit constraint | Proves data paths; applications untested |
> | Rebuild one important service per year, rotating | Teams can spare a few days | Proves full path over time; slower coverage |
> | Tabletop only | Early stage, plans just written | Cheap; low assurance |

*Developed as a case:* [An exit plan the auditors accepted, and a region outage on a Saturday](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/exit-region-outage/index.html).

<a id="sec-exit-plan-auditors-accepted"></a>

## 18.6 Worked Example — An Exit Plan the Auditors Accepted

**Context and constraints.** In year 2 the retailer’s auditors asked how it would continue if its primary provider failed or had to be left. Guidance from its NIS2 supervisor raised the same question. Nineteen of 23 important-service applications depended on that provider. The board had accepted concentration with exit plans as a condition (<a href="ch03-sourcing-models-and-provider-selection.md#sec-sourcing-provider-selection">Chapter 3</a>).

**Approach.** The head of cloud platform owned the exit strategy. Each important service had an exit plan owner. The team used DORA’s practices as a reference, though the retailer was not a financial entity.

<a id="tbl-18-1"></a>



Table 18.1: The retailer’s provider exit strategy

| Element | Content |
|:---|:---|
| Register | 7 tier 1 providers with services, business services and exit references |
| Exit strategy | Triggers, approach per kind of exit, owner, yearly review |
| Exit plans | 19 plans; stressed exit target 4 weeks for order, stock and payment; planned exit 9 months |
| Data | Daily open-format exports to storage at a European provider, separate credentials |
| Target | European provider with managed Kubernetes and open-source databases; minimal landing zone in code |
| Tests | Yearly data restore for all 19; one service rebuild per year, rotating |



**Decisions.** The European provider was contracted for a minimal standing environment and storage. The order platform was rebuilt there in year 2 as the first rebuild test. <a href="#fig-18-6">Figure 18.6</a> follows the register, plans, data path and tests of the exit plan.



<a id="fig-18-6"></a>

![The exit plan: register, plans, data path and tests. Dashed arrows: the failure path and its fix](../../assets/diagrams/rendered/ch18-exitplan.png)

*Figure 18.6: The exit plan: register, plans, data path and tests. Dashed arrows: the failure path and its fix*



**Failure scenario.** The rebuild test of the order platform failed on its first day: the application read secrets from the primary provider’s secrets service, which the target lacked. The team had treated secrets as configuration, not as a dependency. They added a portable secrets store to the design, and the second attempt reached smoke tests in four days.

**Outcome.** Measured times were 22 hours for the order data restore and four days for the order platform rebuild. The auditors accepted the exit position with one recommendation: to test payment reconciliation the next year. The board’s yearly concentration report included measured times for the first time.

> [!NOTE]
>
> ### Review Checklist — Concentration, Exit and Provider Risk
>
> - □ Concentration is mapped from important business services to providers, regions, managed services and SaaS hosts.
> - □ Scenarios and treatments are chosen by tolerance, and residual risk is accepted by the risk committee.
> - □ Infrastructure providers are tiered, assessed and monitored; a register lists them.
> - □ Tier 1 contracts include notice, assistance, audit and exit terms.
> - □ Important services have exit plans for stressed and planned exits.
> - □ Important data is exported regularly in open formats, outside the provider’s control.
> - □ Portability is applied where exit risk justifies it, including surrounding services.
> - □ Exit plans are tested yearly, with measured times reported to the board.

*Developed as a case:* [An exit plan the auditors accepted, and a region outage on a Saturday](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/exit-region-outage/index.html).

<a id="sec_18_7"></a>

## 18.7 Chapter Review

<a id="sec_18_7_1"></a>

### 18.7.1 Key Takeaways

- Concentration is measured by business services, not spend, and accepted explicitly.
- Infrastructure providers are third parties to tier, assess, contract and monitor.
- Exit plans name a trigger, a target, a data path, steps and a time, for stressed and planned exits.
- Data is the part of exit that cannot be improvised; export it in open formats.
- Portability is insurance bought where exit risk is high, covering data, compute, code and operations.
- Only tested exit plans are credible; report measured times.

<a id="sec_18_7_2"></a>

### 18.7.2 Review Questions

1.  Which important business services share one provider, region or managed service?
2.  Which of your infrastructure providers are tier 1, and when were they last assessed?
3.  Could you restore your most important data outside your primary provider, and how long would it take?
4.  What hidden provider dependencies would a rebuild test reveal?
5.  What would your auditors or supervisor accept as evidence of an exit position?

<a id="sec_18_8"></a>

## 18.8 Further Reading

- *Enterprise Architecture Handbook*, [Chapter 14](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy) (Cloud and Platform Strategy), Section 14.3 (Multi-Cloud, Sovereignty and Exit).
- *Security Architecture Handbook*, [Chapter 19](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem) (Third-Party and Ecosystem Security).
- <span data-source="eu-regulation-2022-2554">Regulation (EU) 2022/2554</span> (DORA), Chapter V on ICT third-party risk.
- <span data-source="iso-iec-27036-series">ISO/IEC 27036</span> series, *Cybersecurity — Supplier Relationships*.
- <span data-source="eu-regulation-2023-2854">Data Act</span>, Chapter VI on switching between data processing services.

---

← [17. Sovereignty, Regulation and Data Residency](ch17-sovereignty-regulation-and-data-residency.md) · [Contents](../../README.md) · [19. Infrastructure Resilience Strategy](ch19-infrastructure-resilience-strategy.md) →
