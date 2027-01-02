← [9. Migration and Modernization Portfolio](ch09-migration-and-modernization-portfolio.md) · [Contents](../../README.md) · [11. Wide-Area Networking](ch11-wide-area-networking.md) →

<a id="sec-enterprise-network-strategy"></a>

# 10. Enterprise Network Strategy

Every workload, user and device depends on the network, yet many strategies treat it as plumbing bought from carriers. The enterprise network has changed more in the last decade than in the thirty years before. Traffic now flows to clouds and SaaS rather than to a central data centre. Users work from anywhere, and security has moved from the perimeter to identity and cloud inspection services. A network strategy decides how the enterprise connects sites, people, clouds and partners, and how that changes over the next years. This chapter covers the network as a capability, its domains, principles and target state, governance and roadmaps. It closes with the retailer writing a network strategy for nine countries.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The cloud strategy moves most traffic away from the data centre.
> - Carrier contracts for the WAN approach their end.
> - Users, stores and partners report slow or unreliable access to cloud applications.
> - Security asks for zero trust access and inspection of internet traffic.
> - The network team spends most of its time on changes and incidents, not on design.

> [!TIP]
>
> ### Key Takeaway
>
> The network is a capability with users, services and service levels, not a set of circuits. A network strategy names its domains, states principles and a target state, sets governance and plans a roadmap tied to contracts and the cloud migration. Security architecture sets the controls; the network strategy decides how they are delivered.

<a id="sec-network-as-capability"></a>

## 10.1 The Network as a Capability

A network strategy starts by describing what the network does for the business. This section frames the network as a capability. <a href="#fig-10-1">Figure 10.1</a> shows the network services offered to users, sites, clouds and partners.



<a id="fig-10-1"></a>

![The network as a capability: services offered to users, sites, clouds and partners](../../assets/diagrams/rendered/ch10-cap.png)

*Figure 10.1: The network as a capability: services offered to users, sites, clouds and partners*



<a id="sec_10_1_1"></a>

### 10.1.1 Network Services

**Definition.** Network services are the functions the network offers its users, such as site connectivity, remote access and naming.

**Purpose.** They describe the network in terms that the business and application teams understand.

**What it includes.** A catalogue of services: site connectivity by site type, internet breakout, remote access, cloud connectivity, wireless, DNS and addressing, and traffic protection. Each service with an owner, service levels and a cost. Requests and changes through the catalogue.

**Why it is needed.** When the network is described as circuits and devices, nobody outside the network team can judge it. A service catalogue lets the business see what it gets and what it pays.

<a id="sec_10_1_2"></a>

### 10.1.2 Service Levels

**Definition.** Network service levels state the availability, performance and support that each network service delivers.

**Purpose.** They tie network design to the needs of business services.

**What it includes.** Availability targets by site type, such as stores, warehouses and headquarters. Latency and loss targets for key paths, such as store to cloud region. Recovery times after failures. Support hours and response times. Links to impact tolerances of important business services.

**Why it is needed.** A store that sells offline for 2 hours needs a different network from a warehouse that stops when its link fails. Service levels make these differences explicit and fundable.

<a id="sec_10_1_3"></a>

### 10.1.3 Network Demand

**Definition.** Network demand is the traffic, sites, users and connections the network must support now and in the plan period.

**Purpose.** It sizes the network and reveals changes that the strategy must handle.

**What it includes.** Traffic volumes by site type and direction. Shift of traffic from data centre to cloud and SaaS. Growth from video, AI and new devices. New sites and closures. Mergers and acquisitions. Seasonal peaks.

**Why it is needed.** A WAN designed when all traffic went to the data centre struggles when most traffic goes to the internet. Measuring demand shows the shift before users complain.

<a id="sec_10_1_4"></a>

### 10.1.4 Costs of the Network

**Definition.** The costs of the network are carrier, equipment, software, service and staff costs across all network domains.

**Purpose.** They show what the network really costs and where money can be saved.

**What it includes.** Carrier circuits and internet links. Equipment purchase, support and refresh. Software subscriptions for SD-WAN, security and management. Managed services. Staff. Costs often split across facilities, stores and IT budgets.

**Why it is needed.** Network costs are often the second-largest infrastructure cost after hosting, and the least understood. A full view supports decisions on carriers and services.

<a id="sec_10_1_5"></a>

### 10.1.5 Network Skills

**Definition.** Network skills are the abilities needed to design, automate and run the network.

**Purpose.** They decide whether the enterprise can deliver its target state.

**What it includes.** Classic skills: routing, switching, wireless, carrier management. New skills: cloud networking, automation and network as code, SD-WAN and security service edge platforms, observability. A plan for training and hiring. Balance between internal skills and managed services.

**Why it is needed.** Many network teams know routers well but cloud networking and automation less. The strategy fails if the team cannot build what it describes.

**Example.** In year 0 the retailer’s network served 220 stores, 4 warehouses, a headquarters, 9 country offices and a call centre, in nine countries. Network and telecom cost about 9 million euros a year, of which the store WAN was about 4.1 million.

> [!WARNING]
>
> ### Common Pitfall
>
> The network as plumbing. The strategy covers clouds and applications but treats the network as a cost line. When most traffic moves to the cloud, stores reach applications through the data centre and its saturated internet links. Make the network a capability with its own strategy.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how the network is presented to the business.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Service catalogue with service levels | The business needs to understand and fund network needs | Clear; needs effort to define and measure |
> | Cost centre with projects | The network is stable and changes are few | Simple; little influence on priorities |
> | Part of each platform’s service | Networks are mostly in clouds and managed services | Integrated; site networks may lose attention |

<a id="sec-network-domains"></a>

## 10.2 Network Domains: Campus, Branch, Data Centre, Cloud

The enterprise network consists of domains with different technologies and needs. This section describes them. <a href="#fig-10-2">Figure 10.2</a> shows the five network domains and how they connect.



<a id="fig-10-2"></a>

![Network domains and the connections between them](../../assets/diagrams/rendered/ch10-domains.png)

*Figure 10.2: Network domains and the connections between them*



<a id="sec_10_2_1"></a>

### 10.2.1 Branch and Store

**Definition.** The branch and store domain connects many small sites to the rest of the enterprise and to the internet.

**Purpose.** It serves local operations and staff in each site.

**What it includes.** WAN links, often two per site. Local switches and wireless. Segments for payment, devices, staff and guests. SD-WAN appliances. Backup connectivity. Standard designs replicated across hundreds of sites. <a href="ch11-wide-area-networking.md#sec-wide-area-networking">Chapter 11</a> covers wide-area networking.

**Why it is needed.** This domain has the most sites and often the most incidents. Its standards and automation decide much of the network’s cost and quality.

<a id="sec_10_2_2"></a>

### 10.2.2 Campus and Office

**Definition.** The campus and office domain connects users, devices and meeting rooms in headquarters and offices.

**Purpose.** It serves knowledge workers and their devices.

**What it includes.** Wired and wireless access. Network access control for devices. Voice and video traffic. Guest access. Building systems on separate segments. <a href="ch14-network-sourcing-and-wireless.md#sec-network-sourcing-wireless">Chapter 14</a> covers Wi-Fi.

**Why it is needed.** Offices have changed with hybrid work: fewer desks, more video and more wireless. Campus designs from ten years ago rarely fit today’s use.

<a id="sec_10_2_3"></a>

### 10.2.3 Data Centre and Colocation Hubs

**Definition.** The data centre and colocation domain connects hosted systems to each other and serves as a hub for sites, clouds and carriers.

**Purpose.** It hosts the core of the network and its links to clouds and partners.

