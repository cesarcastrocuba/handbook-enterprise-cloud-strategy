← [Document Control](document-control.md) · [Contents](../../README.md) · [The Cloud Strategist Role](cloud-strategist-role.md) →

<a id="sec_introduction"></a>

# Introduction

<a id="B_sec_purpose_manuscript_fron_1248837e54"></a>

## Purpose

This handbook is a practitioner reference for deciding where an enterprise’s technology runs, who provides it and how its sites, people and clouds are connected. Every application, data platform and AI model sits on infrastructure. That infrastructure is now a mix of owned data centres, colocation, public and private clouds, and stores and warehouses at the edge. Networks join them. The mix is rarely designed. It grows from projects, acquisitions and contracts signed years apart.

The decisions that shape the mix are enterprise decisions. Which provider is primary, and on what terms? Which workloads stay, move or come back? When does a data centre close? How do 220 stores connect when the carrier network ages? Who may create a cloud account, and under which guardrails? What happens if a provider fails, raises prices or falls under a foreign law? This book gives each of these decisions a method, a vocabulary and a worked example.

<a id="B_sec_objectives_manuscript_f_303ac823e6"></a>

## Objectives

The handbook aims to help cloud strategists, enterprise architects and infrastructure leaders:

<div class="rc2-list-group">

1.  Write an infrastructure strategy tied to business goals, and keep an accurate view of the estate.
2.  Choose providers, negotiate commitments and contracts, and manage licences, including AI model contracts.
3.  Place workloads across public, private, hybrid and edge, and plan data centre exits and migrations.
4.  Set the enterprise network strategy: wide-area networks, cloud connectivity, addressing, carriers and wireless.
5.  Design the cloud operating model, landing zones and guardrails, and answer sovereignty, exit and resilience questions.
6.  Keep the estate standard, sustainable, ready for AI and measured.

</div>

<a id="B_sec_scope_manuscript_front__4f6f16a613"></a>

## Scope

**In scope.** Infrastructure strategy and principles. The inventory of the estate. Sourcing, provider selection, business cases, contracts and software licensing. Workload placement, data centre strategy, private and hybrid cloud, edge, stores and workplace infrastructure, and the migration portfolio. Enterprise network strategy, wide-area networking, SD-WAN and security service edge as architecture choices, interconnects, addressing, DNS standards, carriers, Wi-Fi and private cellular networks. The cloud operating model, service management, landing zone design and organization identity. Sovereignty, regulation, concentration, exit and resilience strategy. Standards and lifecycle, sustainability, AI capacity and measures.

**Out of scope.** The design of one solution’s compute, storage, networks and recovery, which the *Cloud and Network Architecture Handbook* covers. Infrastructure code, cluster operations and network engineering, which the *Infrastructure Engineering Handbook* covers. Security controls in depth, which the *Security Architecture Handbook* describes, with [Chapter 11](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture) on network security and [Chapter 12](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture) on cloud security. Data stores and their recovery, which the *Data Architecture Handbook* covers, with [Chapter 18](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery) on backup and disaster recovery. Internal developer platforms, daily operations and on-call, and day-to-day cost management belong to a later series on platforms. Product manuals are also excluded, since they age faster than a book.

<a id="B_sec_cloud_strategy_and_the__9f67f17432"></a>

## Cloud Strategy and the Five Series

This handbook is the first book of the cloud and infrastructure series. The architecture trilogy decides what an organization builds. The security trilogy protects it. The AI trilogy covers software that contains models or is written with them. The data trilogy covers the data that all of them depend on. This series covers the ground they all run on, with the same descent from the enterprise through the solution to the code.

<a id="tbl-0-3"></a>



Table 0.3: The three books of the cloud and infrastructure series

|  | Enterprise cloud strategy (this book) | Cloud and network architecture | Infrastructure engineering |
|:---|:---|:---|:---|
| Question | From whom, where and under which rules does the enterprise run its technology? | Which compute, storage and networks meet one solution’s needs? | How are servers, clusters and networks built and run as code? |
| Time horizon | Years | Months to years | Days to months |
| Typical artifacts | Strategy, placement policy, provider contracts, landing zone design, exit plans | Solution infrastructure designs, network designs, recovery designs | Modules, pipelines, cluster configuration, runbooks |
| Primary readers | Cloud strategists, enterprise architects, infrastructure and network leaders | Cloud, network and solution architects | Platform, cloud, systems and network engineers |



