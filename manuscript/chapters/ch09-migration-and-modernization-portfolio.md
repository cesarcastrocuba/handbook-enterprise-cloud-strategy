← [8. Edge, Stores and Workplace Infrastructure](ch08-edge-stores-and-workplace-infrastructure.md) · [Contents](../../README.md) · [10. Enterprise Network Strategy](ch10-enterprise-network-strategy.md) →

<a id="sec-migration-modernization-portfolio"></a>

# 9. Migration and Modernization Portfolio

Placement decides where each workload should run; migration gets it there. A migration programme of an enterprise moves hundreds of applications over several years, while the business keeps trading. It decides, application by application, whether to move as is, change the platform, rebuild, replace or retire. It groups applications into waves, runs them through a repeatable process and measures progress honestly. Done well, it modernizes as it moves. Done badly, it moves old problems to a more expensive place. This chapter covers dispositions, waves and sequencing, mainframes and large legacy platforms, migration factories and partners, and how to measure progress. It closes with the retailer planning waves two to four.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A placement plan (<a href="ch05-workload-placement-strategy.md#sec-workload-placement">Chapter 5</a>) has assigned target places to hundreds of applications.
> - A data centre exit date (<a href="ch06-data-centre-strategy.md#sec-data-centre-strategy">Chapter 6</a>) sets a deadline for moving everything out.
> - The first migration wave is done and the programme must scale.
> - The board asks why the migration costs more or takes longer than planned.
> - A mainframe or large legacy platform blocks progress.

> [!TIP]
>
> ### Key Takeaway
>
> Each application gets a disposition that balances speed and modernization. Waves group applications by dependency and risk, with the hardest ones planned early. A factory of standard steps and teams moves applications at a steady rate. Progress is measured by what is switched off, not by what is copied.

<a id="sec-dispositions-seven-rs"></a>

## 9.1 Dispositions: the Seven Rs

A disposition states what happens to an application in the migration. This section describes the common set and how to choose among them. <a href="#fig-9-1">Figure 9.1</a> orders the dispositions by how much the application changes.



<a id="fig-9-1"></a>

![The dispositions ordered by how much the application changes](../../assets/diagrams/rendered/ch09-rs.png)

*Figure 9.1: The dispositions ordered by how much the application changes*



<a id="sec_9_1_1"></a>

### 9.1.1 The Seven Dispositions

**Definition.** The seven dispositions are retire, retain, rehost, relocate, replatform, refactor and repurchase, each a way of treating an application in a migration.

**Purpose.** They give the programme a common vocabulary for decisions.

**What it includes.** Retire: switch off applications no longer needed. Retain: keep in place for now, with a review date. Rehost: move servers as they are to cloud instances. Relocate: move a virtualized estate to a cloud-hosted version of the same platform. Replatform: change some platform parts, such as moving a database to a managed service. Refactor: rebuild the application around cloud services. Repurchase: replace with SaaS. The <span data-source="aws-cloud-adoption-framework">AWS Cloud Adoption Framework</span>, <span data-source="microsoft-cloud-adoption-framework">Microsoft Cloud Adoption Framework</span> and <span data-source="google-cloud-adoption-framework">Google Cloud Adoption Framework</span> use similar sets.

**Why it is needed.** A shared vocabulary lets architects, owners and finance discuss hundreds of applications quickly. Each disposition has typical costs, risks and durations that feed the plan.

<a id="sec_9_1_2"></a>

### 9.1.2 Retire and Retain

**Definition.** Retire and retain are the dispositions that move nothing: retire switches an application off, and retain keeps it where it is for a stated time.

**Purpose.** They shrink the migration and defer what cannot move yet.

**What it includes.** Retire candidates from discovery: low use, duplicates after mergers, functions covered elsewhere. Archive of data needed for legal retention before switch-off. Retain for applications waiting for an upgrade, a replacement or the end of a contract. Every retained application has a review date and a host in the target estate, such as colocation.

**Why it is needed.** Retiring is the cheapest migration. Discovery usually finds that 5 to 15 % of applications can go. Retaining without a date, by contrast, leaves applications stranded when the data centre closes.

<a id="sec_9_1_3"></a>

### 9.1.3 Rehost and Relocate

**Definition.** Rehost and relocate move applications without changing them, either server by server or as a whole virtualized estate.

**Purpose.** They move many applications quickly to meet deadlines.

