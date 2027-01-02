← [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) →

<a id="sec_app_f"></a>

# Appendix F — Decision Catalog

This catalog lists the recurring decisions from the Decision & Trade-off callouts of each chapter, with the options that the chapter compares. It is a starting point for a decision record. Find the decision, then read the options and their consequences in the cited section. Record the choice with its reasons, the source of its numbers and the event that would reopen it.

**Using the catalog.** Go through one part of the book per meeting. Mark the decisions that your estate has already taken without anyone noticing. These are the interesting ones. The default terms of a provider’s contract are a decision as well, taken by someone who did not know your business.

**Which decisions are hard to reverse.** Most choices here can be changed within months. A few cannot. They concern the primary provider and the size of its commitment, and the closure of a data centre. They also concern the address plan, the account hierarchy and the network hubs. Spend the time on these.

**Which decisions expire.** Choices of offers and products are valid for a year or two. Decisions on principles, sourcing posture, tiers and sovereignty levels are valid for several years. Write the expiry into the record.

<a id="sec_f_1"></a>

## F.1 Chapter 1: Cloud and Infrastructure Strategy Foundations

<a id="tbl-f-1"></a>



Table F.1: Decisions from Chapter 1

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how broad the infrastructure strategy should be. | Cloud only; Whole estate; Whole estate with workplace | <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-what-infrastructure-strategy-decides">1.1</a> |
| Decide where infrastructure objectives come from. | From the business strategy only; From the business strategy and a technical risk review; From benchmarks against peers | <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-business-to-infrastructure-strategy">1.2</a> |
| Decide how strict the cloud-by-default principle should be. | Cloud by default with placement criteria; Cloud only; Placement case by case | <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-principles-cloud-infrastructure">1.3</a> |
| Decide the horizon of the infrastructure strategy. | Three years with a five-year view; One year; Seven to ten years | <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-strategy-document-horizon">1.4</a> |
| Decide who owns the infrastructure strategy. | The CIO or CTO; The head of infrastructure; A committee of business and technology leaders | <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-roles-strategy-ownership">1.5</a> |



<a id="sec_f_2"></a>

## F.2 Chapter 2: Knowing the Infrastructure Estate

<a id="tbl-f-2"></a>



Table F.2: Decisions from Chapter 2

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how to build the first inventory. | Discovery tools plus interviews; Existing CMDB, corrected by teams; Cloud-native inventories only | <a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec-inventory-sites-hosts-services">2.1</a> |
| Decide where infrastructure contracts are recorded. | In the procurement system, linked to the inventory; In the infrastructure inventory; In both, reconciled quarterly | <a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec-contracts-licences-commitments">2.2</a> |
| Decide how dependencies are discovered. | Network flows and host agents; Documentation and interviews; Both, with flows checked against documents | <a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec-dependencies-data-flows">2.3</a> |
| Decide what to do with unsupported systems in a data centre to be closed. | Buy extended support until migration; Upgrade in place; Isolate and accept | <a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec-age-support-debt">2.4</a> |
| Decide how to handle assets that nobody claims. | Switch off after notice; Keep and flag; Assign to the platform team by default | <a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec-keeping-inventory-true">2.5</a> |



<a id="sec_f_3"></a>

## F.3 Chapter 3: Sourcing Models and Provider Selection

<a id="tbl-f-3"></a>



Table F.3: Decisions from Chapter 3

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide which kind of provider hosts a new set of workloads. | Global hyperscaler; Regional provider; Sovereign offering of a hyperscaler | <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec-market-hyperscalers-regional-sovereign">3.1</a> |
| Decide where systems go that must leave an owned data centre but cannot yet move to public cloud. | Colocation; Managed hosting; Private cloud from a provider | <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec-private-colocation-managed">3.2</a> |
| Decide the provider posture for the enterprise. | Primary provider with exit plans; Best of breed; Active multi-cloud for critical services | <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec-primary-multi-best-of-breed">3.3</a> |
| Decide how to weigh exit criteria in a provider selection. | Low weight, exit handled later; Moderate weight with contract terms; High weight, portability required | <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec-selection-criteria-due-diligence">3.4</a> |
| Decide whether to run a competitive selection at renewal of a primary cloud contract. | Renew directly; Competitive selection with the incumbent; Selection with intent to switch | <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec-running-provider-selection">3.5</a> |



