← [5. Workload Placement Strategy](ch05-workload-placement-strategy.md) · [Contents](../../README.md) · [7. Private and Hybrid Cloud](ch07-private-and-hybrid-cloud.md) →

<a id="sec-data-centre-strategy"></a>

# 6. Data Centre Strategy

Many enterprises still own or lease data centres, even after years of cloud adoption. A data centre is a long commitment: a building, power contracts, cooling plant and staff that cost almost the same whether the halls are full or half empty. Deciding whether to keep, consolidate, move to colocation or close a data centre is therefore one of the largest decisions in an infrastructure strategy. This chapter covers the options for owned facilities, the standards for data centre design, and consolidation and exit programmes. It then covers energy and density, and how to run a data centre in its last years. It closes with the retailer closing its primary data centre.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A data centre lease, power contract or major plant refresh approaches.
> - The cloud strategy leaves a shrinking number of systems in owned facilities.
> - Regulators, customers or auditors ask about the resilience and energy use of facilities.
> - New workloads, such as AI training, need power densities the facility cannot supply.
> - Staff with data centre skills are leaving and are hard to replace.

> [!TIP]
>
> ### Key Takeaway
>
> A data centre strategy decides, for each facility, whether to keep, consolidate, move to colocation or exit, and by when. Standards give a common language for resilience and energy. An exit is a programme with a fixed end date, and the last years of a facility need as much care as the first.

<a id="sec-owned-colocation-exit"></a>

## 6.1 Owned, Colocation and Exit

Each facility the enterprise uses has a future: keep, consolidate, colocate or exit. This section describes the options and how to choose. <a href="#fig-6-1">Figure 6.1</a> shows the options for an owned data centre and the condition that decides each.



<a id="fig-6-1"></a>

![Options for an owned data centre and the condition that usually decides each](../../assets/diagrams/rendered/ch06-options.png)

*Figure 6.1: Options for an owned data centre and the condition that usually decides each*



<a id="sec_6_1_1"></a>

### 6.1.1 Keeping and Investing

**Definition.** Keeping a data centre means continuing to operate it and investing in its plant, security and capacity.

**Purpose.** It suits enterprises with large, steady loads and the skills to run facilities efficiently.

**What it includes.** Plant refresh every 10 to 15 years for power and cooling equipment. Capacity planning for power, cooling and space. Staff for operations, maintenance and security. Compliance with energy and safety rules. Investment cases that compare keeping with alternatives.

**Why it is needed.** Some enterprises, such as those with large steady compute or strict control needs, still run facilities cheaper and safer than alternatives. For most, the cost per server rises as the estate shrinks, because fixed costs stay.

<a id="sec_6_1_2"></a>

### 6.1.2 Consolidation

**Definition.** Consolidation reduces the number of data centres by moving workloads from several facilities into fewer.

**Purpose.** It lowers fixed costs and simplifies operations.

**What it includes.** Inventory of facilities with use, costs and contracts. Selection of the facilities to keep. Moves of workloads and hardware. Closing of the emptied facilities. Often the first step after mergers and acquisitions.

**Why it is needed.** Enterprises built by acquisition often run several half-empty facilities. Consolidating them can save more than any cloud migration in the same period.

<a id="sec_6_1_3"></a>

### 6.1.3 Moving to Colocation

**Definition.** Moving to colocation relocates the enterprise’s hardware from its own facility into a colocation operator’s facility.

**Purpose.** It ends the building and plant commitment while keeping systems on owned hardware.

**What it includes.** Selection of a colocation operator and site. Physical moves, often with a temporary second environment. New network connections, including on-ramps to clouds. Contracts for space and power. Remote hands for simple tasks. Operators differ in reach, interconnection and density more than in basic services.

<a id="tbl-6-1"></a>



