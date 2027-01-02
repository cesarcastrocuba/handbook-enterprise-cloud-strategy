← [Appendix B — Cloud Strategy Artifact Templates](appendix-b-artifact-templates.md) · [Contents](../../README.md) · [Appendix D — Cloud Strategy Review Checklist](appendix-d-review-checklist.md) →

<a id="sec_app_c"></a>

# Appendix C — Reference Models and Viewpoints

This appendix collects the models that the chapters use, in compact form. Each model is a way of looking at an infrastructure estate that has proved useful in decisions. None is a standard. Adapt the names to the enterprise, but keep the distinctions, because each distinction prevents a known mistake.

<a id="sec_c_1"></a>

## C.1 A Metamodel for Infrastructure Strategy

<a id="tbl-c-1"></a>



Table C.1: Metamodel for infrastructure strategy

| Element | Definition | Related to |
|:---|:---|:---|
| Site | A place with infrastructure: data centre, colocation cage, store, warehouse, office | Hosts, network services |
| Provider | An organization that sells infrastructure or services | Offers, contracts, exit plans |
| Offer | One service or contract form of a provider | Workloads, sovereignty levels |
| Account | A provider’s unit of isolation and billing; also called subscription or project | Landing zone, workloads |
| Host | A physical server, virtual machine, cloud instance or edge node | Site or account, owner |
| Workload | An application or part of it, with its data and runtime | Placement, tier, level |
| Network service | Connectivity offered to the enterprise: stores, clouds, internet, remote access, partners | Sites, suppliers |
| Contract | The legal and commercial terms with a provider | Provider, commitment, exit |
| Standard | An approved product, version, image or design | Catalogue, lifecycle |
| Decision record | The reasons behind a strategic choice | All elements |



<a id="sec_c_2"></a>

## C.2 Placement Options

<a id="tbl-c-2"></a>



Table C.2: Placement options and their fit

| Place | Fits best | Main risk | Chapter |
|:---|:---|:---|:---|
| Software as a service | Standard capabilities without differentiation | Fit, data access, exit | <a href="../chapters/ch05-workload-placement-strategy.md#sec-workload-placement">5</a> |
| Public cloud, managed services | Variable demand, fast change, managed data services | Concentration, cost discipline | <a href="../chapters/ch05-workload-placement-strategy.md#sec-workload-placement">5</a>, <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">18</a> |
| Public cloud, infrastructure services | Lift-and-shift, licence constraints | Cost without modernization | <a href="../chapters/ch05-workload-placement-strategy.md#sec-workload-placement">5</a>, <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec-migration-modernization-portfolio">9</a> |
| Private cloud or hybrid stack | Steady demand, data or latency rules | Skills, scale, licences | <a href="../chapters/ch07-private-and-hybrid-cloud.md#sec-private-hybrid-cloud">7</a> |
| Colocation | Long-lived systems, hubs, regulated hardware | Capital, refresh | <a href="../chapters/ch06-data-centre-strategy.md#sec-data-centre-strategy">6</a> |
| Edge | Work that must continue without the network | Fleet management, physical security | <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-stores-workplace">8</a> |



<a id="sec_c_3"></a>

## C.3 Sourcing Postures

<a id="tbl-c-3"></a>



Table C.3: Sourcing postures

| Posture | Description | When it fits |
|:---|:---|:---|
| Single provider | One provider for nearly everything | Small estates, strong exit plans |
| Primary provider with exit plans | One primary, others for specific needs | Most mid-size enterprises |
| Multi-provider by workload | Each workload on the provider that fits it | Large estates with strong platform teams |
| Active multi-cloud | The same workload across providers | Rare; very high resilience or regulatory needs |



<a id="sec_c_4"></a>

## C.4 Network Domains and Services

<a id="tbl-c-4"></a>



Table C.4: Network domains and their services