**What it includes.** Data centre fabrics for servers and storage. Hubs where WAN, internet and cloud interconnects meet. Firewalls and load balancers. Links to partners. As data centres close, hubs move to colocation sites near carriers and cloud on-ramps (<a href="ch12-connecting-sites-and-clouds.md#sec-connecting-sites-clouds">Chapter 12</a>).

**Why it is needed.** Even enterprises without data centres need hubs. Placing them in colocation near carriers and clouds keeps paths short and options open.

<a id="sec_10_2_4"></a>

### 10.2.4 Cloud Networks

**Definition.** The cloud network domain consists of the virtual networks, transit hubs and connections inside and between cloud providers.

**Purpose.** It connects cloud workloads to each other, to sites and to the internet.

**What it includes.** Virtual networks per account or subscription. Transit hubs that connect them. Private endpoints to platform services. Interconnects to hubs. Firewalls and inspection in the cloud. Network landing zones (<a href="ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">Chapter 16</a>). The *Cloud and Network Architecture Handbook* covers design in depth.

**Why it is needed.** Cloud networks grow fast and are often built by each team differently. A common design avoids overlapping addresses and uncontrolled paths.

<a id="sec_10_2_5"></a>

### 10.2.5 Internet and Security Edge

**Definition.** The internet and security edge domain covers how users, sites and workloads reach the internet and how traffic is inspected.

**Purpose.** It provides access to SaaS and the internet with consistent protection.

**What it includes.** Internet links at hubs and sites. Cloud security services for web and SaaS traffic. Zero trust access for applications. Protection of public services against attacks (the *Cloud and Network Architecture Handbook* covers web application firewalls and DDoS protection). Security controls set by the *Security Architecture Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture) (Network Security Architecture).

**Why it is needed.** Most traffic now goes to the internet and SaaS. The security edge has become as important as the WAN, and often decides where traffic flows.

**Example.** The retailer’s network had five domains and four teams. A managed service provider ran stores and warehouses, and the internal network team ran offices. The infrastructure team ran the data centre, and the cloud platform team ran cloud networks.

> [!WARNING]
>
> ### Common Pitfall
>
> Domains that do not talk. The cloud team builds address ranges that overlap with stores. Connecting them later requires address translation in every path. Plan addressing and routing across domains (<a href="ch13-addressing-naming-and-network-standards.md#sec-addressing-naming-standards">Chapter 13</a>).

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how network domains are organized.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One network team for all domains | Domains are few and skills overlap | Consistent design; broad skills needed |
> | Domain teams with a network architect across them | Domains differ greatly | Deep skills; coordination by architecture |
> | Cloud networks in the platform team, others in the network team | Cloud is run as a platform | Close to workloads; risk of divergence |

<a id="sec-network-principles-target"></a>

## 10.3 Principles and Target State

A network strategy states principles and describes the target state. This section covers both. <a href="#fig-10-3">Figure 10.3</a> traces the move from hub-and-spoke to direct, identity-aware connectivity.



<a id="fig-10-3"></a>

![From hub-and-spoke through the data centre to direct, identity-aware connectivity](../../assets/diagrams/rendered/ch10-target.png)

*Figure 10.3: From hub-and-spoke through the data centre to direct, identity-aware connectivity*



<a id="sec_10_3_1"></a>

### 10.3.1 Network Principles

**Definition.** Network principles are short rules that guide network design and decisions.

**Purpose.** They keep many decisions consistent with the strategy.

**What it includes.** Examples: traffic goes to its destination by the shortest inspected path. Access is granted by identity and device state, not by network location. Every site follows a standard design. The network is defined as code. Internet links are the default transport; private circuits need a reason. Every network service has an owner and service levels.

**Why it is needed.** Principles let teams decide quickly without escalating. They also show suppliers what the enterprise expects.

<a id="sec_10_3_2"></a>

### 10.3.2 Zero Trust as a Network Principle

**Definition.** Zero trust treats no network location as trusted and grants access per request, based on identity, device and context.

**Purpose.** It removes the implicit trust that flat networks give attackers.

**What it includes.** Access decisions by policy engines, as described in <span data-source="nist-sp-800-207">NIST SP 800-207</span>. Application access without network-level access for users. Segmentation of sites and workloads. Continuous verification and logging. The *Security Architecture Handbook* sets the controls ([Chapter 11](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture)); the network strategy plans how traffic flows through them.

**Why it is needed.** A user on the store network should not reach the finance system just because both are inside. Zero trust changes network design from perimeters to policy points.

<a id="sec_10_3_3"></a>

### 10.3.3 The Target State

**Definition.** The network target state describes how the network will look at the end of the strategy period.

**Purpose.** It gives programmes and suppliers a common goal.

**What it includes.** Site connectivity over internet transport with SD-WAN and backup. Local internet breakout with cloud inspection. Hubs in colocation and cloud regions. Zero trust access for users and partners. Network defined as code with one source of truth. Service catalogue and levels. A picture per domain and one for the whole.

**Why it is needed.** Without a target state, each contract renewal and project improves one part and breaks another. A target lets each change move towards the same picture.

<a id="sec_10_3_4"></a>

### 10.3.4 Transition States

**Definition.** Transition states are the intermediate network configurations the enterprise passes through on the way to the target.

**Purpose.** They keep the network working while it changes.

**What it includes.** States tied to migration waves and contract dates. Coexistence of old and new WAN. Temporary paths through the data centre until hubs move. Tests of each state. Rollback where possible.

**Why it is needed.** Networks cannot be switched off for rebuilding. Planned transition states avoid the outages that come from improvising.

<a id="sec_10_3_5"></a>

### 10.3.5 Fit with Cloud and Security Strategy

**Definition.** Fit with cloud and security strategy checks that the network target supports placement, landing zones and security controls.

**Purpose.** It makes the three strategies one.

**What it includes.** Network capacity and paths for the migration waves (<a href="ch09-migration-and-modernization-portfolio.md#sec-migration-modernization-portfolio">Chapter 9</a>). Network landing zones in each cloud (<a href="ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">Chapter 16</a>). Inspection and access controls required by security. Hubs placed near clouds and carriers. Joint review by the design authority.

**Why it is needed.** A migration wave that moves before the network is ready sends traffic over the wrong paths. Aligning plans avoids such delays.

**Example.** The retailer stated six network principles. The first was that store traffic goes to cloud and SaaS through local breakout, inspected in the cloud, and no longer through the data centre.

> [!WARNING]
>
> ### Common Pitfall
>
> Target state as a vendor picture. The target state is copied from a supplier’s presentation and names its products. When the supplier changes its offer, the strategy loses meaning. Describe capabilities and patterns; name products only in sourcing decisions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how fast to move from data centre hub to direct breakout.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | All sites at once with the new WAN | A WAN replacement is planned and security services are ready | Fast; large change at once |
> | Site types in sequence | Site types differ and teams need learning | Controlled; longer coexistence |
> | Only for new sites and renewals | Contracts are long and budgets tight | Little disruption; slow benefits |

<a id="sec-network-governance"></a>

## 10.4 Network Architecture Governance

Network decisions need governance like other architecture decisions. This section describes what to govern and how. <a href="#fig-10-4">Figure 10.4</a> places network governance inside the design authority.



<a id="fig-10-4"></a>

![Network governance within the design authority](../../assets/diagrams/rendered/ch10-gov.png)

*Figure 10.4: Network governance within the design authority*



<a id="sec_10_4_1"></a>

### 10.4.1 What to Govern

**Definition.** Network governance decides which network choices need approval and who approves them.

**Purpose.** It keeps the network coherent without slowing changes.

**What it includes.** Governed: reference designs, standards, address plans, carriers and major suppliers, interconnects, security edge architecture, exceptions. Not governed centrally: routine changes inside standards. The network architect sits on the design authority (<a href="ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">Chapter 1</a>).

