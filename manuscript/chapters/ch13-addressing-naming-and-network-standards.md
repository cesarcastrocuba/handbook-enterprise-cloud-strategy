← [12. Connecting Sites and Clouds](ch12-connecting-sites-and-clouds.md) · [Contents](../../README.md) · [14. Network Sourcing and Wireless](ch14-network-sourcing-and-wireless.md) →

<a id="sec-addressing-naming-standards"></a>

# 13. Addressing, Naming and Network Standards

Addresses and names are the least glamorous part of a network and among the most expensive to get wrong. Two networks with overlapping addresses cannot be joined without translation. A name that resolves differently in the cloud and in a store breaks applications in ways that take days to diagnose. A network without standards and a source of truth cannot be automated. These problems surface at the worst moments: an acquisition, a migration, an outage. This chapter covers IP address planning and management, IPv6 adoption, enterprise DNS, network standards and reference designs, and the source of truth for the network. It closes with the retailer untangling overlapping addresses after an acquisition.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - An acquisition brings networks whose addresses overlap with the enterprise’s.
> - Cloud teams pick address ranges without a central plan.
> - The enterprise runs short of private IPv4 space in some environments.
> - Name resolution differs between sites, data centre and clouds.
> - Network automation stalls because nobody knows the intended state.

> [!TIP]
>
> ### Key Takeaway
>
> One enterprise address plan covers sites, data centres and every cloud, managed in one tool. IPv6 is adopted where it removes constraints, starting at the edges. One DNS design resolves names consistently everywhere. Standards and reference designs live in a source of truth that drives automation.

<a id="sec-ip-address-planning"></a>

## 13.1 IP Address Planning and Management

Every device and workload needs an address. This section covers how to plan and manage address space across the enterprise. <a href="#fig-13-1">Figure 13.1</a> shows the address blocks split by region, environment and site.



<a id="fig-13-1"></a>

![A hierarchical address plan: blocks by region, then environment, then site or network](../../assets/diagrams/rendered/ch13-ipam.png)

*Figure 13.1: A hierarchical address plan: blocks by region, then environment, then site or network*



<a id="sec_13_1_1"></a>

### 13.1.1 Private Address Space

**Definition.** Private address space is the IPv4 ranges reserved for internal use, defined in <span data-source="rfc-1918">RFC 1918</span>, which every organization may use.

**Purpose.** It provides addresses for internal networks without buying public addresses.

**What it includes.** Three ranges: 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16. Shared address space 100.64.0.0/10 from <span data-source="rfc-6598">RFC 6598</span>, intended for carriers but sometimes used internally. Reuse by every organization, which causes overlaps when networks join. Cloud defaults that often pick the same ranges.

**Why it is needed.** Because everyone uses the same ranges, overlaps are certain after mergers and with partners. A plan that allocates ranges deliberately reduces internal overlaps to zero.

<a id="sec_13_1_2"></a>

### 13.1.2 The Address Plan

**Definition.** An address plan allocates blocks of address space to regions, clouds, sites and environments in a hierarchy.

**Purpose.** It prevents overlaps and makes routing summaries possible.

**What it includes.** A top-level split, such as one block for clouds, one for sites, one for data centres and hubs. Blocks per cloud region and environment. A standard block size per store, warehouse and office. Reserved space for growth and acquisitions. Rules for how large a workload network may be.

**Why it is needed.** A hierarchical plan lets routers summarize routes and makes every address tell where it belongs. Ad hoc allocation produces fragmented space and long route tables.

<a id="sec_13_1_3"></a>

### 13.1.3 IP Address Management

**Definition.** IP address management is the tool and process that records allocations, assigns addresses and tracks use.

**Purpose.** It makes the plan the source of every allocation.

**What it includes.** A tool that holds the plan, allocations and use. Allocation through requests or automation, never by hand in spreadsheets. Integration with cloud providers’ address management. Discovery to find addresses in use but not recorded. Reports of use and remaining space. The table lists kinds of tools.

<a id="tbl-13-1"></a>



