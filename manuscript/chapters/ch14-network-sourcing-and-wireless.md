← [13. Addressing, Naming and Network Standards](ch13-addressing-naming-and-network-standards.md) · [Contents](../../README.md) · [15. Cloud Operating Model and Organization](ch15-cloud-operating-model-and-organization.md) →

<a id="sec-network-sourcing-wireless"></a>

# 14. Network Sourcing and Wireless

Most of an enterprise’s network is bought: circuits from carriers, equipment from vendors, operation from managed service providers and, increasingly, the whole network as a subscription. Wireless has become the main access network in stores, warehouses and offices, and private cellular networks are emerging for sites where Wi-Fi falls short. These choices tie the enterprise to suppliers for years and decide how well it can change. This chapter covers carriers and telecom contracts, managed network services and network as a service, Wi-Fi, private cellular networks and measuring network suppliers. It closes with the retailer choosing carriers for its 220 stores.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Carrier contracts for many sites must be renewed or retendered.
> - The network team is too small to run all domains and considers a managed provider.
> - Vendors offer network equipment and operation as a subscription.
> - Store or warehouse Wi-Fi cannot support new handhelds, cameras or robots.
> - A warehouse or plant asks for private 5G.

> [!TIP]
>
> ### Key Takeaway
>
> Network sourcing separates what to buy from whom: transport from carriers, platforms from vendors, operation from providers, with the enterprise keeping policy and design. Wireless is designed from coverage and device needs. Suppliers are measured on the outcomes the business feels, and contracts are timed with the network roadmap.

<a id="sec-carriers-telecom-contracts"></a>

## 14.1 Carriers and Telecom Contracts

Carriers supply the links that connect sites and hubs. This section covers how to buy from them. <a href="#fig-14-1">Figure 14.1</a> compares the carrier sourcing models for many sites.



<a id="fig-14-1"></a>

![Carrier sourcing models for many sites](../../assets/diagrams/rendered/ch14-carriers.png)

*Figure 14.1: Carrier sourcing models for many sites*



<a id="sec_14_1_1"></a>

### 14.1.1 What Carriers Supply

**Definition.** Carriers supply the physical and logical links between sites, hubs and the internet: fibre, broadband, private circuits, cellular data and internet transit.

**Purpose.** Their quality and reach decide the network’s availability and cost.

**What it includes.** Access links to each site. Internet transit at hubs. Private circuits where still used. Cellular data plans for backup. Installation, repair and support. Service levels per link type.

**Why it is needed.** The best network design fails if links are late, slow to repair or unavailable in some areas. Carrier choice is as important as design.

<a id="sec_14_1_2"></a>

### 14.1.2 Sourcing Models

**Definition.** Carrier sourcing models describe how the enterprise buys links: from one carrier per country, from an aggregator of many local providers, or a mix.

**Purpose.** They balance coverage, price and management effort.

**What it includes.** Single carrier per country: one contract and support, limited coverage and price competition. Aggregator: one contract covering many local providers, with the best local option per site. Mix: carriers for hubs and large sites, aggregator for small sites. Cellular providers for backup, chosen for coverage.

**Why it is needed.** With internet transport, the best link for each site comes from different providers. Aggregators make that manageable; single carriers make it simple but costly.

<a id="sec_14_1_3"></a>

### 14.1.3 Contract Terms

**Definition.** Carrier contract terms set prices, durations, service levels, change rights and exit conditions.

**Purpose.** They decide flexibility for the network roadmap.

**What it includes.** Term per link and for the master agreement. Rights to add, move and cancel sites. Service levels for availability and time to repair, with credits. Installation lead times. Early termination fees. Co-terminus clauses that align end dates. Price reviews.

**Why it is needed.** Network roadmaps depend on contract dates. Co-terminus clauses and cancellation rights let the enterprise change the network without paying exit fees.

<a id="sec_14_1_4"></a>

### 14.1.4 Diversity and Shared Infrastructure

**Definition.** Diversity checks ensure that links from different carriers do not share the same physical infrastructure.

