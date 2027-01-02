← [Appendix D — Cloud Strategy Review Checklist](appendix-d-review-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →

<a id="sec_app_e"></a>

# Appendix E — Pattern and Anti-Pattern Catalog

This catalog names the recurring solutions and mistakes of the book. Patterns are approaches that worked for the retailer and that the chapters recommend. Anti-patterns are the Common Pitfalls of the sections, each with the remedy the section gives. Names make them easier to discuss in reviews.

<a id="sec_e_1"></a>

## E.1 Strategy and Sourcing Patterns

<a id="tbl-e-1"></a>



Table E.1: Strategy and Sourcing Patterns

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Strategy on four pages | Long strategies that nobody reads | Objectives, principles, defaults and roadmap on four pages, appendices for detail | <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-retailer-infrastructure-strategy">1.6</a> |
| Reconciled inventory | Inventories that drift from reality | Several sources reconciled weekly, owners confirmed, flows observed | <a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec-inventory-sites-hosts-services">2.1</a> |
| Competitive renewal | Terms that drift with an incumbent | A real selection, incumbent included, with exit criteria weighted | <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec-running-provider-selection">3.5</a> |
| Flexible commitment | Commitments lost when plans slip | Commit 70–80 % of forecast, with carry-over and shifting clauses | <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-commitments-discounts-marketplaces">4.2</a> |
| Exit terms at signature | Exit negotiated when it is too late | Assistance, notice of service retirement and data return in the contract | <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-contract-terms-that-matter">4.3</a>, <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec-third-party-risk-providers">18.2</a> |



<a id="sec_e_2"></a>

## E.2 Hosting and Placement Patterns

<a id="tbl-e-2"></a>



Table E.2: Hosting and Placement Patterns

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Placement policy with tests | Placement by fashion or by project | Defaults per workload type and four tests, exceptions recorded | <a href="../chapters/ch05-workload-placement-strategy.md#sec-placement-policy">5.5</a> |
| Autonomy per function | Edge needs judged for a whole application | Test each function for the time a site must work alone | <a href="../chapters/ch05-workload-placement-strategy.md#sec-public-private-hybrid-edge">5.2</a> |
| Shared services first | Exits blocked by forgotten shared services | Inventory directory, backup, monitoring and time in the first month | <a href="../chapters/ch06-data-centre-strategy.md#sec-consolidation-exit-programmes">6.3</a> |
| Short renewal to buy time | Licence shocks with long minimum terms | Renew briefly for what must stay; move the rest | <a href="../chapters/ch07-private-and-hybrid-cloud.md#sec-virtualization-market-changes">7.1</a> |
| Standard site kit | Many models and visits at the edge | One kit, central updates in rings, next-day replacement | <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec_8_7">8.7</a> |
| Dependency groups | Migrations that break hidden links | Move applications in groups formed from observed flows | <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec-waves-sequencing">9.2</a>, <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec-planning-waves-two-to-four">9.6</a> |



<a id="sec_e_3"></a>

## E.3 Network Patterns

<a id="tbl-e-3"></a>



Table E.3: Network Patterns

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Network as services | Networks managed as boxes and circuits | A catalogue of network services with levels and owners | <a href="../chapters/ch10-enterprise-network-strategy.md#sec-network-as-capability">10.1</a> |
| Internet transport with cellular backup | Expensive private circuits without backup | Fibre or broadband plus cellular, SD-WAN and tested failover | <a href="../chapters/ch11-wide-area-networking.md#sec-mpls-to-internet">11.1</a> |
| Colocation hubs | Hubs inside a data centre that will close | Network hubs in colocation near provider and exchange locations | <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec-cloud-exchanges-hubs">12.2</a>, <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec-one-network-hub">12.6</a> |
| One address plan | Overlaps after acquisitions and default ranges | Enterprise blocks per site, account and region, recorded in a source of truth | <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec-untangling-overlapping-addresses">13.6</a> |
| Names instead of addresses | Devices tied to addresses that change | Configuration by DNS name, pushed before readdressing | <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec-enterprise-dns">13.3</a> |
| Lots by access type | One carrier per country with mixed quality | Tender fixed, cellular and managed services separately, co-terminus dates | <a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-carriers-telecom-contracts">14.1</a> |



<a id="sec_e_4"></a>

## E.4 Governance, Sovereignty and Risk Patterns

<a id="tbl-e-4"></a>



Table E.4: Governance, Sovereignty and Risk Patterns

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Platform teams with decision rights | A central cloud team as bottleneck | Platform teams, a governance group and a decision rights table | <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec_15_7">15.7</a> |
| Account vending | Weeks to obtain an account | Accounts created from code in an hour, with guardrails inherited | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-what-landing-zone-holds">16.1</a>, <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-account-vending-lifecycle">16.5</a> |
| Staged policy release | Policies that break workloads at once | Sandbox, non-production, production; detect before prevent | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-guardrails-policies">16.4</a> |
| Sovereignty by level | Labels that promise more than they deliver | Levels per workload with controls and accepted risk | <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec-assessing-sovereignty">17.5</a> |
| External keys for the most sensitive | Keys operated by the provider | Keys held by the enterprise, called by the provider’s services | <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-dimensions">17.1</a> |
| Tested exit | Exit plans on paper | Daily exports, a standing minimal environment and a yearly rebuild test | <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec_18_7">18.7</a> |
| Tiered resilience | Same recovery effort for everything | Tiers 0–3 with tolerances, designs and tests | <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-resilience-tiers">19.1</a> |



<a id="sec_e_5"></a>

## E.5 Standards, Value and Evolution Patterns

<a id="tbl-e-5"></a>



Table E.5: Standards, Value and Evolution Patterns

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Few base images, rebuilt weekly | Many images patched by hand | Four server images, rebuilt weekly, redeploy within 14 days | <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec-four-base-images">20.6</a> |
| Emissions per order | Totals that hide efficiency | Emissions per business unit with levers and targets | <a href="../chapters/ch21-sustainable-infrastructure.md#sec-measuring-infrastructure-emissions">21.1</a>, <a href="../chapters/ch21-sustainable-infrastructure.md#sec-halving-emissions">21.6</a> |
| Channel per AI workload | One way of buying for all AI | Services, spot, reserved or owned capacity by workload | <a href="../chapters/ch22-ai-and-accelerated-infrastructure-strategy.md#sec-buy-rent-use">22.2</a> |
| Quota plan before launch | Launches stopped by provider limits | Quotas sized for peak and raised weeks ahead | <a href="../chapters/ch22-ai-and-accelerated-infrastructure-strategy.md#sec-access-models-clouds">22.4</a> |
| Unit cost headline | Boards alarmed by growing totals | Cost per order or store as the headline, with volume beside it | <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-unit-costs-benchmarks">23.2</a> |



<a id="sec_e_6"></a>

## E.6 Anti-Patterns in Part I — Strategy and Sourcing

<a id="tbl-e-6"></a>



Table E.6: Anti-patterns from Chapters 1–4

| Anti-pattern | What goes wrong, and the remedy | Section |
|:---|:---|:---|
| A technology list called a strategy | The document lists preferred products and target versions but never says where workloads should run or which risks are accepted. | <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-what-infrastructure-strategy-decides">1.1</a> |
| Starting from technology | The infrastructure team writes a strategy around moving everything to the cloud, because the market says so. | <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-business-to-infrastructure-strategy">1.2</a> |
| Principles without implications | The set reads well but says nothing about what teams must do. | <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-principles-cloud-infrastructure">1.3</a> |
| The strategy as an attachment | The document is approved, stored in a shared folder and never presented. | <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-strategy-document-horizon">1.4</a> |
| Ownership by the infrastructure department alone | The strategy is written and owned inside infrastructure, and business units see it as an internal plan. | <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-roles-strategy-ownership">1.5</a> |
| Counting only what the CMDB knows | The strategy uses the configuration management database as its inventory, but the database was filled by hand and missed cloud instances created outside the process. | <a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec-inventory-sites-hosts-services">2.1</a> |
| Contracts held only by procurement | Technology plans a data centre exit for year 3, unaware that the lease renews automatically unless notice is given 18 months earlier. | <a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec-contracts-licences-commitments">2.2</a> |
| A short flow window | The team collects flows for one week and groups applications for migration. | <a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec-dependencies-data-flows">2.3</a> |
| Upgrading what will be retired | The team upgrades every unsupported server in the data centre to a supported version, then migrates half of them to managed services six months later. | <a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec-age-support-debt">2.4</a> |
| A one-time inventory | A consulting firm produces a detailed inventory for a migration business case. | <a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec-keeping-inventory-true">2.5</a> |
| Hidden concentration through SaaS | The enterprise moves its HR, payroll and service desk to SaaS to reduce dependence on its primary cloud. | <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec-market-hyperscalers-regional-sovereign">3.1</a> |
| Managed service without retained knowledge | The enterprise outsources all network operations and lets its last network engineers go. | <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec-private-colocation-managed">3.2</a> |
| Multi-cloud by accident | Each acquisition and team brings its own provider. | <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec-primary-multi-best-of-breed">3.3</a> |
| Feature counting | The team scores providers by the number of services in each category. | <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec-selection-criteria-due-diligence">3.4</a> |
| Selection after the decision | Executives meet one provider at a conference and agree to a deal. | <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec-running-provider-selection">3.5</a> |
| Savings from day one | The case shows the cloud bill replacing the data centre budget in year 1. | <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-cloud-business-case">4.1</a> |
| Committing to the forecast | The enterprise commits to the full spend its migration plan forecasts. | <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-commitments-discounts-marketplaces">4.2</a> |
| Accepting standard terms for critical services | The enterprise signs the provider’s online terms for a service that will run its checkout. | <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-contract-terms-that-matter">4.3</a> |
| Licences discovered after migration | A team moves a database server to cloud instances and the vendor’s audit a year later counts every virtual core. | <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-software-licensing-cloud">4.4</a> |
| Consumer terms in the enterprise | Employees use a model service through personal accounts, whose terms allow retention and training. | <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-contracts-ai-model-providers">4.5</a> |



<a id="sec_e_7"></a>

## E.7 Anti-Patterns in Part II — Hosting and Placement

<a id="tbl-e-7"></a>



Table E.7: Anti-patterns from Chapters 5–9

| Anti-pattern | What goes wrong, and the remedy | Section |
|:---|:---|:---|
| Cost as the only criterion | A team moves a payment switch to the cheapest place, a single colocation cage. | <a href="../chapters/ch05-workload-placement-strategy.md#sec-placement-criteria">5.1</a> |
| Edge by habit | Store systems run locally because they always have. | <a href="../chapters/ch05-workload-placement-strategy.md#sec-public-private-hybrid-edge">5.2</a> |
| One rule for all | The policy sends every workload to the public cloud. | <a href="../chapters/ch05-workload-placement-strategy.md#sec-placement-by-workload-type">5.3</a> |
| Repatriation by headline | The board reads that a famous company saved millions by leaving the cloud and asks for the same. | <a href="../chapters/ch05-workload-placement-strategy.md#sec-repatriation">5.4</a> |
| Policy without records | The policy exists, but placements are decided in meetings and never recorded. | <a href="../chapters/ch05-workload-placement-strategy.md#sec-placement-policy">5.5</a> |
| Refreshing plant in a facility that will close | The enterprise replaces cooling units in a data centre it plans to exit in three years. | <a href="../chapters/ch06-data-centre-strategy.md#sec-owned-colocation-exit">6.1</a> |
| Paying for the highest tier everywhere | The enterprise requires fault-tolerant facilities for all colocation, including test systems. | <a href="../chapters/ch06-data-centre-strategy.md#sec-standards-and-tiers">6.2</a> |
| Shared services discovered at the end | The application systems have all moved. | <a href="../chapters/ch06-data-centre-strategy.md#sec-consolidation-exit-programmes">6.3</a> |
| Planning AI in the old hall | The enterprise buys accelerator servers for its own data centre. | <a href="../chapters/ch06-data-centre-strategy.md#sec-energy-cooling-density">6.4</a> |
| Celebration before the last contract | The team announces the exit when the last server leaves. | <a href="../chapters/ch06-data-centre-strategy.md#sec-last-years-data-centre">6.5</a> |
| Product swap without tools | The enterprise converts its virtual machines to a new hypervisor in a weekend. | <a href="../chapters/ch07-private-and-hybrid-cloud.md#sec-virtualization-market-changes">7.1</a> |
| Private cloud for a shrinking estate | The enterprise spends two years building a private cloud while migrating to public cloud. | <a href="../chapters/ch07-private-and-hybrid-cloud.md#sec-private-cloud-platforms">7.2</a> |
| Refresh by default | Servers reach five years and are replaced like for like, although half their workloads will move to cloud within a year. | <a href="../chapters/ch07-private-and-hybrid-cloud.md#sec-hyperconverged-converged">7.3</a> |
| Autonomy that is not | A plant installs a provider stack to keep running during network outages. | <a href="../chapters/ch07-private-and-hybrid-cloud.md#sec-hybrid-stacks-public-providers">7.4</a> |
| A new place, a new team | The enterprise adds a colocation site run by a separate team with its own tools. | <a href="../chapters/ch07-private-and-hybrid-cloud.md#sec-one-estate-across-places">7.5</a> |
| Everything local | Every store system stays on the store server because that was how it was built. | <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-place-to-run">8.1</a> |
| One design for stores and warehouses | The enterprise applies its store kit, with one server, to a warehouse. | <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec-store-warehouse-infrastructure">8.2</a> |
| Big bang update | A new till version goes to all stores on a Friday evening. | <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec-fleets-of-nodes">8.3</a> |
| Virtual desktops for everyone | The enterprise moves all office staff to virtual desktops to simplify management. | <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec-workplace-devices-vdi">8.4</a> |
| Kits that never retire | The enterprise rolls out a new store kit but never removes the old one. | <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-lifecycle-support">8.5</a> |
| Lift and shift forever | A programme rehosts everything to meet the data centre exit and never returns to modernize. | <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec-dispositions-seven-rs">9.1</a> |
| Hardest last | The programme moves easy applications first and plans the ERP and warehouse systems for the final wave. | <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec-waves-sequencing">9.2</a> |
| Legacy in the critical path | A programme plans to rebuild the mainframe within the data centre exit. | <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec-mainframe-legacy">9.3</a> |
| Partner owns the design | The partner designs and migrates every application its own way. | <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec-migration-factories-partners">9.4</a> |
| Counting copies | The programme reports 300 servers migrated. | <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec-measuring-migration-progress">9.5</a> |



<a id="sec_e_8"></a>

## E.8 Anti-Patterns in Part III — Enterprise Networks

<a id="tbl-e-8"></a>



Table E.8: Anti-patterns from Chapters 10–14

| Anti-pattern | What goes wrong, and the remedy | Section |
|:---|:---|:---|
| The network as plumbing | The strategy covers clouds and applications but treats the network as a cost line. | <a href="../chapters/ch10-enterprise-network-strategy.md#sec-network-as-capability">10.1</a> |
| Domains that do not talk | The cloud team builds address ranges that overlap with stores. | <a href="../chapters/ch10-enterprise-network-strategy.md#sec-network-domains">10.2</a> |
| Target state as a vendor picture | The target state is copied from a supplier’s presentation and names its products. | <a href="../chapters/ch10-enterprise-network-strategy.md#sec-network-principles-target">10.3</a> |
| Changes by console | Network engineers change firewall rules directly on devices. | <a href="../chapters/ch10-enterprise-network-strategy.md#sec-network-governance">10.4</a> |
| Roadmap without contracts | The roadmap plans a new WAN in year 1. | <a href="../chapters/ch10-enterprise-network-strategy.md#sec-network-roadmaps">10.5</a> |
| Two links, one duct | The enterprise orders a second link from another provider for each warehouse. | <a href="../chapters/ch11-wide-area-networking.md#sec-mpls-to-internet">11.1</a> |
| Policies left at defaults | The enterprise deploys SD-WAN with the vendor’s default application classes. | <a href="../chapters/ch11-wide-area-networking.md#sec-sd-wan">11.2</a> |
| Breakout of payment traffic | The new WAN breaks out all store traffic locally, including payment terminals, which the auditor had scoped as isolated. | <a href="../chapters/ch11-wide-area-networking.md#sec-local-internet-breakout">11.3</a> |
| One vendor by default | The enterprise buys SASE from its firewall vendor because it was in the renewal. | <a href="../chapters/ch11-wide-area-networking.md#sec-sase-sse-choices">11.4</a> |
| Backup that was never tested | Cellular routers are installed in all stores. | <a href="../chapters/ch11-wide-area-networking.md#sec-branch-resilience">11.5</a> |
| One link for everything | A single interconnect carries all traffic between the data centre and the cloud. | <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec-dedicated-interconnects">12.1</a> |
| Partners forgotten in the exit | All applications have moved, but the payment processor’s link still ends in the data centre. | <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec-cloud-exchanges-hubs">12.2</a> |
| A network per team | Each team builds its own virtual network with internet gateways and peers it to others directly. | <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec-transit-network-landing-zones">12.3</a> |
| Hairpin through the old data centre | Traffic between two clouds goes through the data centre because that is where both interconnects end. | <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec-multicloud-networking">12.4</a> |
| VPN as the partner door | A logistics partner’s staff use VPN accounts with access to the whole server network. | <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec-remote-access">12.5</a> |
| Default ranges in the cloud | Each cloud account is created with the provider’s default range. | <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec-ip-address-planning">13.1</a> |
| IPv6 nobody watches | Laptops and servers use IPv6 by default on office networks. | <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec-ipv6-adoption">13.2</a> |
| DNS last | A migration wave moves applications to the cloud. | <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec-enterprise-dns">13.3</a> |
| Reference design in a slide deck | The reference design exists as a presentation. | <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec-network-standards-reference">13.4</a> |
| Source of truth by import only | The team imports device data once and never compares it again. | <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec-network-source-of-truth">13.5</a> |
| Exit fees in the small print | The enterprise signs a five-year carrier agreement with each site on its own term. | <a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-carriers-telecom-contracts">14.1</a> |
| Policy outsourced with operation | The provider operates the store network and also sets its policies and addressing. | <a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-managed-network-naas">14.2</a> |
| Access points bought for today’s devices | The enterprise buys the cheapest access points that support current handhelds. | <a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-wifi-sites">14.3</a> |
| 5G because it is new | A site deploys private 5G for handhelds that support only Wi-Fi. | <a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-private-cellular">14.4</a> |
| Trusting supplier reports | The provider reports 99.9 % availability. | <a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-measuring-network-suppliers">14.5</a> |



<a id="sec_e_9"></a>

## E.9 Anti-Patterns in Part IV — Governance, Sovereignty and Risk

<a id="tbl-e-9"></a>



Table E.9: Anti-patterns from Chapters 15–19

| Anti-pattern | What goes wrong, and the remedy | Section |
|:---|:---|:---|
| The centre as gatekeeper | Every cloud request goes to the centre of excellence for approval and build. | <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec-cloud-centre-of-excellence">15.1</a> |
| Cloud skills only bought | The enterprise relies on partners for all cloud work. | <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec-roles-skills-careers">15.2</a> |
| Data centre process in the cloud | Every security group change needs a ticket and approval three days ahead. | <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec-service-management">15.3</a> |
| Configuration database as data entry | Engineers must update the configuration database by hand after each change. | <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec-configuration-change-records">15.4</a> |
| Everyone decides, nobody owns | Platform and product teams both change network rules in shared accounts. | <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec-decision-rights">15.5</a> |
| Landing zone after the migration | The enterprise migrates its first 50 workloads into ad hoc accounts and plans the landing zone for later. | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-what-landing-zone-holds">16.1</a> |
| Hierarchy by department | Accounts are grouped by business department. | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-account-hierarchy">16.2</a> |
| Break-glass that breaks | The emergency administrator account was created years ago. | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-identity-privileged-access">16.3</a> |
| Guardrails that break deployments silently | A new policy denying a resource type is rolled out to all accounts at once. | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-guardrails-policies">16.4</a> |
| Accounts that never close | Project accounts are created for every proof of concept and never removed. | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-account-vending-lifecycle">16.5</a> |
| Sovereignty as one word | The board asks for a “sovereign cloud” and the enterprise moves everything to a sovereign partition. | <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-dimensions">17.1</a> |
| Law read as marketing | A provider claims its sovereign region makes the enterprise “compliant with NIS2”. | <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec-european-rules">17.2</a> |
| Forgotten promises | A privacy notice states that customer data never leaves the country. | <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec-sector-country-rules">17.3</a> |
| Sovereignty by label | The enterprise moves workloads to a sovereign offering, then finds that updates and key services still depend on the parent’s global systems. | <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec-sovereign-offerings-limits">17.4</a> |
| A once-only answer | The board receives a sovereignty assessment and files it. | <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec-assessing-sovereignty">17.5</a> |
| Measuring by spend | The risk report shows the share of spend with each provider. | <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec-concentration-risk">18.1</a> |
| Assessment by questionnaire only | The provider answers 300 questions positively. | <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec-third-party-risk-providers">18.2</a> |
| Exit plan without data | The plan describes redeploying containers elsewhere. | <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec-exit-strategies-plans">18.3</a> |
| Portable in theory | The services run in containers, but their messaging, secrets and identity are provider-specific. | <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec-portability-practice">18.4</a> |
| Testing only the easy service | The yearly exit test always uses the same small, portable service. | <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec-testing-exit">18.5</a> |
| A tier 1 service on a tier 3 foundation | The order platform runs in two regions, but its identity provider runs in one. | <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-resilience-tiers">19.1</a> |
| Second region, same dependency | The services fail over to a second region, but the deployment pipeline and container registry run only in the first. | <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-regions-zones-outages">19.2</a> |
| Backups in the same domain | Backups run in production accounts with production administrator access. | <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-ransomware-isolated-recovery">19.3</a> |
| Contacts in the system that failed | The incident contact list lives in the collaboration suite, which is down. | <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-continuity-sites-networks">19.4</a> |
| Tests that avoid failure | Teams test failover on quiet days with preparation and experts on hand. | <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-proving-resilience">19.5</a> |



<a id="sec_e_10"></a>

## E.10 Anti-Patterns in Part V — Standards, Value and Evolution

<a id="tbl-e-10"></a>



Table E.10: Anti-patterns from Chapters 20–23

| Anti-pattern | What goes wrong, and the remedy | Section |
|:---|:---|:---|
| Catalogue without dates | Products are listed as approved, with no end dates. | <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec-standards-catalogue">20.1</a> |
| Images built by each team | Every team maintains its own base image. | <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec-operating-systems-base-images">20.2</a> |
| Refresh by budget cycle | Every year the remaining budget buys new servers, wherever the oldest ones sit. | <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec-hardware-standards-refresh">20.3</a> |
| Agent sprawl | Each tool purchase adds an agent to every server. | <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec-telemetry-management-standards">20.4</a> |
| Extended support forever | The enterprise buys extended support for an operating system version, then again the next year. | <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec-end-of-life-obsolescence">20.5</a> |
| Only electricity counted | The enterprise reports the electricity of its data centres and ignores device manufacturing. | <a href="../chapters/ch21-sustainable-infrastructure.md#sec-measuring-infrastructure-emissions">21.1</a> |
| Efficiency projects in a closing facility | The enterprise invests in new cooling for a data centre that closes in two years. | <a href="../chapters/ch21-sustainable-infrastructure.md#sec-energy-data-centre-efficiency">21.2</a> |
| Summing incomparable numbers | The report adds one provider’s market-based figures to another’s location-based figures. | <a href="../chapters/ch21-sustainable-infrastructure.md#sec-cloud-carbon-provider-data">21.3</a> |
| Refresh by habit | Laptops are replaced every three years by default, though failure rates are low. | <a href="../chapters/ch21-sustainable-infrastructure.md#sec-hardware-lifecycle-circularity">21.4</a> |
| Targets without levers | The strategy commits to halving technology emissions but lists no actions. | <a href="../chapters/ch21-sustainable-infrastructure.md#sec-reporting-targets">21.5</a> |
| Buying for the hype | A business unit buys a rack of accelerators for a pilot. | <a href="../chapters/ch22-ai-and-accelerated-infrastructure-strategy.md#sec-demand-accelerated-compute">22.1</a> |
| Paying per token forever | A high-volume classification task runs on a large model service at per-token prices. | <a href="../chapters/ch22-ai-and-accelerated-infrastructure-strategy.md#sec-buy-rent-use">22.2</a> |
| A new provider for one job | A team signs with a GPU cloud for a single training run, moving customer data without a security assessment. | <a href="../chapters/ch22-ai-and-accelerated-infrastructure-strategy.md#sec-specialized-sovereign-ai-clouds">22.3</a> |
| Quota surprise at launch | The contact centre assistant launches on Monday and hits the default token quota by 10 a.m. | <a href="../chapters/ch22-ai-and-accelerated-infrastructure-strategy.md#sec-access-models-clouds">22.4</a> |
| Owned cluster, no power | The enterprise orders an accelerator cluster for its colocation cage. | <a href="../chapters/ch22-ai-and-accelerated-infrastructure-strategy.md#sec-capacity-power-siting">22.5</a> |
| Sixty indicators | A team reports 60 measures each month. | <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-indicators-infrastructure">23.1</a> |
| Benchmark as target | Leaders read that peers spend 2 % of revenue on infrastructure and demand the same. | <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-unit-costs-benchmarks">23.2</a> |
| The confident fix | An assistant suggests a routing change during an incident. | <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-ai-infrastructure-operations">23.3</a> |
| The roadmap from year 0 | Three years later, the roadmap still lists a second data centre that the company decided not to build. | <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-reviews-roadmap-updates">23.4</a> |
| Watching everything | The team tracks 40 technology trends and acts on none. | <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-signals-to-watch">23.5</a> |

---

← [Appendix D — Cloud Strategy Review Checklist](appendix-d-review-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →
