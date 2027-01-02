← [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) · [Contents](../../README.md) · [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) →

<a id="sec_app_d"></a>

# Appendix D — Cloud Strategy Review Checklist

This appendix turns the review checks of the chapters into one checklist. It serves three kinds of review: of a strategy or a sourcing decision, of an existing estate, and of the governance and resilience of the estate. D.1 decides how deep a review should be. The sections after it collect the checks of each part of the book. The last section lists the sentences at which an experienced reviewer asks again.

**How to use it.** Choose the parts that fit the occasion. Ask for evidence, not confirmation: a contract clause, an inventory report, a test record, a cost report. Tick a check only when the evidence exists. Close with at most five findings, each with a reason, an owner and a date.

**Who reviews.** Someone who did not write it. A procurement lead reviews contracts, a network lead reviews connectivity, a security architect reviews landing zones, and a resilience lead reviews tiers and tests. Solution designs are reviewed with the checklists of the *Cloud and Network Architecture Handbook*; infrastructure code with those of the *Infrastructure Engineering Handbook*.

<a id="sec_d_1"></a>

## D.1 Occasion and Depth

<a id="tbl-d-1"></a>



Table D.1: Occasion and depth of a review

| Occasion | Parts | Duration |
|:---|:---|:---|
| New or refreshed infrastructure strategy | D.2, then all parts briefly | Two days with the strategy group |
| Provider selection or renewal | D.2 (Chapters <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec-sourcing-provider-selection">3</a> and <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">4</a>), D.5 (<a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">Chapter 18</a>) | One day with procurement |
| Data centre exit or migration wave | D.3 | Half a day per wave |
| Network change across many sites | D.4 | One day with the network lead |
| Landing zone or operating model change | D.5 (Chapters <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec-cloud-operating-model">15</a> and <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">16</a>) | Half a day with the cloud platform team |
| Board question on sovereignty, exit or resilience | D.5 | Half a day with risk and legal |
| Yearly review of the estate | D.6, then the weakest part | One day |



<a id="sec_d_2"></a>

## D.2 Part I: Strategy and Sourcing

**<a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">Chapter 1</a>: Cloud and Infrastructure Strategy Foundations.**

<a id="tbl-d-2"></a>



Table D.2: Review checks from Chapter 1

| Check | Done |
|:---|:---|
| The strategy names its scope, including networks, edge sites and shared services. | □ |
| The five core decisions are stated, each with reasons and review conditions. | □ |
| Hard-to-reverse decisions are marked with their reversal cost. | □ |
| Each objective has a measure, a baseline, a target and an owner. | □ |
| Risk appetite statements on concentration, sovereignty, resilience and obsolescence are approved by the board. | □ |
| Constraints are listed with the date each ends. | □ |
| Principles have statements, rationales and implications; conflicts are resolved by tier. | □ |
| The document fits on four to six pages and has a yearly review date. | □ |
| An executive owns the strategy and a design authority applies it. | □ |
| A scorecard tracks the objectives and is reported to the board. | □ |



**<a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>: Knowing the Infrastructure Estate.**

<a id="tbl-d-3"></a>



Table D.3: Review checks from Chapter 2

| Check | Done |
|:---|:---|
| Sites, hosts, platforms and services are recorded and linked by shared identifiers. | □ |
| Discovery from hypervisors, cloud APIs and networks is reconciled with the CMDB. | □ |
| Every infrastructure contract is in a register with renewal, notice and end dates. | □ |
| Licence metrics and cloud rights are recorded for each licensed product. | □ |
| Hidden costs paid outside the infrastructure budget are found and listed. | □ |
| Dependencies come from at least a month of flows, checked with owners. | □ |
| Support status and hardware age are recorded and ranked against the migration plan. | □ |
| Every asset has an owner, and unclaimed assets follow a notice-then-shutdown rule. | □ |
| Inventory quality is measured and reported monthly. | □ |



**<a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec-sourcing-provider-selection">Chapter 3</a>: Sourcing Models and Provider Selection.**

<a id="tbl-d-4"></a>



Table D.4: Review checks from Chapter 3

| Check | Done |
|:---|:---|
| The market is known by kind of provider, including regional and sovereign offerings. | □ |
| SaaS suppliers are asked where they host, and the answer feeds concentration analysis. | □ |
| Each sourcing model has a target share in the strategy. | □ |
| The provider posture is chosen by tier and recorded with its reasons. | □ |
| Selection criteria cover fit, commercial terms, risk and exit, with fit as a threshold. | □ |
| Every score is backed by evidence from documents, tests or references. | □ |
| Proofs of concept use the enterprise’s own engineers and workloads. | □ |
| At least two candidates stay in negotiation until signature. | □ |
| The decision record states when the choice will be reviewed. | □ |



**<a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a>: Business Cases, Contracts and Licensing.**

<a id="tbl-d-5"></a>



Table D.5: Review checks from Chapter 4

| Check | Done |
|:---|:---|
| The business case uses a full baseline, including facilities, staff and planned refreshes. | □ |
| Dual running is modelled by migration wave. | □ |
| Benefits beyond cost have measures and owners. | □ |
| Sensitivity shows which assumptions decide the case. | □ |
| Commitments are sized to a confident minimum, with carry-over clauses. | □ |
| Every infrastructure contract above a threshold contains the enterprise’s required clauses. | □ |
| Exit, data location and notice-of-change terms are negotiated for important services. | □ |
| Every migration design includes a licence review. | □ |
| Model access runs through approved channels under enterprise terms. | □ |



<a id="sec_d_3"></a>

## D.3 Part II: Hosting and Placement

**<a href="../chapters/ch05-workload-placement-strategy.md#sec-workload-placement">Chapter 5</a>: Workload Placement Strategy.**

<a id="tbl-d-6"></a>



Table D.6: Review checks from Chapter 5

| Check | Done |
|:---|:---|
| Placement criteria are applied in a fixed order: law, autonomy, then cost, resilience and skills. | □ |
| Each workload type has a default place. | □ |
| Every workload answers the data, autonomy, licence and resilience tests. | □ |
| Autonomy is tested per function, not per application. | □ |
| Exceptions have reasons, owners and expiry dates. | □ |
| Placement records live in the inventory and state the reason and review date. | □ |
| Repatriation is considered only after optimization and redesign in place. | □ |
| Placements are reviewed yearly and when costs, laws or services change. | □ |



**<a href="../chapters/ch06-data-centre-strategy.md#sec-data-centre-strategy">Chapter 6</a>: Data Centre Strategy.**

<a id="tbl-d-7"></a>



Table D.7: Review checks from Chapter 6

| Check | Done |
|:---|:---|
| Each facility has a decided future: keep, consolidate, colocate or exit, with a date. | □ |
| Plant refresh is approved only for facilities that will stay. | □ |
| Colocation requirements name an availability class and certifications. | □ |
| Facilities with 500 kW or more of IT demand report their indicators as required. | □ |
| Exit plans inventory shared services and network hubs in the first month. | □ |
| Halls are emptied and shut one by one where cooling allows. | □ |
| Data destruction is certified for every storage device leaving a facility. | □ |
| Key facility staff are retained until the last day. | □ |
| The exit closes only when every contract has ended. | □ |



**<a href="../chapters/ch07-private-and-hybrid-cloud.md#sec-private-hybrid-cloud">Chapter 7</a>: Private and Hybrid Cloud.**

<a id="tbl-d-8"></a>



Table D.8: Review checks from Chapter 7

| Check | Done |
|:---|:---|
| Exposure to each virtualization platform is measured in hosts, cores, costs and dependent tools. | □ |
| Renewals are shortened and sized to the workloads that will remain. | □ |
| A private cloud is built only for enough long-lived workloads to justify it. | □ |
| Hardware refresh follows the placement plan. | □ |
| Hybrid stacks are tested in disconnected mode before being relied on for autonomy. | □ |
| Identity, automation, observability and security policy are common across places. | □ |
| The number of platforms is limited by the technology standards. | □ |
| Backup, monitoring and automation support is confirmed before a hypervisor move. | □ |



**<a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-stores-workplace">Chapter 8</a>: Edge, Stores and Workplace Infrastructure.**

<a id="tbl-d-9"></a>



Table D.9: Review checks from Chapter 8

| Check | Done |
|:---|:---|
| Each edge workload meets at least one reason: autonomy, latency, bandwidth or local rules. | □ |
| Every edge workload has a defined offline behaviour and a tested synchronization. | □ |
| Stores, warehouses and plants each have a standard kit sized to their impact. | □ |
| Edge nodes are managed centrally from desired state, with staged rollouts. | □ |
| Replacement nodes provision themselves without skilled staff on site. | □ |
| Workplace user groups have their own device standards. | □ |
| Workplace services in closing facilities are in the exit plan. | □ |
| Each kit version has a retirement date. | □ |
| Edge costs are measured as one, across budgets. | □ |



**<a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec-migration-modernization-portfolio">Chapter 9</a>: Migration and Modernization Portfolio.**

<a id="tbl-d-10"></a>



Table D.10: Review checks from Chapter 9

| Check | Done |
|:---|:---|
| Every application has a disposition, owner and target place in the inventory. | □ |
| Retired applications have their data archived as legal retention requires. | □ |
| Retained applications have review dates and a host after the exit. | □ |
| Every rehosted application has a modernization review date. | □ |
| Waves are formed from dependency groups and include one hard group each. | □ |
| The hardest applications are planned in the first months. | □ |
| Batch chains are tested end to end before cut-over. | □ |
| The factory has standard steps, templates and throughput measures. | □ |
| The headline measure is servers decommissioned, not servers copied. | □ |



<a id="sec_d_4"></a>

## D.4 Part III: Enterprise Networks

**<a href="../chapters/ch10-enterprise-network-strategy.md#sec-enterprise-network-strategy">Chapter 10</a>: Enterprise Network Strategy.**

<a id="tbl-d-11"></a>



Table D.11: Review checks from Chapter 10

| Check | Done |
|:---|:---|
| The network is described as a catalogue of services with owners and service levels. | □ |
| Network demand is measured, including the shift to cloud and SaaS. | □ |
| Network costs are known across all budgets. | □ |
| Each domain has a reference design and an owner. | □ |
| Principles include direct inspected paths and access by identity. | □ |
| The target state names capabilities and patterns, not products. | □ |
| The network architect sits on the design authority. | □ |
| Network changes are made as code through pipelines. | □ |
| The roadmap is anchored on contract dates, refresh and migration waves. | □ |



**<a href="../chapters/ch11-wide-area-networking.md#sec-wide-area-networking">Chapter 11</a>: Wide-Area Networking.**

<a id="tbl-d-12"></a>



Table D.12: Review checks from Chapter 11

| Check | Done |
|:---|:---|
| Transport is standard per site type, with verified diversity. | □ |
| Every site has a backup path, usually cellular, tested monthly. | □ |
| SD-WAN policies are defined from the enterprise’s traffic classes. | □ |
| Breakout traffic is inspected, at the site or in a cloud service. | □ |
| Payment paths are designed with security and compliance before rollout. | □ |
| The choice of SASE or separate vendors is deliberate and recorded. | □ |
| Points of presence and data processing locations are known. | □ |
| Network equipment has backup power, and critical applications have offline modes. | □ |
| Rollout is phased by contract dates and migration needs. | □ |



**<a href="../chapters/ch12-connecting-sites-and-clouds.md#sec-connecting-sites-clouds">Chapter 12</a>: Connecting Sites and Clouds.**

<a id="tbl-d-13"></a>



Table D.13: Review checks from Chapter 12

| Check | Done |
|:---|:---|
| Important services cross at least two interconnects in two locations. | □ |
| All WAN and interconnect links are encrypted as policy requires. | □ |
| Network hubs sit in colocation near carriers and cloud on-ramps, in two places. | □ |
| Partners are contacted early in any hub move, with deadlines. | □ |
| Each cloud has a transit hub and a network landing zone with inspection and private DNS. | □ |
| Platform services are reached through private endpoints with public access disabled. | □ |
| Cross-cloud paths are few and follow one pattern. | □ |
| Users and partners reach applications by identity; VPN remains only for listed exceptions. | □ |



**<a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec-addressing-naming-standards">Chapter 13</a>: Addressing, Naming and Network Standards.**

<a id="tbl-d-14"></a>



Table D.14: Review checks from Chapter 13

| Check | Done |
|:---|:---|
| One address plan covers sites, data centres, hubs and every cloud. | □ |
| Cloud networks receive ranges from the plan through the landing zone, never by default. | □ |
| Address allocations are recorded in a tool used by automation. | □ |
| A block and a process exist for partners and acquisitions. | □ |
| IPv6 is managed explicitly where enabled, and adopted where it removes constraints. | □ |
| Names resolve the same way from stores, offices, hubs and clouds. | □ |
| Domains are consolidated, monitored and protected. | □ |
| Reference designs live as templates in the source of truth. | □ |
| Discovery compares the network with its recorded intent. | □ |



**<a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-network-sourcing-wireless">Chapter 14</a>: Network Sourcing and Wireless.**

<a id="tbl-d-15"></a>



Table D.15: Review checks from Chapter 14

| Check | Done |
|:---|:---|
| Carrier sourcing uses the best local link per site, through aggregators where useful. | □ |
| Contracts have co-terminus dates and cancellation rights. | □ |
| Physical diversity of links is verified with carriers. | □ |
| Telecom inventory and invoices are checked yearly for unused services. | □ |
| Each network domain has a deliberate sourcing model. | □ |
| Policy, addresses and the source of truth stay with the enterprise. | □ |
| Wi-Fi is designed from device and coverage needs per site type. | □ |
| Private cellular is used only where Wi-Fi cannot meet needs. | □ |
| Suppliers are measured with the enterprise’s own telemetry. | □ |



<a id="sec_d_5"></a>

## D.5 Part IV: Governance, Sovereignty and Risk

**<a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec-cloud-operating-model">Chapter 15</a>: Cloud Operating Model and Organization.**

<a id="tbl-d-16"></a>



Table D.16: Review checks from Chapter 15

| Check | Done |
|:---|:---|
| The centre of excellence enables and governs rather than doing everything. | □ |
| Platform teams run foundations as products with owners and service levels. | □ |
| Product teams own their workloads in build and run, with support. | □ |
| A skills inventory and reskilling paths exist for infrastructure staff. | □ |
| Standard changes are automated; boards handle only high-risk changes. | □ |
| Configuration and change records are generated from code and discovery. | □ |
| Audit evidence is collected automatically. | □ |
| A decision rights table assigns each infrastructure decision to one level. | □ |



**<a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">Chapter 16</a>: Landing Zones, Identity and Guardrails.**

<a id="tbl-d-17"></a>



Table D.17: Review checks from Chapter 16

| Check | Done |
|:---|:---|
| The landing zone exists before the first workload in each provider. | □ |
| Shared services sit in dedicated accounts with restricted access. | □ |
| The hierarchy groups accounts by environment and sensitivity. | □ |
| All human access is federated, with no standing administrator rights. | □ |
| Workloads use short-lived identities; long-lived keys are banned by policy. | □ |
| Guardrails are written as code, mapped to controls and rolled out in stages. | □ |
| Accounts are vended by a pipeline with network, roles, logs, policies and budget. | □ |
| Every account has an owner, a purpose and a lifecycle. | □ |
| The landing zone has an owner, versions and measures. | □ |



**<a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-regulation-residency">Chapter 17</a>: Sovereignty, Regulation and Data Residency.**

<a id="tbl-d-18"></a>



Table D.18: Review checks from Chapter 17

| Check | Done |
|:---|:---|
| Sovereignty questions are clarified by dimension: data, operations, law, technology. | □ |
| Each workload has a sovereignty level recorded in the inventory. | □ |
| Personal data transfers and sub-processors are known for every provider. | □ |
| Data Act switching rights are reflected in contracts and exit plans. | □ |
| NIS2 and, where relevant, DORA obligations are mapped to provider controls. | □ |
| Country qualifications and sector rules are known for each country served. | □ |
| Sovereign offerings are tested with the limit questions before adoption. | □ |
| Residual sovereignty risk is accepted by the accountable owner and reviewed yearly. | □ |



**<a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">Chapter 18</a>: Concentration, Exit and Provider Risk.**

<a id="tbl-d-19"></a>



Table D.19: Review checks from Chapter 18

| Check | Done |
|:---|:---|
| Concentration is mapped from important business services to providers, regions, managed services and SaaS hosts. | □ |
| Scenarios and treatments are chosen by tolerance, and residual risk is accepted by the risk committee. | □ |
| Infrastructure providers are tiered, assessed and monitored; a register lists them. | □ |
| Tier 1 contracts include notice, assistance, audit and exit terms. | □ |
| Important services have exit plans for stressed and planned exits. | □ |
| Important data is exported regularly in open formats, outside the provider’s control. | □ |
| Portability is applied where exit risk justifies it, including surrounding services. | □ |
| Exit plans are tested yearly, with measured times reported to the board. | □ |



**<a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-infrastructure-resilience-strategy">Chapter 19</a>: Infrastructure Resilience Strategy.**

<a id="tbl-d-20"></a>



Table D.20: Review checks from Chapter 19

| Check | Done |
|:---|:---|
| Important business services have impact tolerances set by business owners. | □ |
| Systems are assigned to resilience tiers with standard designs. | □ |
| Shared dependencies such as identity, DNS, networks and keys are tier 0. | □ |
| Tier 1 services run across zones and can recover in a second region. | □ |
| Pipelines, registries and tooling are available in the recovery region. | □ |
| Immutable copies sit in an isolated recovery environment with separate identity. | □ |
| A minimum viable company defines recovery order after a destructive attack. | □ |
| Sites have backup links, backup power, offline modes and offline contact lists. | □ |
| Resilience tests follow a calendar, include unannounced tests and report measured times. | □ |



<a id="sec_d_6"></a>

## D.6 Part V: Standards, Value and Evolution

**<a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec-infrastructure-standards-lifecycle">Chapter 20</a>: Infrastructure Standards and Lifecycle.**

<a id="tbl-d-21"></a>



Table D.21: Review checks from Chapter 20

| Check | Done |
|:---|:---|
| The standards catalogue lists every infrastructure technology with its state, owner and dates. | □ |
| Variety limits exist per category and are reported. | □ |
| Landing zones and pipelines enforce the catalogue. | □ |
| Base images are few, built centrally, hardened, scanned and signed. | □ |
| Cloud workloads are redeployed from current images within a set window. | □ |
| Hardware refresh follows the placement plan. | □ |
| A standard set of agents uses open telemetry formats. | □ |
| Support dates are tracked and plans start 18 to 24 months ahead. | □ |
| Extended support has an exit date. | □ |



**<a href="../chapters/ch21-sustainable-infrastructure.md#sec-sustainable-infrastructure">Chapter 21</a>: Sustainable Infrastructure.**

<a id="tbl-d-22"></a>



Table D.22: Review checks from Chapter 21

| Check | Done |
|:---|:---|
| Infrastructure emissions are measured across devices, facilities, networks and cloud, including manufacturing. | □ |
| Location-based and market-based figures are both reported. | □ |
| Data sources and their quality are documented. | □ |
| Idle capacity is switched off before efficiency investments. | □ |
| Provider emission reports are collected and their methods noted. | □ |
| Flexible workloads consider grid intensity where rules allow. | □ |
| Device and hardware life is extended where safe, with reuse and certified recycling. | □ |
| Targets per unit and in total are tied to funded actions. | □ |
| AI workloads have their own efficiency measures. | □ |



**<a href="../chapters/ch22-ai-and-accelerated-infrastructure-strategy.md#sec-ai-accelerated-infrastructure">Chapter 22</a>: AI and Accelerated Infrastructure Strategy.**

<a id="tbl-d-23"></a>



Table D.23: Review checks from Chapter 22

| Check | Done |
|:---|:---|
| AI demand is forecast from the AI portfolio, by workload type, and reviewed quarterly. | □ |
| Each AI workload uses the cheapest suitable channel. | □ |
| Owned accelerators are bought only for proven, steady, large demand with power secured. | □ |
| AI infrastructure providers are assessed like other tier 1 or tier 2 providers. | □ |
| Model access runs through the gateway with private network paths. | □ |
| Region availability and quotas are checked and raised before launch. | □ |
| Unit costs per request or run are measured. | □ |
| Siting follows data, power and rules. | □ |



**<a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-measuring-evolving-estate">Chapter 23</a>: Measuring and Evolving the Estate.**

<a id="tbl-d-24"></a>



Table D.24: Review checks from Chapter 23

| Check | Done |
|:---|:---|
| The scorecard has about a dozen outcome indicators across cost, resilience, security, agility, sustainability and modernization. | □ |
| Each indicator has an owner, a target, a baseline and a source. | □ |
| Unit costs use business units that leaders already track. | □ |
| Benchmarks are used to ask questions, not to set targets. | □ |
| AI tools in operations act under least privilege and normal change control. | □ |
| The scorecard is reviewed quarterly and the strategy yearly. | □ |
| The roadmap is updated at least yearly. | □ |
| A short list of signals is tracked, each tied to a decision. | □ |



<a id="sec_d_7"></a>

## D.7 Sentences That Call for a Second Question

<a id="tbl-d-25"></a>



Table D.25: Sentences that call for a second question

| Sentence heard | Second question |
|:---|:---|
| “We are cloud first.” | Which workloads does that leave on premises or at the edge, and who decided? |
| “We can leave the provider at any time.” | How long would it take, what has been tested, and which services have no equivalent? |
| “The commitment covers our growth.” | What happens if the migration slips by six months? |
| “The data stays in Europe.” | Who can access it, under which law, and where do support staff sit? |
| “The stores can work offline.” | For how long, with which prices and card limits, and when was it tested? |
| “The landing zone enforces it.” | Which policy, on which accounts, and how was it tested before release? |
| “The network has a backup link.” | When did the backup carry real traffic, and with what signal at that site? |
| “The inventory is complete.” | Which source does it reconcile with, and when did it last miss something? |
| “The region is highly available.” | What happens to our tier 1 services if the whole region fails? |
| “Cloud costs went up.” | Per order, per store or per employee, what happened? |

---

← [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) · [Contents](../../README.md) · [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) →