**Purpose.** They make backup links real backups.

**What it includes.** Questions to carriers on physical routes and exchanges. Wholesale relationships that put two brands on one network. Records of each site’s paths. Different technologies for backup, such as cellular.

**Why it is needed.** Many local providers resell the same incumbent infrastructure. Two contracts may still mean one cable.

<a id="sec_14_1_5"></a>

### 14.1.5 Telecom Expense Management

**Definition.** Telecom expense management tracks invoices, inventories and usage of all telecom services.

**Purpose.** It finds errors, unused services and savings.

**What it includes.** Inventory of circuits and services, linked to sites (<a href="ch13-addressing-naming-and-network-standards.md#sec-addressing-naming-standards">Chapter 13</a>). Invoice checks against contracts. Detection of services still billed after closure. Usage reports for cellular plans. Annual review of costs per site.

**Why it is needed.** Telecom bills are complex and often wrong. Circuits for closed sites are commonly billed for years. Tracking pays for itself.

**Example.** In year 0 the retailer had nine carriers, one per country, for stores. Its inventory found 23 circuits still billed for closed sites and offices, costing about 160,000 euros a year.

> [!WARNING]
>
> ### Common Pitfall
>
> Exit fees in the small print. The enterprise signs a five-year carrier agreement with each site on its own term. When the WAN is replaced, half the sites have years left and early termination fees. Negotiate co-terminus dates and cancellation rights.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to source store links across nine countries.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Aggregator for all stores | Many small sites, internet transport | Best local link per site; one more party between enterprise and provider |
> | One carrier per country | Carriers cover all sites well | Simple support; less price competition |
> | Carrier per country for fibre, aggregator for gaps | Coverage varies by country | Balanced; two models to manage |

<a id="sec-managed-network-naas"></a>

## 14.2 Managed Network Services and Network as a Service

Many enterprises buy network operation as a service. This section covers the models and what to keep. <a href="#fig-14-2">Figure 14.2</a> shows who is responsible for what in each sourcing model.



<a id="fig-14-2"></a>

![Responsibility split in network sourcing models](../../assets/diagrams/rendered/ch14-naas.png)

*Figure 14.2: Responsibility split in network sourcing models*



<a id="sec_14_2_1"></a>

### 14.2.1 Managed Network Services

**Definition.** A managed network service is a contract under which a provider operates part or all of the enterprise’s network to agreed service levels.

**Purpose.** It gives operation capacity and skills that the enterprise does not keep.

**What it includes.** Scope by domain: stores, offices, data centre, cloud networks. Monitoring, incident handling, changes and upgrades. Service levels for availability, response and change times. Equipment owned by the enterprise or the provider. Reporting and service reviews.

**Why it is needed.** Managed services suit enterprises whose network teams are small compared with the number of sites. They work when the enterprise keeps design authority and can measure the provider.

<a id="sec_14_2_2"></a>

### 14.2.2 Network as a Service

**Definition.** Network as a service delivers network equipment, software and operation as a subscription, priced per site, user or port.

**Purpose.** It turns network capital spending into operating spending and shifts lifecycle to the provider.

**What it includes.** Provider-owned equipment refreshed by the provider. Subscription per site, user or access point. Cloud-managed platforms. Service levels and portals. Terms of three to seven years. Offers from vendors, carriers and integrators.

**Why it is needed.** Network as a service removes refresh planning and capital budgets. It also binds the enterprise to one provider’s platform for the contract term, with exit and transition costs at the end.

<a id="sec_14_2_3"></a>

### 14.2.3 What the Enterprise Keeps

**Definition.** The retained network function is the capability the enterprise keeps when it buys network operation.

**Purpose.** It lets the enterprise direct, audit and replace providers.

**What it includes.** Network architecture and standards. Policies, such as SD-WAN and segmentation rules. Source of truth and address plan (<a href="ch13-addressing-naming-and-network-standards.md#sec-addressing-naming-standards">Chapter 13</a>). Supplier management and measurement. Security requirements and audits. A few engineers who can verify provider work.

