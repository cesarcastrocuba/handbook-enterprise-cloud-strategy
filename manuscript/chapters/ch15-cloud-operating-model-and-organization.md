← [14. Network Sourcing and Wireless](ch14-network-sourcing-and-wireless.md) · [Contents](../../README.md) · [16. Landing Zones, Identity and Guardrails](ch16-landing-zones-identity-and-guardrails.md) →

<a id="sec-cloud-operating-model"></a>

# 15. Cloud Operating Model and Organization

Moving workloads to the cloud does not by itself change how infrastructure is run. Many enterprises reproduce their data centre organization in the cloud: tickets for every server, separate teams for each layer, change boards that meet weekly. The result is cloud costs without cloud speed. A cloud operating model decides who builds and runs what, and which decisions belong to whom. It also decides how services are managed and recorded, and which skills the organization needs. This chapter covers the cloud centre of excellence, roles and skills, and service management with ITIL 4 and ISO/IEC 20000. It then covers configuration and change records, and decision rights for infrastructure. It closes with the retailer turning a cloud team into a cloud operating model.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Cloud adoption has grown beyond the team that started it.
> - Teams wait days for accounts, networks or approvals that could be automated.
> - Incidents in the cloud fall between platform, network and application teams.
> - Auditors ask for change and configuration records for cloud resources.
> - Data centre staff need new roles as facilities close.

> [!TIP]
>
> ### Key Takeaway
>
> A cloud operating model gives platform teams ownership of shared foundations and product teams ownership of their workloads, with clear decision rights. Service management keeps its purpose but changes its methods: automated changes, records generated from code and standard services. People move from facility and server roles to platform, automation and reliability roles through planned paths.

<a id="sec-cloud-centre-of-excellence"></a>

## 15.1 Cloud Centre of Excellence

Many enterprises start their cloud journey with a central team. This section describes its role and how it evolves. <a href="#fig-15-1">Figure 15.1</a> shows the centre of excellence moving from doing everything to enabling and governing.



<a id="fig-15-1"></a>

![The cloud centre of excellence: from doing everything to enabling and governing](../../assets/diagrams/rendered/ch15-ccoe.png)

*Figure 15.1: The cloud centre of excellence: from doing everything to enabling and governing*



<a id="sec_15_1_1"></a>

### 15.1.1 Purpose of the Centre of Excellence

**Definition.** A cloud centre of excellence is a cross-functional group that sets cloud standards, builds shared foundations and helps teams adopt the cloud.

**Purpose.** It concentrates scarce skills and keeps adoption consistent.

**What it includes.** Architects, platform engineers, security, finance and operations representatives. Standards and patterns. Landing zones and shared services. Training and advice to product teams. Measures of adoption, cost and risk. The cloud adoption frameworks of the main providers describe similar teams (<span data-source="microsoft-cloud-adoption-framework">Microsoft Cloud Adoption Framework</span>, <span data-source="aws-cloud-adoption-framework">AWS Cloud Adoption Framework</span>, <span data-source="google-cloud-adoption-framework">Google Cloud Adoption Framework</span>).

**Why it is needed.** Early cloud adoption without a centre produces many inconsistent estates. A centre spreads good practice while skills are scarce.

<a id="sec_15_1_2"></a>

### 15.1.2 From Doing to Enabling

**Definition.** The evolution of the centre of excellence moves it from building everything to enabling teams and governing standards.

**Purpose.** It prevents the centre from becoming a bottleneck.

**What it includes.** Early stage: the centre builds accounts, networks and first workloads. Growth stage: it provides self-service landing zones and patterns. Mature stage: platform teams run foundations, product teams run workloads, and a small governance group remains. Measures of time to provision and dependence on the centre.

**Why it is needed.** A centre that keeps doing everything becomes the slowest part of delivery. Its success is measured by how little teams need to wait for it.

<a id="sec_15_1_3"></a>

### 15.1.3 Platform Teams