**Why it is needed.** Governing every change slows the network; governing nothing lets it fragment. A short list of governed choices balances both.

<a id="sec_10_4_2"></a>

### 10.4.2 Network Standards

**Definition.** Network standards specify the approved designs, products, versions and configurations for each domain.

**Purpose.** They make sites and clouds consistent and supportable.

**What it includes.** Reference designs per site type. Approved equipment and software versions. Address and naming rules (<a href="ch13-addressing-naming-and-network-standards.md#sec-addressing-naming-standards">Chapter 13</a>). Security baselines. Lifecycle dates for equipment. Standards kept in a repository with versions.

**Why it is needed.** Every non-standard site multiplies support effort. Standards keep the network manageable as it grows.

<a id="sec_10_4_3"></a>

### 10.4.3 Changes as Code

**Definition.** Network changes as code means that configurations are defined in files, reviewed and applied by pipelines.

**Purpose.** It makes changes repeatable, reviewable and auditable.

**What it includes.** A source of truth for intended state. Templates for site types. Automated tests before changes. Pipelines that apply changes in stages. Records of every change. The *Infrastructure Engineering Handbook* covers network automation.

**Why it is needed.** Manual changes are the main cause of network incidents. Code and pipelines reduce errors and leave an audit trail.

<a id="sec_10_4_4"></a>

### 10.4.4 Exceptions

**Definition.** Network exceptions allow a design to deviate from standards, with a reason, owner and expiry.

**Purpose.** They handle special cases without weakening standards.

**What it includes.** Requests through the design authority. Risk assessment for security exceptions. Expiry dates and reviews. A register of exceptions. Reports to the strategy owner.

**Why it is needed.** Network exceptions tend to become permanent paths that nobody understands. Expiry dates force review.

<a id="sec_10_4_5"></a>

### 10.4.5 Supplier Governance

**Definition.** Network supplier governance manages carriers and service providers against contracts and the strategy.

**Purpose.** It makes suppliers deliver the target state.

**What it includes.** Regular service reviews. Measures of availability, delivery times and incidents (<a href="ch14-network-sourcing-and-wireless.md#sec-network-sourcing-wireless">Chapter 14</a>). Roadmap alignment with suppliers. Contract renewals planned against the strategy. Escalation paths.

**Why it is needed.** Much of the network is delivered by suppliers. Their performance decides the network’s quality as much as the design does.

**Example.** The retailer’s network architect joined the design authority in year 0. Network exceptions fell from 41 undocumented paths found in discovery to 6 recorded exceptions by year 2.

> [!WARNING]
>
> ### Common Pitfall
>
> Changes by console. Network engineers change firewall rules directly on devices. After a year, nobody knows why 2,000 rules exist. Define rules in code with reasons, and review them yearly.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how network changes are made in the target state.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | All changes through code and pipelines | Team has or will build automation skills | Consistent and auditable; investment in tools and skills |
> | Standard changes as code, others manual | Automation is partial | Gradual; two ways of working |
> | Supplier-made changes under contract | Network is fully managed | Less internal work; less visibility |

<a id="sec-network-roadmaps"></a>

## 10.5 Network Roadmaps

A network roadmap plans changes over time. This section covers how to build one. <a href="#fig-10-5">Figure 10.5</a> shows the roadmap set by contract dates, migration waves and refresh.



<a id="fig-10-5"></a>

![A network roadmap driven by contract dates, migration waves and refresh](../../assets/diagrams/rendered/ch10-road.png)

*Figure 10.5: A network roadmap driven by contract dates, migration waves and refresh*



<a id="sec_10_5_1"></a>

### 10.5.1 Drivers of the Roadmap

**Definition.** Roadmap drivers are the dates and events that force or enable network changes.

**Purpose.** They anchor the roadmap in real constraints.

**What it includes.** Carrier contract end dates and notice periods. Equipment end of support. Migration waves and data centre exit dates. New sites and closures. Security programmes. Business events, such as acquisitions.