<a id="sec_f_4"></a>

## F.4 Chapter 4: Business Cases, Contracts and Licensing

<a id="tbl-f-4"></a>



Table F.4: Decisions from Chapter 4

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how to justify a data centre exit to the board. | Cost case; Risk and resilience case; Combined case | <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-cloud-business-case">4.1</a> |
| Decide how much of the forecast cloud spend to commit. | Commit 70-80 % of the forecast; Commit the full forecast; No commitment | <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-commitments-discounts-marketplaces">4.2</a> |
| Decide how to treat a provider’s standard terms. | Accept standard terms; Negotiate key clauses; Require a full negotiated agreement | <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-contract-terms-that-matter">4.3</a> |
| Decide how to license a commercial database moving to the cloud. | Bring your own licence on dedicated hosts; Licence-included managed service; Move to an open-source or cloud-native database | <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-software-licensing-cloud">4.4</a> |
| Decide the main channel for model access. | Cloud provider’s catalogue; Model developer’s enterprise service; Open-weight models run in house | <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-contracts-ai-model-providers">4.5</a> |



<a id="sec_f_5"></a>

## F.5 Chapter 5: Workload Placement Strategy

<a id="tbl-f-5"></a>



Table F.5: Decisions from Chapter 5

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how strictly to apply placement criteria to new workloads. | Policy default unless a filter fails; Full assessment for every workload; Full assessment above a threshold | <a href="../chapters/ch05-workload-placement-strategy.md#sec-placement-criteria">5.1</a> |
| Decide the default place for new enterprise workloads. | Public cloud region; Private cloud; SaaS where available, then public cloud | <a href="../chapters/ch05-workload-placement-strategy.md#sec-public-private-hybrid-edge">5.2</a> |
| Decide the target place for a core ERP system. | Vendor’s SaaS; Public cloud on certified instances; Private cloud until the next upgrade | <a href="../chapters/ch05-workload-placement-strategy.md#sec-placement-by-workload-type">5.3</a> |
| Decide what to do with a large, steady workload that costs more than expected in the cloud. | Optimize in place; Redesign in the cloud; Move back or to a regional provider | <a href="../chapters/ch05-workload-placement-strategy.md#sec-repatriation">5.4</a> |
| Decide who approves placement exceptions. | Design authority; Domain architects within limits; Automatic within guardrails | <a href="../chapters/ch05-workload-placement-strategy.md#sec-placement-policy">5.5</a> |



<a id="sec_f_6"></a>

## F.6 Chapter 6: Data Centre Strategy

<a id="tbl-f-6"></a>



Table F.6: Decisions from Chapter 6

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the future of an owned primary data centre. | Keep and invest; Move to colocation; Exit | <a href="../chapters/ch06-data-centre-strategy.md#sec-owned-colocation-exit">6.1</a> |
| Decide the availability class required of a colocation facility. | Concurrently maintainable; Fault tolerant; Redundant components only | <a href="../chapters/ch06-data-centre-strategy.md#sec-standards-and-tiers">6.2</a> |
| Decide how to sequence the halls of a data centre exit. | Hall by hall; Workload type by type; Fast single move to colocation, then migrate | <a href="../chapters/ch06-data-centre-strategy.md#sec-consolidation-exit-programmes">6.3</a> |
| Decide where to host a new cluster of AI accelerators. | Cloud capacity; Specialized colocation; Own facility after works | <a href="../chapters/ch06-data-centre-strategy.md#sec-energy-cooling-density">6.4</a> |
| Decide how to handle cooling plant that fails one year before exit. | Rent temporary cooling; Accelerate moves from the affected hall; Repair permanently | <a href="../chapters/ch06-data-centre-strategy.md#sec-last-years-data-centre">6.5</a> |