**Definition.** A platform team builds and runs shared foundations, such as landing zones, networks, identity integration and shared services, as products for other teams.

**Purpose.** It gives product teams a reliable, self-service base.

**What it includes.** A product owner and a roadmap. Services offered through self-service and code. Service levels and support. Feedback from user teams. Platform scope agreed with the strategy: the retailer runs developer, data, integration, store edge and AI platforms ([Chapter 14 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy)). The Platform series of this library will cover internal developer platforms in depth.

**Why it is needed.** Without platform teams, each product team rebuilds foundations. With them, teams build on shared, secured and supported services.

<a id="sec_15_1_4"></a>

### 15.1.4 Product Teams and You-Build-It-You-Run-It

**Definition.** Product teams own their applications in build and run, including operations of the cloud resources their applications use.

**Purpose.** It aligns responsibility with knowledge and speeds up change.

**What it includes.** Ownership of application resources in their accounts. On-call for their services. Use of platform services and patterns. Cost visibility and accountability. Support from platform and reliability teams.

**Why it is needed.** Teams that run what they build fix problems faster and design for operability. Teams without the skills need support, or the model fails.

<a id="sec_15_1_5"></a>

### 15.1.5 Governance in the Centre

**Definition.** Governance in the centre sets and checks the standards, guardrails and measures for cloud use.

**Purpose.** It keeps a decentralized model coherent.

**What it includes.** Standards and reference architectures. Guardrails as policy as code (Chapter 16). Cost and risk measures. Exception process. Participation in the design authority (<a href="ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">Chapter 1</a>).

**Why it is needed.** Decentralized delivery needs central rules. Governance that relies on automation rather than reviews scales with the number of teams.

**Example.** In year 0 the retailer’s cloud team of 11 people built and ran all 31 accounts and most cloud networks. New accounts took two to three weeks ([Chapter 14 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy)).

> [!WARNING]
>
> ### Common Pitfall
>
> The centre as gatekeeper. Every cloud request goes to the centre of excellence for approval and build. Its queue grows to six weeks, and teams create accounts with company cards. Turn the centre’s work into self-service with guardrails.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide who runs cloud resources of applications.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Product teams with platform support | Teams have or can gain operations skills | Speed and ownership; needs enablement |
> | Central operations team | Teams lack skills and change is slow | Consistency; bottlenecks and hand-offs |
> | Managed service provider | The enterprise lacks staff for operations | Capacity; distance from applications |

<a id="sec-roles-skills-careers"></a>

## 15.2 Roles, Skills and Career Paths

The cloud changes infrastructure roles. This section describes the roles needed and how people move into them. <a href="#fig-15-2">Figure 15.2</a> maps data centre roles to cloud roles.



<a id="fig-15-2"></a>

![From data centre roles to cloud roles](../../assets/diagrams/rendered/ch15-roles.png)

*Figure 15.2: From data centre roles to cloud roles*



<a id="sec_15_2_1"></a>

### 15.2.1 Infrastructure Roles in the Cloud

**Definition.** Infrastructure roles in the cloud are the jobs needed to design, build and run cloud foundations and workloads.

**Purpose.** They define what the organization must hire or develop.

**What it includes.** Cloud architect. Platform engineer. Cloud network engineer. Site reliability engineer. Security engineer. Cloud financial analyst. Infrastructure automation engineer. Edge platform engineer. Each with skills and responsibilities.

**Why it is needed.** Roles named after data centre tasks, such as storage administrator, fit poorly in the cloud. New role definitions guide hiring, training and careers.

<a id="sec_15_2_2"></a>

### 15.2.2 Skills Inventory

**Definition.** A skills inventory records the skills the organization has and needs, by person and team.

**Purpose.** It shows gaps to close by training, hiring or partners.

**What it includes.** Skills by area: cloud platforms, automation, networking, security, operations, finance. Levels per person. Needs from the roadmap. Gaps by team. Reviewed yearly.