Table 13.1: Market examples of DNS, DHCP and IP address management tools (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| DNS, DHCP and IP address management suites | <span data-product="bluecat">BlueCat</span>, <span data-product="efficientip">EfficientIP</span>, <span data-product="infoblox">Infoblox</span> | Integrated DNS and DHCP, cloud discovery, security features |
| Cloud provider address management | <span data-product="amazon-vpc-ipam">Amazon VPC IP Address Manager</span>, <span data-product="azure-virtual-network-manager">Azure Virtual Network Manager</span> | Allocation within one provider’s networks |
| Open-source source of truth and IPAM | <span data-product="netbox">NetBox</span>, <span data-product="phpipam">phpIPAM</span> | Self-hosted; NetBox also models devices, circuits and sites |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** Spreadsheets of addresses go out of date within months. A tool used by automation stays accurate because allocations cannot happen without it.

<a id="sec_13_1_4"></a>

### 13.1.4 Address Conservation in the Cloud

**Definition.** Address conservation uses private IPv4 space sparingly in cloud environments where workloads consume many addresses.

**Purpose.** It keeps the plan from running out of space.

**What it includes.** Container networking that consumes many addresses per node. Non-routable ranges reused in each cluster, with translation at the edge. Smaller workload networks sized to need. IPv6 for clusters where supported. Reclaiming space from retired networks.

**Why it is needed.** Kubernetes clusters can consume thousands of addresses each. Without conservation, the cloud block runs out and forces a redesign.

<a id="sec_13_1_5"></a>

### 13.1.5 Partner and Acquisition Space

**Definition.** Partner and acquisition space is the part of the plan reserved for connecting organizations whose addresses may overlap.

**Purpose.** It gives a ready way to connect others without readdressing.

**What it includes.** A reserved block for translation when connecting partners. A process to readdress acquired networks into the plan over time. Translation at hubs as an interim. Records of each translated range.

**Why it is needed.** Acquisitions and partners will bring overlaps. A prepared block and process turn a crisis into a routine.

**Example.** In year 0 the retailer’s own stores used 10.x ranges by country; the cloud team had used the provider’s default range in 19 of its first 31 accounts, which overlapped each other and two country store ranges.

> [!WARNING]
>
> ### Common Pitfall
>
> Default ranges in the cloud. Each cloud account is created with the provider’s default range. When the transit hub connects them, a third of the networks overlap and cannot route. Allocate every cloud network from the address plan through the landing zone.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how cloud networks receive address ranges.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Automatically from IPAM through the landing zone | Many accounts, automated landing zone | No overlaps; needs integration |
> | On request from the network team | Few accounts, low change rate | Controlled; slower for teams |
> | Team choice within a reserved block | Sandbox and isolated environments only | Fast; must stay unconnected |

*Developed as a case:* [A new WAN for 220 stores, two colocation hubs and addresses that no longer overlap](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/store-network/index.html).

<a id="sec-ipv6-adoption"></a>

## 13.2 IPv6 Adoption

IPv6 removes the scarcity of IPv4, but adoption in enterprises is slow. This section covers when and how to adopt it. <a href="#fig-13-2">Figure 13.2</a> shows IPv6 adopted from the outside in.



<a id="fig-13-2"></a>

![IPv6 adoption from the outside in](../../assets/diagrams/rendered/ch13-v6.png)

*Figure 13.2: IPv6 adoption from the outside in*



<a id="sec_13_2_1"></a>

### 13.2.1 Why IPv6

**Definition.** IPv6 is the version of the Internet Protocol with 128-bit addresses, specified in <span data-source="rfc-8200">RFC 8200</span>.

**Purpose.** It provides practically unlimited addresses and removes the need for address translation.

**What it includes.** Addresses for every device and workload. No overlap between organizations when using global addresses. Simpler end-to-end connectivity. Required by some mobile networks and public sector buyers. Supported by all major clouds, operating systems and network equipment.

**Why it is needed.** Public IPv4 addresses are scarce and costly; the regional registries have exhausted their free pools. Private IPv4 space runs short in large cloud estates. IPv6 removes both limits.

<a id="sec_13_2_2"></a>

### 13.2.2 Dual Stack and IPv6-Only

**Definition.** Dual stack runs IPv4 and IPv6 side by side; IPv6-only runs IPv6 with translation for IPv4 destinations.

**Purpose.** They are the two ways to introduce IPv6.

**What it includes.** Dual stack: every network and host has both; simplest transition, double the configuration and security rules. IPv6-only: one protocol internally, with translation at the edge for IPv4 services. Mobile networks and some large enterprises run IPv6-only internally.

**Why it is needed.** Dual stack is the usual start but doubles work. IPv6-only fits new environments, such as clusters, where everything is built fresh.

<a id="sec_13_2_3"></a>

### 13.2.3 Where to Start

**Definition.** Starting points for IPv6 are the areas where it brings most benefit and least risk.

**Purpose.** They let the enterprise gain value before converting everything.

**What it includes.** Public services: dual stack on internet-facing load balancers, so IPv6 users connect natively. New Kubernetes clusters with address pressure. Mobile and device networks where carriers prefer IPv6. Leaving stable internal legacy on IPv4.

**Why it is needed.** Converting everything at once is expensive and risky. Starting at the edges and in new environments builds skills where IPv6 pays.

<a id="sec_13_2_4"></a>

### 13.2.4 Security and Operations

**Definition.** IPv6 security and operations cover the controls, tools and skills needed to run IPv6 safely.

**Purpose.** They prevent IPv6 from becoming an unmonitored path.

**What it includes.** Firewall and segmentation rules for IPv6. Monitoring and logging of IPv6 traffic. Address management for IPv6 blocks. Training of network and security staff. Disabling IPv6 where it is not managed, rather than leaving it on by default.

**Why it is needed.** Many networks run IPv6 accidentally, because operating systems enable it. Unmanaged IPv6 can bypass IPv4 controls.

<a id="sec_13_2_5"></a>

### 13.2.5 Planning IPv6 Space

**Definition.** Planning IPv6 space allocates blocks from the enterprise’s IPv6 range to regions, sites and environments.

**Purpose.** It keeps IPv6 orderly from the start.

**What it includes.** An allocation from a regional registry or provider-assigned blocks. A hierarchy like the IPv4 plan, with generous sizes. Standard prefix sizes per site and network. Records in the address management tool.

**Why it is needed.** IPv6 space is abundant, so the plan can be simple and regular. Its value lies in consistency, not conservation.

**Example.** The retailer enabled dual stack on its public web shop and APIs in year 1. Its new Kubernetes clusters in year 2 used IPv6 internally, which ended its address shortage in the cloud block.

> [!WARNING]
>
> ### Common Pitfall
>
> IPv6 nobody watches. Laptops and servers use IPv6 by default on office networks. The firewall filters only IPv4. An attacker on the guest network reaches devices over IPv6. Manage IPv6 explicitly or disable it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the IPv6 approach for the next three years.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Public services and new clusters | Address pressure in cloud, public users on IPv6 | Targeted benefits; dual work in those areas |
> | Dual stack everywhere | Regulation or customers require it | Complete; large effort |
> | IPv4 only, IPv6 disabled | No pressure and limited skills | Least effort; growing constraints later |

<a id="sec-enterprise-dns"></a>

## 13.3 Enterprise DNS

DNS translates names into addresses for every connection. This section covers an enterprise design that works across places. <a href="#fig-13-3">Figure 13.3</a> shows public and private DNS and the forwarding between places.



<a id="fig-13-3"></a>

![Enterprise DNS: public, private and forwarding between places](../../assets/diagrams/rendered/ch13-dns.png)

*Figure 13.3: Enterprise DNS: public, private and forwarding between places*



<a id="sec_13_3_1"></a>

### 13.3.1 Public DNS and Domains

**Definition.** Public DNS publishes the enterprise’s domains to the internet, so customers and partners can find its services.

**Purpose.** It makes services reachable and protects the enterprise’s brands.

**What it includes.** Authoritative DNS hosted by resilient providers. Domain registrations with registrars under enterprise control. Security extensions to sign zones. Monitoring of records and expiry. Consolidation of domains and registrars. The *Security Architecture Handbook*, [Section 11.4](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-dns-email-domain), covers DNS and domain security.

**Why it is needed.** A lapsed domain or hijacked DNS record can take a web shop offline or redirect customers. Consolidated, monitored domains reduce the risk.

<a id="sec_13_3_2"></a>

### 13.3.2 Private DNS

**Definition.** Private DNS resolves internal names for workloads, devices and services inside the enterprise’s networks.

**Purpose.** It lets systems find each other by name across places.

**What it includes.** Private zones in each cloud for workload names. Zones for directory services and on-premises systems. Private endpoint names for platform services (<a href="ch12-connecting-sites-and-clouds.md#sec-connecting-sites-clouds">Chapter 12</a>). A naming convention for zones.

**Why it is needed.** Without private DNS that spans places, applications use addresses in configuration, which break when systems move.

<a id="sec_13_3_3"></a>

### 13.3.3 Resolution across Places

**Definition.** Resolution across places forwards queries between cloud resolvers, hub resolvers and on-premises zones.

**Purpose.** It makes a name resolve the same way everywhere.

**What it includes.** Resolvers in hubs and in each cloud’s network landing zone. Forwarding rules for each zone. Conditional forwarding for partner zones. Redundant resolvers in each place. Tests of resolution from each site type.

**Why it is needed.** Many migration incidents are DNS incidents: a cloud workload cannot resolve an on-premises name, or a store resolves an old address. A designed resolution path prevents them.

<a id="sec_13_3_4"></a>

### 13.3.4 Protective DNS

**Definition.** Protective DNS blocks resolution of known malicious domains and logs queries for security monitoring.

**Purpose.** It stops many attacks at the first step.

**What it includes.** Resolvers or services that filter by threat intelligence. Logging of queries to the security monitoring system. Policies for categories of sites. Coverage for sites, offices and roaming users.

**Why it is needed.** Malware and phishing depend on DNS. Blocking known bad domains at resolution is cheap and effective.

<a id="sec_13_3_5"></a>

### 13.3.5 DNS Operations

**Definition.** DNS operations manage records, changes and monitoring of all zones.

**Purpose.** They keep DNS correct and available.

**What it includes.** Records managed as code, with reviews. Time-to-live values that allow fast changes during migrations. Monitoring of resolution and response times. Ownership per zone. Clean-up of stale records.

**Why it is needed.** Stale DNS records point to retired systems or, worse, to addresses now used by others. Records as code with owners keep zones clean.

**Example.** The retailer held about 640 domains with five registrars in year 0, and consolidated them to two registrars ([Chapter 11 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture)). Its private DNS had separate zones per country, with no forwarding to the cloud.

> [!WARNING]
>
> ### Common Pitfall
>
> DNS last. A migration wave moves applications to the cloud. Stores still resolve the old data centre addresses because forwarding was never set up. Design resolution across places before the first wave.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where private DNS resolution is hosted.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Cloud provider resolvers plus hub resolvers | Primary cloud with hubs in colocation | Native integration; forwarding rules to manage |
> | Enterprise DNS suite everywhere | Many places and strong DNS team | One system; licences and operations |
> | Directory service DNS extended to clouds | Directory is central and stays | Familiar; scaling and resilience limits |

<a id="sec-network-standards-reference"></a>

## 13.4 Network Standards and Reference Designs

Standards and reference designs make the network repeatable. This section describes them. <a href="#fig-13-4">Figure 13.4</a> builds each site type’s design from standard components.



<a id="fig-13-4"></a>

![Reference designs per site type, built from standard components](../../assets/diagrams/rendered/ch13-ref.png)

*Figure 13.4: Reference designs per site type, built from standard components*



<a id="sec_13_4_1"></a>

### 13.4.1 Standard Components

**Definition.** Standard components are the approved equipment models, software versions and services for each network role.

**Purpose.** They limit variety and make support efficient.

**What it includes.** Approved models for routers, switches, access points and firewalls. Approved software versions and upgrade paths. End-of-support dates. Spares policy. Exceptions with expiry.

**Why it is needed.** Every additional model or version adds testing, spares and skills. Standards keep variety low.

<a id="sec_13_4_2"></a>

### 13.4.2 Reference Designs

**Definition.** A reference design is the standard network design for a type of site or environment.

**Purpose.** It makes every site of a type alike.

**What it includes.** Designs for store sizes, warehouse, office, hub and cloud network landing zone. Topology, segments, addressing blocks, routing, security zones and monitoring. Bill of materials. Test procedures. Versions with change history.

**Why it is needed.** Reference designs let new sites be built quickly and supported uniformly. Sites that deviate become the sites with most incidents.

<a id="sec_13_4_3"></a>

### 13.4.3 Segmentation Standards

**Definition.** Segmentation standards define the network zones and segments that every design must include.

**Purpose.** They implement security zones consistently.

**What it includes.** The enterprise’s zones, such as payment, store devices, staff, guest, management and building systems. Rules between zones. Mapping of zones to segments in each design. The *Security Architecture Handbook*, [Section 11.1](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-segmentation), sets the zones; this standard maps them to network designs.

**Why it is needed.** Segmentation is only as good as its most inconsistent site. Standards make the same zones exist everywhere.

<a id="sec_13_4_4"></a>

### 13.4.4 Naming Standards

**Definition.** Naming standards define how devices, networks, sites and DNS names are named.

**Purpose.** They make names meaningful and automation reliable.

**What it includes.** Site codes. Device names with role, site and index. Network and subnet names. DNS zone and record conventions. Tags in cloud networks.

**Why it is needed.** Names that follow rules can be parsed by tools and understood by people during incidents. Random names slow both.

<a id="sec_13_4_5"></a>

### 13.4.5 Lifecycle and Compliance

**Definition.** Lifecycle and compliance track whether sites and devices match current standards.

**Purpose.** It keeps the estate converging rather than drifting.

**What it includes.** Reports of sites per design version. Devices past end of support. Configuration drift from templates. Plans to bring non-compliant sites into line. Links to refresh planning (<a href="ch20-infrastructure-standards-and-lifecycle.md#sec-infrastructure-standards-lifecycle">Chapter 20</a>).

**Why it is needed.** Standards decay without compliance checks. Measured drift shows where to spend upgrade effort.

**Example.** The retailer’s site template defined seven segments for stores and data centres ([Chapter 11 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture)). In year 0, 38 stores, mostly acquired ones, did not follow it.

> [!WARNING]
>
> ### Common Pitfall
>
> Reference design in a slide deck. The reference design exists as a presentation. Engineers build sites from memory and each differs. Keep designs as templates in the source of truth and build from them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how strictly sites must follow the reference design.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | All sites, converged during refresh | Sites are many and similar | Uniform estate; refresh plan needed |
> | New sites only | Existing sites work and budgets are tight | Low cost; mixed estate for years |
> | All sites within a deadline | Security or compliance requires it | Fast convergence; dedicated budget |

<a id="sec-network-source-of-truth"></a>

## 13.5 Source of Truth for the Network

Automation needs a record of how the network should be. This section describes the network source of truth. <a href="#fig-13-5">Figure 13.5</a> shows the source of truth driving automation and checked against reality.



<a id="fig-13-5"></a>

![The source of truth drives automation and is checked against reality](../../assets/diagrams/rendered/ch13-sot.png)

*Figure 13.5: The source of truth drives automation and is checked against reality*



<a id="sec_13_5_1"></a>

### 13.5.1 What a Source of Truth Holds

**Definition.** A network source of truth is the authoritative record of the intended network: sites, devices, interfaces, addresses, circuits and their relationships.

**Purpose.** It gives automation and people one place to read what should exist.

**What it includes.** Sites and their types. Devices with models, roles and versions. Interfaces, links and circuits with carriers. Address allocations and VLANs. Configuration data for templates. Relationships to the infrastructure inventory (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>).

**Why it is needed.** Automation without a source of truth either encodes data in scripts or reads it from devices, which copies errors. A source of truth separates intent from reality.

<a id="sec_13_5_2"></a>

### 13.5.2 Intent and Discovery

**Definition.** Intent is what the source of truth says should exist; discovery is what is found on the network.

**Purpose.** Comparing them finds drift and unrecorded changes.

**What it includes.** Discovery tools that read device configurations and cloud APIs. Reports of differences. Rules for which side wins: intent for configuration, discovery for new devices to record. Regular comparison.

**Why it is needed.** Without comparison, the source of truth drifts from reality and stops being trusted. Regular checks keep both aligned.

<a id="sec_13_5_3"></a>

### 13.5.3 Automation from the Source of Truth

**Definition.** Automation from the source of truth generates and applies configurations from recorded intent.

**Purpose.** It makes changes consistent and repeatable.

**What it includes.** Templates per device role and site type. Pipelines that render, test and apply. Changes made in the source of truth, not on devices. Rollback to the previous intent. The *Infrastructure Engineering Handbook* covers network automation.

**Why it is needed.** Changes made by editing the source of truth are reviewed and recorded. They also apply the same way to 220 stores.

<a id="sec_13_5_4"></a>

### 13.5.4 Integration with Other Records

**Definition.** Integration links the network source of truth with the infrastructure inventory, IPAM, carrier contracts and monitoring.

**Purpose.** It avoids duplicated and conflicting records.

**What it includes.** One record per fact, with links between tools. Circuit records linked to contracts (<a href="ch14-network-sourcing-and-wireless.md#sec-network-sourcing-wireless">Chapter 14</a>). Devices linked to the inventory and configuration database (<a href="ch15-cloud-operating-model-and-organization.md#sec-cloud-operating-model">Chapter 15</a>). Monitoring targets generated from the source of truth.

**Why it is needed.** Several tools holding the same facts disagree within months. Defining which tool owns which fact keeps them consistent.

<a id="sec_13_5_5"></a>

### 13.5.5 Ownership and Data Quality

**Definition.** Ownership and data quality assign responsibility for the source of truth’s content and measure its accuracy.

**Purpose.** It keeps the source of truth trustworthy.

**What it includes.** An owner for the tool and for each data domain. Measures of completeness and accuracy from discovery. Rules that changes go through the source of truth. Regular clean-up.

**Why it is needed.** A source of truth that is 80 % right is not trusted, and people go back to devices. Ownership and measures keep it close to complete.

**Example.** The retailer adopted an open-source source of truth in year 1, loaded from discovery and the store template. By the end of year 2, 98 % of store devices matched their recorded intent.

> [!WARNING]
>
> ### Common Pitfall
>
> Source of truth by import only. The team imports device data once and never compares it again. Six months later engineers stop trusting it and work from devices. Run discovery and drift checks continuously.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what drives network changes.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Source of truth and pipelines | Automation skills and tools exist | Consistent, auditable changes; investment upfront |
> | Templates with manual application | Partial automation | Better consistency; drift remains |
> | Device-by-device changes | Small, stable networks | No tooling; errors and drift |

<a id="sec-untangling-overlapping-addresses"></a>

## 13.6 Worked Example — Untangling Overlapping Addresses after the Acquisition

**Context and constraints.** The 40 acquired stores used the same 192.168.x range in every store, with translation at each store router. Nineteen of the retailer’s first 31 cloud accounts used the provider’s default range. Two country store ranges overlapped with those cloud networks. The new WAN (<a href="ch11-wide-area-networking.md#sec-wide-area-networking">Chapter 11</a>) and the transit hub (<a href="ch12-connecting-sites-and-clouds.md#sec-connecting-sites-clouds">Chapter 12</a>) needed unique addresses everywhere.

**Approach.** The network architect wrote an address plan with blocks for clouds, sites, hubs and acquisitions, and loaded it into the IP address management tool. New cloud accounts received ranges automatically through the landing zone.

<a id="tbl-13-2"></a>



Table 13.2: The retailer’s addressing before and after the new plan

| Area | Before | After |
|:---|:---|:---|
| Acquired stores | Same 192.168.x range in all 40 stores | Unique /22 per store from the sites block, set during the WAN move |
| Cloud accounts | 19 of 31 on default range | All 42 from the cloud block; 19 readdressed or rebuilt |
| Overlapping country ranges | Two countries overlapped cloud | Cloud networks moved; store ranges kept |
| Allocation | Spreadsheets and defaults | IP address management tool, automated through landing zone |
| Kubernetes clusters | Large IPv4 networks per cluster | IPv6 inside clusters from year 2 |



**Decisions.** The acquired stores were readdressed during their WAN move, so each store changed only once. Cloud accounts with simple workloads were rebuilt from code in new ranges; four with complex databases were readdressed in place. <a href="#fig-13-6">Figure 13.6</a> follows the new address plan and the readdressing done with the WAN and cloud moves.



<a id="fig-13-6"></a>

![Untangling addresses: one plan, readdressing with the WAN move and the cloud rebuild. Dashed arrows: the failure path and its fix](../../assets/diagrams/rendered/ch13-addr.png)

*Figure 13.6: Untangling addresses: one plan, readdressing with the WAN move and the cloud rebuild. Dashed arrows: the failure path and its fix*



**Failure scenario.** In the first readdressed store, payment terminals stopped working: their configuration held the old address of the store payment gateway, not a name. The store fell back to offline card limits for three hours. The fix changed terminal configuration to use a DNS name, pushed by the terminal vendor before further moves, which delayed the rollout by four weeks.

**Outcome.** By the end of year 2, no internal ranges overlapped, all networks were allocated from the plan, and cloud accounts received ranges in minutes. The acquisition block and its translation process were kept for future acquisitions.

> [!NOTE]
>
> ### Review Checklist — Addressing, Naming and Network Standards
>
> - □ One address plan covers sites, data centres, hubs and every cloud.
> - □ Cloud networks receive ranges from the plan through the landing zone, never by default.
> - □ Address allocations are recorded in a tool used by automation.
> - □ A block and a process exist for partners and acquisitions.
> - □ IPv6 is managed explicitly where enabled, and adopted where it removes constraints.
> - □ Names resolve the same way from stores, offices, hubs and clouds.
> - □ Domains are consolidated, monitored and protected.
> - □ Reference designs live as templates in the source of truth.
> - □ Discovery compares the network with its recorded intent.

*Developed as a case:* [A new WAN for 220 stores, two colocation hubs and addresses that no longer overlap](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/store-network/index.html).

<a id="sec_13_7"></a>

## 13.7 Chapter Review

<a id="sec_13_7_1"></a>

### 13.7.1 Key Takeaways

- One hierarchical address plan and an IP address management tool prevent overlaps and enable summaries.
- Cloud defaults and acquisitions are the main sources of overlap.
- IPv6 is adopted from the outside in: public services and new clusters first.
- Enterprise DNS needs designed resolution across places, protective filtering and records as code.
- Reference designs and standard components make sites alike; compliance checks show drift.
- A network source of truth separates intent from reality and drives automation.

<a id="sec_13_7_2"></a>

### 13.7.2 Review Questions

1.  How many of your cloud networks use a provider’s default range?
2.  What would happen to addressing if you acquired a company tomorrow?
3.  Where is IPv6 enabled in your networks today, and who manages it?
4.  Does a cloud workload resolve an on-premises name the same way a store does?
5.  Which tool holds the intended state of your network, and how accurate is it?

<a id="sec_13_8"></a>

## 13.8 Further Reading

- <span data-source="rfc-1918">RFC 1918</span>, *Address Allocation for Private Internets*.
- <span data-source="rfc-8200">RFC 8200</span>, *Internet Protocol, Version 6 (IPv6) Specification*.
- *Security Architecture Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture) (Network Security Architecture), Sections 11.1 on segmentation and 11.4 on DNS and domains.

---

← [12. Connecting Sites and Clouds](ch12-connecting-sites-and-clouds.md) · [Contents](../../README.md) · [14. Network Sourcing and Wireless](ch14-network-sourcing-and-wireless.md) →
