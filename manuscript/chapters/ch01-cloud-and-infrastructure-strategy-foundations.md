← [The Cloud Strategist Role](../front-matter/cloud-strategist-role.md) · [Contents](../../README.md) · [2. Knowing the Infrastructure Estate](ch02-knowing-the-infrastructure-estate.md) →

<a id="sec-cloud-infrastructure-strategy-foundations"></a>

# 1. Cloud and Infrastructure Strategy Foundations

Every enterprise runs on infrastructure that it bought, rented or borrowed at different times for different reasons. Servers sit in an owned data centre and workloads run in one or two public clouds. Stores have their own small racks, and a wide-area network ties it all together. Each part was a sensible decision when it was made. Together they rarely form a design. An infrastructure strategy turns that collection into a deliberate estate: it says where workloads should run, from whom the enterprise buys, how sites and clouds connect, and what risks the enterprise accepts. This chapter sets out what such a strategy decides and how it follows from the business strategy. It then covers principles, the strategy document and its owners. It closes with the reference retailer writing its infrastructure strategy on four pages.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The enterprise is about to sign a large cloud commitment, renew a data centre contract or replace its wide-area network.
> - Infrastructure decisions are made project by project and nobody can explain the whole estate.
> - The board asks about cloud costs, sovereignty or provider risk and nobody owns the answer.
> - A data centre exit, a migration programme or an acquisition needs a common direction.
> - Infrastructure, network and cloud teams report to different people and plan separately.

> [!TIP]
>
> ### Key Takeaway
>
> An infrastructure strategy decides where workloads run, from whom the enterprise buys, how sites and clouds connect and which risks it accepts. It follows from the business strategy, states a few principles that settle recurring choices, and fits on a few pages that people actually read. Without an owner and a yearly review it becomes another document nobody uses.

<a id="sec-what-infrastructure-strategy-decides"></a>

## 1.1 What an Infrastructure Strategy Decides

An infrastructure strategy is a small set of decisions that shape thousands of later ones. This section names those decisions and separates them from the work of architects and engineers. <a href="#fig-1-1">Figure 1.1</a> places the strategy between business strategy above and solution designs below.



<a id="fig-1-1"></a>

![The decisions an infrastructure strategy holds, between business strategy and solution design](../../assets/diagrams/rendered/ch01-decides.png)

*Figure 1.1: The decisions an infrastructure strategy holds, between business strategy and solution design*



<a id="sec_1_1_1"></a>

### 1.1.1 Scope of the Strategy

**Definition.** The scope of an infrastructure strategy is the set of places, providers, networks and services on which the enterprise’s applications run.

**Purpose.** It makes clear which assets the strategy governs, so that no part of the estate is left without a direction.

**What it includes.** Data centres, owned or rented. Public clouds and the accounts in them. Private clouds and virtualization platforms. Edge sites such as stores, warehouses and factories. The wide-area network, campus and site networks, and connections to clouds. End-user devices and virtual desktops, as far as they are infrastructure. Shared services such as identity directories, DNS, backup and monitoring platforms. Contracts and licences that pay for all of these. The strategy may exclude software-as-a-service applications, which belong to the application portfolio, but it covers the networks and identities they depend on.

**Why it is needed.** Gaps in scope become gaps in control. A strategy that covers cloud but not the network leaves the most common cause of outages without a direction. One that ignores stores leaves hundreds of small sites to local decisions. Naming the scope also names who must take part in writing it.

<a id="sec_1_1_2"></a>

### 1.1.2 The Five Core Decisions

**Definition.** The five core decisions of an infrastructure strategy are placement, sourcing, connectivity, operating model and risk posture.

**Purpose.** They give the strategy a fixed shape, so that it answers the same questions each time it is revised.

**What it includes.** Placement says where kinds of workloads should run: public cloud, private cloud, data centre, edge or software as a service. Sourcing says from whom the enterprise buys infrastructure and on which terms. Connectivity says how sites, people, partners and clouds reach each other. The operating model says who builds, runs and pays for each part. Risk posture says which risks of concentration, sovereignty and resilience the enterprise accepts. Each decision has a short statement, the reasons behind it and the conditions under which it would be revisited.

<a id="tbl-1-1"></a>



Table 1.1: Core decisions of an infrastructure strategy

| Decision | Question it answers | Typical statement |
|:---|:---|:---|
| Placement | Where should each kind of workload run? | New customer-facing services run in the primary public cloud; store systems run on a standard edge kit |
| Sourcing | From whom do we buy, and how? | One primary cloud provider with exit plans; colocation for the remaining hosting |
| Connectivity | How do sites and clouds connect? | Internet transport with software-defined control for stores; dedicated links to the primary cloud |
| Operating model | Who builds, runs and pays? | Platform teams run shared infrastructure as products; consumers pay by use |
| Risk posture | Which risks do we accept? | Concentration on one provider accepted for most workloads; important services keep a tested exit plan |