**Why it is needed.** Strategies fail when the organization cannot deliver them. An inventory makes the gap visible early.

<a id="sec_15_2_3"></a>

### 15.2.3 Reskilling Data Centre Staff

**Definition.** Reskilling moves staff from data centre and server roles into cloud and platform roles through training and practice.

**Purpose.** It keeps knowledge in the enterprise and treats people fairly.

**What it includes.** Training paths with certifications. Rotation into platform and migration teams. Mentoring by experienced engineers. Time to learn during the migration. Recognition and pay for new skills.

**Why it is needed.** Data centre staff know the estate, its history and its dependencies. Reskilled, they are among the best migration engineers.

<a id="sec_15_2_4"></a>

### 15.2.4 Career Paths

**Definition.** Career paths show how engineers progress in cloud and platform roles.

**Purpose.** They retain skilled people in a competitive market.

**What it includes.** Technical tracks to principal engineer and architect. Management tracks. Criteria for promotion. Links between roles. Rotation between platform, product and reliability teams.

**Why it is needed.** Cloud skills are in high demand. Clear paths and growth keep good engineers longer than pay alone.

<a id="sec_15_2_5"></a>

### 15.2.5 Sourcing Skills

**Definition.** Sourcing skills balances internal staff, hires, contractors and partners.

**Purpose.** It provides capacity at the right cost while keeping knowledge.

**What it includes.** Internal staff for platforms and architecture. Partners for migration factories and peaks (<a href="ch09-migration-and-modernization-portfolio.md#sec-migration-modernization-portfolio">Chapter 9</a>). Contractors for scarce specialist skills. Knowledge transfer clauses. A target ratio of internal to external.

**Why it is needed.** Too much external capacity leaves the enterprise unable to run its estate when partners leave. A target ratio protects knowledge.

**Example.** The retailer’s five data centre engineers and nine server administrators were offered rotation into platform, migration and edge teams. By year 3, eleven held new roles.

> [!WARNING]
>
> ### Common Pitfall
>
> Cloud skills only bought. The enterprise relies on partners for all cloud work. When the partner contract ends, nobody can change a network rule. Build internal skills alongside partners.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to staff new cloud platform roles.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Reskill existing staff | Staff are willing and knowledge of the estate matters | Retains knowledge; slower start |
> | Hire experienced engineers | Skills are needed fast | Faster capability; cost and integration |
> | Partners with knowledge transfer | Temporary peak, such as migration | Capacity now; must plan handover |

<a id="sec-service-management"></a>

## 15.3 Service Management: ITIL 4 and ISO/IEC 20000

Service management keeps infrastructure services reliable and accountable. This section covers how it adapts to the cloud. <a href="#fig-15-3">Figure 15.3</a> shows the service management practices and how each is automated.



<a id="fig-15-3"></a>

![Service management practices adapted to cloud: automated where possible](../../assets/diagrams/rendered/ch15-itsm.png)

*Figure 15.3: Service management practices adapted to cloud: automated where possible*



<a id="sec_15_3_1"></a>

### 15.3.1 Frameworks and Standards

**Definition.** Service management frameworks and standards describe practices for planning, delivering and improving IT services.

**Purpose.** They give a shared vocabulary and audit basis.

**What it includes.** <span data-source="axelos-itil-4">ITIL 4</span>, a framework of guiding principles, a service value system and 34 practices; its successor, <span data-source="peoplecert-itil-5">ITIL (Version 5)</span>, began rolling out in 2026, and ITIL 4 certifications keep their value. <span data-source="iso-iec-20000-1">ISO/IEC 20000-1:2018</span>, a certifiable standard for service management systems. Both apply to cloud services, with methods suited to automation.

**Why it is needed.** Auditors and regulators often expect service management practices. Frameworks show what to cover without dictating slow processes.

<a id="sec_15_3_2"></a>

### 15.3.2 Incident and Problem Management

**Definition.** Incident management restores service quickly; problem management finds and removes causes.

