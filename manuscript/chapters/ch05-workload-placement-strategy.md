← [4. Business Cases, Contracts and Licensing](ch04-business-cases-contracts-and-licensing.md) · [Contents](../../README.md) · [6. Data Centre Strategy](ch06-data-centre-strategy.md) →

<a id="sec-workload-placement"></a>

# 5. Workload Placement Strategy

Every workload runs somewhere: in a public cloud region, a private cloud, a colocation cage, a store back office or a SaaS supplier’s platform. Placement is the decision of where. Made one project at a time, it produces an estate that nobody designed. Made through a policy, it lets teams decide quickly and consistently, and lets the enterprise explain why each workload is where it is. This chapter describes the criteria that decide placement, the places available and typical placements by kind of workload. It then covers moving workloads back out of the cloud and the placement policy itself. It closes with the retailer placing its 150 applications.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A migration programme must decide the target place for each application.
> - Teams ask whether a new workload may run outside the primary cloud.
> - Costs, latency or regulation suggest that some cloud workloads should move back.
> - Store or plant systems need to keep running when the network fails.
> - The strategy’s sourcing mix (<a href="ch03-sourcing-models-and-provider-selection.md#sec-sourcing-provider-selection">Chapter 3</a>) must be turned into decisions per workload.

> [!TIP]
>
> ### Key Takeaway
>
> Placement follows a few criteria: data and law, latency and autonomy, cost at the expected load, resilience and skills. A short policy states the default place and the conditions for exceptions. Placement is revisited when a workload changes, not only at migration.

<a id="sec-placement-criteria"></a>

## 5.1 Placement Criteria

Placement is decided by a small number of criteria. This section describes each and how to weigh them. <a href="#fig-5-1">Figure 5.1</a> groups the placement criteria by what they protect, leading to one decision per workload.



<a id="fig-5-1"></a>

![Placement criteria grouped by what they protect, feeding one decision per workload](../../assets/diagrams/rendered/ch05-criteria.png)

*Figure 5.1: Placement criteria grouped by what they protect, feeding one decision per workload*



<a id="sec_5_1_1"></a>

### 5.1.1 Data and Legal Constraints

**Definition.** Data and legal constraints are the rules on where data may be stored and processed, and under whose control.

**Purpose.** They set hard limits that other criteria cannot override.

**What it includes.** Data residency rules in laws, contracts or customer commitments. Sovereignty requirements for operations and access (<a href="ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-regulation-residency">Chapter 17</a>). Rules for personal data transfers under the <span data-source="eu-regulation-2016-679">GDPR</span>. Sector rules, such as those for financial or health data. Classification of the data the workload holds, from the data governance policy.

**Why it is needed.** A workload placed without checking these constraints may need to move again, at great cost, when an auditor asks. Constraints act as a filter: places that fail them are excluded before other criteria apply.

<a id="sec_5_1_2"></a>

### 5.1.2 Latency and Autonomy

**Definition.** Latency and autonomy describe how close a workload must be to its users or devices, and whether it must keep running without a network.

**Purpose.** They decide when workloads must run at the edge or near other systems.

**What it includes.** Response times needed by users and machines, such as tills, scanners or production lines. Tolerance to network outages: a store till that must sell offline needs local processing. Chatty dependencies between systems that suffer when split across sites. Data volumes from sensors or cameras that are too large to send to a region.

**Why it is needed.** Physics and network failures do not negotiate. Workloads with tight latency or autonomy needs belong near their users, and the rest can move to central regions.

<a id="sec_5_1_3"></a>

### 5.1.3 Cost at the Expected Load

**Definition.** Cost at the expected load compares the total cost of running a workload in each candidate place over its expected life.

**Purpose.** It finds the place that delivers the service at the lowest full cost.