**Why it is needed.** Enterprises that outsource everything lose the ability to judge proposals or change providers. A small retained team protects their options.

<a id="sec_14_2_4"></a>

### 14.2.4 Transitions between Providers

**Definition.** A transition moves network operation from one provider to another, or back in house.

**Purpose.** It lets the enterprise change providers without disrupting the network.

**What it includes.** Exit clauses: documentation, configuration exports, knowledge transfer, overlap period. Ownership of equipment and licences at contract end. Data in provider tools, such as monitoring history. A transition plan with milestones.

**Why it is needed.** Network transitions fail on missing documentation and equipment tied to the old provider. Clauses agreed at signing make them possible.

<a id="sec_14_2_5"></a>

### 14.2.5 Choosing the Model by Domain

**Definition.** Choosing the model by domain applies different sourcing models to stores, offices, hubs and cloud networks.

**Purpose.** It matches each domain’s needs and the team’s strengths.

**What it includes.** Stores: often managed or co-managed, because of scale. Offices: self-run or network as a service. Hubs and cloud networks: usually self-run or co-managed, because they change with the cloud platform. Security edge: with the security function.

**Why it is needed.** One model for all domains rarely fits. Choosing per domain keeps control where change is frequent and buys capacity where scale dominates.

<a id="tbl-14-1"></a>



