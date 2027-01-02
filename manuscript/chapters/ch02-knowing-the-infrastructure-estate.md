← [1. Cloud and Infrastructure Strategy Foundations](ch01-cloud-and-infrastructure-strategy-foundations.md) · [Contents](../../README.md) · [3. Sourcing Models and Provider Selection](ch03-sourcing-models-and-provider-selection.md) →

<a id="sec-knowing-infrastructure-estate"></a>

# 2. Knowing the Infrastructure Estate

No strategy can be better than what it knows about the estate it governs. Most enterprises know roughly how many data centres they run and which cloud provider they use. Few can say how many servers they have, who owns each one, which contracts pay for them, and what breaks if one is switched off. That knowledge is spread across spreadsheets, cloud consoles, procurement systems and the memory of a few engineers. This chapter covers the inventory of sites, hosts and services and the contracts and licences behind them. It then covers dependencies, age and support status, and the work of keeping the inventory true. It closes with the retailer finding 1,900 instances and their owners.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A data centre exit, migration programme or provider selection needs a baseline of what exists.
> - Audits or regulators ask for a register of information assets and their suppliers.
> - Costs rise and nobody can say which systems cause them.
> - Outages reveal dependencies that nobody had recorded.
> - An acquisition brings an estate that must be understood before it is integrated.

> [!TIP]
>
> ### Key Takeaway
>
> An infrastructure inventory records what runs where, who owns it, what it costs, what depends on it and when its support ends. Discovery tools find most of it automatically; owners, purposes and contracts still need people. An inventory is only true if it is updated by the same processes that change the estate.

<a id="sec-inventory-sites-hosts-services"></a>

## 2.1 Inventory of Sites, Hosts and Services

An inventory starts with the physical and logical places where workloads run. This section describes what to record and how to collect it. <a href="#fig-2-1">Figure 2.1</a> stacks the inventory layers from sites up to services, each with an owner.



<a id="fig-2-1"></a>

![The inventory as layers, from sites to services, each linked to an owner](../../assets/diagrams/rendered/ch02-layers.png)

*Figure 2.1: The inventory as layers, from sites to services, each linked to an owner*



<a id="sec_2_1_1"></a>

### 2.1.1 Sites and Locations

**Definition.** A site record describes a physical or virtual location where infrastructure runs, such as a data centre, colocation hall, cloud region or store.

**Purpose.** It anchors every other record in a place with known risks, contracts and connectivity.

**What it includes.** Name, type and address or region. Operator and contract. Power and cooling capacity for owned and rented halls. Resilience features such as dual power feeds or zones. Network connections and their carriers. Jurisdiction, for sovereignty questions. Number of hosts and services on the site. For cloud, each region in use counts as a site, with the accounts and subscriptions that use it.

**Why it is needed.** Site records answer questions that matter to the strategy: what is lost if this site fails, what must move before this lease ends, and where personal data physically sits. They are also the first thing regulators ask about in resilience and outsourcing reviews.

<a id="sec_2_1_2"></a>

### 2.1.2 Hosts and Instances

**Definition.** A host record describes a unit of compute: a physical server, a virtual machine, a cloud instance or a node of a cluster.

**Purpose.** It is the most numerous record in the inventory and the base for counting, costing and patching.

**What it includes.** Identifier, site and platform. Operating system and version. Size in processors, memory and storage. Status: running, stopped, retired. Owner and application. Creation date and last change. For cloud, the account, tags and instance type. Hosts are best collected by discovery from hypervisors, cloud APIs and management agents, not typed in by hand.

**Why it is needed.** Host counts drive licences, support costs, patching effort and migration plans. A host without an owner is a cost and a security risk. Discovery shows hosts that people forgot, which are often the ones that cause incidents.

<a id="sec_2_1_3"></a>

### 2.1.3 Platforms and Shared Services

**Definition.** A platform record describes a shared infrastructure service used by many applications, such as a cluster, directory or backup system.

**Purpose.** It shows where many applications share one failure point, one contract or one upgrade.

**What it includes.** Name, type, version and support status. Site or sites. Capacity and use. Owner team. Applications that depend on it. Contracts and licences. Recovery tier. Platforms are fewer than hosts but more important: one directory or one storage array can carry half of the estate.