<a id="sec_f_7"></a>

## F.7 Chapter 7: Private and Hybrid Cloud

<a id="tbl-f-7"></a>



Table F.7: Decisions from Chapter 7

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the response to a large virtualization renewal increase. | Renew short and shrink; Move to an alternative hypervisor; Accelerate moves to public cloud | <a href="../chapters/ch07-private-and-hybrid-cloud.md#sec-virtualization-market-changes">7.1</a> |
| Decide how to offer infrastructure for workloads that stay on premises. | Virtualization with automation; Private cloud platform; Hosted private cloud | <a href="../chapters/ch07-private-and-hybrid-cloud.md#sec-private-cloud-platforms">7.2</a> |
| Decide the hardware design for a small, long-lived on-premises estate. | Hyperconverged; Converged; Three-tier | <a href="../chapters/ch07-private-and-hybrid-cloud.md#sec-hyperconverged-converged">7.3</a> |
| Decide whether to use a provider’s hybrid stack in a data centre. | Use the hybrid stack; Use a private cloud or virtualization; Use a nearby region or regional provider | <a href="../chapters/ch07-private-and-hybrid-cloud.md#sec-hybrid-stacks-public-providers">7.4</a> |
| Decide how to operate workloads across cloud, colocation and edge. | One platform team for all places; Teams per place with common standards; Managed provider for minor places | <a href="../chapters/ch07-private-and-hybrid-cloud.md#sec-one-estate-across-places">7.5</a> |



<a id="sec_f_8"></a>

## F.8 Chapter 8: Edge, Stores and Workplace Infrastructure

<a id="tbl-f-8"></a>



Table F.8: Decisions from Chapter 8

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the edge tier for a new video analytics workload in stores. | Device edge; Site edge; Regional edge or cloud | <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-place-to-run">8.1</a> |
| Decide the level of site compute redundancy for stores. | Single node with fast replacement; Two nodes per site; Single node with critical functions on devices | <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec-store-warehouse-infrastructure">8.2</a> |
| Decide how edge nodes receive configuration and software. | Pull-based GitOps from the centre; Push-based configuration management; Vendor edge platform | <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec-fleets-of-nodes">8.3</a> |
| Decide the home for virtual desktops when the data centre closes. | Desktop as a service; Virtual desktop platform in the cloud; Managed laptops instead | <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec-workplace-devices-vdi">8.4</a> |
| Decide how replacement of failed store nodes is handled. | Courier with zero-touch provisioning; Field engineer from a provider; Second node takes over | <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-lifecycle-support">8.5</a> |



<a id="sec_f_9"></a>

## F.9 Chapter 9: Migration and Modernization Portfolio

<a id="tbl-f-9"></a>



Table F.9: Decisions from Chapter 9

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the default disposition for stable internal applications under deadline. | Rehost with rightsizing; Replatform databases and keep the rest; Retire or repurchase first | <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec-dispositions-seven-rs">9.1</a> |
| Decide how to order the waves of a data centre exit. | Easy first, hard last; Easy first, one hard application per middle wave; By hall or facility zone | <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec-waves-sequencing">9.2</a> |
| Decide what to do with a large legacy platform during a data centre exit. | Keep in colocation and integrate; Rehost on emulation; Rebuild in stages | <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec-mainframe-legacy">9.3</a> |
| Decide how to staff the migration factory. | Internal teams; Partner-run factory with internal design authority; Mixed teams | <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec-migration-factories-partners">9.4</a> |
| Decide the headline measure of migration progress for the board. | Applications cut over; Servers decommissioned; Run cost versus business case | <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec-measuring-migration-progress">9.5</a> |



<a id="sec_f_10"></a>

## F.10 Chapter 10: Enterprise Network Strategy

<a id="tbl-f-10"></a>