**Why it is needed.** Without a fixed shape, strategies drift into lists of projects or lists of technologies. The five decisions are the ones that later choices depend on. A project can decide its database; it should not decide the enterprise’s cloud provider.

<a id="sec_1_1_3"></a>

### 1.1.3 Strategy, Architecture and Engineering

**Definition.** Strategy, architecture and engineering are three levels of infrastructure work that differ in scope, horizon and the kind of decision made.

**Purpose.** Separating them tells each level what it decides and what it inherits.

**What it includes.** Strategy decides for the enterprise, with a horizon of three to five years, and changes rarely. Architecture designs solutions within that direction: which services, networks and recovery topologies a system uses. Engineering builds and runs the result as code and configuration. This book covers the first level. The *Cloud and Network Architecture Handbook* covers solution design, and the *Infrastructure Engineering Handbook* covers building. The *Enterprise Architecture Handbook* places infrastructure among the other domains of the enterprise in [Chapter 13](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards) and [Chapter 14](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy).

**Why it is needed.** When levels mix, strategy documents fill with product details and solution designs reopen enterprise choices. Each level then does the other’s work badly. Clear levels let a solution architect cite a strategy statement instead of arguing it again.

<a id="sec_1_1_4"></a>

### 1.1.4 Decisions That Are Hard to Reverse

**Definition.** A hard-to-reverse infrastructure decision is one whose cost of change grows large once contracts, data and skills have built up around it.

**Purpose.** It tells the strategy where to spend its care, because most other decisions can be corrected cheaply.

**What it includes.** Signing a multi-year commitment with a cloud provider. Closing or opening a data centre. Choosing a wide-area network carrier for hundreds of sites. Standardizing on a virtualization platform or a container orchestrator. Adopting a provider’s proprietary database or identity service for critical systems. Placing personal data in a jurisdiction. For each, the strategy records the reversal cost in time and money, and the conditions under which the enterprise would pay it.

**Why it is needed.** Infrastructure lock-in is rarely one decision. It accumulates from small choices that each looked free. A strategy that marks the hard-to-reverse ones lets teams move fast elsewhere and slow down only where it matters.

<a id="sec_1_1_5"></a>

### 1.1.5 What the Strategy Does Not Decide

**Definition.** The exclusions of an infrastructure strategy are the decisions it deliberately leaves to solution architects, engineers and product teams.

**Purpose.** They keep the strategy short and stop it from becoming a bottleneck.

**What it includes.** Instance sizes, cluster layouts and subnet plans. The choice among equivalent managed services within an approved provider. Tooling for infrastructure as code, within standards. The detailed design of recovery for one system. The strategy states the guardrails within which these choices are free, such as approved providers, regions and standards, and lets teams decide the rest.

**Why it is needed.** A strategy that tries to decide everything is either ignored or becomes the reason every project waits. Explicit exclusions tell teams where they have freedom, which makes them more willing to respect the constraints that remain.

**Example.** The retailer’s first draft of its infrastructure strategy ran to 60 pages and listed preferred instance types. Nobody outside the infrastructure department read it. The second version kept five decisions and moved product choices to the standards catalogue (<a href="ch20-infrastructure-standards-and-lifecycle.md#sec-infrastructure-standards-lifecycle">Chapter 20</a>).

> [!WARNING]
>
> ### Common Pitfall
>
> A technology list called a strategy. The document lists preferred products and target versions but never says where workloads should run or which risks are accepted. Projects comply with the list and still create a fragmented estate. State the five core decisions first; products belong in standards.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how broad the infrastructure strategy should be.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Cloud only | The data centre is being closed within a year and networks are outsourced | Short; misses the network, edge and devices that remain |
> | Whole estate | Data centres, clouds, networks and edge all remain for years | Complete; needs more people to write and review it |
> | Whole estate with workplace | End-user devices and virtual desktops are run by the same department | One view of all infrastructure; longer and harder to own |

<a id="sec-business-to-infrastructure-strategy"></a>

## 1.2 From Business Strategy to Infrastructure Strategy

An infrastructure strategy that does not start from the business strategy optimizes for the wrong things. This section shows how business goals, risk appetite and constraints become infrastructure objectives. <a href="#fig-1-2">Figure 1.2</a> links each objective to its driver and measure, and all of them to the five core decisions.



<a id="fig-1-2"></a>

![Business drivers become infrastructure objectives through explicit links](../../assets/diagrams/rendered/ch01-drivers.png)

*Figure 1.2: Business drivers become infrastructure objectives through explicit links*



<a id="sec_1_2_1"></a>

### 1.2.1 Business Drivers

**Definition.** Business drivers are the goals, pressures and plans of the enterprise that infrastructure must support.

**Purpose.** They give each infrastructure decision a reason that business leaders recognize.