The books meet at seams. This book sets the providers, the placement rules, the landing zone design, the network standards and the resilience tiers. The *Cloud and Network Architecture Handbook* applies them to each solution. The *Infrastructure Engineering Handbook* builds them in code. <a href="../appendices/appendix-c-reference-models-and-viewpoints.md#sec_app_c">Appendix C</a> lists the seams.

The series also goes deeper than the earlier books. The *Enterprise Architecture Handbook* gives the subject two chapters, [Chapter 13](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards) on technology architecture and standards and [Chapter 14](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy) on cloud and platform strategy. The *Solutions Architecture Handbook* gives one, [Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_ch_12). This book treats each of their topics in a chapter of its own and links back to them.

<a id="B_sec_audience_and_prerequisi_3d2fd5ef43"></a>

## Audience and Prerequisites

The primary readers are cloud strategists and enterprise architects who own the infrastructure direction. Heads of infrastructure, cloud platform and network use the parts on hosting, networks and governance. Procurement, finance, risk and sustainability partners use the chapters on contracts, sovereignty, exit and emissions.

<a id="tbl-0-4"></a>



Table 0.4: The handbook as a reference for each role and reader

| Profile | What they use the handbook for | Start with |
|:---|:---|:---|
| Cloud strategist | Strategy, providers, placement, governance | The role; Chapters <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">1</a>–<a href="../chapters/ch05-workload-placement-strategy.md#sec-workload-placement">5</a> |
| Enterprise architect | Technology direction and standards | Chapters <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">1</a>, <a href="../chapters/ch05-workload-placement-strategy.md#sec-workload-placement">5</a>, <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec-infrastructure-standards-lifecycle">20</a> and <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-measuring-evolving-estate">23</a> |
| Head of infrastructure | Data centres, hybrid, edge, lifecycle | Chapters <a href="../chapters/ch06-data-centre-strategy.md#sec-data-centre-strategy">6</a>–<a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec-migration-modernization-portfolio">9</a> and <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec-infrastructure-standards-lifecycle">20</a> |
| Head of cloud platform | Operating model, landing zones, guardrails | Chapters <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec-cloud-operating-model">15</a> and <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">16</a> |
| Network lead | Strategy, WAN, interconnects, addressing, carriers | Chapters <a href="../chapters/ch10-enterprise-network-strategy.md#sec-enterprise-network-strategy">10</a>–<a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-network-sourcing-wireless">14</a> |
| Procurement and vendor manager | Selection, commitments, contracts, licences | Chapters <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec-sourcing-provider-selection">3</a>, <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">4</a> and <a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-network-sourcing-wireless">14</a> |
| Risk, compliance and legal | Sovereignty, exit, concentration | Chapters <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-regulation-residency">17</a> and <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">18</a> |
| Resilience lead | Tiers, regions, ransomware recovery | <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-infrastructure-resilience-strategy">Chapter 19</a> |
| Sustainability lead | Emissions, efficiency, reporting | <a href="../chapters/ch21-sustainable-infrastructure.md#sec-sustainable-infrastructure">Chapter 21</a> |
| AI platform owner | Accelerated capacity and model access | <a href="../chapters/ch22-ai-and-accelerated-infrastructure-strategy.md#sec-ai-accelerated-infrastructure">Chapter 22</a> |



Readers should have worked with at least one cloud provider or data centre and know the basics of networks. No vendor, provider or industry is assumed. Special terms are explained where they first appear and listed in the glossary (<a href="../appendices/appendix-h-glossary.md#sec_app_h">Appendix H</a>).

<a id="B_sec_structure_of_the_handbo_09372fb5d4"></a>

## Structure of the Handbook

The chapters are grouped in five parts, each answering one question.

<a id="tbl-0-5"></a>



Table 0.5: Parts of the handbook

| Part | Chapters | Question |
|:---|:---|:---|
| I — Strategy and Sourcing | <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">1</a>–<a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">4</a> | Why move, what is there today, and from whom to buy? |
| II — Hosting and Placement | <a href="../chapters/ch05-workload-placement-strategy.md#sec-workload-placement">5</a>–<a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec-migration-modernization-portfolio">9</a> | Where should each workload live, and how does it get there? |
| III — Enterprise Networks | <a href="../chapters/ch10-enterprise-network-strategy.md#sec-enterprise-network-strategy">10</a>–<a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-network-sourcing-wireless">14</a> | How are sites, people and clouds connected? |
| IV — Governance, Sovereignty and Risk | <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec-cloud-operating-model">15</a>–<a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-infrastructure-resilience-strategy">19</a> | Who decides, under which rules, and what if a provider fails? |
| V — Standards, Value and Evolution | <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec-infrastructure-standards-lifecycle">20</a>–<a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-measuring-evolving-estate">23</a> | How is the estate kept current, sustainable and worth its cost? |