| Domain | Typical owner | Main services | Chapter |
|:---|:---|:---|:---|
| Branch and store | Store technology or managed service provider | Store connectivity, Wi-Fi, backup links | <a href="../chapters/ch11-wide-area-networking.md#sec-wide-area-networking">11</a>, <a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-network-sourcing-wireless">14</a> |
| Campus and office | Internal network team | Wired and wireless access, remote access | <a href="../chapters/ch10-enterprise-network-strategy.md#sec-enterprise-network-strategy">10</a>, <a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-network-sourcing-wireless">14</a> |
| Data centre and colocation | Infrastructure team | Fabrics, hubs, interconnects | <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec-connecting-sites-clouds">12</a> |
| Cloud | Cloud platform team | Transit hubs, private endpoints, egress | <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec-connecting-sites-clouds">12</a>, <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">16</a> |
| Wide area and internet | Network lead | Transport, SD-WAN, security service edge | <a href="../chapters/ch11-wide-area-networking.md#sec-wide-area-networking">11</a> |



<a id="sec_c_5"></a>

## C.5 Sovereignty Levels

<a id="tbl-c-5"></a>



Table C.5: Sovereignty levels used in Chapter 17

| Level | Meaning | Typical controls |
|:---|:---|:---|
| 0 | Standard public cloud in European regions | Region choice, contract terms |
| 1 | Data protected against provider access | Customer-managed or external keys, access transparency |
| 2 | Data and operations under European control | Certified national or sovereign offers, local operations |
| 3 | Technology under enterprise or national control | Private or national infrastructure |



<a id="sec_c_6"></a>

## C.6 Resilience Tiers

<a id="tbl-c-6"></a>



Table C.6: Resilience tiers used in Chapter 19

| Tier | Contents | Design |
|:---|:---|:---|
| 0 | Identity, transit hubs, DNS, keys | Multi-zone, multi-region, rebuild from code, tested first |
| 1 | Applications of important business services | Multi-zone; second region recovery within tolerance |
| 2 | Important internal applications | Multi-zone; recovery from backup within a day |
| 3 | Other applications | Backup and rebuild within days |



<a id="sec_c_7"></a>

## C.7 Seams with the Sibling Books and the Other Series

<a id="tbl-c-7"></a>



Table C.7: Seams between this book and the others

| Topic | This book decides | Sibling or other book |
|:---|:---|:---|
| Compute and storage of one solution | Placement rules and standards | *Cloud and Network Architecture Handbook* designs; *Infrastructure Engineering Handbook* builds |
| Landing zone | Design, hierarchy and guardrails | *Infrastructure Engineering Handbook* builds it as code; [Chapter 12 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture) sets security controls |
| Network security | Service model and suppliers | [Chapter 11 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture) designs segmentation, inspection and egress |
| Recovery of data | Resilience tiers and tolerances | [Chapter 18 of the *Data Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery) designs backup and recovery of data |
| Cyber recovery vault | Place in the resilience strategy | [Chapter 21 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture) designs the vault |
| AI platform | Capacity, regions, contracts | [Chapter 16 of the *Enterprise AI Governance Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch16-shared-ai-platform-strategy.md#sec-shared-ai-platform-strategy) governs models and access |
| Cloud strategy at enterprise level | Depth on each topic | [Chapter 14 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy) sets the direction in one chapter |



<a id="sec_c_8"></a>

## C.8 Viewpoints

<a id="tbl-c-8"></a>



Table C.8: Viewpoints of infrastructure strategy

| Viewpoint | Shows | Audience | Chapter |
|:---|:---|:---|:---|
| Estate map | Sites, providers and accounts with workloads | Leaders, architects | <a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">2</a> |
| Placement view | Applications by place and wave | Programme, architects | <a href="../chapters/ch05-workload-placement-strategy.md#sec-workload-placement">5</a>, <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec-migration-modernization-portfolio">9</a> |
| Network view | Sites, hubs, interconnects and suppliers | Network, security | <a href="../chapters/ch10-enterprise-network-strategy.md#sec-enterprise-network-strategy">10</a>, <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec-connecting-sites-clouds">12</a> |
| Landing zone view | Account hierarchy and policies | Cloud platform, security | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">16</a> |
| Dependency and exit view | Providers, tiers and exit routes | Risk, auditors | <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">18</a> |
| Scorecard | Indicators and trends | Executive committee | <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-measuring-evolving-estate">23</a> |

---

← [Appendix B — Cloud Strategy Artifact Templates](appendix-b-artifact-templates.md) · [Contents](../../README.md) · [Appendix D — Cloud Strategy Review Checklist](appendix-d-review-checklist.md) →