**What it includes.** Growth targets, such as doubling online sales. New channels or markets. Acquisitions and divestments. Cost pressure. Regulatory obligations such as operational resilience rules. Customer expectations for availability and speed. Each driver is translated into what it asks of infrastructure: capacity for peaks, presence in new countries, quick integration of acquired sites, lower run costs, provable recovery. The *Enterprise Architecture Handbook* describes how drivers and goals are captured in [Chapter 7](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation).

**Why it is needed.** Infrastructure teams often argue for cloud or for data centres on technical grounds. Boards decide on business grounds. Linking each objective to a driver turns an infrastructure proposal into a business proposal.

<a id="sec_1_2_2"></a>

### 1.2.2 Infrastructure Objectives

**Definition.** Infrastructure objectives are measurable outcomes that the infrastructure must reach to support the business drivers.

**Purpose.** They let the strategy be judged by results, not by activity.

**What it includes.** Each objective has a measure, a baseline and a target date. Examples: peak capacity for five times normal order volume without manual work; recovery of each important business service within its impact tolerance; infrastructure cost per online order down by a fifth; new environments available in under a day; emissions per order down by a third. Objectives are few, usually four to seven. Each names its owner.

<a id="tbl-1-2"></a>



Table 1.2: Business drivers, infrastructure objectives and measures

| Driver | Objective | Measure |
|:---|:---|:---|
| Double online sales in three years | Elastic capacity for peaks | Peak week served without capacity incidents |
| NIS2 continuity obligations and board impact tolerances | Recovery within impact tolerances | Share of important services passing recovery tests |
| Cost pressure on margins | Lower infrastructure cost per order | Infrastructure cost per online order |
| Faster delivery of digital services | Environments on demand | Lead time for a new environment |
| Sustainability reporting | Lower emissions of the estate | Technology emissions per order |
| Compete on delivery reliability | Reliable delivery and store systems | Store and fulfilment availability at peak |



**Why it is needed.** Without objectives, an infrastructure strategy can only be judged by whether its projects finished. Projects can finish while costs rise and outages continue. Objectives with measures make the strategy accountable.

<a id="sec_1_2_3"></a>

### 1.2.3 Risk Appetite

**Definition.** Risk appetite for infrastructure is the amount and kind of infrastructure risk the enterprise is willing to accept in pursuit of its goals.

**Purpose.** It settles in advance the trade-offs between cost, speed, resilience and independence that come up in every infrastructure decision.

