← [20. Infrastructure Standards and Lifecycle](ch20-infrastructure-standards-and-lifecycle.md) · [Contents](../../README.md) · [22. AI and Accelerated Infrastructure Strategy](ch22-ai-and-accelerated-infrastructure-strategy.md) →

<a id="sec-sustainable-infrastructure"></a>

# 21. Sustainable Infrastructure

Infrastructure consumes electricity, water and materials, and produces emissions over the whole life of its equipment. For many enterprises, technology is a modest share of total emissions. It is, however, a share they control directly, and customers, investors and regulators now ask about it. The data centre exit, the cloud migration, device refresh and new AI workloads all change the footprint, for better or worse. This chapter covers measuring infrastructure emissions, energy and data centre efficiency, cloud carbon and provider data, hardware lifecycle and circularity, and reporting and targets. It closes with the retailer halving the emissions of its estate.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The enterprise must report sustainability information that includes technology.
> - A data centre exit or cloud migration is justified partly by lower emissions.
> - Customers or investors ask for the emissions of digital services.
> - AI workloads raise energy demand.
> - Device refresh cycles come up for review.

> [!TIP]
>
> ### Key Takeaway
>
> Infrastructure emissions are measured across devices, facilities and cloud, by location and by market method, with manufacturing included. Most reductions come from using less hardware for longer, efficient facilities and providers, and cleaner electricity. Targets are set per unit of business, tracked yearly and included in the enterprise’s sustainability report.

<a id="sec-measuring-infrastructure-emissions"></a>

## 21.1 Measuring Infrastructure Emissions

Emissions must be measured before they can be managed. This section describes what to measure and how. <a href="#fig-21-1">Figure 21.1</a> shows where emissions arise and which reporting scope each falls in.



<a id="fig-21-1"></a>

![Where infrastructure emissions arise and in which reporting scope](../../assets/diagrams/rendered/ch21-scopes.png)

*Figure 21.1: Where infrastructure emissions arise and in which reporting scope*



<a id="sec_21_1_1"></a>

### 21.1.1 Scopes and Methods

**Definition.** Infrastructure emissions are greenhouse gases caused by running and making technology, reported in scopes under the <span data-source="ghg-protocol-corporate-standard">GHG Protocol</span>.

**Purpose.** They give a common structure for measuring and reporting.

**What it includes.** Scope 1: direct emissions, such as generator fuel. Scope 2: purchased electricity for owned or leased facilities and offices, reported by location and by market method under the <span data-source="ghg-protocol-scope-2-guidance">Scope 2 Guidance</span>. Scope 3: purchased goods and services, including cloud, colocation, hardware manufacturing and disposal. Emission factors per energy source and region.

**Why it is needed.** Without a structure, technology emissions are estimated once and never compared. The GHG Protocol makes them comparable year to year and with other companies.

<a id="sec_21_1_2"></a>

### 21.1.2 The Technology Footprint

**Definition.** The technology footprint is the total emissions of devices, facilities, networks and cloud services used by the enterprise.

**Purpose.** It shows where technology emissions come from.

**What it includes.** End-user devices: laptops, phones, handhelds, tills, screens. Facilities: owned data centres, colocation, server rooms. Networks: equipment and carrier services. Cloud and SaaS services. Manufacturing and end of life for hardware. Shares differ by enterprise; devices often dominate.

**Why it is needed.** Many enterprises assume data centres dominate their technology footprint. In practice, manufacturing of devices is often the largest part.

<a id="sec_21_1_3"></a>

### 21.1.3 Data Sources

**Definition.** Data sources for infrastructure emissions are the measurements and estimates used for each part of the footprint.

**Purpose.** They determine the quality of the result.

**What it includes.** Metered electricity for facilities. Provider reports for cloud and colocation. Manufacturer product carbon footprints for hardware. Inventory counts and ages (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>). Spend-based estimates where nothing better exists. Data quality noted per source.

**Why it is needed.** Results are only as good as their inputs. Knowing which numbers are measured and which are estimated shows where to improve.

<a id="sec_21_1_4"></a>

### 21.1.4 Unit Measures

**Definition.** Unit measures relate emissions to business activity, such as emissions per order, per store or per employee.

**Purpose.** They show efficiency independent of growth.

**What it includes.** Emissions per online order. Emissions per store. Emissions per employee for workplace technology. Emissions per unit of computing for platforms. The software carbon intensity specification, <span data-source="iso-iec-21031">ISO/IEC 21031:2024</span>, defines a rate per functional unit for software.

**Why it is needed.** Total emissions can rise with business growth even when efficiency improves. Unit measures show progress fairly.

<a id="sec_21_1_5"></a>

### 21.1.5 Ownership of Measurement

**Definition.** Ownership of measurement assigns who collects, calculates and checks infrastructure emissions.

**Purpose.** It makes the numbers reliable enough to report.

**What it includes.** Infrastructure teams provide data. The sustainability team calculates and reports. Finance and auditors check. A method document. Yearly calculation, with quarterly indicators where possible.

**Why it is needed.** Reported numbers face assurance under sustainability reporting rules. Clear ownership and methods make them auditable.

**Example.** The retailer’s technology footprint in year 0 was about half devices, a third data centres and the rest cloud and networks ([Chapter 23 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainable-responsible-ea)).

> [!WARNING]
>
> ### Common Pitfall
>
> Only electricity counted. The enterprise reports the electricity of its data centres and ignores device manufacturing. It then extends nothing and refreshes laptops every three years, raising its real footprint. Include manufacturing in scope 3.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the method for cloud emissions in the footprint.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Provider reports | Providers report per customer with known methods | Specific; methods differ between providers |
> | Spend-based estimates | Provider data is missing | Simple; poor for decisions |
> | Usage-based models | Usage data is good and comparability matters | Comparable; model assumptions to document |

<a id="sec-energy-data-centre-efficiency"></a>

## 21.2 Energy and Data Centre Efficiency

Facilities and the equipment in them use energy. This section covers efficiency for those the enterprise controls. <a href="#fig-21-2">Figure 21.2</a> shows the sources of energy savings in facilities and estates.



<a id="fig-21-2"></a>

![Sources of energy savings in facilities and estates](../../assets/diagrams/rendered/ch21-eff.png)

*Figure 21.2: Sources of energy savings in facilities and estates*



<a id="sec_21_2_1"></a>

### 21.2.1 Removing Idle Capacity

**Definition.** Removing idle capacity switches off servers, storage and network equipment that do no useful work.

**Purpose.** It saves energy at once and at no cost.

**What it includes.** Discovery of unused and idle systems (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>). Switch-off after owner confirmation. Consolidation of underused hosts. Power management where safe.

**Why it is needed.** Idle servers still draw a large share of their peak power. Switching them off is the cheapest efficiency measure.

<a id="sec_21_2_2"></a>

### 21.2.2 Facility Efficiency

**Definition.** Facility efficiency is the share of facility energy that reaches IT equipment, measured as power usage effectiveness.

**Purpose.** It shows overhead from cooling and power distribution.

**What it includes.** Measurement under <span data-source="iso-iec-30134-2-2026">ISO/IEC 30134-2</span>. Containment, warmer set points, free cooling. Efficient power equipment. Reporting under the <span data-source="eu-directive-2023-1791">Energy Efficiency Directive</span> for larger facilities (Chapter 6).

**Why it is needed.** Older facilities waste much of their energy on overhead. Exiting them or improving them both cut emissions.

<a id="sec_21_2_3"></a>

### 21.2.3 Efficient Hardware

**Definition.** Efficient hardware delivers more work per unit of energy.

**Purpose.** It reduces energy for the same service.

**What it includes.** Newer processor generations with better performance per watt. Right-sized servers. Energy criteria in procurement. Balance with the emissions of manufacturing new hardware.