**Purpose.** They limit the impact of failures and prevent repeats.

**What it includes.** Incidents detected by monitoring and routed to owning teams. Severity levels linked to business services. Major incident procedures. Problem records and post-incident reviews. Shared timelines between platform, network and product teams.

**Why it is needed.** In the cloud, incidents often cross team boundaries. Clear ownership and shared tools shorten them.

<a id="sec_15_3_3"></a>

### 15.3.3 Change Management

**Definition.** Change management controls changes so that they are made safely and recorded.

**Purpose.** It balances speed with risk.

**What it includes.** Standard changes, pre-approved and automated through pipelines. Normal changes with risk assessment and approval, often by peers. Emergency changes with review after. Records generated from pipelines. Change advisory boards only for high-risk changes.

**Why it is needed.** Weekly change boards for every cloud change slow delivery and do not reduce risk. Automated tests and peer review do more.

<a id="sec_15_3_4"></a>

### 15.3.4 Request and Catalogue

**Definition.** Request management handles standard requests through a service catalogue, ideally by self-service.

**Purpose.** It makes standard services fast and consistent.

**What it includes.** Catalogue of infrastructure services: accounts, networks, environments, access. Self-service through portals or code. Approvals only where policy requires. Fulfilment measures.

**Why it is needed.** A request that takes a week for something a pipeline can do in minutes drives teams to work around the process.

<a id="sec_15_3_5"></a>

### 15.3.5 Service Levels and Reporting

**Definition.** Service levels state what each infrastructure service delivers; reporting shows performance against them.

**Purpose.** They make infrastructure accountable to its users.

**What it includes.** Availability, performance and support targets per service. Measures from monitoring. Monthly reports. Reviews with user teams. Links to impact tolerances.

**Why it is needed.** Platform teams without service levels cannot show their value or prioritize improvements.

**Example.** The retailer replaced its weekly change board for cloud changes with automated standard changes for 80 % of changes. Only network core, identity and production database schema changes still went to a board.

> [!WARNING]
>
> ### Common Pitfall
>
> Data centre process in the cloud. Every security group change needs a ticket and approval three days ahead. Teams open wide rules once to avoid the process. Automate standard changes with tests and guardrails.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how cloud infrastructure changes are approved.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Automated standard changes with peer review | Pipelines and tests exist | Fast and safe; investment in automation |
> | Change board for all changes | Regulation demands it and automation is weak | Familiar; slow, encourages workarounds |
> | Board only for high-risk changes | Mixed maturity | Balanced; needs clear risk criteria |

<a id="sec-configuration-change-records"></a>

## 15.4 Configuration and Change Records

Records of configuration and changes support operations and audits. This section covers how to keep them in the cloud. <a href="#fig-15-4">Figure 15.4</a> shows records generated from code and discovery instead of typed by hand.



<a id="fig-15-4"></a>

![Records generated from code and discovery, not typed by hand](../../assets/diagrams/rendered/ch15-cmdb.png)

*Figure 15.4: Records generated from code and discovery, not typed by hand*



<a id="sec_15_4_1"></a>

### 15.4.1 Configuration Records

**Definition.** Configuration records describe the components of services and their relationships, often in a configuration management database.

**Purpose.** They support incident diagnosis, change impact and audits.

**What it includes.** Components: accounts, networks, instances, clusters, databases, sites. Relationships to applications and business services. Owners. Sources: discovery, cloud APIs and code. Links to the infrastructure inventory (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>).

**Why it is needed.** Without records, the impact of a change or failure is guessed. With records generated from code and discovery, they stay current.

<a id="sec_15_4_2"></a>

### 15.4.2 Records from Code

**Definition.** Records from code derive configuration and change records from infrastructure as code repositories and pipelines.

**Purpose.** They make records accurate without manual work.

**What it includes.** Each pipeline run creates a change record with what changed, who approved and tests passed. Code repositories show the intended configuration. Tags link resources to applications and owners. Export to the service management tool.