Table F.10: Decisions from Chapter 10

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how the network is presented to the business. | Service catalogue with service levels; Cost centre with projects; Part of each platform’s service | <a href="../chapters/ch10-enterprise-network-strategy.md#sec-network-as-capability">10.1</a> |
| Decide how network domains are organized. | One network team for all domains; Domain teams with a network architect across them; Cloud networks in the platform team, others in the network team | <a href="../chapters/ch10-enterprise-network-strategy.md#sec-network-domains">10.2</a> |
| Decide how fast to move from data centre hub to direct breakout. | All sites at once with the new WAN; Site types in sequence; Only for new sites and renewals | <a href="../chapters/ch10-enterprise-network-strategy.md#sec-network-principles-target">10.3</a> |
| Decide how network changes are made in the target state. | All changes through code and pipelines; Standard changes as code, others manual; Supplier-made changes under contract | <a href="../chapters/ch10-enterprise-network-strategy.md#sec-network-governance">10.4</a> |
| Decide how to handle a carrier contract that ends after the planned network change. | Wait for the contract end; Pay the early exit fee; Negotiate a bridge with the carrier | <a href="../chapters/ch10-enterprise-network-strategy.md#sec-network-roadmaps">10.5</a> |



<a id="sec_f_11"></a>

## F.11 Chapter 11: Wide-Area Networking

<a id="tbl-f-11"></a>



Table F.11: Decisions from Chapter 11

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the standard transport for stores. | Fibre or broadband plus cellular backup; Two diverse fixed links; Private circuit plus internet | <a href="../chapters/ch11-wide-area-networking.md#sec-mpls-to-internet">11.1</a> |
| Decide how to operate SD-WAN. | Self-run; Co-managed; Fully managed | <a href="../chapters/ch11-wide-area-networking.md#sec-sd-wan">11.2</a> |
| Decide where breakout traffic is inspected. | Cloud security service; Firewall in each site; Regional hubs | <a href="../chapters/ch11-wide-area-networking.md#sec-local-internet-breakout">11.3</a> |
| Decide whether to source SD-WAN and security service edge together. | Single SASE vendor; Separate SD-WAN and SSE vendors; SSE only, keep private WAN | <a href="../chapters/ch11-wide-area-networking.md#sec-sase-sse-choices">11.4</a> |
| Decide the resilience level for store WAN connectivity. | Fixed link plus cellular, offline mode; Two fixed links, cellular, offline mode; Single link, offline mode only | <a href="../chapters/ch11-wide-area-networking.md#sec-branch-resilience">11.5</a> |



<a id="sec_f_12"></a>

## F.12 Chapter 12: Connecting Sites and Clouds

<a id="tbl-f-12"></a>



Table F.12: Decisions from Chapter 12

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the interconnect design for important services. | Two links in two locations; Two links in one location; One link with internet backup | <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec-dedicated-interconnects">12.1</a> |
| Decide how to connect to clouds and partners after the data centre closes. | Own hubs in colocation; Cloud exchange through a colocation provider; Network-as-a-service only; Provider-managed global network | <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec-cloud-exchanges-hubs">12.2</a> |
| Decide where traffic between cloud workloads is inspected. | Central firewalls in the transit hub; Distributed controls per network; Mixed: central for zones, distributed within | <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec-transit-network-landing-zones">12.3</a> |
| Decide how to connect a second cloud with modest traffic. | Through the colocation hub; Direct cross-cloud interconnect; Internet tunnels | <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec-multicloud-networking">12.4</a> |
| Decide the target for remote user access. | Zero trust application access for all; Zero trust plus VPN for exceptions; VPN in the cloud | <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec-remote-access">12.5</a> |



<a id="sec_f_13"></a>

## F.13 Chapter 13: Addressing, Naming and Network Standards

<a id="tbl-f-13"></a>