**Why it is needed.** New hardware is more efficient but carries manufacturing emissions. Replacing hardware only for efficiency rarely pays in emissions unless the old hardware is very inefficient.

<a id="sec_21_2_4"></a>

### 21.2.4 Edge and Store Energy

**Definition.** Edge and store energy is the electricity used by store servers, network equipment and devices.

**Purpose.** It is often overlooked because it sits in store electricity bills.

**What it includes.** Store kits with low-power nodes (<a href="ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-stores-workplace">Chapter 8</a>). Switching off non-essential equipment out of hours. Efficient access points and switches. Monitoring through fleet tools.

**Why it is needed.** Across hundreds of stores, small savings per store add up to the size of a server room.

<a id="sec_21_2_5"></a>

### 21.2.5 Energy for AI Workloads

**Definition.** Energy for AI workloads is the electricity used for training and serving models on accelerators.

**Purpose.** It is a growing part of infrastructure energy.

**What it includes.** High power draw of accelerators. Efficiency of model choice and size. Batch timing to cleaner electricity periods where flexible. Provider reporting. <a href="ch22-ai-and-accelerated-infrastructure-strategy.md#sec-ai-accelerated-infrastructure">Chapter 22</a> covers AI capacity.

**Why it is needed.** AI workloads can reverse efficiency gains elsewhere. Choosing smaller models and efficient serving keeps them proportionate.

**Example.** Before the exit, the retailer’s primary data centre ran at a power usage effectiveness of 1.9. Switching off 22 unused servers and containing two aisles saved about 40 kW (<a href="ch06-data-centre-strategy.md#sec-data-centre-strategy">Chapter 6</a>).

> [!WARNING]
>
> ### Common Pitfall
>
> Efficiency projects in a closing facility. The enterprise invests in new cooling for a data centre that closes in two years. The savings never pay back. Prefer cheap measures in facilities due to close.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the main lever to cut facility emissions.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Exit to efficient providers | Facilities are old and the cloud strategy supports it | Large cut; depends on providers’ energy |
> | Improve own facilities | Facilities stay for many years | Control; investment needed |
> | Buy renewable electricity | Facilities stay and efficiency is already good | Market-based cut; location-based unchanged |

<a id="sec-cloud-carbon-provider-data"></a>

## 21.3 Cloud Carbon and Provider Data

Cloud emissions depend on providers’ facilities and energy. This section covers how to use provider data. <a href="#fig-21-3">Figure 21.3</a> shows provider data, region choice and efficient use lowering cloud emissions.



<a id="fig-21-3"></a>

![Cloud emissions: provider data, region choice and efficient use](../../assets/diagrams/rendered/ch21-cloudc.png)

*Figure 21.3: Cloud emissions: provider data, region choice and efficient use*



<a id="sec_21_3_1"></a>

### 21.3.1 Provider Emission Reports

**Definition.** Provider emission reports estimate the emissions attributable to a customer’s use of a cloud provider.

**Purpose.** They give the enterprise data for its scope 3 reporting.

**What it includes.** Reports per account, service and region. Location-based and market-based figures, depending on the provider. Methods published by each provider, and differing between them. Delays of one to three months. The table lists provider tools.

<a id="tbl-21-1"></a>



