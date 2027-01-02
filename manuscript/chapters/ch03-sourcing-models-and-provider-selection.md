← [2. Knowing the Infrastructure Estate](ch02-knowing-the-infrastructure-estate.md) · [Contents](../../README.md) · [4. Business Cases, Contracts and Licensing](ch04-business-cases-contracts-and-licensing.md) →

<a id="sec-sourcing-provider-selection"></a>

# 3. Sourcing Models and Provider Selection

Most enterprises do not build their infrastructure; they buy it. They buy capacity from cloud providers, floor space and power from colocation operators, hardware from manufacturers and work from managed service providers. The choice of whom to buy from, and how many to buy from, shapes cost, risk and freedom for years. A primary cloud provider chosen in a rush to meet a project deadline can become the provider of most of the estate a decade later. This chapter describes the infrastructure market and the sourcing models available. It then covers provider postures, selection criteria and due diligence, and how to run a selection. It closes with the retailer choosing its primary provider again after five years.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The enterprise is choosing its first or a new primary cloud provider.
> - A large cloud or hosting contract approaches renewal.
> - The board asks why the enterprise depends on one provider, or why it uses several.
> - Sovereignty rules or customer demands call for European or national providers.
> - A managed service or colocation contract must be retendered.

> [!TIP]
>
> ### Key Takeaway
>
> Sourcing decides from whom the enterprise buys infrastructure and how much it depends on each. Most enterprises do best with one primary cloud provider, a few specialists and tested exit plans. A selection is decided by requirements, terms and the ability to leave, not by feature lists, and it is repeated at renewal.

<a id="sec-market-hyperscalers-regional-sovereign"></a>

## 3.1 The Market: Hyperscalers, Regional and Sovereign Clouds

The cloud market is not one market. This section describes the kinds of provider, what each offers and where each fits. <a href="#fig-3-1">Figure 3.1</a> places the kinds of provider by breadth of services and degree of sovereignty.



<a id="fig-3-1"></a>

![Kinds of cloud provider by breadth of services and degree of sovereignty](../../assets/diagrams/rendered/ch03-market.png)

*Figure 3.1: Kinds of cloud provider by breadth of services and degree of sovereignty*



<a id="sec_3_1_1"></a>

### 3.1.1 Global Hyperscalers

**Definition.** A global hyperscaler is a cloud provider with a very broad catalogue of services, many regions worldwide and capacity at very large scale.

**Purpose.** It offers the widest choice of managed services and the fastest access to new capabilities.

**What it includes.** Hundreds of services from compute and storage to databases, analytics, AI and identity. Regions on several continents, each with several zones. Marketplaces of third-party software billed through the provider. Partner networks for migration and operations. Strong investment in security certifications. The table names the main providers.

<a id="tbl-3-1"></a>