**Why it is needed.** Manual records drift from reality within weeks. Records from code are complete because changes cannot happen without them.

<a id="sec_15_4_3"></a>

### 15.4.3 Drift and Unmanaged Resources

**Definition.** Drift is a difference between the intended configuration in code and the actual configuration; unmanaged resources are those created outside code.

**Purpose.** Detecting them keeps records and reality aligned.

**What it includes.** Drift detection by infrastructure as code tools. Discovery of resources without code or tags. Policies that block console changes in production. Reports and clean-up.

**Why it is needed.** Resources created by hand in an emergency stay forever unless detected. Drift reports bring them back under control.

<a id="sec_15_4_4"></a>

### 15.4.4 Audit Evidence

**Definition.** Audit evidence is the records that show controls work, such as approved changes, access reviews and configuration compliance.

**Purpose.** It satisfies auditors and regulators without special projects.

**What it includes.** Change records from pipelines. Policy compliance reports. Access logs and reviews. Evidence retained for the required periods. Mapping to control frameworks such as <span data-source="iso-iec-27001">ISO/IEC 27001:2022</span>.

**Why it is needed.** Evidence collected automatically costs little; evidence gathered before each audit costs weeks. Designing for evidence pays back yearly.

<a id="sec_15_4_5"></a>

### 15.4.5 Records for Edge and Network

**Definition.** Records for edge and network cover site devices, circuits and network configurations.

**Purpose.** They extend configuration management beyond the cloud.

**What it includes.** The network source of truth (<a href="ch13-addressing-naming-and-network-standards.md#sec-addressing-naming-standards">Chapter 13</a>). Fleet management inventory (Chapter 8). Circuit records linked to contracts (<a href="ch14-network-sourcing-and-wireless.md#sec-network-sourcing-wireless">Chapter 14</a>). Links into the configuration database.

**Why it is needed.** Many incidents involve sites and networks. Records that stop at the cloud leave the hardest incidents without data.

**Example.** The retailer’s configuration database listed 1,540 instances in year 0, against about 1,900 found by discovery (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>). After records were fed from code, cloud APIs and the fleet platform, the gap closed to under 2 %.

> [!WARNING]
>
> ### Common Pitfall
>
> Configuration database as data entry. Engineers must update the configuration database by hand after each change. Within a year, half the cloud records are wrong. Feed records from code and discovery.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the source of configuration records for cloud resources.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Generated from code and cloud APIs | Infrastructure is defined as code | Accurate and cheap; integration work |
> | Discovery tools only | Code coverage is partial | Complete inventory; intent unknown |
> | Manual entry | Very small estates | No tools; inaccurate quickly |

<a id="sec-decision-rights"></a>

## 15.5 Decision Rights for Infrastructure

Decision rights state who decides what. This section sets them out for infrastructure. <a href="#fig-15-5">Figure 15.5</a> assigns decision rights at each level, from strategy to workload.



<a id="fig-15-5"></a>

![Decision rights by level, from strategy to workload](../../assets/diagrams/rendered/ch15-rights.png)

*Figure 15.5: Decision rights by level, from strategy to workload*



<a id="sec_15_5_1"></a>

### 15.5.1 Strategic Decisions

**Definition.** Strategic infrastructure decisions set the direction and large commitments of the estate.

**Purpose.** They belong to those accountable for the enterprise’s risk and spending.