**What it includes.** Replication tools that copy servers to cloud instances with short cut-overs. Rightsizing during the move, based on measured use. Relocation of virtualized estates to a cloud service that runs the same hypervisor, where offered. Few changes to applications, so tests focus on performance and integration.

**Why it is needed.** Rehosting meets deadlines such as a lease end. It also carries over inefficiencies and technical debt. A rehosted application should get a later modernization decision, or it may cost more in the cloud than before.

<a id="sec_9_1_4"></a>

### 9.1.4 Replatform and Refactor

**Definition.** Replatform and refactor change the application to use cloud services: replatform changes some parts, refactor rebuilds the design.

**Purpose.** They gain the operational and cost benefits of the cloud.

**What it includes.** Replatform: managed databases, managed containers, object storage, managed messaging. Refactor: decomposition, serverless functions, event-driven designs, autoscaling. Larger tests, data migrations and changes to operations. Business funding for refactoring, which is product work as much as migration.

**Why it is needed.** Replatforming often gives most of the benefit for a fraction of the refactoring effort. Refactoring belongs to applications that will change a lot anyway, where the business gains from new capabilities.

<a id="sec_9_1_5"></a>

### 9.1.5 Repurchase

**Definition.** Repurchase replaces an application with a SaaS product or a new packaged product.

**Purpose.** It removes the application from the infrastructure estate.