Table 3.1: Market examples of cloud and infrastructure providers (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Global hyperscalers | <span data-product="aws">Amazon Web Services</span>, <span data-product="google-cloud">Google Cloud</span>, <span data-product="microsoft-azure">Microsoft Azure</span>, <span data-product="oracle-cloud-infrastructure">Oracle Cloud Infrastructure</span> | Breadth of managed services, regions, partner ecosystem and enterprise software ties differ |
| Regional and European providers | <span data-product="ionos-cloud">IONOS Cloud</span>, <span data-product="ovhcloud">OVHcloud</span>, <span data-product="scaleway">Scaleway</span>, <span data-product="stackit">STACKIT</span>, <span data-product="t-cloud-public">T Cloud Public</span> | European jurisdiction; fewer managed services; some offer national security qualifications |
| Sovereign offerings with hyperscaler technology | <span data-product="aws-european-sovereign-cloud">AWS European Sovereign Cloud</span>, <span data-product="bleu">Bleu</span>, <span data-product="delos-cloud">Delos Cloud</span>, <span data-product="s3ns">S3NS</span> | Separate operations or joint ventures under European control; service catalogue lags the global one |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** For most enterprises, a hyperscaler is the natural primary provider because of breadth and maturity. The choice among them depends on existing skills, enterprise software, regions needed and commercial terms more than on technical differences.

<a id="sec_3_1_2"></a>

### 3.1.2 Regional and European Providers

**Definition.** A regional cloud provider operates mainly in one country or region, under its law, with a narrower catalogue than a hyperscaler.

**Purpose.** It offers jurisdictional control, local support and sometimes lower prices for standard workloads.

**What it includes.** Compute, storage, networking, managed Kubernetes and databases; fewer advanced services. Data centres in the region only. Ownership and operations under the region’s law. Some hold national qualifications, such as SecNumCloud in France. Many build on open-source software, which can ease portability. <a href="ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-regulation-residency">Chapter 17</a> discusses when sovereignty requires such a provider.

**Why it is needed.** Regional providers matter where law, customers or risk appetite require data and operations under one jurisdiction. They also serve as second providers for exit plans, recovery or price competition. Their narrower catalogue means designs must stay closer to standard building blocks.

<a id="sec_3_1_3"></a>

### 3.1.3 Sovereign Offerings of Hyperscalers

**Definition.** A sovereign offering of a hyperscaler is a separate cloud, run under local control, that uses the hyperscaler’s technology.

**Purpose.** It aims to combine the catalogue of a hyperscaler with control over data, operations and access.

**What it includes.** Three forms are common. A separate partition operated by local staff of the hyperscaler, such as the AWS European Sovereign Cloud, generally available since January 2026. A joint venture with a local company, which licenses the technology and runs it. S3NS in France uses Google Cloud technology, and Bleu uses Microsoft technology. A partner-operated, often disconnected cloud for government. Services, regions and prices differ from the global cloud, and new features arrive later.

**Why it is needed.** These offerings answer sovereignty demands without giving up hyperscaler tools. Their real degree of independence varies: who holds keys, who can push updates, and what happens if the parent company is ordered to act. <a href="ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-regulation-residency">Chapter 17</a> shows how to assess these questions.

<a id="sec_3_1_4"></a>

### 3.1.4 Specialist Providers

**Definition.** A specialist provider offers one kind of infrastructure, such as AI accelerators or bare metal, better or cheaper than general providers.

**Purpose.** It fills needs that the primary provider meets poorly or at high cost.

**What it includes.** Providers focused on graphics processing units for AI training and inference, sometimes called neoclouds. Bare-metal hosting. Content delivery and edge compute networks. Backup and recovery services. Specialized hosting for one enterprise application. <a href="ch22-ai-and-accelerated-infrastructure-strategy.md#sec-ai-accelerated-infrastructure">Chapter 22</a> covers accelerated compute; <a href="ch19-infrastructure-resilience-strategy.md#sec-infrastructure-resilience-strategy">Chapter 19</a> covers recovery services.

**Why it is needed.** A single provider rarely leads in everything. Specialists can cut costs or add capability, but each adds a contract, an integration and an exit plan. The strategy should allow specialists where the gain is clear.

<a id="sec_3_1_5"></a>

### 3.1.5 Software as a Service as Infrastructure

**Definition.** Software as a service becomes part of infrastructure sourcing when it replaces hosted systems, such as an ERP or identity service.

**Purpose.** It reminds the strategy that every SaaS contract moves infrastructure risk to a provider.

**What it includes.** SaaS providers run their own infrastructure, often on a hyperscaler. The enterprise inherits their resilience, location and concentration risks. Contracts must state data location, recovery commitments, exit support and the sub-processors used. The application portfolio decides which applications become SaaS; the infrastructure strategy sets the terms they must meet.

**Why it is needed.** Moving an application to SaaS removes servers from the inventory but not risk. Several SaaS suppliers may run on the same hyperscaler region, which creates concentration the enterprise cannot see without asking.

**Example.** In year 0 the retailer ran about 35 % of its workloads with one hyperscaler and one analytics platform with a second. Its file-transfer service, HR system and identity service were SaaS, two of them hosted on the same hyperscaler region as the retailer’s own workloads.

> [!WARNING]
>
> ### Common Pitfall
>
> Hidden concentration through SaaS. The enterprise moves its HR, payroll and service desk to SaaS to reduce dependence on its primary cloud. All three suppliers run on the same provider and region. A regional outage stops them together. Ask each SaaS supplier where it runs and include that in concentration analysis.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide which kind of provider hosts a new set of workloads.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Global hyperscaler | Broad managed services and global reach matter most | Fast delivery; dependence on one large provider and its jurisdiction |
> | Regional provider | Jurisdiction and local operations matter most, workloads use standard building blocks | Control; fewer services and more design work |
> | Sovereign offering of a hyperscaler | Hyperscaler tools are needed under local control | Combines both; later features, higher prices, independence to verify |

<a id="sec-private-colocation-managed"></a>

## 3.2 Private Cloud, Colocation and Managed Services

Not all infrastructure is bought as public cloud. This section covers the other sourcing models and where they still fit. <a href="#fig-3-2">Figure 3.2</a> sets the four sourcing models side by side with who owns and who runs what.



<a id="fig-3-2"></a>

![Four sourcing models and who owns and runs what in each](../../assets/diagrams/rendered/ch03-models.png)

*Figure 3.2: Four sourcing models and who owns and runs what in each*



<a id="sec_3_2_1"></a>

### 3.2.1 Owned Data Centres

**Definition.** An owned data centre is a facility that the enterprise owns or leases and operates itself.

**Purpose.** It gives full control over location, design and operations, at the price of capital and expertise.

**What it includes.** Building or lease, power, cooling, physical security and staff. Long lifetimes, often 15 to 25 years for the building. Fixed costs that do not fall when use falls. <a href="ch06-data-centre-strategy.md#sec-data-centre-strategy">Chapter 6</a> covers data centre strategy.

**Why it is needed.** Few enterprises outside very large ones still build data centres for general workloads. Those that own one must decide whether to keep, consolidate or exit it, and that decision often dominates the infrastructure strategy for years.

<a id="sec_3_2_2"></a>

### 3.2.2 Colocation

**Definition.** Colocation rents space, power, cooling and connectivity in an operator’s facility, where the enterprise installs and runs its own equipment.

**Purpose.** It removes the cost of owning a building while keeping control of the hardware.

**What it includes.** Space by rack or cage. Power by contracted kilowatts. Cross-connects to carriers and cloud on-ramps. Remote hands for simple tasks. Contracts of three to ten years. Colocation facilities are also network hubs where enterprises connect to clouds and partners (<a href="ch12-connecting-sites-and-clouds.md#sec-connecting-sites-clouds">Chapter 12</a>).

**Why it is needed.** Colocation suits systems that must stay on owned hardware for some years, and network hubs that connect sites to clouds. It is often the landing place for what remains after a data centre exit.

<a id="sec_3_2_3"></a>

### 3.2.3 Managed Hosting and Managed Services

**Definition.** A managed service provider runs infrastructure or operations for the enterprise under a contract with defined service levels.

**Purpose.** It provides skills and capacity that the enterprise lacks or chooses not to keep.

**What it includes.** Scope can range from monitoring and patching to full operation of a data centre, a network or a cloud estate. Pricing per device, per workload or as a fixed fee. Service levels for availability, response and resolution. Transition and exit plans. Many enterprises use a managed service provider for networks and store support even when they run their cloud platform themselves.

**Why it is needed.** Managed services trade control for capacity. They work when the scope and service levels are clear and the enterprise keeps enough knowledge to direct and replace the provider.

<a id="sec_3_2_4"></a>

### 3.2.4 Private Cloud

**Definition.** A private cloud offers cloud-like self-service, automation and metering on infrastructure dedicated to one enterprise.

**Purpose.** It brings some cloud benefits to workloads that must stay on owned or dedicated hardware.

**What it includes.** A virtualization or cloud software platform with self-service, APIs and quotas. Run by the enterprise, a managed service provider or a hardware vendor as a service. Hosted in an owned data centre or in colocation. <a href="ch07-private-and-hybrid-cloud.md#sec-private-hybrid-cloud">Chapter 7</a> covers private and hybrid cloud platforms and the market changes of recent years.

**Why it is needed.** A private cloud can be the right home for workloads with strict location, latency or licensing needs. It is costly to run well, and many private clouds end up as virtualization with a portal. The strategy should be clear about which workloads justify one.

<a id="sec_3_2_5"></a>

### 3.2.5 Choosing a Mix of Models

**Definition.** The sourcing mix is the combination of models the enterprise uses, with the share of workloads in each.

**Purpose.** It states the sourcing part of the strategy as numbers that can be tracked.

**What it includes.** Target shares, such as 75 % public cloud, 15 % SaaS-replaced, 5 % colocation, 5 % edge. Reasons for each share. Dates when shares should change, such as the end of a data centre lease. The mix is reviewed yearly with the strategy.

**Why it is needed.** Without a target mix, each project picks its model and the estate drifts. A stated mix turns sourcing into a plan with milestones.

**Example.** The retailer’s target mix for year 3 has about 75 % of workloads in public cloud and store systems on the standard edge kit. Colocation holds only systems with a retirement date, and no owned data centre remains. Network operation for stores stayed with a managed service provider.

> [!WARNING]
>
> ### Common Pitfall
>
> Managed service without retained knowledge. The enterprise outsources all network operations and lets its last network engineers go. Three years later it cannot evaluate the provider’s proposals or plan the replacement of the store network. Keep a small retained team that can direct, audit and replace each managed provider.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where systems go that must leave an owned data centre but cannot yet move to public cloud.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Colocation | The systems need their current hardware for one to three years | Lower cost than owning; still operated by the enterprise |
> | Managed hosting | The enterprise lacks staff to run the remaining systems | Less operational work; contract and transition costs |
> | Private cloud from a provider | Many such workloads need self-service for years | Cloud-like operation; a platform to pay for and eventually exit |

<a id="sec-primary-multi-best-of-breed"></a>

## 3.3 Primary Provider, Multi-Provider and Best of Breed

How many cloud providers to use is one of the most debated infrastructure questions. This section describes the postures and their consequences. <a href="#fig-3-3">Figure 3.3</a> compares the four provider postures by risk and cost.



<a id="fig-3-3"></a>

![Provider postures from one to many, with what each costs and protects](../../assets/diagrams/rendered/ch03-posture.png)

*Figure 3.3: Provider postures from one to many, with what each costs and protects*



<a id="sec_3_3_1"></a>

### 3.3.1 Single Provider

**Definition.** A single-provider posture runs all cloud workloads with one provider and has no plan to use another.

**Purpose.** It maximizes simplicity, discounts and depth of skills.

**What it includes.** One set of services, tools and certifications. One contract and one commitment. Teams specialize deeply. Recovery from a provider-wide failure or a forced exit has no prepared path.

**Why it is needed.** Many small and mid-size enterprises start here, and it is often efficient. It becomes a risk when the business depends heavily on the provider and regulators or the board ask how the enterprise would leave.

<a id="sec_3_3_2"></a>

### 3.3.2 Primary Provider with Exit Plans

**Definition.** A primary-provider posture runs most workloads with one provider and keeps documented, tested exit plans for important services.

**Purpose.** It keeps most of the simplicity of one provider while limiting the worst consequences of concentration.

**What it includes.** A primary provider for most workloads. Exit plans for important business services, with data exports in open formats and a target environment, sometimes with another provider. Portability practices where cheap, such as containers and infrastructure as code. Chapter 18 describes exit plans. This is the posture chosen by the retailer ([Chapter 14 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy)) and by many regulated enterprises.

**Why it is needed.** It answers regulators’ questions on concentration without paying the full cost of running everything twice. Its weakness is that exit plans decay if not tested.

<a id="sec_3_3_3"></a>

### 3.3.3 Best of Breed

**Definition.** A best-of-breed posture lets each workload use the provider whose services suit it best.

**Purpose.** It gains the strongest services of each provider.

**What it includes.** Workloads on several providers, each chosen per workload. Several sets of skills, tools, contracts and landing zones. Data and network traffic between providers, with transfer charges. Central governance across providers. It often arises unplanned, from acquisitions or team choices.

**Why it is needed.** Best of breed can deliver the best service for each workload, but costs more in skills, governance and network. Without strong platform teams, each additional provider becomes a weaker copy of the first.

<a id="sec_3_3_4"></a>

### 3.3.4 Active Multi-Cloud

**Definition.** Active multi-cloud runs the same workload on several providers at once, so that it survives the loss of one.

**Purpose.** It gives the highest independence from any one provider.

**What it includes.** Workloads built on portable layers, such as Kubernetes and open-source databases. Data replicated across providers. Traffic shared or switched between providers. Very high design and operating cost. Few workloads justify it; examples are payment switches and some public services. The *Cloud and Network Architecture Handbook*, <a href="ch21-sustainable-infrastructure.md#sec-sustainable-infrastructure">Chapter 21</a> (Multi-Cloud and Portable Solutions), covers design.

**Why it is needed.** Active multi-cloud is often proposed as the answer to concentration risk. In practice it limits designs to the lowest common denominator and doubles operating work. The strategy should reserve it for the few services whose risk appetite demands it.

<a id="sec_3_3_5"></a>

### 3.3.5 Choosing the Posture

**Definition.** Choosing the posture means deciding, for the enterprise and for each tier of workload, how many providers to use and how.

**Purpose.** It turns the risk appetite on concentration into an operating rule.

**What it includes.** Inputs are risk appetite, regulation, skills, scale and the nature of workloads. Most enterprises choose a primary provider with exit plans, and allow specialists for particular needs. The posture may differ by tier: active multi-cloud for one critical service, primary provider for the rest.

<a id="tbl-3-2"></a>



Table 3.2: Provider postures compared

| Posture | Concentration risk | Cost and complexity | Fits |
|:---|:---|:---|:---|
| Single provider | Highest | Lowest | Small estates, low regulation |
| Primary provider with exit plans | Reduced for important services | Moderate | Most mid-size and large enterprises |
| Best of breed | Spread, but each workload depends on one | High | Enterprises with strong platform teams |
| Active multi-cloud | Lowest for covered services | Very high | A few critical services |



**Why it is needed.** Postures chosen implicitly lead to the worst mix: the complexity of several providers without the protection of tested exits. Choosing deliberately and by tier aligns cost with risk.

**Example.** The retailer chose a primary provider with exit plans. It allowed one exception: the analytics platform of the online division stayed with a second provider until its contract ended in year 2.

> [!WARNING]
>
> ### Common Pitfall
>
> Multi-cloud by accident. Each acquisition and team brings its own provider. After five years the enterprise has four providers, four landing zones and no exit plan for any. Choose the posture and treat every new provider as an exception that needs approval.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the provider posture for the enterprise.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Primary provider with exit plans | Most workloads fit one provider, regulation asks about concentration | Simple operations; exit plans must be funded and tested |
> | Best of breed | Workloads differ greatly and platform teams are strong | Best services per workload; higher skills and network cost |
> | Active multi-cloud for critical services | A service must survive a provider failure by design | Highest independence; very high cost for those services |

<a id="sec-selection-criteria-due-diligence"></a>

## 3.4 Selection Criteria and Due Diligence

A provider selection should test what matters for the enterprise, not what is easiest to compare. This section lists the criteria and the checks behind them. <a href="#fig-3-4">Figure 3.4</a> groups the selection criteria and the evidence behind each.



<a id="fig-3-4"></a>

![Selection criteria in groups, with due diligence evidence behind each](../../assets/diagrams/rendered/ch03-criteria.png)

*Figure 3.4: Selection criteria in groups, with due diligence evidence behind each*



<a id="sec_3_4_1"></a>

### 3.4.1 Fit Criteria

**Definition.** Fit criteria test whether a provider can host the enterprise’s workloads well.

**Purpose.** They ensure the provider can meet functional and technical needs.

**What it includes.** Services needed by planned workloads, including managed databases, containers, analytics and AI. Regions in the countries required, with enough zones. Support for the enterprise’s operating systems and software. Skills available in the enterprise and on the market. Integration with the enterprise’s identity and tools. Partner ecosystem in the enterprise’s countries.

**Why it is needed.** A cheap provider that cannot host key workloads causes exceptions and a second provider later. Fit is a threshold: providers that fail it are excluded, not scored lower.

<a id="sec_3_4_2"></a>

### 3.4.2 Commercial Criteria

**Definition.** Commercial criteria compare the total cost and the terms of each offer.

**Purpose.** They ensure the enterprise pays a fair price and keeps flexibility.

**What it includes.** Price for a representative bill of services, not a list price comparison. Discounts and commitments offered. Data transfer charges. Support costs. Payment terms. Contract clauses on price changes, audits and liability. <a href="ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a> covers contracts and commitments.

**Why it is needed.** List prices are similar among hyperscalers; real costs differ through discounts, transfer charges and support. Modelling a representative bill shows the real difference.

<a id="sec_3_4_3"></a>

### 3.4.3 Risk Criteria

**Definition.** Risk criteria assess how the provider affects the enterprise’s resilience, security, compliance and sovereignty.

**Purpose.** They make sure the provider fits the enterprise’s risk appetite.

**What it includes.** Track record of outages and how they were handled. Security certifications, such as <span data-source="iso-iec-27001">ISO/IEC 27001:2022</span>, <span data-source="iso-iec-27017">ISO/IEC 27017:2026</span> and <span data-source="iso-iec-27018">ISO/IEC 27018:2025</span>, and attestation reports. Answers to the <span data-source="cloud-security-alliance-cloud-controls-matrix">Cloud Controls Matrix</span> questionnaire. Jurisdiction of the provider and its parent. Sub-processors. Financial health. Commitments under the Digital Operational Resilience Act where the enterprise is a financial entity. <a href="ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">Chapter 18</a> covers third-party risk.

**Why it is needed.** Risk criteria are where providers differ most for regulated enterprises. They are also where marketing claims are least reliable, so evidence matters.

<a id="sec_3_4_4"></a>

### 3.4.4 Exit Criteria

**Definition.** Exit criteria assess how easily the enterprise could leave the provider.

**Purpose.** They price the cost of leaving into the decision to join.

**What it includes.** Export of data in open formats. Use of open interfaces and standards. Contract terms for exit assistance and data retrieval. Charges for leaving, which the EU <span data-source="eu-regulation-2023-2854">Data Act</span> limits for cloud switching and prohibits from 12 January 2027. Availability of equivalent services elsewhere. <a href="ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">Chapter 18</a> covers exit planning.

**Why it is needed.** Leaving costs are easy to ignore at selection and hard to change afterwards. Scoring them now gives the enterprise leverage while it still has it.

<a id="sec_3_4_5"></a>

### 3.4.5 Due Diligence

**Definition.** Due diligence gathers evidence for each criterion from documents, tests and references.

**Purpose.** It replaces claims with facts before the contract is signed.

**What it includes.** Certification reports and attestation documents under non-disclosure. Answers to a standard questionnaire. A proof of concept with representative workloads, run by the enterprise’s own engineers. Reference calls with similar customers. Review of service terms, data processing agreements and sub-processor lists by legal. Review of outage reports from the last three years.

**Why it is needed.** Providers answer questionnaires optimistically. Tests with the enterprise’s own workloads and engineers reveal gaps in services, limits and support that documents hide.

**Example.** In its selection, the retailer weighted fit 30 %, commercial 30 %, risk 25 % and exit 15 %. Each criterion needed evidence: a document, a test result or a reference call.

> [!WARNING]
>
> ### Common Pitfall
>
> Feature counting. The team scores providers by the number of services in each category. The winner has the most services but no region in two of the enterprise’s countries. Make fit a threshold and score only what the enterprise will use.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to weigh exit criteria in a provider selection.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Low weight, exit handled later | The provider will host non-critical workloads only | Simpler selection; exit costs may surprise |
> | Moderate weight with contract terms | Most workloads are important and regulation asks about exit | Balanced; needs legal work on exit clauses |
> | High weight, portability required | The enterprise expects to switch within the contract term | Strong position; may exclude the best-fitting provider |

*Developed as a case:* [Choosing the primary provider again and a three-year commitment without lock-in](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/provider-commitment/index.html).

<a id="sec-running-provider-selection"></a>

## 3.5 Running a Provider Selection

A provider selection is a project with phases, roles and a decision at the end. This section describes how to run one. <a href="#fig-3-5">Figure 3.5</a> sets out the phases of a selection up to the decision gate.



<a id="fig-3-5"></a>

![Phases of a provider selection, with the decision gate at the end](../../assets/diagrams/rendered/ch03-process.png)

*Figure 3.5: Phases of a provider selection, with the decision gate at the end*



<a id="sec_3_5_1"></a>

### 3.5.1 Requirements and Scope

**Definition.** The requirements of a provider selection state what the enterprise needs to buy, for which workloads and for how long.

**Purpose.** They fix the basis on which providers are compared.

**What it includes.** Workloads in scope with their sizes and growth. Regions and countries. Services needed now and in three years. Security, resilience and sovereignty requirements by tier. Expected spend and commitment appetite. Exit expectations. The requirements are approved by the design authority before providers are contacted.

**Why it is needed.** Selections that start without requirements end with the provider that presented best. Approved requirements also protect the team from late changes by stakeholders who prefer one provider.

<a id="sec_3_5_2"></a>

### 3.5.2 From Long List to Short List

**Definition.** The long list contains every provider that might meet the requirements; the short list contains the two to four that go to detailed evaluation.

**Purpose.** It focuses effort on realistic candidates.

**What it includes.** Long list from market knowledge and the threshold criteria: regions, services, certifications. Short list after a first questionnaire and a check against the thresholds. Incumbents are included, as a reference and a negotiating position.

**Why it is needed.** Detailed evaluation is expensive for both sides. A short list keeps it manageable and makes the competition real.

<a id="sec_3_5_3"></a>

### 3.5.3 Tests and Proofs of Concept

**Definition.** A proof of concept tests a provider with representative workloads, run by the enterprise’s engineers, before the decision.

**Purpose.** It checks claims against reality.

**What it includes.** Two or three representative workloads, such as a web application, a database and a batch job. Setup of a minimal landing zone with the enterprise’s identity. Tests of performance, operations, support responsiveness and cost reporting. A time box of four to six weeks. Results recorded against criteria.

**Why it is needed.** Tests reveal service limits, missing features in the enterprise’s regions and the real quality of support. They also show how the enterprise’s engineers find working with each provider, which matters for productivity for years.

<a id="sec_3_5_4"></a>

### 3.5.4 Negotiation

**Definition.** Negotiation agrees prices, commitments and contract terms with the chosen candidates.

**Purpose.** It turns a technical preference into a sound contract.

**What it includes.** Negotiation with at least two candidates in parallel until the end. Price for the representative bill. Commitments matched to the migration plan. Terms on exit assistance, data location, audit rights, notice of changes and liability. Procurement and legal lead, with architects in the room. <a href="ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a> covers contract terms.

**Why it is needed.** The enterprise’s leverage is highest before signing. Negotiating with one candidate only, or after announcing the winner, gives that leverage away.

<a id="sec_3_5_5"></a>

### 3.5.5 The Decision

**Definition.** The decision chooses the provider or providers, records the reasons and sets the conditions for the next review.

**Purpose.** It closes the selection with a clear, defensible result.

**What it includes.** Scores against criteria with evidence. Risks accepted and how they are treated. Negotiated terms. A recommendation approved by the strategy owner and, for large commitments, the board. A decision record that states when the choice will be reviewed, usually at the next renewal.

**Why it is needed.** A recorded decision protects the enterprise against revisiting the choice every time a salesperson calls. It also tells the next selection team what was decided and why.

**Example.** The retailer’s selection took 14 weeks from requirements to signature. It ran proofs of concept with three representative workloads on each short-listed provider.

> [!WARNING]
>
> ### Common Pitfall
>
> Selection after the decision. Executives meet one provider at a conference and agree to a deal. The selection that follows is a formality, and the enterprise signs without exit terms or a real price comparison. Keep at least two candidates in the process until the contract is signed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide whether to run a competitive selection at renewal of a primary cloud contract.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Renew directly | The relationship works, the enterprise is mid-migration, and the price is benchmarked | Fast; weaker negotiating position |
> | Competitive selection with the incumbent | Terms or prices have drifted, or the board asks for assurance | Better terms and a documented decision; 3-4 months of effort |
> | Selection with intent to switch | The incumbent fails fit or risk criteria | Opens real change; migration cost and disruption |

*Developed as a case:* [Choosing the primary provider again and a three-year commitment without lock-in](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/provider-commitment/index.html).

<a id="sec-choosing-primary-provider-again"></a>

## 3.6 Worked Example — Choosing the Primary Provider Again after Five Years

**Context and constraints.** The retailer had chosen its primary cloud provider five years earlier for a web shop project, without a formal selection. Its three-year commitment ended in year 1. The board’s risk committee asked whether the provider was still the right choice for 75 % of the estate. The infrastructure strategy (<a href="ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">Chapter 1</a>) set the posture: one primary provider with exit plans. The data centre exit was under way, and switching would delay it.

**Requirements.** Regions in at least two EU countries with three zones each. Managed Kubernetes, managed relational databases, object storage with immutability, and an AI model catalogue. Integration with the retailer’s workforce identity. Exit assistance and data export for important services. Annual spend expected to rise from about 11 to about 19 million euros over three years.

**Short list.** The incumbent hyperscaler, a second hyperscaler and a European provider. The European provider failed the threshold for managed services needed by the order platform, but stayed in the process for the recovery and analytics scenarios.

<a id="tbl-3-3"></a>



Table 3.3: The retailer’s provider evaluation

| Criterion (weight) | Incumbent | Second hyperscaler | European provider |
|:---|:---|:---|:---|
| Fit (30 %) | Strong; skills in place | Strong; skills to build | Partial; fewer managed services |
| Commercial (30 %) | Good after negotiation | Good, with migration credits | Best for standard compute |
| Risk (25 %) | Good; two outages in three years explained | Good | Good; EU jurisdiction |
| Exit (15 %) | Improved by new clauses | Similar | Strong; open-source services |



**Decision.** The retailer stayed with the incumbent. The competition improved the offer. Effective rates fell by about 22 % for the same usage. The commitment matched the migration plan, with the right to shift amounts between services. The provider agreed to twelve months of exit assistance and at least twelve months’ notice of service retirements. The European provider was kept on file for a later decision on the recovery vault. <a href="#fig-3-6">Figure 3.6</a> follows the year-0 selection, from the competition to the nearly unused commitment.



<a id="fig-3-6"></a>

![The selection of year 0: the competition improved the incumbent’s terms, and the commitment almost went unused. Dashed arrows: the failure path and its fix](../../assets/diagrams/rendered/ch03-selection.png)

*Figure 3.6: The selection of year 0: the competition improved the incumbent’s terms, and the commitment almost went unused. Dashed arrows: the failure path and its fix*



**Failure scenario.** The commitment was sized to the migration plan, which had wave three starting in month 9 and spend rising through year 1. Wave three slipped by five months because the new store network reached most stores later than the wave needed (Chapters <a href="ch10-enterprise-network-strategy.md#sec-enterprise-network-strategy">10</a> and <a href="ch11-wide-area-networking.md#sec-wide-area-networking">11</a>). Year 1 use fell about 0.9 million euros short of the minimum, as <a href="ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a> describes. Without a clause to move unused commitment into the next year, that amount would have been lost. The negotiators had insisted on that clause only because a proof of concept had already taken two weeks longer than planned.

**Outcome.** The selection took 14 weeks and cost about 380,000 euros in internal time and advice. The board accepted the result with the exit plans of <a href="ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">Chapter 18</a> as a condition. The next selection is due before the following renewal, three years later.

> [!NOTE]
>
> ### Review Checklist — Sourcing Models and Provider Selection
>
> - □ The market is known by kind of provider, including regional and sovereign offerings.
> - □ SaaS suppliers are asked where they host, and the answer feeds concentration analysis.
> - □ Each sourcing model has a target share in the strategy.
> - □ The provider posture is chosen by tier and recorded with its reasons.
> - □ Selection criteria cover fit, commercial terms, risk and exit, with fit as a threshold.
> - □ Every score is backed by evidence from documents, tests or references.
> - □ Proofs of concept use the enterprise’s own engineers and workloads.
> - □ At least two candidates stay in negotiation until signature.
> - □ The decision record states when the choice will be reviewed.

*Developed as a case:* [Choosing the primary provider again and a three-year commitment without lock-in](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/provider-commitment/index.html).

<a id="sec_3_7"></a>

## 3.7 Chapter Review

<a id="sec_3_7_1"></a>

### 3.7.1 Key Takeaways

- The cloud market has global hyperscalers, regional providers, sovereign offerings and specialists, each fitting different needs.
- Sourcing models range from owned data centres to colocation, managed services, private and public cloud; the strategy sets a target mix.
- Most enterprises do best with a primary provider, tested exit plans and a few approved specialists.
- Active multi-cloud is costly and belongs only to the few services whose risk appetite demands it.
- Selections score fit, commercial terms, risk and exit with evidence, and test with real workloads.
- Competition improves terms even when the incumbent wins; commitments need flexibility clauses.

<a id="sec_3_7_2"></a>

### 3.7.2 Review Questions

1.  Which of your SaaS suppliers run on the same provider and region as your own workloads?
2.  Is your current provider posture the result of a decision or of history?
3.  How would you weigh exit criteria for your next cloud renewal, and why?
4.  What evidence would convince you that a sovereign offering is independent enough for your needs?
5.  When does your primary cloud contract next renew, and when must a selection start to influence it?

<a id="sec_3_8"></a>

## 3.8 Further Reading

- *Enterprise Architecture Handbook*, Chapter 14 (Cloud and Platform Strategy), Section 14.3 on multi-cloud, sovereignty and exit.
- *Security Architecture Handbook*, [Chapter 19](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem) (Third-Party and Ecosystem Security): assessing suppliers.
- <span data-source="cloud-security-alliance-cloud-controls-matrix">Cloud Controls Matrix</span> and its questionnaire: a common basis for provider due diligence.
- <span data-source="iso-iec-27017">ISO/IEC 27017:2026</span>, *Information Security, Cybersecurity and Privacy Protection — Information Security Controls Based on ISO/IEC 27002 for Cloud Services*.
- <span data-source="iso-iec-27018">ISO/IEC 27018:2025</span>, *Code of Practice for Protection of PII in Public Clouds Acting as PII Processors*.

---

← [2. Knowing the Infrastructure Estate](ch02-knowing-the-infrastructure-estate.md) · [Contents](../../README.md) · [4. Business Cases, Contracts and Licensing](ch04-business-cases-contracts-and-licensing.md) →