**Why it is needed.** Most network changes are cheapest when aligned with contract ends and refresh. A roadmap built from these dates avoids early exit fees and wasted equipment.

<a id="sec_10_5_2"></a>

### 10.5.2 Roadmap Content

**Definition.** Roadmap content lists the network changes, their order and dates, by domain.

**Purpose.** It shows what changes when, and what it depends on.

**What it includes.** Initiatives by domain, with start and end dates. Dependencies between initiatives and on other programmes. Transition states reached at each step. Costs and savings by year. Risks.

**Why it is needed.** A roadmap makes dependencies visible, such as a migration wave that needs the new WAN. Programmes can then plan together.

<a id="sec_10_5_3"></a>

### 10.5.3 Funding

**Definition.** Network funding provides budget for roadmap initiatives and for running the network.

**Purpose.** It ensures the roadmap can be delivered.

**What it includes.** Business cases for major changes, such as WAN replacement. Savings from carrier changes used to fund new services. Run budgets for subscriptions. Capital for equipment.

**Why it is needed.** Network modernization often pays for itself through carrier savings, but savings arrive later than costs. Funding plans must bridge the gap.

<a id="sec_10_5_4"></a>

### 10.5.4 Coordinating with Programmes

**Definition.** Coordination aligns the network roadmap with the cloud migration, security and site programmes.

**Purpose.** It keeps network readiness ahead of the programmes that depend on it.

**What it includes.** Shared plans and milestones. A network lead in the migration programme board. Readiness checks before waves. Joint risk reviews.

**Why it is needed.** Networks often become the critical path of migrations. Coordinating early prevents waves from waiting.

<a id="sec_10_5_5"></a>

### 10.5.5 Reviewing the Roadmap

**Definition.** Reviewing the roadmap updates it as contracts, programmes and technology change.

**Purpose.** It keeps the roadmap realistic.

**What it includes.** A quarterly review of progress and dates. A yearly review with the strategy (<a href="ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">Chapter 1</a>). Updates when suppliers or programmes change. Communication of changes to stakeholders.

**Why it is needed.** Roadmaps decay quickly. A regular review keeps them useful.

**Example.** The retailer’s roadmap had three anchors: the store WAN contract ending in year 2, the data centre exit in month 30 and the store kit rollout (<a href="ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-stores-workplace">Chapter 8</a>).

> [!WARNING]
>
> ### Common Pitfall
>
> Roadmap without contracts. The roadmap plans a new WAN in year 1. The current carrier contract runs until year 3, with an early exit fee of a million euros. Build the roadmap from contract dates first.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to handle a carrier contract that ends after the planned network change.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Wait for the contract end | The change can wait without blocking programmes | No exit fee; delayed benefits |
> | Pay the early exit fee | The change unblocks programmes or saves more than the fee | Faster; one-off cost |
> | Negotiate a bridge with the carrier | The carrier wants future business | Lower fee or reuse; carrier dependence continues |

<a id="sec-network-strategy-nine-countries"></a>

## 10.6 Worked Example — A Network Strategy for Nine Countries

**Context and constraints.** In year 0 the retailer’s network served 220 stores, 4 warehouses, a headquarters, nine country offices and a call centre. Store traffic went over private circuits to the data centre, then to the internet and cloud. The store WAN contract ended at the end of year 2, with an early exit fee of about 1.2 million euros. The data centre would close in month 30.

**Approach.** The network lead, the chief architect and the deputy CISO wrote the network strategy in eight weeks, alongside the infrastructure strategy (<a href="ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">Chapter 1</a>).

<a id="tbl-10-1"></a>



Table 10.1: The retailer’s network strategy