**What it includes.** The infrastructure strategy and its principles (<a href="ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">Chapter 1</a>). Primary provider and posture (<a href="ch03-sourcing-models-and-provider-selection.md#sec-sourcing-provider-selection">Chapter 3</a>). Commitments above a threshold (<a href="ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a>). Data centre exits (<a href="ch06-data-centre-strategy.md#sec-data-centre-strategy">Chapter 6</a>). Sovereignty position (<a href="ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-regulation-residency">Chapter 17</a>). Owned by the CIO, with the board for the largest.

**Why it is needed.** Strategic decisions made by individual projects produce an estate nobody chose. Placing them at the right level makes them deliberate.

<a id="sec_15_5_2"></a>

### 15.5.2 Architecture Decisions

**Definition.** Architecture decisions set standards, reference designs and exceptions for infrastructure.

**Purpose.** They keep the estate coherent across teams.

**What it includes.** Standards and their lifecycle (<a href="ch20-infrastructure-standards-and-lifecycle.md#sec-infrastructure-standards-lifecycle">Chapter 20</a>). Placement policy and exceptions (<a href="ch05-workload-placement-strategy.md#sec-workload-placement">Chapter 5</a>). Network standards (<a href="ch13-addressing-naming-and-network-standards.md#sec-addressing-naming-standards">Chapter 13</a>). Landing zone design (<a href="ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">Chapter 16</a>). Made by the design authority with records.

**Why it is needed.** A design authority with clear scope decides quickly. Without one, every team relitigates the same choices.

<a id="sec_15_5_3"></a>

### 15.5.3 Platform Decisions

**Definition.** Platform decisions are made by platform teams about the services and guardrails they provide.

**Purpose.** They let platform teams improve their products without escalating.

**What it includes.** Service design and roadmap. Guardrail policies within standards. Versions and upgrades. Support models. Consultation with user teams.

**Why it is needed.** Platform teams need authority over their products to deliver them well. Standards bound that authority.

<a id="sec_15_5_4"></a>

### 15.5.4 Workload Decisions

**Definition.** Workload decisions are made by product teams about their applications’ infrastructure within guardrails.

**Purpose.** They give teams autonomy where they know best.

**What it includes.** Instance types, scaling and service choices within standards. Deployment and release designs. Cost optimization of their resources. Requests for exceptions when needed.

**Why it is needed.** Teams closest to workloads make better choices about them. Guardrails prevent those choices from harming others.

<a id="sec_15_5_5"></a>

### 15.5.5 Recording and Reviewing Decision Rights

**Definition.** Recording decision rights writes down who decides what, and reviewing checks that the split still works.

**Purpose.** It prevents conflicts and gaps.

**What it includes.** A decision rights table in the operating model. Escalation paths. Yearly review. Updates when teams or platforms change. Communication to all teams. The *Enterprise Architecture Handbook*, [Chapter 20](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch20-operating-model-and-organization-design.md#sec-operating-model-organization) (Operating Model and Organization Design), covers decision rights across the enterprise.

**Why it is needed.** Unclear decision rights cause both delays and conflicts. A table that everyone can read settles most arguments.

**Example.** The retailer’s decision rights table had 24 rows. It gave product teams authority over instance choices and scaling within guardrails, and reserved new providers and commitments above 1 million euros for the CIO.

> [!WARNING]
>
> ### Common Pitfall
>
> Everyone decides, nobody owns. Platform and product teams both change network rules in shared accounts. An outage follows a change that each team thought the other had reviewed. Assign each resource and decision to one owner.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide who approves a new cloud service for use.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Design authority | The service affects security, cost or exit | Consistent; slower adoption |
> | Platform team within criteria | Criteria for approval are clear | Faster; criteria must be maintained |
> | Product teams freely | Sandbox and non-production only | Fastest; risk if used in production |

<a id="sec-cloud-team-to-operating-model"></a>

## 15.6 Worked Example — From a Cloud Team to a Cloud Operating Model

**Context and constraints.** In year 0 the retailer’s cloud team of 11 people built all accounts and networks. New accounts took two to three weeks. A weekly change board approved every cloud change. The data centre would close in month 30, leaving 14 data centre and server staff without their current roles.

**Approach.** The CIO asked the head of cloud platform and the chief architect to design an operating model in one quarter. They used the decision rights table, service management changes and reskilling plans.

<a id="tbl-15-1"></a>



Table 15.1: The retailer’s operating model in year 0 and year 3

| Element | Year 0 | Year 3 |
|:---|:---|:---|
| Teams | One cloud team of 11 | Five infrastructure teams (cloud foundation, Kubernetes platform, network, store and edge, observability and tooling) and a governance group of 3 |
| Accounts | 31, built by hand | 120, vended through the landing zone: under an hour for non-production, one day for production |
| Changes | Weekly board for all | 80 % automated standard changes |
| Records | Configuration database 19 % short | Generated from code and discovery, gap under 2 % |
| People | 14 data centre and server staff | 11 in platform, migration and edge roles |



**Decisions.** Product teams took on-call for their services, supported by a reliability team. The governance group kept standards, guardrails, cost and exceptions. Partners provided migration capacity but no permanent operations. <a href="#fig-15-6">Figure 15.6</a> follows the cloud team growing into an operating model.



<a id="fig-15-6"></a>

![From a cloud team to an operating model. Dashed arrows: the failure path and its fix](../../assets/diagrams/rendered/ch15-opmodel.png)

*Figure 15.6: From a cloud team to an operating model. Dashed arrows: the failure path and its fix*



**Failure scenario.** In the first months, three product teams were on call without experience of cloud incidents. A night database failover went unacknowledged for 70 minutes. The team’s rota had a gap, and the escalation reached the old cloud team, which no longer owned it. The fix added a reliability team as second line and audited all rotas monthly.

**Outcome.** By year 3, account creation took under an hour for non-production and one day for production, change lead times fell from days to hours, and audit evidence came from pipelines. Eleven former data centre and server staff held new roles; three left with agreed packages.

> [!NOTE]
>
> ### Review Checklist — Cloud Operating Model and Organization
>
> - □ The centre of excellence enables and governs rather than doing everything.
> - □ Platform teams run foundations as products with owners and service levels.
> - □ Product teams own their workloads in build and run, with support.
> - □ A skills inventory and reskilling paths exist for infrastructure staff.
> - □ Standard changes are automated; boards handle only high-risk changes.
> - □ Configuration and change records are generated from code and discovery.
> - □ Audit evidence is collected automatically.
> - □ A decision rights table assigns each infrastructure decision to one level.

<a id="sec_15_7"></a>

## 15.7 Chapter Review

<a id="sec_15_7_1"></a>

### 15.7.1 Key Takeaways

- A cloud operating model splits ownership between platform teams and product teams, with a small governance group.
- The centre of excellence succeeds when teams no longer wait for it.
- Data centre staff can become strong platform and migration engineers through planned reskilling.
- ITIL 4 and ISO/IEC 20000 still apply; their practices are automated in the cloud.
- Records generated from code and discovery stay accurate; manual ones do not.
- Clear decision rights speed decisions and prevent ownership gaps.

<a id="sec_15_7_2"></a>

### 15.7.2 Review Questions

1.  How long does a team wait for a new cloud account or network today?
2.  Which of your cloud changes still go to a weekly board, and why?
3.  How accurate is your configuration database for cloud resources?
4.  What new roles will your data centre staff have when the facility closes?
5.  Who decides whether a new cloud service may be used in production?

<a id="sec_15_8"></a>

## 15.8 Further Reading

- *Enterprise Architecture Handbook*, [Chapter 20](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch20-operating-model-and-organization-design.md#sec-operating-model-organization) (Operating Model and Organization Design).
- *Enterprise Architecture Handbook*, [Chapter 14](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy) (Cloud and Platform Strategy), Section 14.4 on the platform portfolio.
- <span data-source="axelos-itil-4">ITIL 4</span>: service management practices.
- <span data-source="iso-iec-20000-1">ISO/IEC 20000-1:2018</span>, *Service Management System Requirements*.

---

← [14. Network Sourcing and Wireless](ch14-network-sourcing-and-wireless.md) · [Contents](../../README.md) · [16. Landing Zones, Identity and Guardrails](ch16-landing-zones-identity-and-guardrails.md) →
