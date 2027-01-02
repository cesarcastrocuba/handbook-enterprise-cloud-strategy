← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Cloud Strategy Artifact Templates](appendix-b-artifact-templates.md) →

<a id="sec_app_a"></a>

# Appendix A — Worked Cloud Strategy Cases on the Reference Scenario

The chapters develop the infrastructure strategy of the reference retailer one decision at a time. This appendix assembles those steps. <a href="#sec_a_1">A.1</a> describes the organization and its estate. <a href="#sec_a_2">A.2</a> shows the estate before and after the three years of the cases. A.3 groups the failures, A.4 lists the canonical facts and A.5 indexes the cases by chapter.

All figures are illustrative. They describe a fictitious company and are not benchmarks.

<a id="sec_a_1"></a>

## A.1 The Reference Organization

**Context.** The reference retailer is the fictitious, mid-size omnichannel retailer of the companion series. It sells through about 180 own stores, 40 stores of an acquired chain and 62 franchise stores. It also sells through a web shop, a mobile app and a marketplace, in nine countries of Europe. It employs about 7,200 people and runs about 150 applications, 23 of which support its six important business services.

**The estate.** At year 0, the estate held about 1,900 instances: 980 virtual machines and 210 physical servers in an owned primary data centre, 450 cloud instances in 31 accounts and 260 store servers. A secondary data centre ran in colocation. Infrastructure cost about 41 million euros a year, staff excluded.

<a id="tbl-a-1"></a>



Table A.1: Teams in the cases

| Team | Responsible for | Appears above all in |
|:---|:---|:---|
| Infrastructure strategy (chief architect) | Strategy, placement policy, scorecard | Chapters <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">1</a>, <a href="../chapters/ch05-workload-placement-strategy.md#sec-workload-placement">5</a> and <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-measuring-evolving-estate">23</a> |
| Cloud platform | Landing zones, accounts, guardrails, cloud networks | Chapters <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec-cloud-operating-model">15</a> and <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">16</a> |
| Infrastructure and data centre | Data centres, hypervisors, base images | Chapters <a href="../chapters/ch06-data-centre-strategy.md#sec-data-centre-strategy">6</a>, <a href="../chapters/ch07-private-and-hybrid-cloud.md#sec-private-hybrid-cloud">7</a> and <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec-infrastructure-standards-lifecycle">20</a> |
| Store technology with a managed service provider | Store kit, store networks | Chapters <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-stores-workplace">8</a>, <a href="../chapters/ch11-wide-area-networking.md#sec-wide-area-networking">11</a> and <a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-network-sourcing-wireless">14</a> |
| Network | Strategy, hubs, interconnects, addressing | Chapters <a href="../chapters/ch10-enterprise-network-strategy.md#sec-enterprise-network-strategy">10</a>, <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec-connecting-sites-clouds">12</a> and <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec-addressing-naming-standards">13</a> |
| Procurement and finance | Selections, commitments, contracts | Chapters <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec-sourcing-provider-selection">3</a>, <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">4</a> and <a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-network-sourcing-wireless">14</a> |
| Security, risk and legal | Sovereignty, exit, resilience | Chapters <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-regulation-residency">17</a>–<a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-infrastructure-resilience-strategy">19</a> |



<a id="sec_a_2"></a>

## A.2 The Estate before and after

<a id="tbl-a-2"></a>



Table A.2: The retailer’s estate at year 0 and year 3

| Aspect | Year 0 | Year 3 |
|:---|:---|:---|
| Workloads in public cloud | About 35 % | About 75 % target; 105 applications placed in the primary cloud |
| Data centres | Owned primary, colocation secondary | Owned primary closed in month 30; about 12 racks in colocation |
| Cloud accounts | 31 hand-built, then 42 | 120, vended through the landing zone |
| Hypervisors | Three, one from the acquisition | One on premises, plus Kubernetes in cloud and at the edge |
| Store infrastructure | 260 servers of 7 models | One standard kit with central updates |
| Store network | Private circuits, 20 Mbit/s, no backup | Fibre or broadband with cellular backup and SD-WAN |
| Network hub | In the primary data centre | Two colocation hubs in two metros |
| Server base images | 17 | 4 |
| Applications | About 150 | About 121 |



<a id="sec_a_3"></a>

## A.3 The Failures Together

<a id="tbl-a-3"></a>



Table A.3: The failures of the worked examples by group (chapter numbers in brackets)

