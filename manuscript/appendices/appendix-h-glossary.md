← [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) · [Contents](../../README.md) · [Appendix I — Answers to the Review Questions](appendix-i-answers-to-the-review-questions.md) →

<a id="sec_app_h"></a>

# Appendix H — Glossary of Terms and Acronyms

Terms are listed alphabetically, followed by the acronyms. The last column points to the section that defines or discusses each term. General terms of enterprise architecture, such as capability or roadmap, are defined in the glossary of the *Enterprise Architecture Handbook*. Security terms are defined in the *Security Architecture Handbook*, and data terms in the books of the data trilogy.

The definitions describe how this book uses a term. Where a law or a standard defines the same term, that definition prevails in its own field. The definitions are shared with the other handbooks through the library’s dictionary.

<a id="sec_h_1"></a>

## H.1 Terms

<!-- library:glossary terms -->

<a id="tbl-h-1"></a>



Table H.1: Terms used in this handbook

| Term | Meaning | Defined in |
|:---|:---|:---|
| Account hierarchy | The grouping of a provider’s accounts, subscriptions or projects into units by environment and sensitivity, under which policies apply. | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec_16_2_2">16.2.2</a> |
| Account vending | The creation of new cloud accounts from a request through an automated pipeline, with guardrails inherited. | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec_16_5_1">16.5.1</a> |
| Address plan | The allocation of address space to regions, clouds, sites and environments in a hierarchy. | <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec_13_1_2">13.1.2</a> |
| Autonomy | The ability of a workload to keep running at a site without a network connection to the centre. | <a href="../chapters/ch05-workload-placement-strategy.md#sec_5_1_2">5.1.2</a> |
| Availability class | A grade of how far a facility’s power and cooling paths are redundant and can be maintained without outage. | <a href="../chapters/ch06-data-centre-strategy.md#sec_6_2_2">6.2.2</a> |
| Base image | A standard, hardened image from which servers or containers are built. | <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec_20_2_2">20.2.2</a> |
| Bring your own licence | The use, on cloud infrastructure, of software licences the enterprise already owns. | <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec_4_4_2">4.4.2</a> |
| Circularity | Giving hardware a second life by reuse inside the enterprise, resale or refurbishment. | <a href="../chapters/ch21-sustainable-infrastructure.md#sec_21_4_2">21.4.2</a> |
| Cloud centre of excellence | A cross-functional group that sets cloud standards, builds shared foundations and helps teams adopt the cloud. | <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec_15_1_1">15.1.1</a> |
| Cloud commitment | An agreement to spend an amount or use a capacity with a cloud provider in exchange for lower prices. | <a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec_2_2_3">2.2.3</a> |
| Cloud exchange | A service in colocation facilities that provides virtual connections to many clouds and partners through one physical port. | <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec_12_2_2">12.2.2</a> |
| Cloud marketplace | A catalogue of third-party software and services billed through the cloud provider. | <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec_4_2_3">4.2.3</a> |
| Colocation | Space, power, cooling and connectivity rented in an operator’s facility, where the enterprise installs and runs its own equipment. | <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec_3_2_2">3.2.2</a> |
| Colocation hub | Network equipment in a colocation facility where the enterprise’s wide-area network, cloud interconnects, internet and partner links meet. | <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec_12_2_1">12.2.1</a> |
| Concentration | Dependence of many uses on the same supplier, model, platform, region or person. | <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec-concentration-risk">18.1</a> |
| Configuration record | A description of a component of a service and its relationships, often kept in a configuration management database. | <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec_15_4_1">15.4.1</a> |
| Contract register | The list of every contract that pays for infrastructure, with supplier, scope, value and dates. | <a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec_2_2_1">2.2.1</a> |
| Control plane | The management functions of a platform that create, change and monitor resources, as distinct from the resources that run workloads. | <a href="../chapters/ch07-private-and-hybrid-cloud.md#sec_7_4_3">7.4.3</a> |
| Converged infrastructure | A pre-validated combination of servers, storage and network, sold and supported as one system. | <a href="../chapters/ch07-private-and-hybrid-cloud.md#sec_7_3_2">7.3.2</a> |
| Cut-over | The moment and procedure by which an application switches from its old place to its new one. | <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec_9_2_4">9.2.4</a> |
| Data boundary | A provider’s commitment to keep data, and some processing and support, within a geography such as the European Union. | <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec_17_4_1">17.4.1</a> |
| Data centre exit | Emptying a facility of all workloads and hardware, then handing back or selling the building. | <a href="../chapters/ch06-data-centre-strategy.md#sec_6_1_4">6.1.4</a> |
| Data sovereignty | Control over where data is stored and processed, and who may access it. | <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec_17_1_1">17.1.1</a> |
| Decision rights | The written split of who proposes, decides and is consulted for each kind of decision. | <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec_15_5_5">15.5.5</a> |
| Dedicated interconnect | A private physical or virtual link between the enterprise’s network and a cloud provider’s network, outside the public internet. | <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec_12_1_1">12.1.1</a> |
| Dependency group | A set of applications and infrastructure that must move together because of the dependencies between them. | <a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec_2_3_3">2.3.3</a> |
| Design authority | The forum that applies the infrastructure strategy to proposals, decides on exceptions within its mandate and keeps the roadmap current. | <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec_1_5_3">1.5.3</a> |
| Detective guardrail | A policy that finds resources that violate a rule after they are created. | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec_16_4_2">16.4.2</a> |
| Digital sovereignty | The ability to decide independently on data, systems and suppliers, even under legal or political pressure. | <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-dimensions">17.1</a> |
| Disposition | The treatment chosen for an application in a migration: retire, retain, rehost, relocate, replatform, refactor or repurchase. | <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec_9_1_1">9.1.1</a> |
| Diversity | The property of a site’s links not sharing the same failure points, such as a cable route, exchange or provider. | <a href="../chapters/ch11-wide-area-networking.md#sec_11_1_4">11.1.4</a> |
| Drift | A difference between the configuration intended in code and the configuration actually running. | <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec_15_4_3">15.4.3</a> |
| Dual stack | Running IPv4 and IPv6 side by side on the same networks and hosts. | <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec_13_2_2">13.2.2</a> |
| Due diligence | The gathering of evidence on each selection criterion from documents, tests and references before a provider is chosen. | <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec_3_4_5">3.4.5</a> |
| Edge | Places outside data centres and cloud regions where workloads run close to users, devices or sites. | <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec_8_1_1">8.1.1</a> |
| Edge tier | A kind of edge place, from devices to site servers to regional hubs. | <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec_8_1_2">8.1.2</a> |
| Endpoint management | Central configuration, updating and securing of user devices across their lifecycle. | <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec_8_4_2">8.4.2</a> |
| Enterprise spend commitment | A promise to spend a total amount with a provider over several years, in exchange for a discount on most services. | <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec_4_2_2">4.2.2</a> |
| Exception | A limited, documented permission to deviate from a standard, with a compensating measure and an end date. | <a href="../chapters/ch05-workload-placement-strategy.md#sec_5_5_3">5.5.3</a> |
| Exit strategy | The conditions under which the enterprise would leave a provider, and the general approach for doing so. | <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec_18_3_1">18.3.1</a> |
| Extended support | Paid support beyond the standard end date, offered by the vendor or a third party. | <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec_20_5_3">20.5.3</a> |
| Federation | Signing in to a service with the enterprise identity, without separate user accounts in that service. | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec_16_3_1">16.3.1</a> |
| FinOps | The practice of making technology cost visible, assigning it and steering it together with those who cause it. | <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec_23_2_1">23.2.1</a> |
| Guardrail | A limit within which teams may decide freely; technically, a check that enforces such a limit. | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-guardrails-policies">16.4</a> |
| Hybrid stack | A public provider’s services run on hardware in the enterprise’s site and managed from the provider’s cloud. | <a href="../chapters/ch05-workload-placement-strategy.md#sec_5_2_3">5.2.3</a> |
| Hyperconverged infrastructure | Infrastructure that combines compute and storage in each node, with software that pools storage across nodes. | <a href="../chapters/ch07-private-and-hybrid-cloud.md#sec_7_3_3">7.3.3</a> |
| Hyperscaler | A cloud provider with a very broad catalogue of services, many regions worldwide and capacity at very large scale. | <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec_3_1_1">3.1.1</a> |
| Hypervisor | Software that creates and runs virtual machines by sharing physical CPU, memory and devices among them. | <a href="../chapters/ch07-private-and-hybrid-cloud.md#sec_7_1_4">7.1.4</a> |
| Immutable copy | A backup that cannot be changed or deleted for a retention period, even by administrators. | <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec_19_3_2">19.3.2</a> |
| Impact tolerance | The maximum disruption that an important business service can bear, set by the business. | <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec_19_1_1">19.1.1</a> |
| Inference | Running a trained model to produce outputs for users or systems. | <a href="../chapters/ch22-ai-and-accelerated-infrastructure-strategy.md#sec_22_1_3">22.1.3</a> |
| Infrastructure inventory | The record of sites, hosts, platforms, services, contracts and dependencies of the estate, each with an owner. | <a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec_2_1_6">2.1.6</a> |
| Infrastructure scorecard | A small set of outcome indicators across cost, resilience, security, agility, sustainability and modernization, reviewed quarterly. | <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec_23_4_1">23.4.1</a> |
| Infrastructure standards catalogue | The list of approved infrastructure technologies, each with its lifecycle state, owner and dates. | <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec_20_1_1">20.1.1</a> |
| Infrastructure strategy | The enterprise’s decisions on the places, providers, networks and services on which its applications run, with principles and a roadmap. | <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec_1_1_1">1.1.1</a> |
| Internet transport | Business broadband or fibre internet links used as the wide-area network, with encryption and overlay management. | <a href="../chapters/ch11-wide-area-networking.md#sec_11_1_2">11.1.2</a> |
| IP address management | The tool and process that records address allocations, assigns addresses and tracks their use. | <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec_13_1_3">13.1.3</a> |
| Isolated recovery environment | A separate domain, with its own identity and network, where clean copies are kept and services can be rebuilt after an attack. | <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec_19_3_3">19.3.3</a> |
| Landing zone | A pre-configured cloud environment with the structure, identity, network, logging, security and policies that workloads need. | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec_16_1_1">16.1.1</a> |
| Large legacy platform | A system too large, old or specific for standard migration methods, such as a mainframe or a heavily customized enterprise package. | <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec_9_3_1">9.3.1</a> |
| Licence metric | The unit by which software is licensed, such as physical cores, virtual cores, sockets, hosts or users. | <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec_4_4_1">4.4.1</a> |
| Lifecycle state | The status of a technology in the standards catalogue: emerging, preferred, allowed, contained or retired. | <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec_20_1_2">20.1.2</a> |
| Local internet breakout | Sending internet-bound traffic directly from a site rather than through a central data centre. | <a href="../chapters/ch11-wide-area-networking.md#sec_11_3_1">11.3.1</a> |
| Managed network service | A contract under which a provider operates part or all of the enterprise’s network to agreed service levels. | <a href="../chapters/ch14-network-sourcing-and-wireless.md#sec_14_2_1">14.2.1</a> |
| Migration factory | An organization that moves applications through standard steps, each run by specialized teams. | <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec_9_4_1">9.4.1</a> |
| Migration wave | A group of applications that moves together in one period of a migration programme. | <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec_9_2_2">9.2.2</a> |
| Minimum viable company | The smallest set of services and infrastructure the enterprise needs to keep trading after a destructive attack. | <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec_19_3_4">19.3.4</a> |
| Multi-cloud | The use of more than one cloud provider; in its active form, the same workload runs on several providers at once. | <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec_3_3_4">3.3.4</a> |
| Multicloud network platform | A product that provides a common network overlay and management across several clouds. | <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec_12_4_3">12.4.3</a> |
| Network as a service | Network equipment, software and operation delivered as a subscription, priced per site, user or port. | <a href="../chapters/ch14-network-sourcing-and-wireless.md#sec_14_2_2">14.2.2</a> |
| Network domain | A part of the enterprise network with its own design and owner: branch and store, campus and office, data centre and colocation hubs, cloud, and internet and security edge. | <a href="../chapters/ch10-enterprise-network-strategy.md#sec_10_2_1">10.2.1</a> |
| Network landing zone | The standard network foundation of a cloud landing zone: transit hub, inspection, DNS, address plan and rules for workload networks. | <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec_12_3_2">12.3.2</a> |
| Network service | A function the network offers its users, such as site connectivity, cloud connectivity, internet access or remote access. | <a href="../chapters/ch10-enterprise-network-strategy.md#sec_10_1_1">10.1.1</a> |
| Network source of truth | The authoritative record of the intended network: sites, devices, interfaces, addresses, circuits and their relationships. | <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec_13_5_1">13.5.1</a> |
| Offline operation | The ability of site applications to keep critical functions running without the wide-area network. | <a href="../chapters/ch11-wide-area-networking.md#sec_11_5_3">11.5.3</a> |
| Operational sovereignty | Control over who operates, supports and updates the services that hold the enterprise’s data. | <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec_17_1_2">17.1.2</a> |
| Outcome indicator | A measure of a result that matters to the business, as distinct from an activity indicator that measures work done. | <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec_23_1_1">23.1.1</a> |
| Placement policy | The rules that decide where each type of workload runs: defaults, tests, exceptions and records. | <a href="../chapters/ch05-workload-placement-strategy.md#sec_5_5_1">5.5.1</a> |
| Platform team | A team that builds and runs shared foundations, such as landing zones, networks and identity integration, as products for other teams. | <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec_15_1_3">15.1.3</a> |
| Policy as code | Guardrails written as versioned code, tested and deployed through pipelines. | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec_16_4_4">16.4.4</a> |
| Power usage effectiveness | The ratio of a data centre’s total energy use to the energy used by its IT equipment. | <a href="../chapters/ch06-data-centre-strategy.md#sec_6_2_3">6.2.3</a> |
| Preventive guardrail | A policy that blocks an action before a resource is created or changed. | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec_16_4_1">16.4.1</a> |
| Primary provider | The cloud provider that runs most of an enterprise’s workloads, chosen with documented exit plans for important services. | <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec_3_3_2">3.3.2</a> |
| Private cellular network | A 4G or 5G network dedicated to one enterprise’s site, with its own radio units, core functions and devices. | <a href="../chapters/ch14-network-sourcing-and-wireless.md#sec_14_4_1">14.4.1</a> |
| Private circuit | A wide-area link supplied by a carrier over its own network, with guaranteed performance. | <a href="../chapters/ch11-wide-area-networking.md#sec_11_1_1">11.1.1</a> |
| Private cloud | Cloud-like self-service, automation and metering on infrastructure dedicated to one enterprise. | <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec_3_2_4">3.2.4</a> |
| Private DNS | Name resolution for workloads, devices and services inside the enterprise’s networks. | <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec_13_3_2">13.3.2</a> |
| Private endpoint | A private address through which workloads reach a provider’s platform service, such as a database, storage or AI model. | <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec_12_3_4">12.3.4</a> |
| Protective DNS | Name resolution that blocks known malicious domains and logs queries for security monitoring. | <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec_13_3_4">13.3.4</a> |
| Provider tier | A grade of an infrastructure provider by the importance of the business services it supports. | <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec_18_2_1">18.2.1</a> |
| Provisioned throughput | A purchased, guaranteed rate of requests or tokens for a model service, beyond the default quota. | <a href="../chapters/ch22-ai-and-accelerated-infrastructure-strategy.md#sec_22_4_3">22.4.3</a> |
| Rack density | The power drawn per rack, which determines cooling and power distribution design. | <a href="../chapters/ch06-data-centre-strategy.md#sec_6_4_3">6.4.3</a> |
| Reconciliation | The regular comparison of the inventory with what discovery finds, with the differences resolved by owners. | <a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec_2_5_2">2.5.2</a> |
| Reference design | The standard design for a type of site or environment, reused for every instance of it. | <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec_13_4_2">13.4.2</a> |
| Refresh cycle | The expected life of a hardware type before it is replaced. | <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec_20_3_2">20.3.2</a> |
| Region | A geographic area where a cloud provider runs a set of zones, with its own services and control systems. | <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec_19_2_2">19.2.2</a> |
| Register of arrangements | The list of every provider contract with its tier, services, business services supported and key terms. | <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec_18_2_5">18.2.5</a> |
| Rehost | Moving an application to new infrastructure without changing it. | <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec_9_1_3">9.1.3</a> |
| Repatriation | Moving a workload from a public cloud to owned, colocated or dedicated infrastructure. | <a href="../chapters/ch05-workload-placement-strategy.md#sec_5_4_1">5.4.1</a> |
| Replatform | Moving an application while changing some parts to use cloud services, such as a managed database. | <a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec_9_1_4">9.1.4</a> |
| Reservation | A commitment to capacity or hourly spend on a cloud service for one or three years, in exchange for a discount. | <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec_4_2_1">4.2.1</a> |
| Reserved capacity | Accelerator or compute capacity committed for a period, from weeks to years, to secure supply and a lower price. | <a href="../chapters/ch22-ai-and-accelerated-infrastructure-strategy.md#sec_22_2_3">22.2.3</a> |
| Resilience tier | A class of applications with shared recovery targets, required designs and tests. | <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec_19_1_2">19.1.2</a> |
| Risk appetite | The amount and type of risk that the governing body will accept in pursuit of its goals. | <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec_1_2_3">1.2.3</a> |
| SASE | Secure access service edge: wide-area connectivity and security services delivered together from the cloud; its security part is the security service edge. | <a href="../chapters/ch11-wide-area-networking.md#sec_11_4_1">11.4.1</a> |
| SD-WAN | A software-defined overlay that builds encrypted tunnels over any transport and steers traffic by application policy from a central controller. | <a href="../chapters/ch11-wide-area-networking.md#sec_11_2_1">11.2.1</a> |
| Service rebuild test | A test that redeploys an important service in an alternative environment and checks that it works. | <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec_18_5_3">18.5.3</a> |
| Sovereign partition | A separate cloud operated by a provider’s European entity, with European staff and separate control systems. | <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec_17_4_2">17.4.2</a> |
| Specialized GPU cloud | A provider focused on renting accelerators, often with newer hardware or lower prices than general clouds. | <a href="../chapters/ch22-ai-and-accelerated-infrastructure-strategy.md#sec_22_3_1">22.3.1</a> |
| Spot capacity | Spare cloud capacity rented at a lower price that the provider can reclaim at short notice. | <a href="../chapters/ch22-ai-and-accelerated-infrastructure-strategy.md#sec_22_2_2">22.2.2</a> |
| Staged rollout | Applying a change to a few sites first and then to larger groups, with checks between stages. | <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec_8_3_3">8.3.3</a> |
| Standard kit | The defined set of hardware, software and configuration installed in every site of a kind. | <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec_8_3_1">8.3.1</a> |
| Stressed exit | An exit forced by events, such as a provider failure or a sanction, carried out under time pressure. | <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec_18_3_3">18.3.3</a> |
| Switching | Moving workloads and data from one provider of data processing services to another, or to the enterprise’s own infrastructure. | <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec_4_3_4">4.3.4</a> |
| Technological sovereignty | The ability to replace a technology or provider within an acceptable time and cost. | <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec_17_1_4">17.1.4</a> |
| Technology footprint | The total emissions of the devices, facilities, networks and cloud services the enterprise uses. | <a href="../chapters/ch21-sustainable-infrastructure.md#sec_21_1_2">21.1.2</a> |
| Telecom expense management | The tracking of invoices, inventories and usage of all telecom services. | <a href="../chapters/ch14-network-sourcing-and-wireless.md#sec_14_1_5">14.1.5</a> |
| Transit hub | A central routing service in a cloud region that connects workload networks, shared services and external links. | <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec_12_3_1">12.3.1</a> |
| Transition architecture | A stable state on the way to a target that brings benefit by itself. | <a href="../chapters/ch10-enterprise-network-strategy.md#sec_10_3_4">10.3.4</a> |
| Unit cost | Cost divided by a business measure, such as an order, a store or an employee. | <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec_23_2_2">23.2.2</a> |
| Virtual desktop | A user’s desktop run in a data centre or cloud and streamed to any device. | <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec_8_4_3">8.4.3</a> |
| Workload identity | An identity given to an application or automation so that it can authenticate to services without stored secrets. | <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec_16_3_4">16.3.4</a> |
| Workload placement | The decision on where a workload runs, from its data and legal constraints, latency and autonomy, cost, resilience and skills. | <a href="../chapters/ch05-workload-placement-strategy.md#sec_5_1_6">5.1.6</a> |
| Zero trust network access | Access granted to specific applications, not to networks, after the user’s identity and device are verified. | <a href="../chapters/ch11-wide-area-networking.md#sec_11_4_3">11.4.3</a> |
| Zero-touch provisioning | Automatic configuration of a new or replacement device when it is plugged in, without skilled staff on site. | <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec_8_3_4">8.3.4</a> |
| Zone | A separate data centre or group of data centres within a cloud region, with independent power, cooling and network. | <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec_19_2_1">19.2.1</a> |