**What it includes.** Statements on four kinds of risk. Concentration: how much depends on one provider. Sovereignty: which data and operations stay under which jurisdiction. Resilience: which services survive the loss of a region or a provider. Obsolescence: how long unsupported technology may run. The board or its risk committee approves these statements. The strategy then uses them as given. The *Security Architecture Handbook* shows how risk appetite becomes control objectives in [Chapter 3](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch03-security-frameworks-and-reference-architectures.md#sec-security-frameworks).

**Why it is needed.** Many infrastructure arguments are really disagreements about risk. Is it acceptable that 80 % of revenue depends on one cloud provider? Without an agreed appetite, each project answers differently. With one, the answer is already given.

<a id="sec_1_2_4"></a>

### 1.2.4 Constraints

**Definition.** Constraints are the conditions that limit infrastructure choices regardless of preference: money, people, contracts, laws and existing assets.

**Purpose.** They keep the strategy realistic by stating what it cannot change in its horizon.

**What it includes.** Budget for investment and for running costs. Skills available inside and on the market. Contracts that cannot be ended early, such as a data centre lease or a network contract. Laws on data location and on critical infrastructure. Assets with remaining value, such as recently bought hardware. Dependencies on suppliers, such as an ERP vendor that supports only certain platforms. Each constraint has a date when it ends or can be renegotiated.

**Why it is needed.** Strategies that ignore constraints promise exits that contracts forbid or migrations that nobody has the skills to run. Stating constraints openly also shows the board which ones it could remove, for example by funding training or paying an exit fee.

<a id="sec_1_2_5"></a>

### 1.2.5 Linking Decisions to Drivers

**Definition.** Linking decisions to drivers records, for each strategic decision, which objectives it serves and which risk or constraint shaped it.

**Purpose.** It lets later readers understand why a decision was made and when it should be revisited.

**What it includes.** A short table or diagram connects each of the five core decisions to the objectives it serves. Each link names the driver and, where relevant, the risk appetite statement. When a driver changes, such as an acquisition or a new regulation, the links show which decisions to review. The same links feed the business case (<a href="ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a>) and the scorecard (<a href="ch23-measuring-and-evolving-the-estate.md#sec-measuring-evolving-estate">Chapter 23</a>).

**Why it is needed.** Strategies age. Without recorded links, the next team cannot tell whether a decision still holds or was made for a reason that no longer exists. Links make the strategy maintainable.

**Example.** The retailer’s business strategy had three goals: double online sales, compete on delivery reliability and stock availability, and cut IT cost per order by a fifth. The infrastructure group translated them, with sustainability reporting, into five objectives with measures: elastic peak capacity, lower cost per order, environments on demand, reliable delivery and store systems, and lower emissions per order. NIS2 required business continuity and disaster recovery measures. The board set an impact tolerance for each important business service, which added a sixth objective: every such service recovers within its tolerance.

> [!WARNING]
>
> ### Common Pitfall
>
> Starting from technology. The infrastructure team writes a strategy around moving everything to the cloud, because the market says so. The board asks what the move does for sales or margins, and the team has no answer. Start from drivers and objectives; cloud is a means, not a goal.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where infrastructure objectives come from.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | From the business strategy only | The business strategy is current and specific | Aligned with the board; may miss technical risks such as end of support |
> | From the business strategy and a technical risk review | The estate carries obsolescence or resilience risks the business has not seen | Complete; needs a clear account of each technical risk in business terms |
> | From benchmarks against peers | No business strategy exists or it is too vague | Gives targets quickly; may copy objectives that do not fit the enterprise |

<a id="sec-principles-cloud-infrastructure"></a>

## 1.3 Principles for Cloud and Infrastructure

Principles turn the strategy into rules that teams can apply without asking. This section shows how to write infrastructure principles that settle real choices. <a href="#fig-1-3">Figure 1.3</a> lists seven typical principles, each with its main implication.



<a id="fig-1-3"></a>

![Seven typical infrastructure principles and the main implication of each](../../assets/diagrams/rendered/ch01-principles.png)

*Figure 1.3: Seven typical infrastructure principles and the main implication of each*



<a id="sec_1_3_1"></a>

### 1.3.1 What Makes a Good Principle

**Definition.** A good infrastructure principle is a short, durable rule that settles a recurring choice and could reasonably be disagreed with.

**Purpose.** It saves teams from arguing the same question in every project.

**What it includes.** Each principle has a statement, a rationale and implications. The *Enterprise Architecture Handbook*, [Chapter 6](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards), describes this format. The statement is one sentence. The rationale links it to objectives or risk appetite. The implications say what teams must do, stop doing or pay for. A principle that nobody could disagree with, such as “infrastructure shall be reliable”, settles nothing and is removed.

**Why it is needed.** Principles are cheap to write and expensive to ignore. A short set of real principles changes behaviour; a long list of platitudes changes nothing. The test is whether a principle has ever decided a disputed case.

<a id="sec_1_3_2"></a>

### 1.3.2 Typical Infrastructure Principles

**Definition.** Typical infrastructure principles are the statements that most enterprises need on placement, sourcing, automation, resilience, security and cost.

**Purpose.** They give a starting set that the enterprise adapts rather than invents.

**What it includes.** The table lists common principles. Each must be adapted: a manufacturer with plants may need an edge principle stronger than a bank does.

<a id="tbl-1-3"></a>



Table 1.3: Common infrastructure principles

| Principle | Statement | Implication |
|:---|:---|:---|
| Cloud by default | New workloads run in the approved public cloud unless placement criteria say otherwise | Exceptions need a placement assessment (<a href="ch05-workload-placement-strategy.md#sec-workload-placement">Chapter 5</a>) |
| Managed before self-run | Prefer managed services where they meet requirements | Fewer servers to patch; more provider dependence |
| Everything as code | Infrastructure is defined, changed and recovered from code | Manual changes in production are exceptions with a record |
| Recoverable by design | Every workload has a tested recovery path matching its tier | Recovery tests are part of acceptance |
| Identity first | Access to infrastructure goes through central identity, never shared accounts | No long-lived keys for people |
| Exit is designed | Important services keep a documented and tested exit path | Data exports and portability tests are funded |
| Pay for what is used | Costs are tagged, shown to owners and charged back | Untagged resources are blocked |



**Why it is needed.** Starting from a known set speeds up the work and shows gaps. Adapting each principle to the enterprise makes it its own. Copying a list unchanged produces principles nobody owns.

<a id="sec_1_3_3"></a>

### 1.3.3 Principles That Conflict

**Definition.** Conflicting principles are pairs whose implications pull in opposite directions in some cases, such as “managed before self-run” and “exit is designed”.

**Purpose.** Naming the conflict in advance tells teams how to resolve it.

**What it includes.** Every real set of principles has tensions. Managed services increase dependence on one provider; exit design wants portability. Cost principles push toward commitments; agility principles push toward flexibility. The strategy states which principle wins in which kind of case, usually by tier of workload. For important business services, exit wins over convenience; for internal tools, convenience wins.

**Why it is needed.** Teams that discover a conflict alone resolve it in the way that suits them. Stating the resolution once makes behaviour consistent and keeps architecture reviews short.

<a id="sec_1_3_4"></a>

### 1.3.4 Applying Principles in Decisions

**Definition.** Applying principles means citing them in decision records, reviews and exception requests as the reason for a choice.

**Purpose.** It turns principles from posters into tools.

**What it includes.** Decision records for infrastructure cite the principles they follow or break. Architecture reviews check designs against the principles. Exceptions name the principle broken, the reason and an expiry date. The number and kind of exceptions are reviewed yearly: many exceptions to one principle mean the principle is wrong or premature.

**Why it is needed.** A principle that is never cited has no effect. One cited in every review shapes thousands of small choices. Tracking exceptions also shows the strategy owner where reality and intention differ.

<a id="sec_1_3_5"></a>

### 1.3.5 Retiring and Changing Principles

**Definition.** Retiring a principle removes or rewrites it when it no longer settles choices well.

**Purpose.** It keeps the set short and true.

**What it includes.** Triggers include a principle that nobody follows and a change in drivers, such as an acquisition. Others are a change in the market, such as new sovereignty offerings, or a principle that has become a standard. Changes are recorded with their reason. The set stays at seven to twelve principles.

**Why it is needed.** Principle lists grow until nobody reads them. A regular cleanup keeps them useful and signals that the strategy is alive.

**Example.** The retailer drafted seven infrastructure principles in year 0. The design authority’s first review found that “cloud by default” would need 14 exceptions, nine of them for store systems that had to run without the network. The infrastructure group added an edge principle before approval, so the board approved eight. Five exceptions remained in year 1.

> [!WARNING]
>
> ### Common Pitfall
>
> Principles without implications. The set reads well but says nothing about what teams must do. Projects agree with all of it and change nothing. Write the implication of each principle as a concrete rule or cost.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how strict the cloud-by-default principle should be.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Cloud by default with placement criteria | Most workloads fit the public cloud and exceptions are known kinds | Fast decisions; exceptions need a light assessment |
> | Cloud only | The data centre closes soon and no workload needs local hosting | Simple; fails for stores, plants and latency-sensitive systems |
> | Placement case by case | The estate is mixed and no default fits most workloads | Flexible; every project reopens the question |

*Developed as a case:* [An infrastructure strategy on four pages and a place for 150 applications](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/infrastructure-strategy/index.html).

<a id="sec-strategy-document-horizon"></a>

## 1.4 The Strategy Document and Its Horizon

The strategy must be written down in a form that people read. This section describes the document, its horizon and how it relates to roadmaps and standards. <a href="#fig-1-4">Figure 1.4</a> shows the short core document and the living parts it points to.



<a id="fig-1-4"></a>

![The strategy document is short and points to living parts that change more often](../../assets/diagrams/rendered/ch01-document.png)

*Figure 1.4: The strategy document is short and points to living parts that change more often*



<a id="sec_1_4_1"></a>

### 1.4.1 Structure of the Document

**Definition.** The structure of an infrastructure strategy document is the fixed set of sections that every edition contains.

**Purpose.** It makes editions comparable and helps readers find what they need.

**What it includes.** Context: drivers, objectives and risk appetite. The five core decisions with reasons. Principles. Target state, described in a page and one diagram. Roadmap at the level of years and major programmes. Measures and owners. Constraints and open questions. Appendices point to standards, the current estate and detailed plans. The main text fits on four to six pages.

**Why it is needed.** Long strategies are not read by those who must approve or follow them. A fixed, short structure also makes it obvious when a section is empty, such as a strategy with no measures.

<a id="sec_1_4_2"></a>

### 1.4.2 Horizon and Review Cycle

**Definition.** The horizon of an infrastructure strategy is the period it plans for, and the review cycle is how often it is revised.

**Purpose.** Together they balance stability, so that teams can plan, with adaptation to change.

**What it includes.** Infrastructure decisions run on longer cycles than software: data centre leases run five to fifteen years, network contracts three to five, cloud commitments one to three, hardware four to seven. A horizon of three years with a five-year view fits most enterprises. The full strategy is reviewed yearly. The roadmap is updated quarterly. Events such as an acquisition or a major outage trigger a review outside the cycle.

**Why it is needed.** A strategy without a review cycle is out of date within two years. One revised every quarter is not a strategy. A yearly review with quarterly roadmap updates keeps direction stable and plans current.

<a id="sec_1_4_3"></a>

### 1.4.3 Target State

**Definition.** The target state is a short description of the estate the strategy aims for at the end of its horizon.

**Purpose.** It gives teams a picture of where things are going, so that today’s decisions move toward it.

**What it includes.** One diagram showing the places where workloads run, the main providers, the network and the shared services. A table of target shares, such as the share of workloads in public cloud, in the data centre and at the edge. Statements on what will no longer exist, such as an owned data centre. Transition states between today and the target, where the path is long. The *Enterprise Architecture Handbook* describes transition architectures in [Chapter 16](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions).

**Why it is needed.** Without a target, each migration chooses its own destination. A single diagram shared across the enterprise does more for coherence than many pages of text.

<a id="sec_1_4_4"></a>

### 1.4.4 Roadmap

**Definition.** The infrastructure roadmap is the time-ordered plan of programmes and milestones that moves the estate from its current state to the target state.

**Purpose.** It turns direction into commitments with dates and owners.

**What it includes.** Programmes such as data centre exit, network replacement, landing zone expansion and store kit refresh. Milestones tied to contract dates and business events, such as the end of a lease or the start of peak season. Dependencies between programmes. Funding status of each. The roadmap is a living artefact, linked from the strategy rather than included in full.

**Why it is needed.** Infrastructure programmes depend on each other: a data centre exit needs the network to clouds first. A roadmap makes these dependencies visible and keeps programmes from starting in the wrong order.

<a id="sec_1_4_5"></a>

### 1.4.5 Communicating the Strategy

**Definition.** Communicating the strategy means presenting it to each audience in the form and depth that audience needs.

**Purpose.** A strategy that teams do not know cannot guide their decisions.

**What it includes.** The board gets one page: objectives, major decisions, risks accepted and investment. Leaders of business units get the effects on their services and costs. Architects and engineers get the full document, the principles and the standards. Suppliers get the parts that affect them. Questions and objections are recorded and answered in the next edition. A short version is published on the internal site, with a date and an owner.

**Why it is needed.** Most strategy failures are failures of communication. Teams that do not know the strategy make choices against it in good faith. Repeated, audience-specific communication is cheap compared to undoing those choices.

**Example.** The retailer’s strategy document fits on four pages plus appendices. It is reviewed every January, before the budget cycle, and its roadmap is updated each quarter by the infrastructure design authority.

> [!WARNING]
>
> ### Common Pitfall
>
> The strategy as an attachment. The document is approved, stored in a shared folder and never presented. A year later, half of the architects have never read it. Present the strategy to each audience and link it from the places where decisions are made.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the horizon of the infrastructure strategy.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Three years with a five-year view | Most contracts and programmes fit within five years | Stable direction; needs yearly review |
> | One year | The enterprise is in rapid change, such as just after a merger | Responsive; little guidance for long contracts |
> | Seven to ten years | A new data centre or long network contract is planned | Covers the asset life; assumptions will be wrong |

<a id="sec-roles-strategy-ownership"></a>

## 1.5 Roles: Who Owns the Strategy

A strategy needs owners who write it, approve it, apply it and measure it. This section describes the roles and how they work together. <a href="#fig-1-5">Figure 1.5</a> shows who approves, owns, applies and follows the strategy.



<a id="fig-1-5"></a>

![Roles around the infrastructure strategy, from approval to application](../../assets/diagrams/rendered/ch01-roles.png)

*Figure 1.5: Roles around the infrastructure strategy, from approval to application*



<a id="sec_1_5_1"></a>

### 1.5.1 The Accountable Owner

**Definition.** The accountable owner of the infrastructure strategy is the executive who answers for its content and results, usually the CIO or CTO.

**Purpose.** It gives the strategy authority and a single person to whom questions and escalations go.

**What it includes.** The owner approves the strategy, presents it to the board, secures funding for its programmes and resolves conflicts between units. The owner signs off exceptions to the hard-to-reverse decisions. The owner reports the scorecard to the board each year.

**Why it is needed.** Strategies owned by committees are owned by nobody. A named executive makes the strategy part of someone’s performance, which keeps it funded and enforced.

<a id="sec_1_5_2"></a>

### 1.5.2 Writers and Maintainers

**Definition.** The writers and maintainers of the strategy are the architects and infrastructure leaders who draft it, keep it current and answer questions about it.

**Purpose.** They bring technical depth and keep the document connected to the estate.

**What it includes.** Usually the chief architect, the head of infrastructure or cloud platform, the network lead and a representative of security. Finance and procurement join for sourcing and contracts. The writers collect input from business units, operations and suppliers. They maintain the principles, roadmap and scorecard between reviews.

**Why it is needed.** A strategy written by one person reflects one view. A small group with the main disciplines produces a document that each discipline will defend.

<a id="sec_1_5_3"></a>

### 1.5.3 The Design Authority

**Definition.** The infrastructure design authority is the forum that applies the strategy to proposals, decides on exceptions within its mandate and keeps the roadmap current.

**Purpose.** It makes the strategy operational by using it in real decisions every week.

**What it includes.** It meets weekly or every two weeks. It reviews designs that touch hard-to-reverse decisions, approves exceptions with expiry dates and escalates those beyond its mandate. Its members are senior architects and engineers from infrastructure, network, security and platform teams. The *Enterprise Architecture Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch18-enterprise-architecture-governance.md#sec-ea-governance), describes design authorities in general.

**Why it is needed.** Without a forum, the strategy is applied unevenly, depending on who reviews a project. A standing body builds a body of decisions that become precedent.

<a id="sec_1_5_4"></a>

### 1.5.4 Teams That Apply the Strategy

**Definition.** The teams that apply the strategy are the platform, infrastructure, network and product teams whose daily choices put it into effect.

**Purpose.** They turn decisions into an estate and report where the strategy does not fit.

**What it includes.** Platform teams build the landing zones, networks and shared services that make the strategy the easy path. Product teams place workloads according to the placement policy. Operations teams report incidents and costs that show where the strategy works or fails. All of them raise exceptions and propose changes. <a href="ch15-cloud-operating-model-and-organization.md#sec-cloud-operating-model">Chapter 15</a> describes the operating model in detail.

**Why it is needed.** A strategy succeeds when following it is easier than ignoring it. That happens through platforms and paved paths, not through policing.

<a id="sec_1_5_5"></a>

### 1.5.5 Measuring the Strategy

**Definition.** Measuring the strategy tracks its objectives and the health of its decisions over time.

**Purpose.** It shows the board whether the strategy works and shows the owners where to adjust.

**What it includes.** A scorecard with the objectives’ measures, reviewed quarterly by the owner and yearly by the board. Leading indicators such as the share of new workloads placed according to policy, and lagging ones such as cost per order and recovery test results. Exceptions and their trends. <a href="ch23-measuring-and-evolving-the-estate.md#sec-measuring-evolving-estate">Chapter 23</a> describes the scorecard in detail.

**Why it is needed.** Without measurement the strategy cannot show value, and it will lose funding at the first budget squeeze. Measures also surface decisions that need revisiting before they fail.

**Example.** At the retailer, the CIO owns the infrastructure strategy. The chief architect and the head of cloud platform write it with the network lead and the deputy chief information security officer. The infrastructure design authority, created in year 0, meets every Tuesday.

> [!WARNING]
>
> ### Common Pitfall
>
> Ownership by the infrastructure department alone. The strategy is written and owned inside infrastructure, and business units see it as an internal plan. When it asks them to move workloads or pay for exit plans, they refuse. Make an executive the owner and include business representatives among the reviewers.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide who owns the infrastructure strategy.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | The CIO or CTO | Infrastructure serves the whole enterprise and competes for the same budget as applications | Authority and funding; strategy competes with other priorities of the same executive |
> | The head of infrastructure | Infrastructure is run as a separate unit with its own budget | Deep knowledge; less weight with the board |
> | A committee of business and technology leaders | Infrastructure decisions affect business units very differently | Broad support; slow decisions and unclear accountability |

<a id="sec-retailer-infrastructure-strategy"></a>

## 1.6 Worked Example — Writing the Retailer’s Infrastructure Strategy on Four Pages

**Context and constraints.** In year 0 the retailer’s infrastructure had grown over twenty years. It ran an owned primary data centre and a colocation secondary site. About 35 % of workloads ran in one public cloud, and a second provider hosted one analytics platform. The 220 stores had their own small racks, linked by a wide-area network on private circuits. Infrastructure cost about 41 million euros a year, without staff. The enterprise architecture programme had decided to leave the owned data centre within three years ([Chapter 14](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy)). NIS2 required business continuity and disaster recovery measures. The board set an impact tolerance for each important business service. The CIO asked the chief architect and the head of cloud platform for an infrastructure strategy within ten weeks, before the budget cycle.

**Approach.** The group gathered inputs in four weeks: the business strategy, the risk appetite statements approved by the board, a first inventory extract (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>), contract dates and cost figures. It interviewed twelve leaders from business units, operations and finance. It wrote the five core decisions first, then the principles, then the target state.

<a id="tbl-1-4"></a>



Table 1.4: The retailer’s infrastructure spend at the start

| Spend area | Annual cost at start | Main contract end |
|:---|:---|:---|
| Data centres and hosting | ~15 million euros | Primary data centre lease: year 3 |
| Public cloud | ~11 million euros | Commitment renewal: year 1 |
| Network and telecom | ~9 million euros | Store circuits: year 2 |
| Workplace and store device infrastructure | ~6 million euros | Rolling refresh |
| Total | ~41 million euros |  |



**Decisions.** Placement: customer-facing and analytical workloads in the primary public cloud; store systems on a standard edge kit; the remaining hosting in colocation until each system is retired or migrated. Sourcing: one primary cloud provider with exit plans for important services; the second provider kept for the analytics platform until its contract ends in year 2. Connectivity: replace store circuits with internet transport under software-defined control, with dedicated links from colocation to the primary cloud. Operating model: platform teams run shared infrastructure as products with charge-back. Risk posture: concentration on the primary provider accepted; important services keep tested exit plans and recover from a separate recovery vault. <a href="#fig-1-6">Figure 1.6</a> puts the retailer’s strategy on one page and marks the store gap found in review.



<a id="fig-1-6"></a>

![The retailer’s infrastructure strategy on one page, and the store gap found in review. Dashed arrows: the gap and its fix](../../assets/diagrams/rendered/ch01-strategy.png)

*Figure 1.6: The retailer’s infrastructure strategy on one page, and the store gap found in review. Dashed arrows: the gap and its fix*



**Principles and target.** Seven draft principles, each with implications (<a href="#sec-principles-cloud-infrastructure">Section 1.3</a>); review added an eighth, the edge principle. The target state for year 3 has about 75 % of workloads in public cloud and no owned data centre. Colocation holds only systems with a retirement date. All stores run the standard kit, and recovery is tested for all 23 important-service applications.

**Failure scenario.** The design authority’s first review found a gap. “Cloud by default” would push store systems to the cloud, but stores had to keep selling for two hours without the network. Nine store applications would have needed exceptions. The group added an edge principle: systems that serve a site’s operation run on the site and synchronize with the cloud. The store exceptions disappeared.

**Outcome.** The board approved the strategy in its January meeting. The document had four pages, one target diagram and three appendices: the inventory summary, the standards catalogue and the roadmap. Its six objectives fed the infrastructure scorecard of 12 indicators in six dimensions, reported quarterly and to the board each year from year 1 (<a href="ch23-measuring-and-evolving-the-estate.md#sec-measuring-evolving-estate">Chapter 23</a>).

> [!NOTE]
>
> ### Review Checklist — Cloud and Infrastructure Strategy Foundations
>
> - □ The strategy names its scope, including networks, edge sites and shared services.
> - □ The five core decisions are stated, each with reasons and review conditions.
> - □ Hard-to-reverse decisions are marked with their reversal cost.
> - □ Each objective has a measure, a baseline, a target and an owner.
> - □ Risk appetite statements on concentration, sovereignty, resilience and obsolescence are approved by the board.
> - □ Constraints are listed with the date each ends.
> - □ Principles have statements, rationales and implications; conflicts are resolved by tier.
> - □ The document fits on four to six pages and has a yearly review date.
> - □ An executive owns the strategy and a design authority applies it.
> - □ A scorecard tracks the objectives and is reported to the board.

*Developed as a case:* [An infrastructure strategy on four pages and a place for 150 applications](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/infrastructure-strategy/index.html).

<a id="sec_1_7"></a>

## 1.7 Chapter Review

<a id="sec_1_7_1"></a>

### 1.7.1 Key Takeaways

- An infrastructure strategy makes five core decisions: placement, sourcing, connectivity, operating model and risk posture.
- It covers the whole estate: data centres, clouds, edge sites, networks and shared services.
- Objectives with measures link the strategy to business drivers and make it accountable.
- Approved risk appetite settles in advance the trade-offs between cost, resilience and independence.
- Principles turn decisions into rules teams can apply; each needs a rationale and implications.
- The document is short, reviewed yearly, and points to a roadmap updated quarterly.
- An executive owns it, a design authority applies it, and platforms make it the easy path.

<a id="sec_1_7_2"></a>

### 1.7.2 Review Questions

1.  Which of the five core decisions does your enterprise currently leave to individual projects, and what has that cost?
2.  How would you state your enterprise’s risk appetite for dependence on one cloud provider?
3.  Which of your infrastructure principles has actually decided a disputed case in the last year?
4.  What contract dates constrain your infrastructure strategy over the next three years?
5.  Who owns your infrastructure strategy today, and how would the board know whether it works?

<a id="sec_1_8"></a>

## 1.8 Further Reading

- *Enterprise Architecture Handbook*, Chapter 13 (Technology Architecture and Standards) and Chapter 14 (Cloud and Platform Strategy): the enterprise view that this book develops.
- <span data-source="nist-sp-800-145">NIST SP 800-145</span>, *The NIST Definition of Cloud Computing* (2011): the service and deployment models used throughout this book.
- <span data-source="iso-iec-22123-1">ISO/IEC 22123-1:2023</span>, *Cloud Computing — Part 1: Vocabulary*: the international vocabulary for cloud terms.
- Briggs, B. and Kassner, E. *<span data-source="briggs-2017-enterprise-cloud-strategy">Enterprise Cloud Strategy</span>*, 2nd edition. Microsoft Press, 2017: an early account of an enterprise moving its estate to cloud.
- The cloud adoption frameworks of the major providers (<span data-source="microsoft-cloud-adoption-framework">Microsoft Cloud Adoption Framework</span>, <span data-source="aws-cloud-adoption-framework">AWS Cloud Adoption Framework</span>, <span data-source="google-cloud-adoption-framework">Google Cloud Adoption Framework</span>): strategy and planning guidance, each written from one provider’s view.

---

← [The Cloud Strategist Role](../front-matter/cloud-strategist-role.md) · [Contents](../../README.md) · [2. Knowing the Infrastructure Estate](ch02-knowing-the-infrastructure-estate.md) →