| Group | Failures | Lesson |
|:---|:---|:---|
| Unknown dependencies | Price-label server switched off as unclaimed (2); store backup system found in month 26 (6); terminals with a hard-coded address (13) | Inventories must include owners and flows, and names beat addresses |
| Plans that slipped | Commitment sized to a migration plan that slipped (3, 4); new WAN reached most stores after wave 3 needed it (9, 10); fibre lead times (14); payment processor link late (12) | Flexibility clauses, early network work and temporary paths |
| Edge autonomy | Price-label application placed in the cloud (5); one day of cached prices (8); stores offline beyond design (19) | Test autonomy per function and cache enough for the longest outage |
| Tools and platforms | Backup tool lacking snapshot support (7); secrets tied to one provider (18); stateful services that could not be redeployed (20) | Check supporting tools and hidden dependencies before moves |
| Change at scale | Policy rolled out to all accounts at once (16); on-call gap after the reorganization (15) | Stage releases and test the operating model |
| Measures | Weak cellular signal hidden until failover tests (11); AI growth in emissions (21); quota hit at peak (22); total cost as headline (23) | Test before relying on a path; measure per unit; plan quotas |



<a id="sec_a_4"></a>

## A.4 Canonical Facts

<a id="tbl-a-4"></a>



Table A.4: Canonical facts of the reference scenario in this book

| Fact | Value | Chapters |
|:---|:---|:---|
| Stores | About 180 own, 40 of the acquired chain, 62 franchise | <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">1</a>, <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-stores-workplace">8</a>, <a href="../chapters/ch11-wide-area-networking.md#sec-wide-area-networking">11</a> |
| Infrastructure spend at year 0 | About 41 million euros a year: data centres and hosting 15, cloud 11, network and telecom 9, workplace and store 6 | <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">1</a>, <a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">2</a>, <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">4</a> |
| Instances at year 0 | About 1,900: 980 virtual machines, 210 physical servers, 450 cloud instances, 260 store servers | <a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">2</a>, <a href="../chapters/ch06-data-centre-strategy.md#sec-data-centre-strategy">6</a> |
| Infrastructure contracts | 63, about 34 million euros a year; 7 tier 1 providers | <a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">2</a>, <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">18</a> |
| Important business services | Six; tolerances from 2 hours (store sales) to 24 hours (replenishment); online ordering 4 hours | <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">1</a>, <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-infrastructure-resilience-strategy">19</a> |
| Provider selection | 14 weeks; effective rates about 22 % lower; incumbent kept | <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec-sourcing-provider-selection">3</a> |
| Cloud commitment | About 38 million euros over three years; yearly minimums of 10, 13 and 15 million; carry-over once | <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">4</a> |
| Placement of 150 applications | 105 public cloud, 27 SaaS, 7 edge, 3 colocation, 8 retired | <a href="../chapters/ch05-workload-placement-strategy.md#sec-workload-placement">5</a> |
| Primary data centre | Built 2009; PUE 1.9; closed in month 30; about 6.8 million euros a year of facility costs stopped | <a href="../chapters/ch06-data-centre-strategy.md#sec-data-centre-strategy">6</a> |
| Virtualization | Renewal 2.7 times; about 1.8 million euros for a one-year renewal and the new hypervisor instead of <a href="../chapters/ch05-workload-placement-strategy.md#sec_5_7">5.7</a>, plus short host extensions to month 29 | <a href="../chapters/ch07-private-and-hybrid-cloud.md#sec-private-hybrid-cloud">7</a> |
| Store kit | One small node, two in the 12 largest stores; field visits about 310 to 90 a month | <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-stores-workplace">8</a> |
| Migration waves | Wave 2: 31 applications; wave 3: 46; wave 4: 46; SaaS track 13 | <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec-migration-modernization-portfolio">9</a> |
| Network and telecom | About 9 million euros a year, to about 7.6 million by the end of year 2 | <a href="../chapters/ch10-enterprise-network-strategy.md#sec-enterprise-network-strategy">10</a>, <a href="../chapters/ch11-wide-area-networking.md#sec-wide-area-networking">11</a> |
| Network hubs | Two colocation hubs; two 10 Gbit/s links from each to two provider locations | <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec-connecting-sites-clouds">12</a> |
| Domains | About 640 across 5 registrars, then 2 | <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec-addressing-naming-standards">13</a> |
| Cloud accounts | 31, 42 at the end of wave 1, 120 by year 3; 34 preventive and 60 detective policies | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">16</a> |
| Sovereignty levels | 128 applications level 0, 19 level 1, 3 level 2 | <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-regulation-residency">17</a> |
| Exit | Stressed exit target 4 weeks; planned exit 9 months; 19 exit plans | <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">18</a> |
| Region outage | Year 3; tier 1 in the second region after 2 hours 50 minutes; stores offline 3 hours 20 minutes | <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-infrastructure-resilience-strategy">19</a> |
| Base images | 17 server images to 4; 41 container images to 6 | <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec-infrastructure-standards-lifecycle">20</a> |
| Emissions per online order | About 45 % lower by year 3 | <a href="../chapters/ch21-sustainable-infrastructure.md#sec-sustainable-infrastructure">21</a>, <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-measuring-evolving-estate">23</a> |
| AI workloads | Agent copilot, demand forecasting, queue detection; no accelerators bought | <a href="../chapters/ch22-ai-and-accelerated-infrastructure-strategy.md#sec-ai-accelerated-infrastructure">22</a> |
| Cost per online order | About 14 % lower by year 3, with orders up about 30 % | <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-measuring-evolving-estate">23</a> |