**What it includes.** Selection of a SaaS product that covers the functions. Data migration and integration. Process changes for users. Contract terms on data location, resilience and exit (<a href="ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a>). Retirement of the old application after cut-over.

**Why it is needed.** Repurchase is the right answer for standard functions such as HR or service management. It is a business change, not only a migration, and its timeline depends on user adoption.

<a id="sec_9_1_6"></a>

### 9.1.6 Choosing Dispositions

**Definition.** Choosing dispositions assigns one to each application, using its target place, value, condition and constraints.

**Purpose.** It turns the placement plan into migration work.

**What it includes.** Inputs: placement (<a href="ch05-workload-placement-strategy.md#sec-workload-placement">Chapter 5</a>), business value and change plans, technical condition and debt, licences, vendor support and deadlines. A default disposition per application type, such as rehost for stable internal systems. Review of the 20 % largest or most critical applications by architects. Records in the inventory (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>). The *Enterprise Architecture Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch11-application-portfolio-management.md#sec-application-portfolio-management) (Application Portfolio Management), covers the portfolio view.

**Why it is needed.** Disposition choices decide the cost and benefit of the migration. A rule of thumb for most and a careful review for the few large ones balances speed and quality.

**Example.** In wave 1 the retailer moved seven applications: two replatformed, three rehosted, one replaced by SaaS and one retired. The cloud share of workloads rose from 35 % to 48 % ([Chapter 14 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy)).

> [!WARNING]
>
> ### Common Pitfall
>
> Lift and shift forever. A programme rehosts everything to meet the data centre exit and never returns to modernize. Two years later the cloud bill exceeds the old data centre costs, with the same fragile applications. Give every rehosted application a modernization review date.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the default disposition for stable internal applications under deadline.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rehost with rightsizing | The deadline is fixed and the applications will not change much | Fast; modernization deferred |
> | Replatform databases and keep the rest | Databases are the main cost and operations burden | Moderate effort; good gains |
> | Retire or repurchase first | Many functions are duplicated or standard | Fewer applications to move; business change needed |

<a id="sec-waves-sequencing"></a>

## 9.2 Waves and Sequencing

A migration moves applications in groups called waves. This section covers how to form and order them. <a href="#fig-9-2">Figure 9.2</a> shows dependency groups formed into waves and ordered by risk and deadline.



<a id="fig-9-2"></a>

![Forming waves from dependency groups and ordering them by risk and deadline](../../assets/diagrams/rendered/ch09-waves.png)

*Figure 9.2: Forming waves from dependency groups and ordering them by risk and deadline*



<a id="sec_9_2_1"></a>

### 9.2.1 Dependency Groups

**Definition.** A dependency group is a set of applications that talk to each other so much that they must move together.

**Purpose.** It prevents moves that break integrations or add latency.

**What it includes.** Dependencies from the inventory, from interviews and from network flow analysis (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>). Groups formed around shared databases, chatty interfaces and batch chains. Shared services, such as directory and file services, listed separately. Decisions on which links can tolerate the latency between data centre and cloud during transition.

**Why it is needed.** Moving one end of a chatty interface to the cloud, while the other stays behind, can slow batch jobs by hours. Dependency groups prevent that surprise.

<a id="sec_9_2_2"></a>

### 9.2.2 Wave Size and Rhythm

**Definition.** Wave size and rhythm set how many applications move together and how often waves run.

**Purpose.** They give the programme a steady pace that teams and the business can absorb.

**What it includes.** Waves of 10 to 30 applications, depending on complexity. A rhythm of one wave every six to ten weeks. Change freezes around peak trading periods. Capacity of migration teams, testers and business users. A buffer between waves for fixes.

**Why it is needed.** Waves that are too large overwhelm testing and support; waves too small make the programme last forever. A steady rhythm makes performance measurable and improves with each wave.

<a id="sec_9_2_3"></a>

### 9.2.3 Ordering Waves

**Definition.** Ordering waves decides which groups move first, next and last.

**Purpose.** It balances learning, risk and deadlines.

**What it includes.** First waves: simple, low-risk applications that build skills and confidence. Middle waves: the bulk of the estate. Early planning for the hardest applications, even if they move late. Deadlines from leases and contracts that set the last date. Shared services and network hubs moved in time for their dependants.

**Why it is needed.** Programmes that leave the hardest applications to the end usually miss their deadline. Planning them early, and moving one hard application in a middle wave, exposes problems while there is time.

<a id="sec_9_2_4"></a>

### 9.2.4 Cut-Over Planning

**Definition.** Cut-over planning defines how each application switches from its old place to its new one.

**Purpose.** It keeps business disruption within agreed limits.

**What it includes.** Cut-over windows agreed with owners. Data synchronization until cut-over. Rollback criteria and plans. Tests before and after. Communication to users. Support during the first days.

**Why it is needed.** Each cut-over is a small outage risk. A clear plan with rollback turns a failed cut-over into a delay, not an incident.

<a id="sec_9_2_5"></a>

### 9.2.5 Dual Running and Decommissioning

**Definition.** Dual running keeps the old environment available after cut-over; decommissioning switches it off for good.

**Purpose.** It gives a safety net without paying for it too long.

**What it includes.** A dual running period, usually two to four weeks. Criteria for decommissioning: stable operation, no rollback needed, data verified. Switch-off, archive, and update of the inventory. Release of licences and hardware. Tracking of servers still running after cut-over.

**Why it is needed.** Old servers that are never switched off cost money and keep the data centre open. The migration is complete when the old server is off, not when the new one is on.

**Example.** In wave 1, replenishment overran its batch window by 3 hours after cut-over, because one ERP interface stayed in the data centre ([Chapter 14 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy)). From wave 2 on, the retailer tested batch chains end to end before cut-over.

> [!WARNING]
>
> ### Common Pitfall
>
> Hardest last. The programme moves easy applications first and plans the ERP and warehouse systems for the final wave. Their licence and support issues appear three months before the lease ends. Plan the hardest applications in the first months, even if they move last.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to order the waves of a data centre exit.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Easy first, hard last | No fixed deadline, teams need to learn | Smooth start; risk concentrated at the end |
> | Easy first, one hard application per middle wave | A deadline exists and the estate is mixed | Learning plus early discovery of hard problems |
> | By hall or facility zone | Savings come from emptying halls (<a href="ch06-data-centre-strategy.md#sec-data-centre-strategy">Chapter 6</a>) | Earlier savings; mixed difficulty in each wave |

<a id="sec-mainframe-legacy"></a>

## 9.3 Mainframe and Large Legacy Platforms

Some platforms are too large or too specific for standard migration. This section covers them. <a href="#fig-9-3">Figure 9.3</a> shows the options for a mainframe or large legacy platform.



<a id="fig-9-3"></a>

![Options for a mainframe or large legacy platform](../../assets/diagrams/rendered/ch09-legacy.png)

*Figure 9.3: Options for a mainframe or large legacy platform*



<a id="sec_9_3_1"></a>

### 9.3.1 What Makes a Platform Large Legacy

**Definition.** A large legacy platform is a system too large, old or specific for standard migration methods, such as a mainframe.

**Purpose.** Recognizing it early lets the programme plan a separate track.

**What it includes.** Proprietary hardware or operating systems. Code in older languages, with few remaining experts. Very large databases and batch chains. Many integrations. Critical business functions. Long licence and support contracts.

**Why it is needed.** These platforms are often the last obstacle to a data centre exit. Treating them as ordinary applications ensures they block the programme.

<a id="sec_9_3_2"></a>

### 9.3.2 Keep and Integrate

**Definition.** Keeping a legacy platform leaves it in place or in colocation and connects it to modern systems through interfaces.

**Purpose.** It avoids the risk of moving a critical system that works.

**What it includes.** Hosting in colocation or a provider’s managed facility. APIs and events that expose its functions and data. Gradual reduction of its scope. A plan for skills and support.

**Why it is needed.** Keeping is often right for a few years, while the business decides on replacement. It needs a real plan for skills, or the platform becomes unmaintainable.

<a id="sec_9_3_3"></a>

### 9.3.3 Rehost on Emulation

**Definition.** Rehosting on emulation runs legacy code on cloud or standard servers through software that emulates the original environment.

**Purpose.** It removes the proprietary hardware while keeping the code.

**What it includes.** Emulation or compatibility software for mainframe workloads. Recompilation of code where needed. Data migration. Testing of batch chains and performance. Licences for the emulation software.

**Why it is needed.** Emulation can exit expensive hardware quickly. It leaves the code and its skills problem unchanged.

<a id="sec_9_3_4"></a>

### 9.3.4 Convert or Rebuild in Stages

**Definition.** Conversion translates legacy code to a modern language automatically; rebuilding in stages replaces functions one by one with new services.

**Purpose.** They modernize the platform while reducing risk.

**What it includes.** Automated code conversion, increasingly assisted by AI tools. Strangler patterns that route functions to new services one at a time. Data synchronization between old and new. Long programmes, often several years. The *AI Software Engineering Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-modernizing-legacy) (Modernizing Legacy Systems with Agents), covers AI-assisted modernization of code.