**What it includes.** Compute, storage and network costs in each place. Licences, which may change with place (<a href="ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a>). Data transfer charges, which rise with traffic between places. Staff and tools to run each place. Load shape: steady loads suit committed or owned capacity, variable loads suit elastic capacity. Expected changes in load over the workload’s life.

**Why it is needed.** Cost comparisons often ignore transfer charges and staff. Steady, very large loads can cost less on owned or dedicated hardware; variable and growing loads usually cost less in the cloud.

<a id="sec_5_1_4"></a>

### 5.1.4 Resilience and Recovery

**Definition.** Resilience and recovery describe how a place lets a workload survive failures and meet its impact tolerance.

**Purpose.** They match each workload’s place to the importance of the service it supports.

**What it includes.** Zones and regions available in each place. Distance between primary and recovery sites. Recovery tools and immutable backups. The impact tolerance of the business service the workload supports. Concentration with other important workloads in the same place. <a href="ch19-infrastructure-resilience-strategy.md#sec-infrastructure-resilience-strategy">Chapter 19</a> covers resilience strategy.

**Why it is needed.** A workload that supports an important business service needs a place that can meet its tolerance. Some places, such as a single store server, cannot do so without a design that spreads the risk.

<a id="sec_5_1_5"></a>

### 5.1.5 Skills and Supportability

**Definition.** Skills and supportability describe whether the enterprise can run the workload well in a place, with its people, partners and tools.

**Purpose.** They avoid places that the enterprise cannot operate.

**What it includes.** Skills of platform and application teams. Partners who support the place. Tools for monitoring, security and automation. Support from the software vendor for running its product in that place. Number of places the enterprise already runs.

**Why it is needed.** Each additional place costs skills and attention. A place that suits one workload perfectly but that nobody can run is a poor choice.

<a id="sec_5_1_6"></a>

### 5.1.6 Weighing the Criteria

**Definition.** Weighing the criteria applies them in a fixed order: hard constraints first, then latency and autonomy, then cost, resilience and skills.

**Purpose.** It keeps decisions consistent and quick.

**What it includes.** Filter: data and legal constraints exclude places. Filter: latency and autonomy exclude central places where needed. Score: cost, resilience and skills among remaining places. Default: the place the policy names, unless the score clearly favours another. The result and reasons are recorded in the inventory (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>).

**Why it is needed.** Teams that weigh everything at once argue for weeks. A fixed order settles most decisions in minutes and leaves debate for the few close cases.

**Example.** The retailer applied its criteria in this order. Data and law excluded no place for most applications, because both cloud regions were in the EU. Autonomy sent the till and store stock systems to the edge.

> [!WARNING]
>
> ### Common Pitfall
>
> Cost as the only criterion. A team moves a payment switch to the cheapest place, a single colocation cage. It cannot meet its impact tolerance when the cage loses power. Apply constraints and resilience before cost.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how strictly to apply placement criteria to new workloads.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Policy default unless a filter fails | Most workloads are similar and speed matters | Fast and consistent; rare edge cases may be suboptimal |
> | Full assessment for every workload | Workloads differ greatly or regulation demands evidence | Best fit; slow, costly for small workloads |
> | Full assessment above a threshold | Mix of small and important workloads | Balanced; needs a clear threshold |

<a id="sec-public-private-hybrid-edge"></a>

## 5.2 Public, Private, Hybrid and Edge

The places available to a workload have different strengths. This section describes them briefly; later chapters cover each in depth. <a href="#fig-5-2">Figure 5.2</a> orders the places a workload can run, from central to local.



<a id="fig-5-2"></a>

![Places where workloads can run, from central to local](../../assets/diagrams/rendered/ch05-places.png)

*Figure 5.2: Places where workloads can run, from central to local*



<a id="sec_5_2_1"></a>

### 5.2.1 Public Cloud Regions

**Definition.** A public cloud region is a set of data centres of a provider in one geography, offering its services to many customers.

**Purpose.** It gives elastic capacity and managed services without owning infrastructure.

**What it includes.** Zones within the region, each with separate power and network. Managed services for compute, data, integration and AI. Pay-as-you-go and committed pricing. Shared responsibility for security (<a href="ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">Chapter 16</a>). Choice of region by law, latency and service availability.

**Why it is needed.** Public cloud regions are the default place for most enterprise workloads today. They fit variable loads, new development and services that need managed capabilities.

<a id="sec_5_2_2"></a>

### 5.2.2 Private Cloud and Colocation

**Definition.** A private cloud or colocation place runs workloads on infrastructure dedicated to the enterprise, in its own or a rented facility.

**Purpose.** It suits workloads that need dedicated hardware, specific licences or full control.

**What it includes.** Virtualization or private cloud platforms (<a href="ch07-private-and-hybrid-cloud.md#sec-private-hybrid-cloud">Chapter 7</a>). Hardware owned or leased by the enterprise. Network hubs to clouds and sites (<a href="ch12-connecting-sites-and-clouds.md#sec-connecting-sites-clouds">Chapter 12</a>). Staff or a managed provider to operate it. Fixed capacity that must be planned and bought ahead.

**Why it is needed.** Private places still suit some workloads, such as large steady databases with licence limits or systems near their end. The strategy should name which workloads and for how long.

<a id="sec_5_2_3"></a>

### 5.2.3 Hybrid Stacks

**Definition.** A hybrid stack runs a public provider’s services on hardware in the enterprise’s site, managed from the provider’s cloud.

**Purpose.** It brings cloud services and tools to places where data or latency keeps workloads local.

**What it includes.** Provider-supplied racks or software on enterprise hardware. The same interfaces and tools as in the cloud region. Management through the provider’s control plane, which may need connectivity. <a href="ch07-private-and-hybrid-cloud.md#sec-private-hybrid-cloud">Chapter 7</a> covers hybrid stacks in detail.

**Why it is needed.** Hybrid stacks reduce the number of ways of working across places. They also extend dependence on the provider into the enterprise’s own buildings.

<a id="sec_5_2_4"></a>

### 5.2.4 Edge Locations

**Definition.** An edge location runs workloads close to users or devices, outside central data centres and regions, such as in stores, warehouses or plants.

**Purpose.** It meets latency and autonomy needs that central places cannot.

**What it includes.** Small servers or clusters in each site. Local processing for tills, scanners, cameras and machines. Central management of thousands of nodes. Limited physical security and local skills. <a href="ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-stores-workplace">Chapter 8</a> covers edge strategy.

**Why it is needed.** Edge places are hard to run well because they are many and remote. Only workloads that truly need them should go there, and those workloads should be built for central management.

<a id="sec_5_2_5"></a>

### 5.2.5 SaaS as a Place

**Definition.** SaaS as a place means that a supplier runs the whole application, so the enterprise chooses a supplier rather than infrastructure.

**Purpose.** It removes infrastructure work for standard functions.

**What it includes.** Standard applications such as HR, service management and collaboration. Supplier responsibility for infrastructure, with the enterprise retaining data duties. Integration through APIs. Data location and exit terms in the contract (<a href="ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a>).

**Why it is needed.** For standard functions, SaaS is often the best place, because the enterprise gains nothing by running them. The infrastructure strategy still sets the terms suppliers must meet.

**Example.** At the end of year 0 the retailer ran one primary cloud with two EU regions and a second cloud for online analytics. It also had one owned data centre, one colocation site, 220 store back offices and about 40 SaaS suppliers.

> [!WARNING]
>
> ### Common Pitfall
>
> Edge by habit. Store systems run locally because they always have. Some of them, such as the store manager’s reporting, would work better centrally. Apply the autonomy test to each store workload and move the rest to the cloud.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the default place for new enterprise workloads.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Public cloud region | Most workloads are variable, new or need managed services | Fast delivery; dependence on the provider |
> | Private cloud | Most workloads are steady and must stay on dedicated hardware | Control; capacity to plan and staff to keep |
> | SaaS where available, then public cloud | Many functions are standard | Least infrastructure work; supplier dependence |

<a id="sec-placement-by-workload-type"></a>

## 5.3 Placement by Workload Type

Most workloads fall into recognizable types with typical placements. This section gives a starting point for each. <a href="#fig-5-3">Figure 5.3</a> maps each workload type to its usual place, with the deciding criterion on the arrow; core systems follow the vendor’s roadmap and licences.



<a id="fig-5-3"></a>

![Typical placement by workload type, with the deciding criterion on each arrow](../../assets/diagrams/rendered/ch05-types.png)

*Figure 5.3: Typical placement by workload type, with the deciding criterion on each arrow*



<a id="sec_5_3_1"></a>

### 5.3.1 Customer-Facing Digital Services

**Definition.** Customer-facing digital services are web shops, mobile back ends and APIs used by customers and partners.

**Purpose.** Their placement must support peaks, global reach and fast change.

**What it includes.** Variable load with seasonal and daily peaks. Need for content delivery and protection at the network edge. Frequent releases. Integration with core systems. Usually placed in public cloud regions, near customers, with content delivery networks in front.

**Why it is needed.** These services gain most from elasticity and managed services. Placing them anywhere else usually costs more and slows delivery.

<a id="sec_5_3_2"></a>

### 5.3.2 Core Business Systems

**Definition.** Core business systems are ERP, warehouse management, finance and similar systems that run the enterprise.

**Purpose.** Their placement must balance stability, licences and integration.

**What it includes.** Steady load with month-end and season peaks. Large databases and commercial licences. Many integrations. Vendor support rules for each place. Options include the vendor’s SaaS, public cloud on dedicated or certified instances, or private cloud until the next major upgrade.

**Why it is needed.** Core systems are often the last to move and the most expensive to move wrongly. Their placement follows the vendor’s roadmap as much as the enterprise’s preference.

<a id="sec_5_3_3"></a>

### 5.3.3 Data, Analytics and AI

**Definition.** Data, analytics and AI workloads store, process and learn from large volumes of data.

**Purpose.** Their placement must follow data gravity, capacity and cost.

**What it includes.** Large data volumes, which are expensive to move between places. Bursty compute for processing and training. Specialized hardware for AI (<a href="ch22-ai-and-accelerated-infrastructure-strategy.md#sec-ai-accelerated-infrastructure">Chapter 22</a>). Data location rules. The *Data Architecture Handbook* covers storage in [Chapter 4](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch04-storage-architecture.md#sec-storage-architecture) (Storage Architecture) and data across regions in [Chapter 10](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems) (Distributed Data Systems).

**Why it is needed.** Data attracts processing. Splitting data and its processing across places creates transfer costs and latency. Placement decisions for analytics and AI follow where the main data sets live.

<a id="sec_5_3_4"></a>

### 5.3.4 Store, Warehouse and Plant Systems

**Definition.** Store, warehouse and plant systems serve local operations such as selling, picking and controlling machines.

**Purpose.** Their placement must keep local operations running during network outages.

**What it includes.** Tills, scanners, label printers, cameras, sensors and controllers. Tolerance to network loss measured in hours. Local data that is synchronized centrally. Many identical sites. Typical placement is a small edge node per site, managed centrally, with central systems in the cloud.

**Why it is needed.** Local operations stop when local systems fail, whatever the cloud’s availability. These systems need edge placement for their critical functions only.

<a id="sec_5_3_5"></a>

### 5.3.5 Batch, Test and Disposable Workloads

**Definition.** Batch, test and disposable workloads run for limited times, such as reporting jobs, test environments and experiments.

**Purpose.** Their placement should minimize cost while they run and leave nothing behind.

**What it includes.** Scheduled or on-demand runs. Environments created and destroyed by automation. Discounted spare capacity where interruptions are acceptable. Automatic expiry of resources. Usually placed in public cloud with strong tagging (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>).

**Why it is needed.** These workloads waste most money when left running. The cloud suits them because they can be switched off; the strategy should require that they are.

**Example.** The retailer’s 150 applications held 41 customer-facing services, 23 core systems and 19 data and analytics workloads. The rest were 12 store and warehouse systems and 55 internal applications.

> [!WARNING]
>
> ### Common Pitfall
>
> One rule for all. The policy sends every workload to the public cloud. The till system moves to a region and stores stop selling when the WAN fails. Give each workload type its typical place, and require a test of autonomy for local systems.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the target place for a core ERP system.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Vendor’s SaaS | The vendor offers a SaaS edition that meets requirements | Least infrastructure work; upgrade and customization limits |
> | Public cloud on certified instances | The enterprise keeps its edition and wants cloud benefits | Flexibility; licences and support rules to manage |
> | Private cloud until the next upgrade | Licences or customization make a move costly now | No disruption; remains in a place the strategy plans to shrink |

<a id="sec-repatriation"></a>

## 5.4 Repatriation and Moving Back

Not every workload stays in the cloud. This section covers when moving workloads back to owned or dedicated infrastructure makes sense. <a href="#fig-5-4">Figure 5.4</a> shows the reasons to move a workload back and the checks before deciding.



<a id="fig-5-4"></a>

![Reasons to move a workload back and the checks before deciding](../../assets/diagrams/rendered/ch05-repat.png)

*Figure 5.4: Reasons to move a workload back and the checks before deciding*



<a id="sec_5_4_1"></a>

### 5.4.1 What Repatriation Is

**Definition.** Repatriation moves a workload from a public cloud to owned, colocated or dedicated infrastructure.

**Purpose.** It corrects placements that no longer fit the workload or the enterprise.

**What it includes.** Moves of whole applications, or of parts such as storage or steady compute. Moves to a private cloud, colocation or a regional provider. Often partial: a workload keeps its variable parts in the cloud and moves its steady base. Public cases of large repatriations exist, but most enterprises repatriate only a few workloads.

**Why it is needed.** Repatriation is a normal correction, not a failure of cloud strategy. Treating it as taboo leaves expensive placements in place; treating it as a trend leads to moves that do not pay back.

<a id="sec_5_4_2"></a>

### 5.4.2 Cost-Driven Repatriation

**Definition.** Cost-driven repatriation moves workloads whose steady, large load costs more in the cloud than on owned infrastructure.

**Purpose.** It lowers costs for workloads that do not use cloud elasticity.

**What it includes.** Workloads with steady load, large storage or heavy data transfer. Full cost comparison including staff, facilities, refresh and licences. Prior optimization in the cloud: rightsizing, commitments and storage tiers. Exit costs and dual running during the move.

**Why it is needed.** Many workloads that seem cheaper on owned hardware become close calls once staff, facilities and refresh are counted. Repatriation pays when loads are very large and steady and the enterprise already runs efficient facilities.

<a id="sec_5_4_3"></a>

### 5.4.3 Repatriation for Law, Sovereignty or Performance

**Definition.** Repatriation for law, sovereignty or performance moves workloads because a new rule, risk or technical need requires another place.

**Purpose.** It responds to changes that the cloud place can no longer meet.

**What it includes.** New rules on data location or foreign control. Customer contracts that require national operation. Latency or hardware needs, such as specialized accelerators or very high storage throughput. Often the target is a regional or sovereign provider rather than owned hardware (Chapter 17).

**Why it is needed.** These moves are forced rather than chosen. An enterprise with exit plans (<a href="ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">Chapter 18</a>) can make them in months; one without can need years.

<a id="sec_5_4_4"></a>

### 5.4.4 The Repatriation Decision

**Definition.** The repatriation decision compares staying, redesigning in the cloud and moving back, on full cost, risk and effort.

**Purpose.** It ensures that a move back is the best of the available options.

**What it includes.** Option to optimize in place, such as rightsizing or commitments. Option to redesign, such as moving to managed services or cheaper storage tiers. Option to move back, with its one-off and ongoing costs. Effect on skills, facilities and the strategy’s sourcing mix. A decision record with a review date.

**Why it is needed.** Most cost problems in the cloud are solved by optimization or redesign. Moving back should be chosen when these fail, not as the first response to a large bill.

<a id="sec_5_4_5"></a>

### 5.4.5 Keeping Return Possible

**Definition.** Keeping return possible means designing and contracting so that a workload could move back or elsewhere if needed.

**Purpose.** It keeps the option of moving cheap enough to use.

**What it includes.** Portable formats for data and images. Infrastructure as code that can target more than one place. Contracts with exit terms (<a href="ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a>). Network hubs where workloads in different places can connect. Facilities or colocation contracts that could absorb returning workloads, or a regional provider on file.

**Why it is needed.** Options that are not prepared are rarely usable. A modest effort on portability and contracts gives the enterprise a credible alternative in negotiations and emergencies.

**Example.** The retailer reviewed its cloud placements in year 2 and moved one workload back: an image archive of 380 TB with steady access, moved to a European provider’s object storage. Two other candidates were solved by storage tiering in place.

> [!WARNING]
>
> ### Common Pitfall
>
> Repatriation by headline. The board reads that a famous company saved millions by leaving the cloud and asks for the same. Analysis shows that most of the enterprise’s workloads are variable and small. Compare full costs workload by workload before moving any.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what to do with a large, steady workload that costs more than expected in the cloud.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Optimize in place | Rightsizing, commitments or storage tiers would close most of the gap | Quick; modest gains |
> | Redesign in the cloud | Managed services or a new architecture would lower costs | Durable gains; engineering effort |
> | Move back or to a regional provider | Load is steady and large, and the full cost elsewhere is clearly lower | Lower run cost; move cost and another place to operate |

<a id="sec-placement-policy"></a>

## 5.5 A Placement Policy

A placement policy turns criteria into rules that teams apply without a meeting. This section describes its content and use. <a href="#fig-5-5">Figure 5.5</a> shows how defaults, filters, exceptions and review make up the policy.



<a id="fig-5-5"></a>

![A placement policy: defaults, filters, exceptions and review](../../assets/diagrams/rendered/ch05-policy.png)

*Figure 5.5: A placement policy: defaults, filters, exceptions and review*



<a id="sec_5_5_1"></a>

### 5.5.1 Defaults

**Definition.** Placement defaults state the place each type of workload goes to unless a filter or exception applies.

**Purpose.** They let most decisions be made without debate.

**What it includes.** A default place per workload type: public cloud for customer-facing and internal applications, edge for local operations, SaaS for standard functions. A default region or set of regions. Defaults for development and test environments. A reference to the landing zones where workloads are placed (<a href="ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">Chapter 16</a>).

**Why it is needed.** Defaults make the common case fast. They also make deviations visible, because each one must be explained.

<a id="sec_5_5_2"></a>

### 5.5.2 Filters and Tests

**Definition.** Filters and tests are the questions every workload must answer before taking the default place.

**Purpose.** They catch the cases where the default would be wrong.

**What it includes.** A data and law test: does the workload hold data with location rules? An autonomy test: must it run during a network outage? A licence test: would its licences cost more in the default place? A resilience test: does it support an important business service? Each test has a short guide and an owner who can answer questions.

**Why it is needed.** A few questions catch most wrong placements. Asking them early avoids moves later.

<a id="sec_5_5_3"></a>

### 5.5.3 Exceptions

**Definition.** A placement exception allows a workload to run outside its default place, with reasons, an owner and an expiry date.

**Purpose.** It handles real needs without weakening the policy.

**What it includes.** A request with the reason and the alternative considered. Approval by the design authority. An expiry date or a review date. Registration in the inventory (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>). A yearly report of exceptions to the strategy owner.

**Why it is needed.** Exceptions without expiry become permanent and the policy loses meaning. Exceptions with dates show which needs are real and which were habits.

<a id="sec_5_5_4"></a>

### 5.5.4 Placement Records

**Definition.** A placement record states where a workload runs, why, and when the decision will be reviewed.

**Purpose.** It lets anyone understand and revisit a placement later.

**What it includes.** The workload, its type and its place. Results of the filters. The reason for the place, in a sentence. The review date. Links to architecture decisions where they exist. Records live in the inventory, not in separate documents.

**Why it is needed.** Without records, every review of the estate restarts the debate. With them, reviews focus on what changed.

<a id="sec_5_5_5"></a>

### 5.5.5 Reviewing Placements

**Definition.** Reviewing placements checks yearly whether workloads still fit their places, given changes in load, cost, law and technology.

**Purpose.** It keeps the estate aligned with the strategy as conditions change.

**What it includes.** A yearly review of placement records due for review. Triggers for earlier review, such as a cost rise, a new law or a change in a provider’s services. Reports of costs and incidents per place. Recommendations to move, optimize or keep.

**Why it is needed.** Placements age. A workload that fitted the cloud at launch may fit a regional provider better five years later, or the reverse. Regular review keeps decisions current without constant churn.

**Example.** The retailer’s placement policy fitted on two pages. It named five defaults, four tests and the approval route for exceptions. Without the edge principle, 14 of 150 applications would have needed exceptions, 9 of them store systems. In year 1, five exceptions remained.

> [!WARNING]
>
> ### Common Pitfall
>
> Policy without records. The policy exists, but placements are decided in meetings and never recorded. A year later nobody knows why the warehouse system is in colocation. Record each placement and its reason in the inventory.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide who approves placement exceptions.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Design authority | Exceptions affect cost, risk or the sourcing mix | Consistent; adds a step for teams |
> | Domain architects within limits | Exceptions are frequent and small | Faster; risk of drift between domains |
> | Automatic within guardrails | Exceptions fit predefined patterns, such as test workloads | Fastest; only for low-risk cases |

*Developed as a case:* [An infrastructure strategy on four pages and a place for 150 applications](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/infrastructure-strategy/index.html).

<a id="sec-placing-150-applications"></a>

## 5.6 Worked Example — Placing 150 Applications

**Context and constraints.** In year 0 the retailer had about 150 applications on 1,900 instances (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>). The strategy set a target of 75 % of workloads in public cloud within three years and the exit of the owned data centre. The primary data centre lease needed 18 months’ notice. Stores had to keep selling for 2 hours without the network, and online ordering had an impact tolerance of 4 hours.

**Approach.** Architects applied the placement policy to every application in six weeks. Each application owner answered the four tests. The design authority reviewed every exception and every core system.

<a id="tbl-5-1"></a>



Table 5.1: The retailer’s placement of about 150 applications

| Workload type | Applications | Target place | Notes |
|:---|:---|:---|:---|
| Customer-facing digital services | 41 | Public cloud, two EU regions | Content delivery and protection in front |
| Core business systems | 23 | 9 SaaS, 11 public cloud, 3 colocation | ERP and two warehouse systems tied to it; the ERP stays in colocation until its retirement in year 3 |
| Data and analytics | 19 | Public cloud next to the data platform | Online analytics joins the primary provider in year 2 |
| Store and warehouse systems | 12 | Edge for till, stock and scanning; 5 move to cloud | Autonomy test decided |
| Internal and supporting | 55 | 18 SaaS, 29 public cloud, 8 retired | Retirements found in discovery |



**Decisions.** Retirement and SaaS removed 35 applications from the hosting plan. In total, 105 applications went to public cloud, 27 to SaaS, 7 to the edge and 3 to colocation, and 8 were retired. The ERP and two warehouse systems tied to it went to colocation; the ERP stays there until its retirement in year 3. The *Enterprise Architecture Handbook*, [Chapter 19](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch19-enterprise-transformation-and-modernization.md#sec-transformation-modernization) (Enterprise Transformation and Modernization), retires it in three slices. Licence and vendor support rules made a cloud move before that retirement costly. Five store applications, such as store reporting, moved to the cloud because the autonomy test showed they did not need to run offline. <a href="#fig-5-6">Figure 5.6</a> follows 150 applications through filters, defaults and exceptions.



<a id="fig-5-6"></a>

![Placing 150 applications: filters, then defaults, then exceptions. Dashed arrows: the failure path and its fix](../../assets/diagrams/rendered/ch05-placing.png)

*Figure 5.6: Placing 150 applications: filters, then defaults, then exceptions. Dashed arrows: the failure path and its fix*



**Failure scenario.** The price-label application was placed in the cloud because its owner answered the autonomy test for the application as a whole: price changes are planned centrally. In a store pilot, a WAN outage stopped label printing during a price change, and staff could not relabel promotions for three hours. The test was changed to ask about each function, and label printing stayed at the edge with central planning in the cloud.

**Outcome.** The placement plan gave the migration programme its target for each application (<a href="ch09-migration-and-modernization-portfolio.md#sec-migration-modernization-portfolio">Chapter 9</a>). About 75 % of workloads would run in public cloud at the end of year 3, matching the strategy. The plan also fixed the colocation need after the data centre exit at about 12 racks.

> [!NOTE]
>
> ### Review Checklist — Workload Placement Strategy
>
> - □ Placement criteria are applied in a fixed order: law, autonomy, then cost, resilience and skills.
> - □ Each workload type has a default place.
> - □ Every workload answers the data, autonomy, licence and resilience tests.
> - □ Autonomy is tested per function, not per application.
> - □ Exceptions have reasons, owners and expiry dates.
> - □ Placement records live in the inventory and state the reason and review date.
> - □ Repatriation is considered only after optimization and redesign in place.
> - □ Placements are reviewed yearly and when costs, laws or services change.

*Developed as a case:* [An infrastructure strategy on four pages and a place for 150 applications](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/infrastructure-strategy/index.html).

<a id="sec_5_7"></a>

## 5.7 Chapter Review

<a id="sec_5_7_1"></a>

### 5.7.1 Key Takeaways

- Placement follows a few criteria applied in order: hard constraints first, then cost, resilience and skills.
- Each place has its strengths: public cloud for elasticity, private and colocation for steady dedicated needs, edge for autonomy, SaaS for standard functions.
- Workload types have typical placements that make most decisions quick.
- Repatriation is a normal correction for a few workloads, decided on full cost after optimization.
- A short placement policy with defaults, tests, exceptions and records keeps the estate coherent.

<a id="sec_5_7_2"></a>

### 5.7.2 Review Questions

1.  Which of your local systems would stop if the network failed, and which only seem to need local placement?
2.  Which workloads in your cloud estate have steady, large loads that might cost less elsewhere?
3.  Do your placement records explain why each workload runs where it does?
4.  How many placement exceptions do you have, and how many have an expiry date?
5.  Which of your core systems follow a vendor roadmap that limits where they can run?

<a id="sec_5_8"></a>

## 5.8 Further Reading

- *Enterprise Architecture Handbook*, [Chapter 14](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy) (Cloud and Platform Strategy): cloud adoption and placement at enterprise level.
- *Data Architecture Handbook*, [Chapter 10](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems) (Distributed Data Systems): data across regions and sites.
- *Solutions Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_ch_12) (Infrastructure and Cloud Architecture): infrastructure choices for one solution.
- <span data-source="nist-sp-800-145">NIST SP 800-145</span>, *The NIST Definition of Cloud Computing*: service and deployment models.

---

← [4. Business Cases, Contracts and Licensing](ch04-business-cases-contracts-and-licensing.md) · [Contents](../../README.md) · [6. Data Centre Strategy](ch06-data-centre-strategy.md) →