**Why it is needed.** Platform records reveal concentration inside the enterprise’s own estate, not only on providers. Strategies that only count servers miss the one storage system or identity service whose loss stops everything.

<a id="sec_2_1_4"></a>

### 2.1.4 Business Services and Applications

**Definition.** The service layer of the inventory links infrastructure to the applications and business services it supports.

**Purpose.** It lets the strategy talk about infrastructure in terms the business understands: which service stops if this fails.

**What it includes.** Each application record lists the hosts and platforms it runs on. Each business service lists the applications it needs. The application portfolio is usually held by enterprise architecture (the *Enterprise Architecture Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch11-application-portfolio-management.md#sec-application-portfolio-management)). The infrastructure inventory links to it by a shared identifier, not by copying it.

**Why it is needed.** Without this link, infrastructure is just a list of machines. With it, the enterprise can say which important business services depend on the data centre it plans to close. It can then plan the order of migration.

<a id="sec_2_1_5"></a>

### 2.1.5 Edge and Store Assets

**Definition.** Edge asset records describe the infrastructure at sites outside data centres, such as stores, warehouses, plants and offices.

**Purpose.** They bring hundreds of small sites into the same view as the data centres.

**What it includes.** Per site: servers or appliances, network devices and Wi-Fi access points. Payment terminals, printers and scanners managed by technology. The uplinks to the wide-area network. Standard kits are recorded once as a template, with deviations per site. Store management systems, network controllers and endpoint management tools usually hold the data. Each site links to the business unit that runs it.

**Why it is needed.** Edge sites are often the largest part of the estate by device count and the least documented. A store outage stops sales as surely as a data centre outage, but over a smaller area and more often. Planning a kit refresh or a network replacement needs the same baseline as a data centre exit.

<a id="sec_2_1_6"></a>

### 2.1.6 Collecting the Inventory

**Definition.** Collecting the inventory is the combination of automatic discovery, imports from management systems and interviews that produces the first complete picture.

**Purpose.** It turns scattered knowledge into one data set that the strategy can use.

**What it includes.** Discovery from hypervisor managers, cloud asset APIs, network scans and endpoint agents finds most hosts. Imports from procurement, finance and the configuration management database add contracts and owners. Interviews with teams fill purposes and dependencies. Results are reconciled: one host found by three sources must become one record. The first full inventory usually takes six to twelve weeks for a mid-size enterprise.

<a id="tbl-2-1"></a>



Table 2.1: Market examples of infrastructure inventory and discovery tools (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Cloud-native inventories | <span data-product="aws-config">AWS Config</span>, <span data-product="azure-resource-graph">Azure Resource Graph</span>, <span data-product="google-cloud-asset-inventory">Google Cloud Asset Inventory</span> | Free or low cost; one provider each; no on-premises view |
| IT asset and discovery suites | <span data-product="flexera-one">Flexera One</span>, <span data-product="lansweeper">Lansweeper</span>, <span data-product="servicenow-discovery">ServiceNow Discovery</span> | Many sources and licence data; licence cost; needs integration work |
| Open-source asset and infrastructure records | <span data-product="glpi">GLPI</span>, <span data-product="netbox">NetBox</span> | Free to run; NetBox is strong on networks and racks, GLPI on assets and tickets |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** Each source alone is incomplete. Discovery misses owners and purposes; interviews miss forgotten machines; finance misses anything paid on a credit card. Reconciling them is the only way to a picture good enough for strategic decisions.

**Example.** The retailer’s first discovery found about 1,900 instances: 980 virtual machines in two of its three data centre halls (B and C), 210 physical servers, 450 cloud instances and 260 servers in stores. The configuration management database had listed 1,540.

> [!WARNING]
>
> ### Common Pitfall
>
> Counting only what the CMDB knows. The strategy uses the configuration management database as its inventory, but the database was filled by hand and missed cloud instances created outside the process. The migration plan underestimates the work by a fifth. Start from discovery and reconcile the database against it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to build the first inventory.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Discovery tools plus interviews | The estate spans data centres and clouds and records are poor | Complete and current; takes weeks and some tool cost |
> | Existing CMDB, corrected by teams | The CMDB is maintained by a working change process | Fast; inherits its gaps |
> | Cloud-native inventories only | Nearly everything already runs in one cloud | Cheap and accurate there; blind to stores, devices and on-premises |

<a id="sec-contracts-licences-commitments"></a>

## 2.2 Contracts, Licences and Commitments

Infrastructure is paid for through contracts that outlive many technical decisions. This section explains how to record them so that the strategy can see what it is bound to. <a href="#fig-2-2">Figure 2.2</a> links each contract to the assets it pays for and to its constraining dates.



<a id="fig-2-2"></a>

![Contracts link to the assets they pay for and to the dates that constrain the strategy](../../assets/diagrams/rendered/ch02-contracts.png)

*Figure 2.2: Contracts link to the assets they pay for and to the dates that constrain the strategy*



<a id="sec_2_2_1"></a>

### 2.2.1 The Contract Register

**Definition.** The infrastructure contract register lists every contract that pays for infrastructure, with its supplier, scope, value and dates.

**Purpose.** It shows what the enterprise is committed to and when it can change.

**What it includes.** Supplier and contract reference. Scope: which sites, services or assets. Annual value and remaining commitment. Start, renewal and end dates. Notice period. Termination rights and fees. Owner in procurement and in technology. Data centre leases, colocation, cloud agreements, network circuits, managed services, hardware support and software licences all belong here.

**Why it is needed.** Contract dates are often the real constraints of an infrastructure strategy. A data centre exit that misses a lease notice date costs another five years of rent. The register makes these dates visible to those who plan.

<a id="sec_2_2_2"></a>

### 2.2.2 Licences

**Definition.** An infrastructure licence record describes a right to use infrastructure software, with its licence metric and quantity.

**Purpose.** It shows what the enterprise may run, what it pays, and how changes in the estate change the bill.

**What it includes.** Product, edition and licence metric, such as per processor core, per host or per user. Quantity owned and quantity in use. Support and renewal dates. Rights to use the licence in a public cloud, often called bring-your-own-licence or licence mobility. Audit history. <a href="ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a> covers licensing in the cloud in detail.

**Why it is needed.** Licence metrics can turn a technical change into a financial shock. Moving a database from a large host to many small cloud instances can multiply its cost if the licence counts cores in a different way. Recording metrics lets the strategy see these effects before migrations start.

<a id="sec_2_2_3"></a>

### 2.2.3 Cloud Commitments

**Definition.** A cloud commitment record describes an agreement to spend an amount or use a capacity in exchange for lower prices.

**Purpose.** It shows how much flexibility the enterprise has already sold.

**What it includes.** Type, such as a spend commitment, reserved capacity or savings plan. Amount, term and remaining balance. Scope: which accounts, regions and services it covers. Use rate. Expiry dates. Marketplace purchases that count against the commitment. <a href="ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a> describes how to negotiate them.

**Why it is needed.** Commitments lower prices but bind the enterprise to a provider and sometimes to a region or service. Unused commitments are pure waste. A strategy that plans to move workloads must know which commitments it would leave unused.

<a id="sec_2_2_4"></a>

### 2.2.4 Hidden Costs

**Definition.** Hidden infrastructure costs are infrastructure expenses that appear outside infrastructure budgets, such as cloud services paid by card.

**Purpose.** Finding them completes the cost baseline and often reveals unmanaged risk.

**What it includes.** Credit card and expense claims for cloud services. Hosting paid by marketing or business units. Power and cooling charged to facilities. Network charges in store budgets. Software as a service that includes hosting. Finance data, card statements and network traffic to cloud providers help find them.

**Why it is needed.** Hidden costs distort business cases. A cloud migration that claims savings against a data centre budget may forget that facilities pay the power bill. Hidden cloud accounts also hold data outside the controls of the landing zone.

<a id="sec_2_2_5"></a>

### 2.2.5 Commitments as Constraints

**Definition.** Treating commitments as constraints means listing every contract term that limits a strategic decision, with its end date and exit cost.

**Purpose.** It makes the cost of changing direction explicit.

**What it includes.** A constraints table derived from the register: lease ends, notice dates, minimum spends, exclusivity clauses, early termination fees. Each line names the decisions it affects, such as data centre exit or provider change. The table is reviewed with procurement before every strategy revision.

**Why it is needed.** Strategies fail when they promise changes that contracts forbid. Showing the cost of breaking a contract also lets the board decide whether paying it is worth an earlier change.

**Example.** The retailer’s register listed 63 infrastructure contracts worth about 34 million euros a year. The primary data centre lease required 18 months’ notice. The wide-area network contract for stores ran to the end of year 2 with a fee of about 1.2 million euros for early exit.

> [!WARNING]
>
> ### Common Pitfall
>
> Contracts held only by procurement. Technology plans a data centre exit for year 3, unaware that the lease renews automatically unless notice is given 18 months earlier. The notice date passes and the enterprise pays rent for five more years. Put key contract dates in the roadmap and assign an owner to each.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where infrastructure contracts are recorded.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In the procurement system, linked to the inventory | Procurement runs a contract system with good data | One source; needs a shared identifier and discipline |
> | In the infrastructure inventory | Procurement data is poor or hard to reach | Close to the assets; duplicates procurement work |
> | In both, reconciled quarterly | Both systems are needed for different purposes | Complete; effort to keep them consistent |

<a id="sec-dependencies-data-flows"></a>

## 2.3 Dependencies and Data Flows

What depends on what decides the order of every migration and the impact of every failure. This section covers how to find and record infrastructure dependencies. <a href="#fig-2-3">Figure 2.3</a> shows the sources that reveal dependencies and the cross-check between them.



<a id="fig-2-3"></a>

![Dependencies are found from several sources and checked against each other](../../assets/diagrams/rendered/ch02-deps.png)

*Figure 2.3: Dependencies are found from several sources and checked against each other*



<a id="sec_2_3_1"></a>

### 2.3.1 Kinds of Dependency

**Definition.** An infrastructure dependency is a relation in which one component needs another to work, such as an application needing a database.

**Purpose.** Knowing the kinds of dependency tells the inventory what to look for.

**What it includes.** Runtime calls between applications. Data dependencies, such as a nightly file transfer. Platform dependencies on directories, DNS, time servers, storage and backup. Network dependencies on links, firewalls and load balancers. Human dependencies, such as an operator who restarts a job each morning. Each dependency has a direction, a frequency and a criticality.

**Why it is needed.** Migrations break hidden dependencies. A system moved to the cloud may still need a file share in the data centre, adding latency or failing outright. The kinds above are where hidden dependencies usually sit.

<a id="sec_2_3_2"></a>

### 2.3.2 Finding Dependencies from Flows

**Definition.** Finding dependencies from flows uses network traffic records to see which hosts talk to which, on which ports and how often.

**Purpose.** It finds dependencies that nobody documented.

**What it includes.** Flow records from switches, firewalls and cloud virtual networks. Agents on hosts that record connections. A collection period long enough to see monthly and quarterly jobs, usually 30 to 90 days. Results are grouped by application and reviewed with owners, who explain unexpected flows.

**Why it is needed.** Documentation records what people remember. Flows record what actually happens. Month-end and year-end jobs are the classic hidden dependency; a short collection window misses them.

<a id="sec_2_3_3"></a>

### 2.3.3 Grouping for Migration

**Definition.** Grouping for migration uses dependencies to form sets of applications and infrastructure that should move together.

**Purpose.** It avoids moving one side of a chatty dependency and leaving the other behind.

**What it includes.** Applications with frequent, latency-sensitive calls form a group. Shared databases tie their users together. Groups are sized to fit a migration wave (<a href="ch09-migration-and-modernization-portfolio.md#sec-migration-modernization-portfolio">Chapter 9</a>). Where a group is too large, the dependency is broken first, for example by placing an interface in front of a shared database. The *Enterprise Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api), describes such interfaces.

**Why it is needed.** Moving dependent systems apart creates latency, data transfer charges and new failure modes. Groups based on measured dependencies keep these effects small.

<a id="sec_2_3_4"></a>

### 2.3.4 Shared Infrastructure Dependencies

**Definition.** Shared infrastructure dependencies are the platforms that almost every system needs, such as identity, DNS, time, certificates, backup and monitoring.

**Purpose.** They must be available in every place where workloads run, or each migration will reach back to the old site.

**What it includes.** A list of shared services with the sites where they are offered today and in the target state. A plan to provide each one in the cloud and at the edge before workloads arrive there. Tests that confirm migrated workloads no longer use the old instances.

**Why it is needed.** Data centre exits stall when the last directory server or DNS resolver cannot move, because everything still points to it. Planning shared services first removes that blocker.

<a id="sec_2_3_5"></a>

### 2.3.5 Recording Dependencies

**Definition.** Recording dependencies stores them in a form that tools and people can query, usually in the configuration management database or an architecture repository.

**Purpose.** It makes the map reusable for incident analysis, change review and resilience planning.

**What it includes.** Each dependency links two records by identifier, with direction, type and criticality. Discovered flows update the map automatically; reviewed dependencies carry the owner’s confirmation. Views show one application’s neighbours, one platform’s users and the paths from a business service to its infrastructure.

**Why it is needed.** A dependency map drawn once for a migration is lost when the project ends. One stored with the inventory serves change, incident and resilience work for years.

**Example.** The retailer collected network flows for 60 days in halls B and C, not in hall A. They revealed 214 dependencies not in any document, including a payment reconciliation job that read a file share every night.

> [!WARNING]
>
> ### Common Pitfall
>
> A short flow window. The team collects flows for one week and groups applications for migration. At month end, the finance close fails because a reporting job in the cloud cannot reach a database left in the data centre. Collect flows for at least one full month, and ask owners about quarterly and yearly jobs.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how dependencies are discovered.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Network flows and host agents | The estate is large and documentation is poor | Finds hidden dependencies; needs tools and review time |
> | Documentation and interviews | The estate is small or well documented | Cheap; misses forgotten jobs |
> | Both, with flows checked against documents | A migration or resilience programme depends on the map | Most complete; most effort |

<a id="sec-age-support-debt"></a>

## 2.4 Age, Support and Technical Debt

Every component of the estate ages, and each has a date after which its maker stops supporting it. This section shows how to record that and turn it into strategic choices. <a href="#fig-2-4">Figure 2.4</a> shows the support stages of a component and where the plan must act.



<a id="fig-2-4"></a>

![Each component moves through support stages, and the strategy plans before the last one](../../assets/diagrams/rendered/ch02-lifecycle.png)

*Figure 2.4: Each component moves through support stages, and the strategy plans before the last one*



<a id="sec_2_4_1"></a>

### 2.4.1 Support Status

**Definition.** Support status records whether the maker of a component still provides fixes, security patches and help for the version in use.

**Purpose.** It shows which parts of the estate are becoming risks that only a change can remove.

**What it includes.** Product, version and current support phase. Dates of end of mainstream support and end of extended support. Paid extended support options and their cost. Security fixes available or not. Support status is collected for operating systems, hypervisors, databases, firmware, network devices and storage arrays. Makers publish their lifecycle policies; the inventory compares versions in use against them.

**Why it is needed.** Unsupported components cannot be patched against new vulnerabilities. Regulators and auditors treat them as findings. Planning replacements before end of support costs far less than emergency upgrades after an incident.

<a id="sec_2_4_2"></a>

### 2.4.2 Hardware Age

**Definition.** Hardware age records when each physical asset was bought and when it is due for replacement.

**Purpose.** It plans refresh spending and shows where failures will become more frequent.

**What it includes.** Purchase date, warranty end and planned refresh date for servers, storage, network devices and store equipment. Failure rates by age. Refresh cycles vary: four to seven years for servers, five to eight for network devices, three to five for end-user devices. <a href="ch20-infrastructure-standards-and-lifecycle.md#sec-infrastructure-standards-lifecycle">Chapter 20</a> covers hardware standards and refresh.

**Why it is needed.** Old hardware fails more often and costs more to support. It also holds back software upgrades. Knowing its age lets the strategy decide whether to refresh in place or move the workload elsewhere.

<a id="sec_2_4_3"></a>

### 2.4.3 Infrastructure Technical Debt

**Definition.** Infrastructure technical debt is the accumulated cost of past shortcuts and delays in the estate, such as manual configurations, unsupported versions and undocumented exceptions.

**Purpose.** It makes the hidden cost of the current estate visible, so that it can be paid down deliberately.

**What it includes.** Typical items are servers configured by hand and firewall rules nobody understands. Others are unsupported versions, single points of failure and scripts that only one person can run. Each item has an estimate of risk and of the effort to remove it. <a href="ch13-addressing-naming-and-network-standards.md#sec-addressing-naming-standards">Chapter 13</a> of the *Enterprise Architecture Handbook* describes portfolio-level technical debt ([Chapter 13](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards)).

**Why it is needed.** Debt grows quietly until it limits change: a migration cannot start because a server’s configuration is unknown. A register with estimates lets the strategy decide which debt to pay and which to retire with the system.

<a id="sec_2_4_4"></a>

### 2.4.4 Version Sprawl

**Definition.** Version sprawl is the number of different versions of the same product running in the estate.

**Purpose.** It measures complexity that makes patching, support and skills more expensive.

**What it includes.** Count of versions per product: operating systems, databases, hypervisors, middleware. Count of hosts per version. A target number of versions, often two per product: current and previous. Reducing sprawl is part of the standards work in <a href="ch20-infrastructure-standards-and-lifecycle.md#sec-infrastructure-standards-lifecycle">Chapter 20</a>.

**Why it is needed.** Each version needs its own patches, tests and knowledge. Sprawl turns a small fix into many projects. It is also a good indicator of how well past standards were followed.

<a id="sec_2_4_5"></a>

### 2.4.5 Prioritizing Obsolescence

**Definition.** Prioritizing obsolescence ranks unsupported or ageing components by the risk they carry and the business services they support.

**Purpose.** It focuses limited funds on the replacements that matter most.

**What it includes.** A score combining support status, exposure to networks, data sensitivity and the importance of the services that depend on the component. Components that will be retired by a planned migration within the support gap may need only extended support. Components that will stay must be upgraded. The ranking feeds the roadmap.

**Why it is needed.** Not every unsupported server deserves an upgrade. Some will leave with the data centre. A ranked list keeps money away from systems about to be retired and toward systems that will stay.

**Example.** The retailer found 23 database versions across 9 products, matching the enterprise architecture findings ([Chapter 13](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards)). It also found 118 servers on operating systems past the end of extended support, 74 of them in the data centre to be closed.

> [!WARNING]
>
> ### Common Pitfall
>
> Upgrading what will be retired. The team upgrades every unsupported server in the data centre to a supported version, then migrates half of them to managed services six months later. The upgrade money was wasted. Rank obsolescence against the migration plan first.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what to do with unsupported systems in a data centre to be closed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Buy extended support until migration | Migration is planned within the extended support period | Lowest cost; depends on the migration date holding |
> | Upgrade in place | The system will stay for years or migration is uncertain | Removes the risk; money spent on a platform being left |
> | Isolate and accept | Neither upgrade nor support is possible and migration is near | Cheap; needs network isolation and an accepted risk |

<a id="sec-keeping-inventory-true"></a>

## 2.5 Keeping the Inventory True

An inventory that is correct on one day becomes wrong within weeks unless it is part of how the estate changes. This section describes how to keep it current. <a href="#fig-2-5">Figure 2.5</a> shows the change processes that keep the inventory up to date.



<a id="fig-2-5"></a>

![The inventory stays true when the processes that change the estate also update it](../../assets/diagrams/rendered/ch02-loop.png)

*Figure 2.5: The inventory stays true when the processes that change the estate also update it*



<a id="sec_2_5_1"></a>

### 2.5.1 Updating Through Change

**Definition.** Updating through change means that every process that creates, changes or removes infrastructure also updates the inventory.

**Purpose.** It keeps the inventory current without a separate effort to maintain it.

**What it includes.** Infrastructure created from code writes its records through the pipeline. Cloud accounts are created through account vending (<a href="ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">Chapter 16</a>), which registers owner and cost centre. Change tickets for manual work update the configuration management database. Retirements close records and release licences. Tags on cloud resources carry owner, application and environment.

**Why it is needed.** Inventories maintained by a separate team after the fact always lag. When the change itself writes the record, the inventory is as current as the estate.

<a id="sec_2_5_2"></a>

### 2.5.2 Reconciliation

**Definition.** Reconciliation compares the inventory with what discovery finds and flags the differences.

**Purpose.** It catches changes that bypassed the normal processes.

**What it includes.** Scheduled comparison of discovered hosts and resources with inventory records. Differences fall into three kinds: in the estate but not in the inventory, in the inventory but not found, and found with different attributes. Each difference becomes a task for its owner. The rate of differences is a measure of inventory quality.

**Why it is needed.** Some changes will always bypass the process: an emergency fix, a test machine, a resource created in a console. Reconciliation finds them before they become surprises in an audit or an outage.

<a id="sec_2_5_3"></a>

### 2.5.3 Tagging Standards

**Definition.** A tagging standard defines the labels that every cloud resource and, where possible, every on-premises asset must carry.

**Purpose.** It makes ownership, cost and purpose readable by machines.

**What it includes.** Mandatory tags such as owner, application, cost centre, environment and data classification. Allowed values from controlled lists. Enforcement by policy at creation time (<a href="ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">Chapter 16</a>). Reports of coverage by account and team. The retailer’s enterprise architecture programme raised tagging coverage from 58 % to 96 % ([Chapter 14](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy)).

**Why it is needed.** Without tags, cloud costs cannot be shown to owners and orphan resources cannot be found. Tags enforced at creation are far cheaper than tags added later by hand.

<a id="sec_2_5_4"></a>

### 2.5.4 Ownership

**Definition.** Ownership assigns each record in the inventory to a person or team accountable for it.

**Purpose.** It gives every asset someone who answers for its cost, security and lifecycle.

**What it includes.** An owner team for each host, platform and site. An owner for each contract in technology and in procurement. Rules for assets without owners: notice, then shutdown, then deletion. Owners confirm their records periodically, such as twice a year.

**Why it is needed.** Assets without owners are the ones that stay unpatched and keep costing money after their purpose ended. A rule that unowned assets are switched off makes ownership real.

<a id="sec_2_5_5"></a>

### 2.5.5 Measuring Inventory Quality

**Definition.** Measuring inventory quality tracks how complete and correct the inventory is.

**Purpose.** It shows whether the inventory can be trusted for strategic decisions.

**What it includes.** Share of discovered assets with a matching record. Share of records with owner, application and cost centre filled. Age of the last confirmation. Number of differences found by reconciliation per month. Targets such as 98 % match and 95 % ownership.

**Why it is needed.** Decisions based on a poor inventory are poor decisions. Measures show when the inventory is good enough and where it is not.

<a id="sec_2_5_6"></a>

### 2.5.6 Inventories for Regulators and Auditors

**Definition.** A regulatory inventory view is the extract of the infrastructure inventory that a regulator or auditor asks to see.

**Purpose.** It answers resilience and outsourcing questions from the same data the strategy uses, instead of a separate spreadsheet.

**What it includes.** Operational resilience rules ask for the assets and third parties behind each important business service. The <span data-source="eu-regulation-2022-2554">Digital Operational Resilience Act</span> asks financial entities for a register of information on all contractual arrangements with ICT third-party providers. <span data-source="eu-directive-2022-2555">NIS2</span> asks essential and important entities to manage assets as part of their risk measures. <span data-source="iso-iec-27001">ISO/IEC 27001:2022</span> asks for an inventory of information and associated assets. Each view is a query on the inventory, with the owners and dates it needs.

**Why it is needed.** When each request is answered by hand, answers differ and effort repeats every year. Built as views, they stay consistent and cost little. They also show regulators that the enterprise knows its estate, which shortens reviews.

**Example.** After the first discovery, the retailer found 71 instances with no owner. It gave owners 30 days to claim them. Owners claimed 49; the rest were switched off, and three of those were found to be needed and restarted within a day.

> [!WARNING]
>
> ### Common Pitfall
>
> A one-time inventory. A consulting firm produces a detailed inventory for a migration business case. The project starts six months later and finds a fifth of the records wrong. Make the inventory part of the change process, and reconcile it continuously.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to handle assets that nobody claims.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Switch off after notice | Discovery is reliable and owners had a clear deadline | Removes waste and risk; occasional restart of a needed asset |
> | Keep and flag | The asset might support a critical process nobody knows | Safe; waste and risk continue |
> | Assign to the platform team by default | The platform team can investigate and decide | Clear accountability; adds work to one team |

<a id="sec-finding-1900-instances"></a>

## 2.6 Worked Example — Finding 1,900 Instances and Who Owns Them

**Context and constraints.** The infrastructure strategy (<a href="ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">Chapter 1</a>) needed a baseline before the board meeting. The configuration management database listed 1,540 instances, but the head of cloud platform doubted its numbers. Three groups held the facts: data centre operations, the cloud platform team and store technology. Ten weeks were available.

**Approach.** The team combined four sources: hypervisor managers in halls B and C, the cloud provider’s asset inventory, the store management system and the configuration management database. It collected network flows for 60 days. Procurement supplied the contract register. Each application owner reviewed the hosts linked to their applications.

<a id="tbl-2-2"></a>



Table 2.2: Sources of the retailer’s infrastructure inventory

| Source | Instances found | Notes |
|:---|:---|:---|
| Data centre hypervisors | 980 | Two clusters per hall |
| Physical servers by network scan | 210 | Mostly databases and old appliances |
| Cloud asset inventory | 450 | 31 accounts at the time |
| Store management system | 260 | One or two per store |
| Total | 1,900 | CMDB had listed 1,540 |



**Findings.** About 360 instances were missing from the configuration management database, most of them cloud instances created by teams. 71 instances had no owner. 118 servers ran operating systems past the end of extended support. 214 dependencies appeared only in network flows. The contract register had 63 infrastructure contracts; three cloud accounts were paid by business units on cards. <a href="#fig-2-6">Figure 2.6</a> follows four sources into one inventory and the restart of a server that was still needed.



<a id="fig-2-6"></a>

![Four sources reconciled into one inventory, and the restart of a needed server. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch02-inventory.png)

*Figure 2.6: Four sources reconciled into one inventory, and the restart of a needed server. Dashed arrows: the failure path*



**Failure scenario.** After notice, owners claimed 49 of the 71 instances. The other 22 were switched off, and three of them were needed. One was the server that sent price labels to store printers each night. Stores opened with old labels in one country, and staff relabelled shelves by hand. The server was restarted within a day and assigned to store technology. The team then added a rule: before shutdown, flows from the instance are checked, and any instance with live traffic gets a named investigator.

**Outcome.** The inventory became the baseline for the strategy and the data centre exit. Reconciliation runs weekly. After six months, 98 % of discovered instances matched a record and 96 % had an owner. The three card-paid cloud accounts moved into the landing zone.

> [!NOTE]
>
> ### Review Checklist — Knowing the Infrastructure Estate
>
> - □ Sites, hosts, platforms and services are recorded and linked by shared identifiers.
> - □ Discovery from hypervisors, cloud APIs and networks is reconciled with the CMDB.
> - □ Every infrastructure contract is in a register with renewal, notice and end dates.
> - □ Licence metrics and cloud rights are recorded for each licensed product.
> - □ Hidden costs paid outside the infrastructure budget are found and listed.
> - □ Dependencies come from at least a month of flows, checked with owners.
> - □ Support status and hardware age are recorded and ranked against the migration plan.
> - □ Every asset has an owner, and unclaimed assets follow a notice-then-shutdown rule.
> - □ Inventory quality is measured and reported monthly.

<a id="sec_2_7"></a>

## 2.7 Chapter Review

<a id="sec_2_7_1"></a>

### 2.7.1 Key Takeaways

- An inventory covers sites, hosts, platforms, services, contracts and dependencies, linked by identifiers.
- Discovery finds what exists; people supply owners, purposes and contracts.
- Contract dates and licence metrics are often the real constraints of a strategy.
- Dependencies come from flows observed for a month or more, not from memory.
- Obsolescence is ranked against the migration plan before money is spent.
- An inventory stays true only when the processes that change the estate update it, and reconciliation catches the rest.

<a id="sec_2_7_2"></a>

### 2.7.2 Review Questions

1.  How many instances does your discovery find that your CMDB does not list?
2.  Which contract notice dates fall within the horizon of your infrastructure strategy?
3.  How long did you collect network flows before your last migration, and what did you miss?
4.  Which unsupported components in your estate will be retired before they are upgraded?
5.  What happens today to an infrastructure asset that nobody claims?

<a id="sec_2_8"></a>

## 2.8 Further Reading

- *Enterprise Architecture Handbook*, Chapter 11 (Application Portfolio Management) and Chapter 13 (Technology Architecture and Standards): the portfolio and technology views the inventory links to.
- <span data-source="iso-iec-19770-1">ISO/IEC 19770-1:2017</span>, *IT Asset Management — Part 1: IT Asset Management Systems — Requirements*: the international standard for managing IT assets.
- <span data-source="axelos-itil-4">ITIL 4</span>: service configuration management practice, for the link between changes and configuration records.

---

← [1. Cloud and Infrastructure Strategy Foundations](ch01-cloud-and-infrastructure-strategy-foundations.md) · [Contents](../../README.md) · [3. Sourcing Models and Provider Selection](ch03-sourcing-models-and-provider-selection.md) →