Table F.13: Decisions from Chapter 13

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how cloud networks receive address ranges. | Automatically from IPAM through the landing zone; On request from the network team; Team choice within a reserved block | <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec-ip-address-planning">13.1</a> |
| Decide the IPv6 approach for the next three years. | Public services and new clusters; Dual stack everywhere; IPv4 only, IPv6 disabled | <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec-ipv6-adoption">13.2</a> |
| Decide where private DNS resolution is hosted. | Cloud provider resolvers plus hub resolvers; Enterprise DNS suite everywhere; Directory service DNS extended to clouds | <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec-enterprise-dns">13.3</a> |
| Decide how strictly sites must follow the reference design. | All sites, converged during refresh; New sites only; All sites within a deadline | <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec-network-standards-reference">13.4</a> |
| Decide what drives network changes. | Source of truth and pipelines; Templates with manual application; Device-by-device changes | <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec-network-source-of-truth">13.5</a> |



<a id="sec_f_14"></a>

## F.14 Chapter 14: Network Sourcing and Wireless

<a id="tbl-f-14"></a>



Table F.14: Decisions from Chapter 14

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how to source store links across nine countries. | Aggregator for all stores; One carrier per country; Carrier per country for fibre, aggregator for gaps | <a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-carriers-telecom-contracts">14.1</a> |
| Decide the sourcing model for store networks. | Managed service with retained policy; Network as a service; Self-run | <a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-managed-network-naas">14.2</a> |
| Decide when to refresh store Wi-Fi. | With store refurbishments; With the device rollout; Fleet-wide at once | <a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-wifi-sites">14.3</a> |
| Decide the wireless technology for a large warehouse with robots. | Wi-Fi with a site-specific design; Private cellular; Both, by area | <a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-private-cellular">14.4</a> |
| Decide the main measure in network supplier reviews. | Supplier-reported service levels; Enterprise telemetry per site; Business incidents attributed to network | <a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-measuring-network-suppliers">14.5</a> |



<a id="sec_f_15"></a>

## F.15 Chapter 15: Cloud Operating Model and Organization

<a id="tbl-f-15"></a>



Table F.15: Decisions from Chapter 15

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide who runs cloud resources of applications. | Product teams with platform support; Central operations team; Managed service provider | <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec-cloud-centre-of-excellence">15.1</a> |
| Decide how to staff new cloud platform roles. | Reskill existing staff; Hire experienced engineers; Partners with knowledge transfer | <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec-roles-skills-careers">15.2</a> |
| Decide how cloud infrastructure changes are approved. | Automated standard changes with peer review; Change board for all changes; Board only for high-risk changes | <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec-service-management">15.3</a> |
| Decide the source of configuration records for cloud resources. | Generated from code and cloud APIs; Discovery tools only; Manual entry | <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec-configuration-change-records">15.4</a> |
| Decide who approves a new cloud service for use. | Design authority; Platform team within criteria; Product teams freely | <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec-decision-rights">15.5</a> |



<a id="sec_f_16"></a>

## F.16 Chapter 16: Landing Zones, Identity and Guardrails

<a id="tbl-f-16"></a>



Table F.16: Decisions from Chapter 16

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how to build the first landing zone. | Provider accelerator, adapted; Custom design in code; Partner-built | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-what-landing-zone-holds">16.1</a> |
| Decide the granularity of accounts. | Account per application and environment; Account per domain and environment; Few large accounts | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-account-hierarchy">16.2</a> |
| Decide how administrators gain privileged cloud access. | Just-in-time elevation with approval; Standing access for a small group; Privileged access workstations plus just-in-time | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-identity-privileged-access">16.3</a> |
| Decide how new guardrails are introduced. | Detect first, then prevent; Prevent immediately; Prevent in new accounts, detect in old | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-guardrails-policies">16.4</a> |
| Decide approval for new accounts. | Automatic for all, guardrails decide; Automatic for non-production, review for production; Review for all | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-account-vending-lifecycle">16.5</a> |



<a id="sec_f_17"></a>

## F.17 Chapter 17: Sovereignty, Regulation and Data Residency

<a id="tbl-f-17"></a>