**Why it is needed.** Staged rebuilding spreads risk and delivers value early. Automated conversion can be fast but produces code that teams must still learn to maintain.

<a id="sec_9_3_5"></a>

### 9.3.5 Replace with a Package

**Definition.** Replacing with a package moves the functions of a legacy platform to a commercial product or SaaS.

**Purpose.** It ends the legacy platform entirely.

**What it includes.** Selection of a product. Process changes to fit the product. Data migration and archive of history. Integration. Business programme with its own case and sponsor.

**Why it is needed.** Replacement is a business transformation, not an infrastructure task. Its timeline rarely fits a data centre exit, which is why many exits keep the legacy platform in colocation for a while.

**Example.** The retailer had no mainframe. Its large legacy platform was the ERP, heavily customized and due for retirement in year 3 ([Chapter 19 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch19-enterprise-transformation-and-modernization.md#sec-transformation-modernization)). It stayed in colocation until then, with new APIs for the systems that moved to the cloud.

> [!WARNING]
>
> ### Common Pitfall
>
> Legacy in the critical path. A programme plans to rebuild the mainframe within the data centre exit. Two years later the rebuild is half done and the lease ends. Separate the legacy track from the exit, with an interim host.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what to do with a large legacy platform during a data centre exit.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Keep in colocation and integrate | The platform will be replaced or upgraded later | Meets the exit date; colocation and skills to keep |
> | Rehost on emulation | Hardware is the main cost and code is stable | Exits hardware; code problem remains |
> | Rebuild in stages | The business needs change in these functions | Modernizes; long programme beyond the exit |

<a id="sec-migration-factories-partners"></a>

## 9.4 Migration Factories and Partners

A large migration is run like a factory: standard steps, specialized teams and tools. This section describes how. <a href="#fig-9-4">Figure 9.4</a> shows the standard steps of the factory and the team for each.



<a id="fig-9-4"></a>

![A migration factory: standard steps with teams specialized by step](../../assets/diagrams/rendered/ch09-factory.png)

*Figure 9.4: A migration factory: standard steps with teams specialized by step*



<a id="sec_9_4_1"></a>

### 9.4.1 The Factory Model

**Definition.** A migration factory moves applications through standard steps run by teams that specialize in each step.

**Purpose.** It makes migration fast, predictable and improvable.

**What it includes.** Steps: assess, plan, design, migrate, test, cut over, decommission. Templates and checklists for each step. Teams for assessment, migration engineering, testing and cut-over. A backlog of applications ready for each step. Metrics of throughput and quality.

**Why it is needed.** Factories reach steady throughput after a few waves and improve with each. Without them, each migration is a new project with new mistakes.

<a id="sec_9_4_2"></a>

### 9.4.2 Tools

**Definition.** Migration tools discover, assess, replicate and validate applications and data.

**Purpose.** They reduce manual work and errors.

**What it includes.** Discovery and assessment tools that measure use and dependencies. Server replication for rehosting. Database migration services. Validation tools that compare data. Infrastructure as code for target environments. The table lists kinds.

<a id="tbl-9-1"></a>



Table 9.1: Market examples of migration services (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Provider migration services | <span data-product="aws-application-migration-service">AWS Transform MGN</span>, <span data-product="azure-migrate">Azure Catalyst</span>, <span data-product="google-cloud-migration-center">Google Cloud Migration Center</span> | Discovery, assessment and replication into one provider’s cloud |
| Database migration services | <span data-product="aws-database-migration-service">AWS Database Migration Service</span>, <span data-product="azure-database-migration-service">Azure Database Migration Service</span>, <span data-product="google-cloud-database-migration-service">Google Cloud Database Migration Service</span> | Engines supported, online replication, schema conversion |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** Provider tools are often free or cheap and well integrated. They favour the provider’s own cloud, which matters when exit plans need a different target.

<a id="sec_9_4_3"></a>

### 9.4.3 Partners

**Definition.** Migration partners are firms that provide migration capacity, skills and methods.

**Purpose.** They let the enterprise move faster than its own staff allow.

**What it includes.** Partners for assessment, factory operation, or specific platforms. Pricing per application, per server or per time. Funding programmes from providers that subsidize partners. Knowledge transfer to internal teams. Clear ownership of design decisions by the enterprise.

**Why it is needed.** Partners bring capacity and experience, but they leave. The enterprise must keep the design authority and learn enough to run what is migrated.

<a id="sec_9_4_4"></a>

### 9.4.4 Application Owners and the Business

**Definition.** Application owners and business users provide knowledge, testing and acceptance for each migration.

**Purpose.** Their involvement makes migrations safe and accepted.

**What it includes.** Owners who confirm dependencies and acceptance criteria. Business users who test functions. Agreed cut-over windows. Communication before and after moves. Owners’ sign-off for decommissioning.

**Why it is needed.** Migrations fail most often on unknown dependencies and untested functions. Owners and users know them; their time must be planned like any other resource.

<a id="sec_9_4_5"></a>

### 9.4.5 Funding the Factory

**Definition.** Funding the factory allocates budget and capacity for the migration programme as a whole, not application by application.

**Purpose.** It keeps the factory running at a steady pace.

**What it includes.** A programme budget for factory teams and tools. Provider credits and partner funding. Business funding for refactoring and replacement. Contingency for difficult applications. Tracking against the business case (<a href="ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a>).

**Why it is needed.** Funding application by application causes stop-and-go work and lost momentum. A programme budget with clear tracking keeps throughput high.

**Example.** From wave 2, the retailer ran a factory with four teams: assessment, migration engineering, testing and cut-over. A partner provided half the engineering capacity, funded in part by provider migration credits.

> [!WARNING]
>
> ### Common Pitfall
>
> Partner owns the design. The partner designs and migrates every application its own way. After the partner leaves, the cloud estate has three network patterns and no documentation. Keep design authority and standards in the enterprise.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to staff the migration factory.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Internal teams | Skills exist and the estate is modest | Knowledge stays; slower start |
> | Partner-run factory with internal design authority | Large estate, deadline, limited internal capacity | Fast; knowledge transfer needed |
> | Mixed teams | Medium estate and a wish to build skills | Balanced; coordination effort |

<a id="sec-measuring-migration-progress"></a>

## 9.5 Measuring Migration Progress

Migration programmes are measured by many numbers. This section names the ones that show real progress. <a href="#fig-9-5">Figure 9.5</a> orders the measures from activity to outcome.



<a id="fig-9-5"></a>

![Measures from activity to outcome](../../assets/diagrams/rendered/ch09-measure.png)

*Figure 9.5: Measures from activity to outcome*



<a id="sec_9_5_1"></a>

### 9.5.1 Throughput

**Definition.** Throughput is the number of applications and servers that pass through each step per period.

**Purpose.** It shows whether the factory runs at the planned pace.

**What it includes.** Applications assessed, migrated, cut over and decommissioned per wave. Servers replicated and switched off. Comparison with plan. Bottlenecks by step.

**Why it is needed.** Throughput shows where the factory stalls. A backlog before testing, for example, calls for more testers rather than more engineers.

<a id="sec_9_5_2"></a>

### 9.5.2 Decommissioning Rate

**Definition.** The decommissioning rate counts old servers and applications switched off after migration.

**Purpose.** It measures the result that releases costs.

**What it includes.** Servers switched off per wave. Servers past their dual running period still on. Halls or racks emptied. Licences released.

**Why it is needed.** A programme can report many migrations while the data centre stays full, because old servers keep running. The decommissioning rate exposes this.

<a id="sec_9_5_3"></a>

### 9.5.3 Cost and Value

**Definition.** Cost and value measures compare the programme’s spend and benefits with the business case.

**Purpose.** They show whether the migration delivers what was promised.

**What it includes.** Programme costs by category against budget. Run costs of migrated applications against estimates. Dual running costs. Benefits achieved, such as closed halls and retired contracts. Forecast to completion.

**Why it is needed.** Run costs in the cloud often exceed estimates in the first months, before rightsizing. Tracking them per application shows where to act.

<a id="sec_9_5_4"></a>

### 9.5.4 Quality

**Definition.** Quality measures show whether migrations cause incidents, rollbacks or performance problems.

**Purpose.** They balance speed with safety.

**What it includes.** Incidents in the 30 days after cut-over. Rollbacks. Performance against baseline. User complaints. Defects found in testing versus production.

**Why it is needed.** Speed without quality creates incidents that destroy trust in the programme. Quality measures keep both in view.

<a id="sec_9_5_5"></a>

### 9.5.5 Reporting

**Definition.** Reporting presents progress, risks and forecasts to the programme board and the strategy owner.

**Purpose.** It keeps decisions informed and timely.

**What it includes.** A monthly dashboard of the measures. Risks and issues with owners. Forecast of the end date and cost. Decisions needed from the board. Links to the inventory as the source of facts.

**Why it is needed.** Boards act on clear forecasts. A dashboard that shows decommissioning, cost and date in one view lets them decide early when the plan slips.

**Example.** After wave 1, the retailer’s dashboard showed seven applications migrated but only 31 of 64 servers switched off, because two owners delayed decommissioning approval.

> [!WARNING]
>
> ### Common Pitfall
>
> Counting copies. The programme reports 300 servers migrated. The data centre still runs 290 of the originals because no one approved switching them off. Report decommissioned servers alongside migrated ones.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the headline measure of migration progress for the board.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Applications cut over | The programme is early and focused on building pace | Easy to understand; hides old servers still running |
> | Servers decommissioned | The goal is a data centre exit | Shows real release of costs |
> | Run cost versus business case | The goal is cost or value | Shows outcome; needs good cost data |

<a id="sec-planning-waves-two-to-four"></a>

## 9.6 Worked Example — Planning Waves Two to Four

**Context and constraints.** After wave 1, the retailer had moved 7 of about 150 applications. The data centre exit date was month 30 (<a href="ch06-data-centre-strategy.md#sec-data-centre-strategy">Chapter 6</a>), and the placement plan (<a href="ch05-workload-placement-strategy.md#sec-workload-placement">Chapter 5</a>) set the target for each application. Of 150 applications, 8 would retire, 27 would become SaaS, 7 would run at the edge and 3 would move to colocation. Hall C, with test and development systems, should close in month 14.

**Approach.** The architects formed 19 dependency groups from inventory and flow data. They planned three more waves, each containing one difficult group, and a parallel track for SaaS replacements.

<a id="tbl-9-2"></a>



Table 9.2: The retailer’s migration waves

| Wave | Months | Applications | Content |
|:---|:---|:---|:---|
| 2 | 4-10 | 31 | Test and development systems, internal applications, first SaaS cut-overs; hall C closes |
| 3 | 9-18 | 46 | Customer-facing services, data platform, replenishment and supplier payment group |
| 4 | 16-26 | 46 | Remaining internal systems, store back ends, shared services, ERP to colocation |
| SaaS track | 3-24 | 13 | Replacements not yet cut over in waves 2-4 |



**Decisions.** Seven internal systems moved from wave 2 to wave 4, beside the remaining internal systems, so wave 2 held 31 applications. Wave 3 included the replenishment group, the hardest in dependencies, to discover problems in the middle of the programme. The ERP move to colocation was designed in month 3, though it moved in wave 4. Every rehosted application got a modernization review date within 18 months. <a href="#fig-9-6">Figure 9.6</a> follows waves two to four and the store network dependency.



<a id="fig-9-6"></a>

![Waves two to four: one hard group per wave, with the store network dependency. Dashed arrows: the failure path and its fix](../../assets/diagrams/rendered/ch09-waves6.png)

*Figure 9.6: Waves two to four: one hard group per wave, with the store network dependency. Dashed arrows: the failure path and its fix*



**Failure scenario.** Wave 3 moved store-facing services whose traffic would come from stores over the new WAN. Most stores would reach the new WAN only when the old contract ended (<a href="ch10-enterprise-network-strategy.md#sec-enterprise-network-strategy">Chapter 10</a>), long after wave 3 needed it. Moving the services without it would have sent store traffic through the data centre’s internet links, which lacked capacity. The programme split wave 3: services used by stores already on the new WAN moved first, and the rest waited five months. This is the delay that tested the commitment’s carry-over clause (<a href="ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a>).

**Outcome.** Waves 2 to 4 moved 123 applications by month 26, and 13 SaaS replacements finished by month 24. Hall C closed in month 14, as planned. The decommissioning rate became the headline measure, and the last server in hall A was switched off in month 29.

> [!NOTE]
>
> ### Review Checklist — Migration and Modernization Portfolio
>
> - □ Every application has a disposition, owner and target place in the inventory.
> - □ Retired applications have their data archived as legal retention requires.
> - □ Retained applications have review dates and a host after the exit.
> - □ Every rehosted application has a modernization review date.
> - □ Waves are formed from dependency groups and include one hard group each.
> - □ The hardest applications are planned in the first months.
> - □ Batch chains are tested end to end before cut-over.
> - □ The factory has standard steps, templates and throughput measures.
> - □ The headline measure is servers decommissioned, not servers copied.

*Developed as a case:* [Closing the primary data centre and leaving a virtualization contract](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/datacentre-exit/index.html).

<a id="sec_9_7"></a>

## 9.7 Chapter Review

<a id="sec_9_7_1"></a>

### 9.7.1 Key Takeaways

- Dispositions balance speed and modernization; rehosting meets deadlines but needs a later review.
- Retiring is the cheapest migration and discovery often finds many candidates.
- Waves are formed from dependency groups, with the hardest work planned early.
- Mainframes and large legacy platforms need a separate track and often an interim host.
- A migration factory with standard steps and specialized teams gives steady, improving throughput.
- Progress is measured by what is switched off and what it costs, not by what is copied.

<a id="sec_9_7_2"></a>

### 9.7.2 Review Questions

1.  What share of your applications could be retired rather than moved?
2.  Which rehosted applications in your cloud estate have no modernization plan?
3.  Which dependency in your estate would break if one side moved to the cloud first?
4.  Where is your hardest application in the migration plan, and when was it last examined?
5.  How many migrated servers are still running in your data centre?

<a id="sec_9_8"></a>

## 9.8 Further Reading

- *Enterprise Architecture Handbook*, [Chapter 14](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy) (Cloud and Platform Strategy), Section 14.6 on the first migration wave.
- *Enterprise Architecture Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch11-application-portfolio-management.md#sec-application-portfolio-management) (Application Portfolio Management): portfolio decisions behind dispositions.
- *AI Software Engineering Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-modernizing-legacy) (Modernizing Legacy Systems with Agents).
- <span data-source="aws-cloud-adoption-framework">AWS Cloud Adoption Framework</span>, <span data-source="microsoft-cloud-adoption-framework">Microsoft Cloud Adoption Framework</span> and <span data-source="google-cloud-adoption-framework">Google Cloud Adoption Framework</span>: migration methods.

---

← [8. Edge, Stores and Workplace Infrastructure](ch08-edge-stores-and-workplace-infrastructure.md) · [Contents](../../README.md) · [10. Enterprise Network Strategy](ch10-enterprise-network-strategy.md) →