Table 21.1: Market examples of carbon reporting tools and estimators (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Provider carbon reporting tools | <span data-product="aws-customer-carbon-footprint-tool">AWS Customer Carbon Footprint Tool</span>, <span data-product="google-cloud-carbon-footprint">Google Cloud Carbon Footprint</span>, <span data-product="azure-carbon-optimization">Azure carbon optimization</span> | Scopes covered, location or market method, granularity and delay |
| Open-source estimators | <span data-product="cloud-carbon-footprint">Cloud Carbon Footprint</span>, <span data-product="kepler">Kepler</span> | Usage-based estimates across providers; Kepler measures Kubernetes workloads |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** Provider reports differ in method, so totals across providers are not directly comparable. Documenting methods keeps reports honest.

<a id="sec_21_3_2"></a>

### 21.3.2 Region Choice

**Definition.** Region choice for emissions places workloads in regions with lower-carbon electricity, where other constraints allow.

**Purpose.** It lowers emissions without changing workloads.

**What it includes.** Grid carbon intensity per region, published by providers and grid operators. Constraints of data location, latency and resilience (<a href="ch05-workload-placement-strategy.md#sec-workload-placement">Chapter 5</a>). Batch and training workloads that can run anywhere. Trade-offs with data transfer.

**Why it is needed.** The same workload can emit several times more in one region than another. Where placement is free, choosing cleaner regions is a cheap gain.

<a id="sec_21_3_3"></a>

### 21.3.3 Efficient Use of Cloud

**Definition.** Efficient use of cloud reduces the resources that workloads consume.

**Purpose.** It cuts emissions and costs together.

**What it includes.** Rightsizing instances. Autoscaling and switching off idle environments. Storage tiering and deletion of unneeded data. Efficient processors offered by providers. Managed services that share capacity.

**Why it is needed.** Most cloud waste is idle or oversized resources. Cost optimization and emission reduction share the same actions.

<a id="sec_21_3_4"></a>

### 21.3.4 Provider Commitments

**Definition.** Provider commitments are the targets and actions providers publish on energy, water and emissions.

**Purpose.** They inform provider selection and expectations.

**What it includes.** Renewable energy targets and progress. Water use and replenishment. Hardware lifecycle and reuse. Reporting under EU rules for their data centres. Inclusion as criteria in selection (<a href="ch03-sourcing-models-and-provider-selection.md#sec-sourcing-provider-selection">Chapter 3</a>).

**Why it is needed.** Providers’ commitments affect the enterprise’s scope 3. Selecting and contracting with them in mind supports the enterprise’s targets.

<a id="sec_21_3_5"></a>

### 21.3.5 Software Efficiency

**Definition.** Software efficiency designs and runs software to do its work with fewer resources.

**Purpose.** It reduces demand on infrastructure.

**What it includes.** Efficient code and queries. Caching. Appropriate data retention. Model size choices for AI. Measures per functional unit (<a href="#sec-measuring-infrastructure-emissions">Section 21.1</a>). Guidance from the Green Software Foundation.

**Why it is needed.** Infrastructure efficiency has limits; software decides how much infrastructure is needed. Including software in targets widens the levers.

**Example.** After the exit, the retailer’s provider reported emissions by account monthly. The retailer moved nightly analytics batch jobs to its second EU region, whose grid intensity was about 40 % lower, where data rules allowed.

> [!WARNING]
>
> ### Common Pitfall
>
> Summing incomparable numbers. The report adds one provider’s market-based figures to another’s location-based figures. Year-on-year changes reflect methods, not reality. Report both methods separately and note sources.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide whether to place flexible workloads by grid intensity.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Yes, for batch and training | Workloads are flexible and data rules allow | Lower emissions; data transfer and complexity |
> | No, keep with primary data | Workloads depend on large data sets | Simpler; higher emissions |
> | Only for new workloads | Existing placement is stable | Gradual gains |

<a id="sec-hardware-lifecycle-circularity"></a>

## 21.4 Hardware Lifecycle and Circularity

Manufacturing is a large share of hardware emissions. This section covers keeping hardware longer and reusing it. <a href="#fig-21-4">Figure 21.4</a> orders the circular choices: longer life, reuse, refurbish, recycle.



<a id="fig-21-4"></a>

![Circular hardware: longer life, reuse, refurbish, recycle](../../assets/diagrams/rendered/ch21-circ.png)

*Figure 21.4: Circular hardware: longer life, reuse, refurbish, recycle*



<a id="sec_21_4_1"></a>

### 21.4.1 Extending Device Life

**Definition.** Extending device life keeps laptops, handhelds and other devices in use longer than their default cycle.

**Purpose.** It cuts manufacturing emissions and costs.

**What it includes.** Refresh cycles reviewed with failure and support data (<a href="ch20-infrastructure-standards-and-lifecycle.md#sec-infrastructure-standards-lifecycle">Chapter 20</a>). Battery and part replacement. Operating system support dates. User satisfaction. The retailer extended handheld refresh from four to five years ([Chapter 23 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainable-responsible-ea)).

**Why it is needed.** Most of a device’s emissions come from manufacturing. Each extra year of use spreads them over more time.

<a id="sec_21_4_2"></a>

### 21.4.2 Reuse and Refurbishment

**Definition.** Reuse and refurbishment give hardware a second life inside the enterprise or elsewhere.

**Purpose.** It avoids new manufacturing.

**What it includes.** Redeploying returned devices to less demanding users. Refurbished devices in purchasing. Resale through certified partners. Data wiping before reuse (<a href="ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-stores-workplace">Chapter 8</a>).

**Why it is needed.** Devices replaced for one group often meet the needs of another. Reuse delays new purchases.

<a id="sec_21_4_3"></a>

### 21.4.3 Responsible Recycling

**Definition.** Responsible recycling recovers materials from hardware at end of life under environmental rules.

**Purpose.** It reduces waste and meets legal duties.

**What it includes.** Certified recyclers. Compliance with waste electrical and electronic equipment rules. Records of volumes and certificates. Take-back agreements with manufacturers.

**Why it is needed.** Recycling is the last step, not the first. It matters for compliance and materials, but saves less than extending life.

<a id="sec_21_4_4"></a>

### 21.4.4 Server and Network Hardware

**Definition.** Server and network hardware lifecycle covers the equipment in colocation, edge and offices.

**Purpose.** It extends circularity to infrastructure.

**What it includes.** Life extension with third-party support where safe. Reuse of retired servers as spares. Decommissioned hardware from the data centre exit resold or recycled. Procurement criteria for repairability.

**Why it is needed.** A data centre exit releases large volumes of hardware. Planning its reuse and resale turns waste into value.

<a id="sec_21_4_5"></a>

### 21.4.5 Procurement Criteria

**Definition.** Procurement criteria for sustainability set requirements on energy, durability, repairability and take-back.

**Purpose.** They make sustainable hardware the default.

**What it includes.** Energy efficiency labels. Product carbon footprints. Warranty length and spare parts availability. Take-back and refurbishment programmes. Weight in tender scoring.

**Why it is needed.** What is bought decides the footprint for years. Criteria at purchase are the cheapest lever.

**Example.** The retailer’s data centre exit released about 1,300 servers, storage and network items. About 30 % were resold through a certified partner, 10 % kept as spares, and the rest recycled with certificates.

> [!WARNING]
>
> ### Common Pitfall
>
> Refresh by habit. Laptops are replaced every three years by default, though failure rates are low. Extend cycles based on data and user needs.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the laptop refresh cycle.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Four years | Users need performance and support allows | Moderate footprint and cost |
> | Five years with battery service | Failure rates are low and support continues | Lower footprint and cost; some user dissatisfaction |
> | Three years | Heavy users or high failure rates | Highest footprint and cost |

<a id="sec-reporting-targets"></a>

## 21.5 Reporting and Targets

Infrastructure emissions feed the enterprise’s sustainability report and targets. This section covers both. <a href="#fig-21-5">Figure 21.5</a> leads from measurement to targets and reporting.



<a id="fig-21-5"></a>

![From measurement to targets and reporting](../../assets/diagrams/rendered/ch21-rep.png)

*Figure 21.5: From measurement to targets and reporting*



<a id="sec_21_5_1"></a>

### 21.5.1 Sustainability Reporting

**Definition.** Sustainability reporting discloses the enterprise’s impacts, risks and targets, including emissions, under applicable rules.

**Purpose.** It makes technology’s share visible to investors and regulators.

**What it includes.** The <span data-source="eu-directive-2022-2464">Corporate Sustainability Reporting Directive</span> and European Sustainability Reporting Standards for in-scope companies. Climate disclosures with scope 1, 2 and 3 emissions. Limited assurance by auditors. The *Enterprise Architecture Handbook*, [Chapter 23](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainable-responsible-ea) (Sustainable and Responsible Enterprise Architecture), covers the reporting duties.

**Why it is needed.** Reported numbers are audited. Infrastructure data must be traceable to sources and methods.

<a id="sec_21_5_2"></a>

### 21.5.2 Infrastructure Targets

**Definition.** Infrastructure targets set reductions in technology emissions, in total and per unit, by date.

**Purpose.** They turn intentions into commitments.

**What it includes.** Targets aligned with the enterprise’s climate targets. Unit targets, such as emissions per online order. Interim milestones. Levers per target: facilities, cloud, devices, AI. Ownership by the infrastructure strategy owner.

**Why it is needed.** Without targets, sustainability competes with every other priority and loses. Targets in the strategy give it weight.

<a id="sec_21_5_3"></a>

### 21.5.3 Actions in the Roadmap

**Definition.** Sustainability actions are the roadmap items that reduce emissions.

**Purpose.** They connect targets to work.

**What it includes.** Data centre exit. Device life extension. Store kit energy design. Region choice for flexible workloads. Efficiency in AI serving. Procurement criteria. Each with an estimated effect.

**Why it is needed.** Actions tied to existing programmes cost less than separate sustainability projects.

<a id="sec_21_5_4"></a>

### 21.5.4 Trade-Offs

**Definition.** Sustainability trade-offs weigh emissions against cost, resilience and performance.

**Purpose.** They make choices explicit.

**What it includes.** Second regions for resilience double some emissions. Longer device life may lower satisfaction. Cleaner regions may raise latency. Decisions recorded with their effects.

**Why it is needed.** Ignoring trade-offs leads to targets that conflict with resilience or service. Making them explicit lets leaders choose.

<a id="sec_21_5_5"></a>

### 21.5.5 Communicating Results

**Definition.** Communicating results shares emissions and progress with staff, customers and investors.

**Purpose.** It builds credibility and engagement.

**What it includes.** Yearly results in the sustainability report. Internal dashboards. Answers to customer and investor questionnaires. Avoiding claims that cannot be supported.

**Why it is needed.** Unsupported green claims draw regulatory and public criticism. Measured results with methods are credible.

**Example.** The retailer fell within the amended CSRD thresholds and prepared its first report for financial year 2027 ([Chapter 23 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainable-responsible-ea)). Technology was a small share of total emissions but had its own target.

> [!WARNING]
>
> ### Common Pitfall
>
> Targets without levers. The strategy commits to halving technology emissions but lists no actions. Three years later, emissions have risen with AI use. Tie each target to funded actions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to set the technology emissions target.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Per unit of business | Business is growing | Fair measure of efficiency; total may rise |
> | Absolute reduction | Enterprise climate targets are absolute | Aligned with climate science; harder with growth |
> | Both | Reporting and investors expect both | Complete; two measures to manage |

<a id="sec-halving-emissions"></a>

## 21.6 Worked Example — Halving the Emissions of the Estate

**Context and constraints.** In year 0 the retailer’s technology footprint was about half devices, a third data centres and the rest cloud and networks ([Chapter 23 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainable-responsible-ea)). The data centre exit, the store kit and the device policy were all planned. The board asked for a technology target in the first sustainability report.

**Approach.** The sustainability team and the infrastructure strategy owner set a four-year target. Technology emissions per online order would halve, and total technology emissions would fall by a third.

<a id="tbl-21-2"></a>



Table 21.2: Levers of the retailer’s technology footprint target

| Lever | Action | Estimated effect on the technology footprint |
|:---|:---|:---|
| Data centre exit | Move to cloud and colocation with better efficiency and renewable supply | About -20 % |
| Devices | Laptops four to five years, handhelds four to five years, refurbished share | About -10 % |
| Store kit | One low-power node instead of one or two old servers | About -3 % |
| Cloud use | Rightsizing, idle environments off, batch in cleaner region | About -5 % |
| Hardware from the exit | Resale and spares instead of disposal | Avoided emissions, reported separately |



**Decisions.** Both location-based and market-based figures were reported. AI workloads were tracked separately, with their own efficiency measures. <a href="#fig-21-6">Figure 21.6</a> shows the levers that cut emissions per order by about 45 % and the AI growth that offset part of the gain.



<a id="fig-21-6"></a>

![Towards halving emissions per order: the levers, about 45 % lower by year 3, and the AI growth that offset part of the gain. Dashed arrows: the failure path and its fix](../../assets/diagrams/rendered/ch21-emis.png)

*Figure 21.6: Towards halving emissions per order: the levers, about 45 % lower by year 3, and the AI growth that offset part of the gain. Dashed arrows: the failure path and its fix*



**Failure scenario.** In year 3, AI workloads grew faster than planned and added about 6 % to the technology footprint. Part of the growth came from a team using the largest available model for simple classification. The fix added model size guidance to the AI platform and measured emissions per request.

**Outcome.** By year 3, technology emissions per online order were about 45 % lower than in year 0, close to the target. Total technology emissions were about 28 % lower. Emissions per online order fell by about 30 % after the data centre exit alone, in line with earlier estimates ([Chapter 23 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainable-responsible-ea)).

> [!NOTE]
>
> ### Review Checklist — Sustainable Infrastructure
>
> - □ Infrastructure emissions are measured across devices, facilities, networks and cloud, including manufacturing.
> - □ Location-based and market-based figures are both reported.
> - □ Data sources and their quality are documented.
> - □ Idle capacity is switched off before efficiency investments.
> - □ Provider emission reports are collected and their methods noted.
> - □ Flexible workloads consider grid intensity where rules allow.
> - □ Device and hardware life is extended where safe, with reuse and certified recycling.
> - □ Targets per unit and in total are tied to funded actions.
> - □ AI workloads have their own efficiency measures.

<a id="sec_21_7"></a>

## 21.7 Chapter Review

<a id="sec_21_7_1"></a>

### 21.7.1 Key Takeaways

- Infrastructure emissions span devices, facilities, networks, cloud and manufacturing; devices often dominate.
- The GHG Protocol and unit measures make results comparable and fair.
- The cheapest reductions come from removing idle capacity and extending hardware life.
- Provider data and region choice help reduce cloud emissions; methods must be documented.
- Targets need levers in the roadmap, including control of AI growth.

<a id="sec_21_7_2"></a>

### 21.7.2 Review Questions

1.  What share of your technology footprint comes from device manufacturing?
2.  Which idle systems could you switch off this month?
3.  Which of your workloads could run in a region with cleaner electricity?
4.  What refresh cycles do your devices follow, and are they based on data?
5.  How are AI workloads included in your technology emissions?

<a id="sec_21_8"></a>

## 21.8 Further Reading

- *Enterprise Architecture Handbook*, [Chapter 23](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainable-responsible-ea) (Sustainable and Responsible Enterprise Architecture).
- <span data-source="ghg-protocol-corporate-standard">GHG Protocol Corporate Standard</span> and <span data-source="ghg-protocol-scope-2-guidance">Scope 2 Guidance</span>.
- <span data-source="iso-iec-21031">ISO/IEC 21031:2024</span>, *Software Carbon Intensity (SCI) Specification*.
- <span data-source="iso-iec-30134-2-2026">ISO/IEC 30134-2</span>, *Power Usage Effectiveness (PUE)*.

---

← [20. Infrastructure Standards and Lifecycle](ch20-infrastructure-standards-and-lifecycle.md) · [Contents](../../README.md) · [22. AI and Accelerated Infrastructure Strategy](ch22-ai-and-accelerated-infrastructure-strategy.md) →