<a id="sec_a_5"></a>

## A.5 Index of Cases by Chapter

<a id="tbl-a-5"></a>



Table A.5: Worked examples and their failures by chapter

| Chapter | Worked example | Failure |
|:---|:---|:---|
| <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">1</a> | Writing the retailer’s infrastructure strategy on four pages | “Cloud by default” would have pushed store systems to the cloud |
| <a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">2</a> | Finding 1,900 instances and who owns them | A price-label server was switched off as unclaimed |
| <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec-sourcing-provider-selection">3</a> | Choosing the primary provider again after five years | The commitment assumed waves that slipped |
| <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">4</a> | A three-year commitment without lock-in | Year 1 used 9.1 million euros against a 10 million minimum |
| <a href="../chapters/ch05-workload-placement-strategy.md#sec-workload-placement">5</a> | Placing 150 applications | Label printing stopped in a WAN outage |
| <a href="../chapters/ch06-data-centre-strategy.md#sec-data-centre-strategy">6</a> | Closing the primary data centre | The store backup system was found in month 26 |
| <a href="../chapters/ch07-private-and-hybrid-cloud.md#sec-private-hybrid-cloud">7</a> | Leaving a virtualization contract | The backup tool lacked snapshot support for the new hypervisor |
| <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-stores-workplace">8</a> | A standard kit for 220 stores | Tills sold at old prices for 90 minutes |
| <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec-migration-modernization-portfolio">9</a> | Planning waves two to four | Wave 3 needed a WAN that reached most stores five months later |
| <a href="../chapters/ch10-enterprise-network-strategy.md#sec-enterprise-network-strategy">10</a> | A network strategy for nine countries | The strategy missed the dependency between WAN and wave 3 |
| <a href="../chapters/ch11-wide-area-networking.md#sec-wide-area-networking">11</a> | Replacing the store MPLS network | Cellular signal too weak in 9 of 40 stores |
| <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec-connecting-sites-clouds">12</a> | One network hub for two clouds and a data centre | The payment processor’s link came late |
| <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec-addressing-naming-standards">13</a> | Untangling overlapping addresses after the acquisition | Payment terminals held the old gateway address |
| <a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-network-sourcing-wireless">14</a> | Choosing carriers for 220 stores | Fibre lead times over 90 days for 31 stores |
| <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec-cloud-operating-model">15</a> | From a cloud team to a cloud operating model | A night failover went unacknowledged for 70 minutes |
| <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">16</a> | A landing zone for 42 accounts becomes one for 120 | A policy release broke batch jobs in 14 accounts |
| <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-regulation-residency">17</a> | Answering the board’s sovereignty question | The first key design left keys with the provider |
| <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">18</a> | An exit plan the auditors accepted | The rebuild test failed on a provider-specific secrets service |
| <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-infrastructure-resilience-strategy">19</a> | A region outage on a Saturday | Stores stayed offline beyond their design |
| <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec-infrastructure-standards-lifecycle">20</a> | Four base images instead of seventeen | 23 stateful services could not be redeployed |
| <a href="../chapters/ch21-sustainable-infrastructure.md#sec-sustainable-infrastructure">21</a> | Halving the emissions of the estate | AI workloads added about 6 % to the footprint |
| <a href="../chapters/ch22-ai-and-accelerated-infrastructure-strategy.md#sec-ai-accelerated-infrastructure">22</a> | Capacity for three AI workloads | The copilot hit a regional quota in December |
| <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-measuring-evolving-estate">23</a> | The infrastructure scorecard after three years | The three-year board report led with total cost |

---

← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Cloud Strategy Artifact Templates](appendix-b-artifact-templates.md) →