| Element | Content |
|:---|:---|
| Services | Eight network services in a catalogue, with service levels by site type |
| Principles | Six, starting with direct inspected breakout and access by identity |
| Target state | SD-WAN over internet with cellular backup; hubs in colocation and two cloud regions; zero trust access |
| Governance | Network architect on the design authority; standards and changes as code |
| Roadmap | New WAN from year 1 in new and refurbished stores; full cut-over at contract end in year 2; hub to colocation by month 24 |



**Decisions.** The retailer did not pay the early exit fee. It started the new WAN in the 40 acquired stores, which had separate contracts ending in year 1, and in refurbished stores. The bulk moved at the end of the old contract. <a href="#fig-10-6">Figure 10.6</a> shows the anchors, the target and the conflict with the migration plan.



<a id="fig-10-6"></a>

![The network strategy: anchors, target and the conflict with the migration plan. Dashed arrows: the failure path and its fix](../../assets/diagrams/rendered/ch10-net.png)

*Figure 10.6: The network strategy: anchors, target and the conflict with the migration plan. Dashed arrows: the failure path and its fix*



**Failure scenario.** The migration plan needed store-facing services in the cloud in wave 3, from month 9. Most stores would reach the cloud directly only after the old contract ended. The strategy had not checked this dependency. The fix moved 60 more stores to the new WAN early, within the old contract’s allowed reductions, and split wave 3 (<a href="ch09-migration-and-modernization-portfolio.md#sec-migration-modernization-portfolio">Chapter 9</a>).

**Outcome.** The network strategy fitted on three pages plus a roadmap. By the end of year 2, all stores used the new WAN and local breakout. Network and telecom costs fell from about 9 million to about 7.6 million euros a year. Capacity per store rose at least fivefold (<a href="ch11-wide-area-networking.md#sec-wide-area-networking">Chapter 11</a>).

> [!NOTE]
>
> ### Review Checklist — Enterprise Network Strategy
>
> - □ The network is described as a catalogue of services with owners and service levels.
> - □ Network demand is measured, including the shift to cloud and SaaS.
> - □ Network costs are known across all budgets.
> - □ Each domain has a reference design and an owner.
> - □ Principles include direct inspected paths and access by identity.
> - □ The target state names capabilities and patterns, not products.
> - □ The network architect sits on the design authority.
> - □ Network changes are made as code through pipelines.
> - □ The roadmap is anchored on contract dates, refresh and migration waves.

<a id="sec_10_7"></a>

## 10.7 Chapter Review

<a id="sec_10_7_1"></a>

### 10.7.1 Key Takeaways

- The network is a capability with services, service levels, costs and skills, not a set of circuits.
- Its domains, from stores to clouds, need their own designs under one architecture.
- Principles such as direct inspected breakout and access by identity shape the target state.
- Zero trust changes network design from perimeters to policy points.
- Governance covers standards, exceptions and suppliers; changes are made as code.
- The roadmap follows contract dates, refresh and migration waves, and is coordinated with them.

<a id="sec_10_7_2"></a>

### 10.7.2 Review Questions

1.  Which network services does your business consume, and with which service levels?
2.  How much of your site traffic still passes through a data centre on its way to the cloud?
3.  Which network domains are designed by different teams with different rules?
4.  What are the end dates and exit fees of your carrier contracts?
5.  Which migration waves depend on network changes, and are they planned together?

<a id="sec_10_8"></a>

## 10.8 Further Reading

- *Security Architecture Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture) (Network Security Architecture): controls and zones.
- <span data-source="nist-sp-800-207">NIST SP 800-207</span>, *Zero Trust Architecture*.
- <span data-source="nist-sp-800-215">NIST SP 800-215</span>, *Guide to a Secure Enterprise Network Landscape*.
- *Enterprise Architecture Handbook*, [Chapter 13](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards) (Technology Architecture and Standards): technology standards.

---

← [9. Migration and Modernization Portfolio](ch09-migration-and-modernization-portfolio.md) · [Contents](../../README.md) · [11. Wide-Area Networking](ch11-wide-area-networking.md) →