Table 14.1: Market examples of cloud-managed and open-source network platforms (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Cloud-managed network platforms offered as a service | <span data-product="cisco-meraki">Cisco Meraki</span>, <span data-product="hpe-aruba-central">HPE Aruba Central</span>, <span data-product="juniper-mist">HPE Mist</span> | Device range, AI-assisted operations, subscription terms |
| Open-source network operating systems | <span data-product="sonic">SONiC</span> | Disaggregated switching on standard hardware; mostly data centre and large campus use |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The retailer kept its managed service provider for store and warehouse networks, but moved to co-management: the provider ran the platform, the retailer’s network team owned SD-WAN policy, addresses and the source of truth.

> [!WARNING]
>
> ### Common Pitfall
>
> Policy outsourced with operation. The provider operates the store network and also sets its policies and addressing. When the enterprise retenders, nobody can describe the network the new provider must run. Keep policy, addresses and the source of truth.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the sourcing model for store networks.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Managed service with retained policy | Many stores, small network team | Capacity and scale; supplier management needed |
> | Network as a service | Wish to avoid capital and refresh, stable design | Predictable costs; long dependence on one platform |
> | Self-run | Strong team and automation | Control; staffing for scale |

<a id="sec-wifi-sites"></a>

## 14.3 Wi-Fi in Stores, Warehouses and Offices

Wireless is the main access network in most sites. This section covers its design and lifecycle. <a href="#fig-14-3">Figure 14.3</a> shows the Wi-Fi design derived from devices and coverage needs.



<a id="fig-14-3"></a>

![Designing Wi-Fi from devices and coverage needs](../../assets/diagrams/rendered/ch14-wifi.png)

*Figure 14.3: Designing Wi-Fi from devices and coverage needs*



<a id="sec_14_3_1"></a>

### 14.3.1 Wi-Fi Needs by Site Type

**Definition.** Wi-Fi needs by site type describe the devices, coverage and capacity each kind of site requires.

**Purpose.** They drive the design and budget per site.

**What it includes.** Stores: handhelds, electronic shelf labels, tablets, staff and guest access. Warehouses: scanners, vehicle terminals, robots, coverage between high racks and in cold rooms. Offices: laptops, phones, video, density in meeting rooms. Roaming without drops for voice and scanners.

**Why it is needed.** A warehouse designed like an office loses connections behind racks. Needs by site type prevent costly redesign.

<a id="sec_14_3_2"></a>

### 14.3.2 Standards and Bands

**Definition.** Wi-Fi standards and bands set the speed, capacity and range available to devices.

**Purpose.** They decide what new devices can use and how long access points remain useful.

**What it includes.** Wi-Fi 6 and 6E, based on IEEE 802.11ax, and Wi-Fi 7, based on IEEE 802.11be. Bands at 2.4, 5 and 6 GHz, where the 6 GHz band is allowed. Device support, which lags access points by years. Security with WPA3.

**Why it is needed.** Buying access points that support newer standards extends their useful life, but the benefit depends on devices. Many handhelds stay on older standards for years.

<a id="sec_14_3_3"></a>

### 14.3.3 Surveys and Design

**Definition.** Wi-Fi surveys measure radio conditions on site, and design places access points to meet coverage and capacity.

**Purpose.** They make coverage predictable before installation.

**What it includes.** Predictive design from floor plans. On-site surveys for complex sites, such as warehouses. Validation after installation. Standard designs for store formats. Redesign when layouts change.

**Why it is needed.** Stores change layouts and stock; warehouses change racks. Designs that ignore this develop dead spots that only appear when staff complain.

<a id="sec_14_3_4"></a>

### 14.3.4 Segmentation and Security

**Definition.** Wi-Fi segmentation and security separate wireless users and devices by role and protect access.

**Purpose.** They keep guest and device traffic away from business systems.

**What it includes.** Separate networks or roles for staff, devices, payment-related devices and guests. Authentication by certificates for managed devices. Isolation of guest clients. Detection of rogue access points. Mapping to the segmentation standard (<a href="ch13-addressing-naming-and-network-standards.md#sec-addressing-naming-standards">Chapter 13</a>).

**Why it is needed.** Wireless reaches beyond walls. Weak segmentation turns a car park into an entry point.

<a id="sec_14_3_5"></a>

### 14.3.5 Lifecycle and Operations

**Definition.** Wi-Fi lifecycle and operations cover monitoring, updates, refresh and support of wireless networks.

**Purpose.** They keep wireless reliable as devices and sites change.

**What it includes.** Cloud-managed controllers with central monitoring. Client experience measures, such as connection success and roaming time. Firmware updates in rings. Refresh every five to seven years, aligned with device refresh. Spares.

**Why it is needed.** Users experience Wi-Fi problems as application problems. Client measures help the support desk find the real cause.

**Example.** The retailer’s stores used access points from three generations. The planned electronic shelf labels and new handhelds needed better coverage in back rooms and cold rooms than the oldest stores offered.

> [!WARNING]
>
> ### Common Pitfall
>
> Access points bought for today’s devices. The enterprise buys the cheapest access points that support current handhelds. Two years later, new cameras and labels need capacity the network lacks. Size for the device roadmap, not only today’s devices.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide when to refresh store Wi-Fi.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | With store refurbishments | Refurbishments are frequent and current Wi-Fi works | Low disruption; older stores wait |
> | With the device rollout | New devices need better coverage | Aligned benefits; tight coordination |
> | Fleet-wide at once | Current access points reach end of support | Uniform estate; large one-off cost |

<a id="sec-private-cellular"></a>

## 14.4 Private Cellular Networks

Private 4G and 5G networks offer an alternative to Wi-Fi for some sites. This section covers when they fit. <a href="#fig-14-4">Figure 14.4</a> shows the components of a private cellular network.



<a id="fig-14-4"></a>

![Private cellular network components](../../assets/diagrams/rendered/ch14-p5g.png)

*Figure 14.4: Private cellular network components*



<a id="sec_14_4_1"></a>

### 14.4.1 What Private Cellular Offers

**Definition.** A private cellular network is a 4G or 5G network dedicated to one enterprise’s site, with its own radio units, core functions and devices.

**Purpose.** It gives predictable coverage, mobility and capacity where Wi-Fi struggles.

**What it includes.** Radio units covering large indoor or outdoor areas. Core functions on site or hosted. Spectrum from local licences, shared spectrum or a mobile operator. Devices with SIM or eSIM. Strong mobility for vehicles and robots. Predictable latency.

**Why it is needed.** Large warehouses, ports, plants and yards with moving equipment suffer from Wi-Fi roaming and interference. Private cellular can serve them better.

<a id="sec_14_4_2"></a>

### 14.4.2 Spectrum Options

**Definition.** Spectrum options describe how the enterprise gains the right to use radio frequencies for a private network.

**Purpose.** They decide feasibility and cost per country.

**What it includes.** Local licences for enterprise use, offered in some countries. Shared spectrum frameworks in others. Networks provided by mobile operators using their spectrum. Unlicensed options with different characteristics. Rules differ by country and change.

**Why it is needed.** Spectrum availability varies across the countries an enterprise operates in. A design that works in one country may not be allowed in another.

<a id="sec_14_4_3"></a>

### 14.4.3 Delivery Models

**Definition.** Delivery models for private cellular describe who builds and runs the network.

**Purpose.** They match the network to the enterprise’s skills.

**What it includes.** Mobile operator-delivered private networks. Integrator-delivered networks with vendor equipment. Cloud provider offers with hosted core functions. Self-built with open components, for advanced teams. Managed service terms.

**Why it is needed.** Few enterprises have cellular skills. Operator or integrator delivery is the usual path, with the enterprise owning requirements and measures.

<a id="sec_14_4_4"></a>

### 14.4.4 When Wi-Fi Is Enough

**Definition.** The Wi-Fi-first rule uses Wi-Fi unless a site has needs it cannot meet.

**Purpose.** It avoids running two wireless technologies without reason.

**What it includes.** Indoor sites with standard devices: Wi-Fi. Large outdoor areas, high-speed mobility, interference or many machines: consider private cellular. Device availability with cellular modules. Total cost including devices.

**Why it is needed.** Private cellular adds cost and complexity. Most stores and offices are better served by well-designed Wi-Fi.

<a id="sec_14_4_5"></a>

### 14.4.5 Integration with the Enterprise Network

**Definition.** Integration connects the private cellular network to the enterprise network, identity and security.

**Purpose.** It makes cellular devices first-class members of the network.

**What it includes.** Connection of the core to the site network and segments. Device identity and SIM management. Policies for traffic and access. Monitoring in common tools. Security controls equal to Wi-Fi.

**Why it is needed.** A private network outside enterprise controls becomes a shadow network. Integrating it keeps security and operations consistent.

<a id="tbl-14-2"></a>



Table 14.2: Market examples of private cellular platforms and cores (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Private cellular platforms | <span data-product="celona">Celona</span>, <span data-product="ericsson-private-5g">Ericsson Private 5G</span>, <span data-product="nokia-dac">Nokia Digital Automation Cloud</span> | Indoor focus versus industrial campuses, core hosting, partner channels |
| Open-source cellular cores | <span data-product="free5gc">free5GC</span>, <span data-product="open5gs">Open5GS</span> | Self-built cores; needs specialist skills |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The retailer’s largest warehouse planned autonomous mobile robots in year 2. A survey showed Wi-Fi could cover them after redesign, so it chose Wi-Fi and kept private cellular as an option for its yard.

> [!WARNING]
>
> ### Common Pitfall
>
> 5G because it is new. A site deploys private 5G for handhelds that support only Wi-Fi. The network runs empty while staff carry two devices. Start from devices and needs.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the wireless technology for a large warehouse with robots.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Wi-Fi with a site-specific design | Indoor coverage, devices support Wi-Fi | Familiar; careful design for roaming |
> | Private cellular | Large areas, fast mobility, interference | Predictable coverage; spectrum, devices and skills |
> | Both, by area | Indoor Wi-Fi, outdoor yard cellular | Best fit per area; two networks |

<a id="sec-measuring-network-suppliers"></a>

## 14.5 Measuring Network Suppliers

Network suppliers deliver most of the network’s quality. This section covers how to measure them. <a href="#fig-14-5">Figure 14.5</a> orders the supplier measures from delivery to experience.



<a id="fig-14-5"></a>

![Supplier measures from delivery to experience](../../assets/diagrams/rendered/ch14-msup.png)

*Figure 14.5: Supplier measures from delivery to experience*



<a id="sec_14_5_1"></a>

### 14.5.1 Delivery Measures

**Definition.** Delivery measures track how quickly and reliably suppliers install and change services.

**Purpose.** They show whether suppliers can support the roadmap.

**What it includes.** Lead times for new links by site type and country. Percentage delivered on the promised date. Change request turnaround. Installation defects.

**Why it is needed.** Late installations delay store openings and migration waves. Measuring them shows which suppliers to rely on for urgent work.

<a id="sec_14_5_2"></a>

### 14.5.2 Operational Measures

**Definition.** Operational measures track availability and repair of services.

**Purpose.** They show whether suppliers meet service levels.

**What it includes.** Availability per link and per site. Mean and maximum time to repair. Incidents per supplier. Repeat faults. Service credits due and received.

**Why it is needed.** Supplier reports often show average availability that hides bad sites. Per-site measures find them.

<a id="sec_14_5_3"></a>

### 14.5.3 Experience Measures

**Definition.** Experience measures track what sites and users actually experience, independent of supplier reports.

**Purpose.** They connect supplier performance to business impact.

**What it includes.** SD-WAN telemetry of loss, latency and jitter. Application response times from sites. Wi-Fi client success rates. Store incidents attributed to the network. Surveys of site staff.

**Why it is needed.** Suppliers measure their own part; users feel the whole path. Experience measures show whether the network serves the business.

<a id="sec_14_5_4"></a>

### 14.5.4 Commercial Measures

**Definition.** Commercial measures track invoices, credits and cost trends per supplier.

**Purpose.** They keep costs under control and contracts honest.

**What it includes.** Invoice accuracy. Credits claimed versus due. Cost per site over time. Unused services. Benchmarks against market prices.

**Why it is needed.** Credits are rarely paid unless claimed. Tracking them turns service levels into real money and attention.

<a id="sec_14_5_5"></a>

### 14.5.5 Supplier Reviews

**Definition.** Supplier reviews discuss measures, issues and plans with each supplier at regular intervals.

**Purpose.** They drive improvement and alignment with the roadmap.

**What it includes.** Monthly operational reviews. Quarterly business reviews with roadmap and contract topics. Improvement plans for weak areas. Escalation for repeated failures. Records of agreements.

**Why it is needed.** Measures without reviews change nothing. Regular reviews make suppliers accountable and informed.

**Example.** After the WAN change, the retailer’s monthly review used SD-WAN telemetry to rank providers by store. Three local providers accounted for 40 % of store link incidents while serving 15 % of stores.

> [!WARNING]
>
> ### Common Pitfall
>
> Trusting supplier reports. The provider reports 99.9 % availability. Stores report frequent slowness. SD-WAN data shows high loss at peak on one provider’s links. Measure from the enterprise’s own telemetry.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the main measure in network supplier reviews.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Supplier-reported service levels | Early, before own telemetry exists | Easy; may hide problems |
> | Enterprise telemetry per site | SD-WAN and monitoring in place | Objective; needs data and analysis |
> | Business incidents attributed to network | Business focus is strong | Clear impact; slower to show causes |

<a id="sec-choosing-carriers-220-stores"></a>

## 14.6 Worked Example — Choosing Carriers for 220 Stores

**Context and constraints.** The new store WAN (<a href="ch11-wide-area-networking.md#sec-wide-area-networking">Chapter 11</a>) needed a fibre or broadband link and a cellular backup in each store, in nine countries. The old contracts used one carrier per country. They ended at the end of year 2 for 180 stores, and in year 1 for the 40 acquired stores. Store opening hours meant installation windows were tight.

**Approach.** Procurement and the network lead ran a tender with three lots: fixed access per country, cellular backup across all countries, and the managed SD-WAN service.

<a id="tbl-14-3"></a>



Table 14.3: The retailer’s network tender

| Lot | Bidders | Choice | Reason |
|:---|:---|:---|:---|
| Fixed access | 4 national carriers, 2 aggregators | Aggregator in six countries, national carrier in three | Best local link per site; national carriers stronger where fibre was theirs |
| Cellular backup | 3 operators, 1 aggregator of SIMs | SIM aggregator with two networks per SIM | Coverage across countries; network fallback |
| Managed SD-WAN | 3 providers | Incumbent managed service provider, co-managed | Knowledge of stores; retained policy |



**Decisions.** Contracts set co-terminus dates for all sites and cancellation rights. These covered closed stores and repeated breaches of the repair time. Contracts also set a time to repair of eight hours for store links, and exit assistance. The retailer kept its source of truth, address plan and SD-WAN policy. <a href="#fig-14-6">Figure 14.6</a> follows the three lots and the lead-time problem in two countries.



<a id="fig-14-6"></a>

![Choosing carriers: three lots, and the lead time problem found in two countries. Dashed arrows: the failure path and its fix](../../assets/diagrams/rendered/ch14-carriers6.png)

*Figure 14.6: Choosing carriers: three lots, and the lead time problem found in two countries. Dashed arrows: the failure path and its fix*



**Failure scenario.** In two countries, fibre lead times for 31 stores exceeded 90 days, which would have missed the old contract’s end. The cellular SIMs, chosen as backup, ran as primary links in those stores for up to four months, with traffic limits on video and updates. No store lost the network, but two stores ran on a single path until fibre arrived.

**Outcome.** All 220 stores had new links by the end of year 2. Store link incidents fell by about 60 % in the first year, measured by SD-WAN telemetry. The 23 billed circuits for closed sites were cancelled. The three weakest local providers were replaced in year 3 using the cancellation rights.

> [!NOTE]
>
> ### Review Checklist — Network Sourcing and Wireless
>
> - □ Carrier sourcing uses the best local link per site, through aggregators where useful.
> - □ Contracts have co-terminus dates and cancellation rights.
> - □ Physical diversity of links is verified with carriers.
> - □ Telecom inventory and invoices are checked yearly for unused services.
> - □ Each network domain has a deliberate sourcing model.
> - □ Policy, addresses and the source of truth stay with the enterprise.
> - □ Wi-Fi is designed from device and coverage needs per site type.
> - □ Private cellular is used only where Wi-Fi cannot meet needs.
> - □ Suppliers are measured with the enterprise’s own telemetry.

*Developed as a case:* [A new WAN for 220 stores, two colocation hubs and addresses that no longer overlap](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/store-network/index.html).

<a id="sec_14_7"></a>

## 14.7 Chapter Review

<a id="sec_14_7_1"></a>

### 14.7.1 Key Takeaways

- Network sourcing separates transport, platforms and operation, with the enterprise keeping policy and design.
- Aggregators help buy the best local link per site; contracts need co-terminus dates and cancellation rights.
- Managed services and network as a service add capacity, with exit terms agreed at signing.
- Wi-Fi remains the main access network; private cellular fits large, mobile or harsh sites.
- Suppliers are measured by delivery, operations, experience and commercial terms, using own telemetry.

<a id="sec_14_7_2"></a>

### 14.7.2 Review Questions

1.  How many carriers serve your sites, and when do their contracts end?
2.  Which telecom services are billed for sites you have closed?
3.  What network knowledge would you lose if your managed provider left tomorrow?
4.  Which of your sites have devices that Wi-Fi cannot serve well?
5.  Whose measures do you use in supplier reviews, theirs or yours?

<a id="sec_14_8"></a>

## 14.8 Further Reading

- *Security Architecture Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch18-ot-stores-and-iot.md#sec-ot-stores-iot) (OT, Stores and IoT): wireless and device security in stores and warehouses.
- *Security Architecture Handbook*, [Chapter 19](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem) (Third-Party and Ecosystem Security): assessing suppliers.
- <span data-source="nist-sp-800-215">NIST SP 800-215</span>, *Guide to a Secure Enterprise Network Landscape*.

---

← [13. Addressing, Naming and Network Standards](ch13-addressing-naming-and-network-standards.md) · [Contents](../../README.md) · [15. Cloud Operating Model and Organization](ch15-cloud-operating-model-and-organization.md) →