Table 6.1: Market examples of colocation and interconnection providers (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Global colocation and interconnection | <span data-product="digital-realty">Digital Realty</span>, <span data-product="equinix">Equinix</span>, <span data-product="ntt-global-data-centers">NTT Global Data Centers</span> | Many metros, dense carrier and cloud on-ramp ecosystems |
| European colocation operators | <span data-product="data4">Data4</span>, <span data-product="iron-mountain-data-centers">Iron Mountain Data Centers</span>, <span data-product="telehouse">Telehouse</span> | Regional footprint, campuses near major cities, varying interconnection depth |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** Colocation is often the right home for what cannot move to cloud yet. It also places the enterprise’s network hub next to carriers and cloud on-ramps (<a href="ch12-connecting-sites-and-clouds.md#sec-connecting-sites-clouds">Chapter 12</a>).

<a id="sec_6_1_4"></a>

### 6.1.4 Exit

**Definition.** A data centre exit empties a facility of all workloads and hardware, then hands back or sells the building.

**Purpose.** It removes the facility’s fixed costs and risks entirely.

**What it includes.** A placement decision for every workload (<a href="ch05-workload-placement-strategy.md#sec-workload-placement">Chapter 5</a>). Migration waves to cloud, SaaS or colocation (<a href="ch09-migration-and-modernization-portfolio.md#sec-migration-modernization-portfolio">Chapter 9</a>). Decommissioning of hardware with secure data destruction. Termination of power, network and service contracts. Handover of the building. A fixed end date tied to the lease or sale.

**Why it is needed.** An exit without a fixed end date drags on, because the last systems are always the hardest. Linking the end date to a lease or contract makes it real.

<a id="sec_6_1_5"></a>

### 6.1.5 Choosing per Facility

**Definition.** Choosing per facility applies one of the options to each data centre, with a date and a reason.

**Purpose.** It turns the sourcing mix (<a href="ch03-sourcing-models-and-provider-selection.md#sec-sourcing-provider-selection">Chapter 3</a>) into commitments for each building.

**What it includes.** Facility facts: age, plant condition, capacity, costs, lease terms and risks. Workloads hosted and their placements. Options compared on cost, risk and time. A decision recorded in the strategy with a date. Review when facts change, such as a lease offer or plant failure.

**Why it is needed.** Facilities often carry decisions made by previous managers decades ago. Deciding each explicitly, with dates, shows the board what it pays for and when it can stop paying.

**Example.** In year 0 the retailer had two facilities: an owned primary data centre, built in 2009, and a secondary site in colocation. The primary’s cooling plant was due for replacement in year 2, at an estimated 2.4 million euros.

> [!WARNING]
>
> ### Common Pitfall
>
> Refreshing plant in a facility that will close. The enterprise replaces cooling units in a data centre it plans to exit in three years. The investment never pays back. Decide the facility’s future before approving plant refresh, and plan temporary measures if exit comes first.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the future of an owned primary data centre.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Keep and invest | Load is large and steady, plant is sound, and staff are available | Control; fixed costs and refresh for 10 or more years |
> | Move to colocation | Hardware must stay for years but the building is a burden | Lower fixed costs; move risk and colocation fees |
> | Exit | Most workloads can move to cloud or SaaS within the lease notice | Removes fixed costs; programme risk and dual running |

<a id="sec-standards-and-tiers"></a>

## 6.2 Data Centre Standards and Tiers

Standards describe how data centres are designed, built and run, and give a common language for resilience. This section introduces the main ones. <a href="#fig-6-2">Figure 6.2</a> orders the resilience classes by redundancy of power and cooling paths.



<a id="fig-6-2"></a>

![Resilience classes from basic to fault tolerant, by redundancy of power and cooling paths](../../assets/diagrams/rendered/ch06-tiers.png)

*Figure 6.2: Resilience classes from basic to fault tolerant, by redundancy of power and cooling paths*



<a id="sec_6_2_1"></a>

### 6.2.1 Design and Build Standards

**Definition.** Data centre design standards specify requirements for building, power, cooling, cabling, security and management of a facility.

**Purpose.** They give designers, operators and buyers a common basis for requirements and audits.

**What it includes.** The <span data-source="en-50600">EN 50600</span> series, published in Europe and adopted internationally as ISO/IEC 22237, covers construction, power, environmental control, cabling, security and management. <span data-source="ansi-tia-942">ANSI/TIA-942-C</span>, published in 2024, covers telecommunications infrastructure and rated levels for data centres. Both define classes or ratings of availability.

**Why it is needed.** Standards make requirements comparable across facilities and operators. A colocation contract that names a standard class is easier to verify than one that promises “high availability”.

<a id="sec_6_2_2"></a>

### 6.2.2 Availability Classes and Tiers

**Definition.** An availability class or tier describes how far a facility’s power and cooling paths are redundant and can be maintained without outage.

**Purpose.** It indicates how often the facility may fail and how it is maintained.

**What it includes.** Classes from basic to fault tolerant. Basic: single paths. Redundant components: spare units on a single path. Concurrently maintainable: any component can be maintained without stopping IT. Fault tolerant: any single failure is survived without outage. Some operators also use proprietary tier certifications for design and construction.

**Why it is needed.** Higher classes cost much more to build and run. Most enterprise workloads are better protected by spreading across two facilities or zones than by one facility of the highest class.

<a id="sec_6_2_3"></a>

### 6.2.3 Energy and Environmental Metrics

**Definition.** Energy metrics measure how efficiently a facility uses energy, water and renewable sources.

**Purpose.** They track efficiency and support reporting obligations.

**What it includes.** Power usage effectiveness, defined in <span data-source="iso-iec-30134-2-2026">ISO/IEC 30134-2</span>: total facility energy divided by IT equipment energy. Water usage effectiveness. Renewable energy factor. Energy reuse factor, such as heat sent to district heating. Metrics measured continuously, not estimated once.

**Why it is needed.** A power usage effectiveness of 2.0 means the facility spends as much energy on overhead as on IT. Many older enterprise facilities sit near that figure, while modern large facilities report values close to <a href="ch01-cloud-and-infrastructure-strategy-foundations.md#sec-business-to-infrastructure-strategy">1.2</a>.

<a id="sec_6_2_4"></a>

### 6.2.4 Regulatory Reporting

**Definition.** Regulatory reporting obliges data centre operators to disclose energy and sustainability data to public authorities.

**Purpose.** It makes data centre energy use visible and comparable.

**What it includes.** In the EU, the <span data-source="eu-directive-2023-1791">Energy Efficiency Directive</span> covers data centres with an IT power demand of at least 500 kW. Their operators report key performance indicators yearly to a European database. <span data-source="eu-regulation-2024-1364">Delegated Regulation (EU) 2024/1364</span> sets the first phase of the common rating scheme and lists the indicators. National laws may add stricter rules. Corporate sustainability reporting includes data centre emissions (<a href="ch21-sustainable-infrastructure.md#sec-sustainable-infrastructure">Chapter 21</a>).

**Why it is needed.** Facilities that were never measured must now report. Enterprises that plan to keep facilities need metering; those planning exit must still report until they close.

<a id="sec_6_2_5"></a>

### 6.2.5 Standards for Colocation and Cloud Providers

**Definition.** Standards for providers are the certifications and classes the enterprise requires from colocation and cloud operators.

**Purpose.** They make provider facilities meet the enterprise’s resilience, security and energy needs.

**What it includes.** Availability class or tier of each facility. Certification under <span data-source="iso-iec-27001">ISO/IEC 27001:2022</span> for security and <span data-source="iso-22301">ISO 22301</span> for continuity. Energy reporting under the directive. Physical security standards. Audit reports and site visits where the contract allows.

**Why it is needed.** Requirements stated as standards are easier to check than descriptions. They also let the enterprise compare offers from different operators.

**Example.** The retailer’s primary data centre had redundant components but was not concurrently maintainable. Its power usage effectiveness, first measured in year 0, was 1.9. The colocation site was concurrently maintainable and certified to ISO/IEC 27001.

> [!WARNING]
>
> ### Common Pitfall
>
> Paying for the highest tier everywhere. The enterprise requires fault-tolerant facilities for all colocation, including test systems. Costs double without benefit. Match the class to the workload’s tolerance, and protect important services by spreading them across sites.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the availability class required of a colocation facility.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Concurrently maintainable | Production workloads with recovery to a second site | Common and affordable; single failures may cause outages |
> | Fault tolerant | Important services without a second site in time | Highest single-site protection; much higher cost |
> | Redundant components only | Test, archive or workloads with long tolerances | Lowest cost; outages during maintenance |

<a id="sec-consolidation-exit-programmes"></a>

## 6.3 Consolidation and Exit Programmes

A data centre exit is a programme that runs for years. This section describes its structure. <a href="#fig-6-3">Figure 6.3</a> sets out the phases of an exit, from decision to handover.



<a id="fig-6-3"></a>

![Phases of a data centre exit, from decision to handover](../../assets/diagrams/rendered/ch06-exit.png)

*Figure 6.3: Phases of a data centre exit, from decision to handover*



<a id="sec_6_3_1"></a>

### 6.3.1 Setting the End Date

**Definition.** Setting the end date fixes the day by which the facility must be empty, tied to a lease, contract or sale.

**Purpose.** It gives every team a deadline that cannot drift.

**What it includes.** Lease notice periods, such as 18 months. Power and network contract end dates. Plant refresh dates that the exit avoids. A buffer of several months for the last systems. Board approval of the date.

**Why it is needed.** Without an end date, the exit competes with every other priority and loses. A date backed by a lease notice forces decisions.

<a id="sec_6_3_2"></a>

### 6.3.2 The Exit Plan

**Definition.** The exit plan lists every workload in the facility with its target place, migration wave and owner.

**Purpose.** It makes the exit traceable and complete.

**What it includes.** Inventory of every server, device and network service in the facility (Chapter 2). Target place per workload (<a href="ch05-workload-placement-strategy.md#sec-workload-placement">Chapter 5</a>). Waves, sequenced by dependency and risk (<a href="ch09-migration-and-modernization-portfolio.md#sec-migration-modernization-portfolio">Chapter 9</a>). Owners for each workload. Systems nobody claims, which are switched off after a warning period. Weekly tracking of remaining systems.

**Why it is needed.** The last 10 % of systems causes 50 % of the delay. A complete inventory and early decisions for difficult systems prevent the long tail.

<a id="sec_6_3_3"></a>

### 6.3.3 Network and Shared Services

**Definition.** Network and shared services are the functions a facility provides to others, such as WAN hubs, identity, and backup.

**Purpose.** They must be moved before the facility closes, often last.

**What it includes.** WAN and internet connections that terminate in the facility. Directory and name services. Backup infrastructure for other sites. Management tools. Interconnects to cloud. Each is moved to a new hub, usually in colocation or cloud (<a href="ch12-connecting-sites-and-clouds.md#sec-connecting-sites-clouds">Chapter 12</a>).

**Why it is needed.** Shared services are easy to forget because no application owner claims them. Missing one can cut off stores or offices after the facility closes.

<a id="sec_6_3_4"></a>

### 6.3.4 Decommissioning and Data Destruction

**Definition.** Decommissioning removes hardware from service; data destruction makes data on storage media unrecoverable.

**Purpose.** It closes the facility without data leaks or orphaned contracts.

**What it includes.** Shutdown after a final backup and owner sign-off. Destruction of storage media by certified methods, with certificates. Recycling or resale of hardware with records. Termination of maintenance contracts and licences. Updating the inventory and the configuration database.

**Why it is needed.** Hardware leaving a facility is a data leak risk. Certificates of destruction protect the enterprise in audits and incidents.

<a id="sec_6_3_5"></a>

### 6.3.5 Dual Running and Programme Cost

**Definition.** Dual running is the period when the facility and the new places both run and cost money.

**Purpose.** Managing it keeps the exit within its business case.

**What it includes.** Facility costs that continue until the last system leaves. Cloud and colocation costs that rise from the first wave. Staff who run both. Costs that fall only in steps, such as when a hall is emptied and its cooling switched off. Tracking against the business case (<a href="ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a>).

**Why it is needed.** The longer the exit, the more dual running costs. Emptying and shutting halls one by one brings savings earlier than leaving the whole facility half full.

**Example.** The retailer’s exit plan covered 980 virtual machines, 210 physical servers and 34 network and shared services in the primary data centre. Of the shared services, the store WAN hub and the backup system for stores were the hardest to move.

> [!WARNING]
>
> ### Common Pitfall
>
> Shared services discovered at the end. The application systems have all moved. In the last month the team finds that store printers authenticate against a directory server in the facility. Inventory shared services at the start and move them early.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to sequence the halls of a data centre exit.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Hall by hall | The facility has several halls with separate cooling | Earlier savings from shutting halls; more physical moves |
> | Workload type by type | Halls are mixed and cannot be shut separately | Simpler waves; savings only at the end |
> | Fast single move to colocation, then migrate | The end date is too close for migrations | Meets the date; double move for some workloads |

*Developed as a case:* [Closing the primary data centre and leaving a virtualization contract](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/datacentre-exit/index.html).

<a id="sec-energy-cooling-density"></a>

## 6.4 Energy, Cooling and Density

Energy and cooling decide what a facility can host and what it costs. This section covers the issues that affect strategy. <a href="#fig-6-4">Figure 6.4</a> shows rack density rising and the cooling each level needs.



<a id="fig-6-4"></a>

![Rising rack density and the cooling it requires](../../assets/diagrams/rendered/ch06-density.png)

*Figure 6.4: Rising rack density and the cooling it requires*



<a id="sec_6_4_1"></a>

### 6.4.1 Power Capacity

**Definition.** Power capacity is the electrical power a facility can deliver to IT equipment, with redundancy.

**Purpose.** It sets the limit on what the facility can host.

**What it includes.** Utility connection and its size. Transformers, switchgear and uninterruptible power supplies. Generators and fuel. Redundancy of each part. Contracted power in colocation, paid whether used or not. Lead times for new grid connections, which in some regions run to several years.

**Why it is needed.** Power, not space, is now the scarce resource in many regions. An enterprise that needs more power for new workloads may find its facility cannot get it in time.

<a id="sec_6_4_2"></a>

### 6.4.2 Cooling

**Definition.** Cooling removes the heat produced by IT equipment to keep it within operating limits.

**Purpose.** It is the largest energy overhead in most facilities.

**What it includes.** Air cooling with computer room units and raised floors. Hot or cold aisle containment. Free cooling with outside air or water when climate allows. Liquid cooling, by rear-door heat exchangers or direct to the chip. Operating temperature ranges that allow warmer rooms and less cooling.

**Why it is needed.** Older facilities use more energy for cooling than modern ones. Simple steps, such as containment and warmer set points, can lower energy use quickly; major changes need investment.

<a id="sec_6_4_3"></a>

### 6.4.3 Rack Density and AI

**Definition.** Rack density is the power drawn per rack, which determines cooling and power distribution design.

**Purpose.** It decides whether a facility can host modern servers and AI accelerators.

**What it includes.** Traditional enterprise racks draw 5 to 10 kW. Modern general compute may draw 10 to 20 kW. AI accelerator racks can draw from tens of kW to more than 100 kW and need liquid cooling. Floor loading and power distribution limits. <a href="ch22-ai-and-accelerated-infrastructure-strategy.md#sec-ai-accelerated-infrastructure">Chapter 22</a> covers AI capacity strategy.

**Why it is needed.** Most enterprise facilities cannot host dense AI clusters without major works. Enterprises that want to run their own accelerators often place them in specialized colocation or use cloud capacity instead.

<a id="sec_6_4_4"></a>

### 6.4.4 Energy Sourcing

**Definition.** Energy sourcing is how the facility buys electricity and how much of it comes from renewable sources.

**Purpose.** It affects cost, emissions and reporting.

**What it includes.** Electricity contracts and price risk. Renewable energy through power purchase agreements or certificates. On-site generation. Heat reuse. Reporting of emissions by location and by market method (<a href="ch21-sustainable-infrastructure.md#sec-sustainable-infrastructure">Chapter 21</a>).

**Why it is needed.** Energy prices have become a large and volatile part of facility costs. Energy sourcing also decides much of the facility’s emissions, which customers and regulators ask about.

<a id="sec_6_4_5"></a>

### 6.4.5 Efficiency Improvements

**Definition.** Efficiency improvements reduce the energy a facility uses for the same IT work.

**Purpose.** They lower costs and emissions, sometimes quickly.

**What it includes.** Removing idle and unused servers. Virtualization and consolidation. Containment and warmer set points. Replacing old cooling and power equipment. Measuring and reporting metrics monthly. Targets in the strategy.

**Why it is needed.** In facilities that will stay for years, efficiency projects often pay back within two or three years. In facilities that will close soon, removing idle servers and simple containment are usually enough.

**Example.** The retailer’s primary data centre drew about 620 kW in year 0, of which about 330 kW reached IT equipment. Switching off the 22 unused servers found in discovery and containing two aisles lowered the draw by about 40 kW within three months.

> [!WARNING]
>
> ### Common Pitfall
>
> Planning AI in the old hall. The enterprise buys accelerator servers for its own data centre. The racks need 40 kW each and the hall supports 8 kW per rack. The servers sit in boxes while works are planned. Check power and cooling limits before buying dense hardware.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where to host a new cluster of AI accelerators.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Cloud capacity | Demand is uncertain or bursty | No facility works; capacity limits and cost at steady load |
> | Specialized colocation | Demand is steady and large, and the enterprise wants its own hardware | Dense power and liquid cooling; contract and operations to manage |
> | Own facility after works | The facility has power headroom and will stay for many years | Full control; long works and capital cost |

<a id="sec-last-years-data-centre"></a>

## 6.5 Running the Last Years of a Data Centre

A facility that will close still needs to run safely until its last day. This section covers how to run it. <a href="#fig-6-5">Figure 6.5</a> shows the three pressures on a closing facility and the risk plan that answers them.



<a id="fig-6-5"></a>

![Three pressures on a closing facility and the risk plan that answers them](../../assets/diagrams/rendered/ch06-last.png)

*Figure 6.5: Three pressures on a closing facility and the risk plan that answers them*



<a id="sec_6_5_1"></a>

### 6.5.1 Minimal Investment

**Definition.** Minimal investment funds only what is needed to keep the facility safe and compliant until it closes.

**Purpose.** It avoids spending on a facility that will not exist.

**What it includes.** Maintenance contracts kept to the end date. Spare parts for critical plant bought or borrowed. Temporary measures, such as rented cooling, instead of permanent refresh. Safety and compliance work done in full. A budget line for unexpected failures.

**Why it is needed.** Underinvestment causes outages; overinvestment wastes money. A clear budget for the last years, with a contingency, avoids both.

<a id="sec_6_5_2"></a>

### 6.5.2 Retaining Staff

**Definition.** Retaining staff keeps the people who know the facility until it closes.

**Purpose.** It ensures that someone can respond when plant fails.

**What it includes.** Retention bonuses tied to the end date. Clear roles after the exit, such as colocation or cloud operations. Documentation of plant and procedures. Contracts with the plant maintenance supplier for emergency support. Training of remaining staff on critical systems.

**Why it is needed.** Staff in a closing facility look for other jobs. Losing the one engineer who knows the generator controls can turn a minor fault into an outage.

<a id="sec_6_5_3"></a>

### 6.5.3 Rising Risk

**Definition.** Rising risk is the increase in failure probability as plant ages, staff leave and attention moves elsewhere.

**Purpose.** Recognizing it lets the enterprise protect the systems that remain.

**What it includes.** Risk assessment of plant, staff and dependencies. Moving the most important workloads early. Monitoring of plant condition. Recovery plans for remaining systems, tested. Clear criteria for accelerating moves if plant fails.

**Why it is needed.** The workloads left in a closing facility are often the hardest ones, and some are important. Their protection must increase while the facility’s quality declines.

<a id="sec_6_5_4"></a>

### 6.5.4 Communication

**Definition.** Communication keeps owners, users and suppliers informed of the exit’s progress and of changes that affect them.

**Purpose.** It avoids surprises and secures cooperation.

**What it includes.** A calendar of moves and freezes. Notices to application owners and users. Notices to suppliers and carriers. Regular reports to the board. A contact point for questions.

**Why it is needed.** Exits fail on cooperation as often as on technology. Owners who learn of their system’s move late resist it; suppliers who learn late cannot terminate on time.

<a id="sec_6_5_5"></a>

### 6.5.5 The Last Day

**Definition.** The last day closes the facility: the final systems leave, contracts end and the building is handed over.

**Purpose.** It ends costs and risks and records that the exit is complete.

**What it includes.** Final inventory showing no systems left. Certificates of data destruction. Terminations confirmed. Building handover inspection. Closing report with costs, savings and lessons. Updating the strategy and inventory.

**Why it is needed.** An exit is complete only when the last contract ends. A formal closing makes sure no costs continue unnoticed.

**Example.** The retailer gave retention bonuses to its five data centre engineers, payable on the handover date. Four took roles in the cloud platform and colocation teams afterwards.

> [!WARNING]
>
> ### Common Pitfall
>
> Celebration before the last contract. The team announces the exit when the last server leaves. Six months later finance finds that the power contract and two carrier circuits are still billed. Close the exit only when every contract has ended.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to handle cooling plant that fails one year before exit.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rent temporary cooling | The failure is partial and the exit date holds | Moderate cost; operational effort |
> | Accelerate moves from the affected hall | Remaining systems can move sooner | Avoids works; pressure on migration teams |
> | Repair permanently | The exit date may slip by years | Safe; spending on a facility that will close |

<a id="sec-closing-primary-data-centre"></a>

## 6.6 Worked Example — Closing the Primary Data Centre

**Context and constraints.** In year 0 the retailer decided to exit its owned primary data centre. The lease required 18 months’ notice, the cooling plant needed replacement in year 2, and power usage effectiveness was 1.9. The facility hosted 980 virtual machines, 210 physical servers and 34 network and shared services. The secondary site in colocation would remain.

**Approach.** The strategy set the end date at month 30 from the decision, so the lease notice was given in month 12. Placement (<a href="ch05-workload-placement-strategy.md#sec-workload-placement">Chapter 5</a>) assigned every workload; migration waves (<a href="ch09-migration-and-modernization-portfolio.md#sec-migration-modernization-portfolio">Chapter 9</a>) moved them. The facility had three halls with separate cooling, so the exit went hall by hall.

<a id="tbl-6-2"></a>



Table 6.2: Phases of the retailer’s data centre exit

| Phase | Months | Content |
|:---|:---|:---|
| Decide and notify | 0-12 | Placement of all workloads; lease notice in month 12 |
| Hall C | 3-14 | Test and development systems to cloud; hall shut in month 14 |
| Hall B | 10-24 | Applications in waves two and three; hall shut in month 24 |
| Hall A | 18-30 | Shared services, network hub and last systems; ERP to colocation |
| Handover | 30 | Building returned; contracts ended |



**Decisions.** The cooling refresh was cancelled; two rented cooling units covered hall A for its last year. The ERP and two warehouse systems moved to 12 racks in the existing colocation site, which also became the network hub. Five data centre engineers received retention bonuses. <a href="#fig-6-6">Figure 6.6</a> follows the primary data centre closing hall by hall.



<a id="fig-6-6"></a>

![Closing the primary data centre hall by hall. Dashed arrows: the failure path and its fix](../../assets/diagrams/rendered/ch06-dc.png)

*Figure 6.6: Closing the primary data centre hall by hall. Dashed arrows: the failure path and its fix*



**Failure scenario.** In month 26 the team found that the backup system for store servers ran in hall A. It had no owner in the inventory. It had been classed as a data centre system, not a store system. Moving it required a new design: store backups went to an immutable vault in the cloud (<a href="ch19-infrastructure-resilience-strategy.md#sec-infrastructure-resilience-strategy">Chapter 19</a>). The work took two months and used the whole buffer.

**Outcome.** The building was handed over in month 30. Facility costs of about 6.8 million euros a year stopped, against colocation costs that rose by about 0.9 million. The technology footprint fell, in line with the target of <a href="ch21-sustainable-infrastructure.md#sec-sustainable-infrastructure">Chapter 21</a>. The closing report recommended inventorying shared services in the first month of any future exit.

> [!NOTE]
>
> ### Review Checklist — Data Centre Strategy
>
> - □ Each facility has a decided future: keep, consolidate, colocate or exit, with a date.
> - □ Plant refresh is approved only for facilities that will stay.
> - □ Colocation requirements name an availability class and certifications.
> - □ Facilities with 500 kW or more of IT demand report their indicators as required.
> - □ Exit plans inventory shared services and network hubs in the first month.
> - □ Halls are emptied and shut one by one where cooling allows.
> - □ Data destruction is certified for every storage device leaving a facility.
> - □ Key facility staff are retained until the last day.
> - □ The exit closes only when every contract has ended.

*Developed as a case:* [Closing the primary data centre and leaving a virtualization contract](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/datacentre-exit/index.html).

<a id="sec_6_7"></a>

## 6.7 Chapter Review

<a id="sec_6_7_1"></a>

### 6.7.1 Key Takeaways

- A data centre strategy decides each facility’s future and date: keep, consolidate, colocate or exit.
- Standards such as EN 50600 and ANSI/TIA-942 give a common language for availability and design.
- EU rules now require energy reporting by data centres with at least 500 kW of IT demand.
- Exits need a fixed end date, a complete inventory including shared services, and hall-by-hall savings.
- Power and cooling limit what facilities can host, especially dense AI hardware.
- A closing facility needs a risk plan, retained staff and minimal but sufficient investment.

<a id="sec_6_7_2"></a>

### 6.7.2 Review Questions

1.  What is the planned future and date of each facility you use?
2.  Which shared services in your data centres have no application owner?
3.  What availability class do your colocation contracts require, and does it match the workloads?
4.  Could your facilities host racks of 30 kW or more if needed?
5.  Who knows your facility’s critical plant, and what happens if they leave?

<a id="sec_6_8"></a>

## 6.8 Further Reading

- <span data-source="en-50600">EN 50600</span> series, *Information Technology — Data Centre Facilities and Infrastructures*.
- <span data-source="ansi-tia-942">ANSI/TIA-942-C</span>, *Telecommunications Infrastructure Standard for Data Centers*.
- <span data-source="iso-iec-30134-2-2026">ISO/IEC 30134-2</span>, *Data Centres — Key Performance Indicators — Part 2: Power Usage Effectiveness (PUE)*.
- <span data-source="eu-directive-2023-1791">Energy Efficiency Directive</span>, Article 12 on data centres, and <span data-source="eu-regulation-2024-1364">Delegated Regulation (EU) 2024/1364</span> on the rating scheme.
- *Enterprise Architecture Handbook*, [Chapter 13](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards): technology reference model and the data centre exit.

---

← [5. Workload Placement Strategy](ch05-workload-placement-strategy.md) · [Contents](../../README.md) · [7. Private and Hybrid Cloud](ch07-private-and-hybrid-cloud.md) →