<!-- /library -->

<a id="sec_h_2"></a>

## H.2 Acronyms

<!-- library:glossary acronyms -->

<a id="tbl-h-2"></a>



Table H.2: Acronyms used in this handbook

| Acronym | Meaning | See |
|:---|:---|:---|
| BYOL | Bring your own licence | <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec_4_4_2">4.4.2</a> |
| CMDB | Configuration management database | <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec_15_4_1">15.4.1</a> |
| DORA | DevOps Research and Assessment; also the Digital Operational Resilience Act of the European Union | <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec_17_2_4">17.2.4</a> |
| GDPR | General Data Protection Regulation | <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec_17_2_1">17.2.1</a> |
| IPAM | IP address management | <a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec_13_1_3">13.1.3</a> |
| MPLS | Multiprotocol label switching | <a href="../chapters/ch11-wide-area-networking.md#sec_11_1_1">11.1.1</a> |
| PUE | Power usage effectiveness | <a href="../chapters/ch06-data-centre-strategy.md#sec_6_2_3">6.2.3</a> |
| SSE | Security service edge | <a href="../chapters/ch11-wide-area-networking.md#sec_11_4_1">11.4.1</a> |
| VDI | Virtual desktop infrastructure | <a href="../chapters/ch08-edge-stores-and-workplace-infrastructure.md#sec_8_4_3">8.4.3</a> |
| ZTNA | Zero trust network access | <a href="../chapters/ch11-wide-area-networking.md#sec_11_4_3">11.4.3</a> |



<!-- /library -->

---

← [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) · [Contents](../../README.md) · [Appendix I — Answers to the Review Questions](appendix-i-answers-to-the-review-questions.md) →