Table F.17: Decisions from Chapter 17

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the default sovereignty level for new workloads. | Level 0: EU regions and standard terms; Level 1: customer-controlled keys; Level 2 or 3 for all | <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-dimensions">17.1</a> |
| Decide how to track regulatory change affecting cloud. | Legal and compliance track, architecture assesses impact; Provider updates as the main source; External advisers on demand | <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec-european-rules">17.2</a> |
| Decide where health data of a retail pharmacy business is hosted. | Certified national service; Primary cloud region with certification; Keep in colocation | <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec-sector-country-rules">17.3</a> |
| Decide where workloads with operational sovereignty needs run. | Provider’s sovereign partition; Joint venture or licensed operator; European provider | <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec-sovereign-offerings-limits">17.4</a> |
| Decide how sovereignty is managed across the estate. | Levels per workload in the inventory; Enterprise-wide level; Case by case | <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec-assessing-sovereignty">17.5</a> |



<a id="sec_f_18"></a>

## F.18 Chapter 18: Concentration, Exit and Provider Risk

<a id="tbl-f-18"></a>



Table F.18: Decisions from Chapter 18

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how to treat concentration on the primary provider. | Accept with exit plans and multi-region designs; Alternative provider for critical functions; Spread workloads across providers | <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec-concentration-risk">18.1</a> |
| Decide how deeply to assess the primary cloud provider. | Certifications and reports only; Reports, questionnaire and outage review; Full assessment with audits | <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec-third-party-risk-providers">18.2</a> |
| Decide the target environment for stressed exit of important services. | Another hyperscaler; Regional provider with containers and open databases; Colocation with standby hardware | <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec-exit-strategies-plans">18.3</a> |
| Decide the portability requirement for a new important service. | Portable data and compute; Portable data only; No portability requirement | <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec-portability-practice">18.4</a> |
| Decide the depth of yearly exit tests. | Data restore for all important services; Rebuild one important service per year, rotating; Tabletop only | <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec-testing-exit">18.5</a> |



<a id="sec_f_19"></a>

## F.19 Chapter 19: Infrastructure Resilience Strategy

<a id="tbl-f-19"></a>



Table F.19: Decisions from Chapter 19

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide who sets recovery objectives for applications. | Business service owners through tolerances; Infrastructure teams by tier; Each application owner | <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-resilience-tiers">19.1</a> |
| Decide the regional design for tier 1 services. | Active-passive with tested failover; Active-active; Multi-zone plus offline modes | <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-regions-zones-outages">19.2</a> |
| Decide where the isolated recovery environment runs. | Separate organization in the same provider; Different provider or regional provider; Managed recovery service | <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-ransomware-isolated-recovery">19.3</a> |
| Decide how long stores must operate without central systems. | 2 hours; 8 hours; A full day | <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-continuity-sites-networks">19.4</a> |
| Decide how tier 1 regional failover is tested. | Yearly planned failover; Twice yearly, one unannounced; Continuous active-active with traffic shifts | <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-proving-resilience">19.5</a> |



<a id="sec_f_20"></a>

## F.20 Chapter 20: Infrastructure Standards and Lifecycle

<a id="tbl-f-20"></a>



Table F.20: Decisions from Chapter 20

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how strictly the catalogue is enforced for new work. | Automated enforcement in landing zones and pipelines; Design review only; Advisory | <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec-standards-catalogue">20.1</a> |
| Decide the source of container base images. | Build in house from a minimal distribution; Subscribe to vendor-hardened images; Mix: vendor images for runtimes, in house for special cases | <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec-operating-systems-base-images">20.2</a> |
| Decide how to handle servers past their standard life that host workloads leaving within a year. | Extend with third-party support; Replace with temporary capacity; Accelerate migration | <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec-hardware-standards-refresh">20.3</a> |
| Decide how telemetry is collected across the estate. | Open-standard collectors to chosen back ends; Single vendor’s agents; Provider-native tools per cloud | <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec-telemetry-management-standards">20.4</a> |
| Decide how to handle a platform reaching end of support next year. | Upgrade in place; Replace during migration; Buy extended support with exit date | <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec-end-of-life-obsolescence">20.5</a> |



<a id="sec_f_21"></a>