- **The Cloud Strategist Role** describes what the role decides and with whom.
- **Part I (Chapters <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">1</a>–<a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">4</a>)** covers strategy foundations, the inventory of the estate, sourcing and provider selection, and business cases, contracts and licensing.
- **Part II (Chapters <a href="../chapters/ch05-workload-placement-strategy.md#sec-workload-placement">5</a>–<a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec-migration-modernization-portfolio">9</a>)** covers workload placement, data centre strategy, private and hybrid cloud, edge, stores and workplace infrastructure, and the migration portfolio.
- **Part III (Chapters <a href="../chapters/ch10-enterprise-network-strategy.md#sec-enterprise-network-strategy">10</a>–<a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-network-sourcing-wireless">14</a>)** covers the enterprise network strategy, wide-area networking, connecting sites and clouds, addressing and naming, and network sourcing and wireless.
- **Part IV (Chapters <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec-cloud-operating-model">15</a>–<a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-infrastructure-resilience-strategy">19</a>)** covers the cloud operating model, landing zones and guardrails, sovereignty, exit and provider risk, and resilience strategy.
- **Part V (Chapters <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec-infrastructure-standards-lifecycle">20</a>–<a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-measuring-evolving-estate">23</a>)** covers infrastructure standards and lifecycle, sustainability, AI capacity and the measurement of the estate.
- **Conclusions** draw the principles together. **Appendices <a href="../appendices/appendix-a-worked-cloud-strategy-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-d-review-checklist.md#sec_app_d">D</a>** provide the worked cases with the canonical facts, artifact templates, reference models and a review checklist. **Appendices <a href="../appendices/appendix-e-pattern-and-anti-pattern-catalog.md#sec_app_e">E</a>–<a href="../appendices/appendix-h-glossary.md#sec_app_h">H</a>** provide patterns and anti-patterns, a decision catalog, the standards cited and the glossary. **<a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">Appendix I</a>** answers the review questions. **References** list the sources.

Every chapter follows the same anatomy. It opens with when to use it and a key takeaway. Its sections are made of units that say what a concept is, what it is for, what it includes and why it is needed. Each section adds an example, a common pitfall and a decision table. A worked example with a failure, a review checklist, a chapter review and further reading close the chapter.

<a id="B_sec_how_to_use_this_handboo_f1e279ff61"></a>

## How to Use This Handbook

Rows follow the reading sequence of the handbook.

<a id="tbl-0-6"></a>



Table 0.6: Reading routes by need

| If you need to… | Start with |
|:---|:---|
| Write or refresh an infrastructure strategy | <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">Chapter 1</a> |
| Find out what the estate holds and who owns it | <a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a> |
| Choose or re-select a primary cloud provider | <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec-sourcing-provider-selection">Chapter 3</a> |
| Negotiate a commitment or check licence terms | <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a> |
| Decide where a workload should run | <a href="../chapters/ch05-workload-placement-strategy.md#sec-workload-placement">Chapter 5</a> |
| Close or consolidate a data centre | <a href="../chapters/ch06-data-centre-strategy.md#sec-data-centre-strategy">Chapter 6</a> |
| Respond to a virtualization licence change | <a href="../chapters/ch07-private-and-hybrid-cloud.md#sec-private-hybrid-cloud">Chapter 7</a> |
| Standardize store, warehouse or workplace infrastructure | <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-stores-workplace">Chapter 8</a> |
| Plan migration waves | <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec-migration-modernization-portfolio">Chapter 9</a> |
| Set a network direction for many countries | <a href="../chapters/ch10-enterprise-network-strategy.md#sec-enterprise-network-strategy">Chapter 10</a> |
| Replace a carrier network with SD-WAN | <a href="../chapters/ch11-wide-area-networking.md#sec-wide-area-networking">Chapter 11</a> |
| Connect data centres, sites and several clouds | <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec-connecting-sites-clouds">Chapter 12</a> |
| Fix overlapping addresses or plan IPv6 | <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec-addressing-naming-standards">Chapter 13</a> |
| Tender carriers or plan Wi-Fi and private 5G | <a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-network-sourcing-wireless">Chapter 14</a> |
| Organize the cloud team and service management | <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec-cloud-operating-model">Chapter 15</a> |
| Design or scale a landing zone | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">Chapter 16</a> |
| Answer a sovereignty question | <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-regulation-residency">Chapter 17</a> |
| Write an exit plan for a provider | <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">Chapter 18</a> |
| Prepare for a region outage or ransomware | <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-infrastructure-resilience-strategy">Chapter 19</a> |
| Reduce the number of operating system images | <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec-infrastructure-standards-lifecycle">Chapter 20</a> |
| Measure and cut infrastructure emissions | <a href="../chapters/ch21-sustainable-infrastructure.md#sec-sustainable-infrastructure">Chapter 21</a> |
| Find capacity for AI workloads | <a href="../chapters/ch22-ai-and-accelerated-infrastructure-strategy.md#sec-ai-accelerated-infrastructure">Chapter 22</a> |
| Report on the estate to the board | <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-measuring-evolving-estate">Chapter 23</a> |
| Review a strategy, a contract or a design | <a href="../appendices/appendix-d-review-checklist.md#sec_app_d">Appendix D</a> |



<a id="B_sec_conventions_manuscript__75c5338a5e"></a>

## Conventions

**Normative language.** *Must* marks a condition without which the stated claim does not hold. *Should* marks a recommended default that may be overridden with a recorded reason. *May* marks an option.

**Provider, offer and product.** A provider sells infrastructure or services: a cloud, a colocation operator, a carrier. An offer is one service or contract form. A product is software or hardware the enterprise buys and runs. Account means the provider’s unit of isolation and billing, which some providers call a subscription or a project.

**Figures.** Boxes are sites, providers, components or steps. Solid arrows show the main flow or dependency. Dashed arrows show a secondary path: in worked examples, the failure path and its fix; elsewhere, an occasional flow named by its label. Dotted lines show an optional or weaker link. The blue box marks the subject of the figure or the chosen design. Figures are sized so that their text prints at 8 points or more.

**Terms.** In this book, a site is any place with infrastructure: a data centre, colocation cage, store, warehouse or office. The retailer’s shops are called stores, as in the other books.

**Numbers.** All figures of the reference scenario are illustrative. Prices, discounts and capacities depend on providers and contracts and must be checked in each case. Orders of magnitude are given as orientation.

**Products.** The teaching text stays neutral and names categories, criteria and standards. Products and providers appear only in tables marked “Market examples (as of December 2026)”. They are listed alphabetically, with at least three vendors and open-source software where it exists. They are examples, not recommendations, and each is listed in the shared library. Licences and offers change, so the provider’s current documentation always decides.

**Cross-references.** References such as “<a href="../chapters/ch06-data-centre-strategy.md#sec-standards-and-tiers">Section 6.2</a>” point within this handbook. References to books of the other series name the book and link to the exact chapter or section in its published edition. References to the sibling books of this series name the book, the chapter and its title; they become keyed links once all three books are listed in the library.

**Sources.** Each chapter lists its further reading. The References bring all sources together.

<a id="B_sec_reference_scenario_manu_7393a6c2e6"></a>

## Reference Scenario

All handbooks of the five series use the same organization. It is a fictitious, mid-size omnichannel retailer, described in the *Enterprise Architecture Handbook*. For this book, the following assumptions matter:

- The retailer sells through about 180 own stores, 40 stores of an acquired chain and 62 franchise stores. It also sells through a web shop, a mobile app and a marketplace, in nine countries of Europe. It employs about 7,200 people and runs about 150 applications.
- It spends about 41 million euros a year on infrastructure, staff excluded. About 15 million go to data centres and hosting and 11 million to cloud. Network and telecom take 9 million, and workplace and store infrastructure 6 million.
- At year 0 it owns a primary data centre and rents a secondary one in colocation. About 35 % of workloads run in a primary public cloud, with a second provider for one analytics platform. The primary data centre closes in month 30.
- Its six important business services have impact tolerances from 2 hours for store sales to 24 hours for store replenishment. Online ordering must recover within 4 hours. It is an important entity under NIS2 and not a financial entity under DORA.
- A cyber recovery vault, described in the *Security Architecture Handbook*, holds immutable copies of the most important systems. An AI platform with a model gateway, described in the *Enterprise AI Governance Handbook*, serves the retailer’s AI use cases.

Each chapter develops one step in this environment and shows at least one failure. The failures are not decoration. Most of the rules in this book were derived from one. <a href="../appendices/appendix-a-worked-cloud-strategy-cases.md#sec_app_a">Appendix A</a> assembles the examples into cases and lists the canonical facts.

---

← [Document Control](document-control.md) · [Contents](../../README.md) · [The Cloud Strategist Role](cloud-strategist-role.md) →