## F.21 Chapter 21: Sustainable Infrastructure

<a id="tbl-f-21"></a>



Table F.21: Decisions from Chapter 21

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the method for cloud emissions in the footprint. | Provider reports; Spend-based estimates; Usage-based models | <a href="../chapters/ch21-sustainable-infrastructure.md#sec-measuring-infrastructure-emissions">21.1</a> |
| Decide the main lever to cut facility emissions. | Exit to efficient providers; Improve own facilities; Buy renewable electricity | <a href="../chapters/ch21-sustainable-infrastructure.md#sec-energy-data-centre-efficiency">21.2</a> |
| Decide whether to place flexible workloads by grid intensity. | Yes, for batch and training; No, keep with primary data; Only for new workloads | <a href="../chapters/ch21-sustainable-infrastructure.md#sec-cloud-carbon-provider-data">21.3</a> |
| Decide the laptop refresh cycle. | Four years; Five years with battery service; Three years | <a href="../chapters/ch21-sustainable-infrastructure.md#sec-hardware-lifecycle-circularity">21.4</a> |
| Decide how to set the technology emissions target. | Per unit of business; Absolute reduction; Both | <a href="../chapters/ch21-sustainable-infrastructure.md#sec-reporting-targets">21.5</a> |



<a id="sec_f_22"></a>

## F.22 Chapter 22: AI and Accelerated Infrastructure Strategy

<a id="tbl-f-22"></a>



Table F.22: Decisions from Chapter 22

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how to forecast AI capacity. | From the AI portfolio, quarterly; From current usage trends; Reserve generously and resell | <a href="../chapters/ch22-ai-and-accelerated-infrastructure-strategy.md#sec-demand-accelerated-compute">22.1</a> |
| Decide the channel for a steady, high-volume inference workload. | Model service with provisioned throughput; Self-hosted open-weight model on reserved instances; Owned accelerators in colocation | <a href="../chapters/ch22-ai-and-accelerated-infrastructure-strategy.md#sec-buy-rent-use">22.2</a> |
| Decide where to obtain training capacity when the primary cloud is short. | Specialized GPU cloud; Wait for primary cloud capacity; Smaller model or fewer runs | <a href="../chapters/ch22-ai-and-accelerated-infrastructure-strategy.md#sec-specialized-sovereign-ai-clouds">22.3</a> |
| Decide how applications reach models. | Through the AI platform gateway only; Directly to cloud catalogues with landing zone policies; Mixed by sensitivity | <a href="../chapters/ch22-ai-and-accelerated-infrastructure-strategy.md#sec-access-models-clouds">22.4</a> |
| Decide where to run a steady inference workload with customer data. | Primary cloud region with provisioned throughput; Self-hosted in primary cloud on reserved instances; Sovereign or European AI capacity | <a href="../chapters/ch22-ai-and-accelerated-infrastructure-strategy.md#sec-capacity-power-siting">22.5</a> |



<a id="sec_f_23"></a>

## F.23 Chapter 23: Measuring and Evolving the Estate

<a id="tbl-f-23"></a>



Table F.23: Decisions from Chapter 23

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the shape of the infrastructure scorecard. | A dozen outcome indicators across dimensions; Detailed operational dashboard; Single headline cost measure | <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-indicators-infrastructure">23.1</a> |
| Decide what to compare infrastructure costs against. | Own trend in unit costs; Peer benchmarks with matched definitions; Published industry averages | <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-unit-costs-benchmarks">23.2</a> |
| Decide how far AI may act on infrastructure. | Assist only: summaries and suggestions; Read-only agents for diagnostics; Agents with limited write access and approvals | <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-ai-infrastructure-operations">23.3</a> |
| Decide how often to review infrastructure strategy. | Quarterly scorecard and yearly strategy; Yearly only; Continuous with triggers | <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-reviews-roadmap-updates">23.4</a> |
| Decide how to track signals. | Short list tied to decisions; Broad horizon scanning; Rely on providers and analysts | <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-signals-to-watch">23.5</a> |

---

← [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) →
