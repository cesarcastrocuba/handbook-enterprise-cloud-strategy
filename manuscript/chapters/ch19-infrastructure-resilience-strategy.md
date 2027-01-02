← [18. Concentration, Exit and Provider Risk](ch18-concentration-exit-and-provider-risk.md) · [Contents](../../README.md) · [20. Infrastructure Standards and Lifecycle](ch20-infrastructure-standards-and-lifecycle.md) →

<a id="sec-infrastructure-resilience-strategy"></a>

# 19. Infrastructure Resilience Strategy

Every infrastructure fails sometimes: a disk, a zone, a region, a carrier, a provider’s control system, a ransomware attack that encrypts everything reachable. Resilience is the ability to keep important business services within their impact tolerances when that happens. It is designed at enterprise level, because the same regions, networks, identity systems and backup vaults serve many services. A resilience strategy sets tiers and chooses how to survive provider outages. It prepares for destructive attacks, protects sites and networks, and proves that all of it works. This chapter covers each of those. It closes with the retailer’s response to a region outage on a Saturday.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Important business services move to the cloud and must still meet their impact tolerances.
> - A major provider outage or ransomware attack elsewhere prompts the board to ask about exposure.
> - Regulators or auditors ask for evidence of resilience testing.
> - Recovery designs differ by team, and nobody knows whether they fit together.
> - Backups exist but have never been restored at scale.

> [!TIP]
>
> ### Key Takeaway
>
> Resilience starts from important business services and their impact tolerances, mapped to tiers with standard designs. Zones protect against common failures, regions and offline modes against rarer ones, and an isolated recovery vault against destructive attacks. Shared dependencies, such as identity and networks, are designed for the highest tier they serve. Resilience is proven by tests with measured times.

<a id="sec-resilience-tiers"></a>

## 19.1 Resilience Tiers for the Enterprise

Resilience tiers group services by the protection they need. This section defines them and links them to business services. <a href="#fig-19-1">Figure 19.1</a> leads from impact tolerances to resilience tiers and standard designs.



<a id="fig-19-1"></a>

![From business impact tolerances to resilience tiers and standard designs](../../assets/diagrams/rendered/ch19-tiers.png)

*Figure 19.1: From business impact tolerances to resilience tiers and standard designs*



<a id="sec_19_1_1"></a>

### 19.1.1 Impact Tolerances and Recovery Objectives

**Definition.** An impact tolerance is the maximum disruption a business service can bear; recovery objectives are the technical targets that keep it within that tolerance.

**Purpose.** They connect business decisions to infrastructure design.

**What it includes.** Tolerances set by business owners for important business services, such as 4 hours for online ordering and 2 hours for store sales. Recovery time objectives and recovery point objectives for each supporting system. Dependencies traced from service to infrastructure. Business continuity management under <span data-source="iso-22301">ISO 22301</span>.

**Why it is needed.** Infrastructure teams cannot choose recovery targets alone; the business must say what it can bear. Tolerances make that choice explicit.

<a id="sec_19_1_2"></a>

### 19.1.2 Tier Definitions

**Definition.** Resilience tiers are a small number of classes, each with recovery targets and required designs.

**Purpose.** They let hundreds of systems be protected consistently without designing each from scratch.

**What it includes.** Tier 1: important business services; multi-zone and recovery in a second region within hours; data loss minutes. Tier 2: significant services; multi-zone, recovery within a day. Tier 3: other services; backup and restore within days. Tier 0: shared foundations such as identity, networks and key management, at least as resilient as tier 1. Targets in a table owned by the design authority.

**Why it is needed.** Without tiers, each team chooses its own level, and costs and gaps vary randomly. Tiers make protection proportional and comparable.

<a id="sec_19_1_3"></a>

### 19.1.3 Standard Designs per Tier

**Definition.** Standard designs per tier are reference patterns that meet each tier’s targets on each platform.

**Purpose.** They make the right design the easy one.

**What it includes.** Patterns for compute, databases, storage, messaging and networks per tier. Templates in the landing zone and platforms. Costs per tier. The *Cloud and Network Architecture Handbook* covers the designs in depth.

**Why it is needed.** Teams adopt patterns that are documented and templated. Standard designs also make tests and audits simpler.

<a id="sec_19_1_4"></a>

### 19.1.4 Shared Dependencies

**Definition.** Shared dependencies are infrastructure services that many business services rely on, such as identity, DNS, networks, key management and monitoring.

**Purpose.** They must be at least as resilient as the most important service that uses them.

**What it includes.** An inventory of shared dependencies and the services using them. Tier 0 designs for them. Recovery order: identity, network, keys, then applications. Independent paths for recovery, such as break-glass access.

**Why it is needed.** A tier 1 application that depends on a tier 3 identity service is a tier 3 application. Shared dependencies often decide real resilience.

<a id="sec_19_1_5"></a>

### 19.1.5 Costs of Resilience

**Definition.** The costs of resilience are the extra spending on redundancy, recovery environments, tests and staff for each tier.

**Purpose.** They let the business weigh protection against tolerance.

**What it includes.** Redundant capacity in zones and regions. Data replication and transfer. Backup storage and vaults. Test time. Licences for standby systems. Costs reported per tier and per business service.

**Why it is needed.** Resilience bought without cost visibility either overspends on minor services or underspends on important ones. Costs per tier support honest trade-offs.

**Example.** The retailer’s six important business services had tolerances of 2 to 72 hours. Its 23 important-service applications were tier 1; identity, the transit hubs, DNS and key management were tier 0.

> [!WARNING]
>
> ### Common Pitfall
>
> A tier 1 service on a tier 3 foundation. The order platform runs in two regions, but its identity provider runs in one. During a regional outage, the order platform stays up and nobody can sign in. Classify shared dependencies as tier 0.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide who sets recovery objectives for applications.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Business service owners through tolerances | Important services are defined | Aligned with business; needs mapping |
> | Infrastructure teams by tier | Business engagement is weak | Fast; risk of misalignment |
> | Each application owner | Small estates | Flexible; inconsistent |

<a id="sec-regions-zones-outages"></a>

## 19.2 Regions, Zones and Provider Outages

Cloud resilience relies on zones and regions. This section covers how to use them and what they do not protect against. <a href="#fig-19-2">Figure 19.2</a> shows the zone, region and provider failure domains and the protection each needs.



<a id="fig-19-2"></a>

![Failure domains: zone, region, provider and the protection each needs](../../assets/diagrams/rendered/ch19-zones.png)

*Figure 19.2: Failure domains: zone, region, provider and the protection each needs*



<a id="sec_19_2_1"></a>

### 19.2.1 Zones

**Definition.** Availability zones are separate groups of one or more data centres within a region, with independent power, cooling and network.

**Purpose.** They protect against the most common infrastructure failures.

**What it includes.** Workloads spread across two or three zones. Load balancing across zones. Databases with synchronous replication across zones. Across a provider’s many regions, zone failures are not rare events.

**Why it is needed.** Multi-zone design is the baseline for any production service. It is cheap and handles most failures automatically.

<a id="sec_19_2_2"></a>

### 19.2.2 Regions

**Definition.** A second region protects against failure of a whole region, a rarer but longer event.

**Purpose.** It keeps tier 1 services running when a region fails.

**What it includes.** Active-active or active-passive designs across regions. Asynchronous data replication with some data loss. Failover procedures and automation. Network paths between regions (<a href="ch12-connecting-sites-and-clouds.md#sec-connecting-sites-clouds">Chapter 12</a>). Data location rules that allow the second region (<a href="ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-regulation-residency">Chapter 17</a>).

**Why it is needed.** Region failures are rare but can last hours. Tier 1 services need a tested way to run elsewhere.

<a id="sec_19_2_3"></a>

### 19.2.3 Global Services and Control Planes

**Definition.** Global services and control planes are provider systems that span regions, such as identity, DNS and management interfaces.

**Purpose.** Their failure can affect all regions at once.

**What it includes.** Dependencies on global provider services. Data plane operations that continue when control planes fail. Designs that avoid control plane calls during failover. Static stability: systems that keep running without changes.

**Why it is needed.** Some of the largest outages in recent years started in global services. A second region in the same provider does not protect against them.

<a id="sec_19_2_4"></a>

### 19.2.4 Provider-Wide Failure

**Definition.** Provider-wide failure is the loss of a provider’s services across regions, through technical, legal or commercial causes.

**Purpose.** It is the scenario that only exit plans and offline modes address.

**What it includes.** Offline modes for critical functions, such as store sales (<a href="ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-stores-workplace">Chapter 8</a>). Stressed exit plans (<a href="ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">Chapter 18</a>). Data held outside the provider. Decision criteria for invoking them.

**Why it is needed.** Provider-wide failure is unlikely, but its impact on a concentrated estate is extreme. Offline modes buy hours; exit plans buy weeks.

<a id="sec_19_2_5"></a>

### 19.2.5 Recovery Capacity and Quotas

**Definition.** Recovery capacity is the compute, quota and network capacity that a recovery region must provide when workloads fail over to it.

**Purpose.** It ensures that a failover finds room to run.

**What it includes.** Quotas in the recovery region sized for tier 1 at peak. Capacity reservations for scarce instance types and accelerators. Interconnect and transit capacity for the shifted traffic. Tests that start services at full size, not only a token instance.

**Why it is needed.** In a regional outage, many customers fail over to the same neighbouring regions at once. Quotas and capacity reserved in advance turn a recovery plan into a recovery.

<a id="sec_19_2_6"></a>

### 19.2.6 Learning from Provider Incidents

**Definition.** Learning from provider incidents reviews public post-incident reports and the enterprise’s own experience to improve designs.

**Purpose.** It turns other people’s outages into lessons.

**What it includes.** Review of provider incident reports. Questions: would we have been affected, and how long? Updates to designs and tests. Sharing in the design authority.

**Why it is needed.** Each major provider outage shows a dependency someone missed. Reviewing them is cheap preparation.

**Example.** The retailer’s tier 1 services ran in three zones of its primary region, with recovery to a second EU region within 4 hours. Stores sold offline for 2 hours.

> [!WARNING]
>
> ### Common Pitfall
>
> Second region, same dependency. The services fail over to a second region, but the deployment pipeline and container registry run only in the first. Nobody can deploy a fix during the outage. Include tooling in regional designs.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the regional design for tier 1 services.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Active-passive with tested failover | Tolerances of hours | Moderate cost; failover time |
> | Active-active | Tolerances of minutes | Highest availability; cost and data consistency complexity |
> | Multi-zone plus offline modes | Sites can operate offline for the tolerance | Lower cost; relies on offline design |

*Developed as a case:* [An exit plan the auditors accepted, and a region outage on a Saturday](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/exit-region-outage/index.html).

<a id="sec-ransomware-isolated-recovery"></a>

## 19.3 Ransomware and Isolated Recovery

Destructive attacks require a different kind of resilience. This section covers isolated recovery at enterprise level. <a href="#fig-19-3">Figure 19.3</a> shows immutable copies in a separate domain restored into a clean room.



<a id="fig-19-3"></a>

![Isolated recovery: immutable copies in a separate domain, restored into a clean room](../../assets/diagrams/rendered/ch19-vault.png)

*Figure 19.3: Isolated recovery: immutable copies in a separate domain, restored into a clean room*



<a id="sec_19_3_1"></a>

### 19.3.1 Why Destructive Attacks Differ

**Definition.** Destructive attacks, such as ransomware, deliberately encrypt or delete systems and backups that attackers can reach.

**Purpose.** They defeat replication and ordinary backups.

**What it includes.** Attackers gain administrative access and target backups first. Replication copies encryption to the second region. Recovery requires clean copies and clean infrastructure. Recovery times often measured in days, not hours.

**Why it is needed.** Designs for infrastructure failure assume the infrastructure is honest. Destructive attacks break that assumption, so recovery must be designed separately.

<a id="sec_19_3_2"></a>

### 19.3.2 Immutable Copies

**Definition.** Immutable copies are backups that cannot be changed or deleted for a retention period, even by administrators.

**Purpose.** They guarantee that clean data survives an attack.

**What it includes.** Object lock or vault features with compliance retention. Copies outside the production identity domain. Retention long enough to precede undetected compromise. Copies of infrastructure code, images and configuration, not only data.

**Why it is needed.** Backups that an administrator can delete can be deleted by an attacker with that administrator’s credentials. Immutability removes that path.

<a id="sec_19_3_3"></a>

### 19.3.3 Isolated Recovery Environments

**Definition.** An isolated recovery environment is a separate domain, with its own identity and network, where clean copies are kept and services can be rebuilt.

**Purpose.** It provides a place to recover that attackers cannot reach.

**What it includes.** A separate cloud organization or account set. Independent identity and break-glass access. One-way data transfer from production. A clean room for scanning and restoring. Rebuild from code. The *Security Architecture Handbook*, [Section 21.2](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-recovery), describes vaults and clean rooms.

**Why it is needed.** Restoring into compromised infrastructure re-infects it. An isolated environment gives a trustworthy starting point.

<a id="sec_19_3_4"></a>

### 19.3.4 Minimum Viable Company

**Definition.** The minimum viable company is the smallest set of services and infrastructure the enterprise needs to keep trading after a destructive attack.

**Purpose.** It sets the priority and scope of isolated recovery.

**What it includes.** Important business services and their minimum functions. Shared dependencies needed first: identity, network, keys. Recovery order and target times. Manual workarounds for the rest. Defined with business owners ([Chapter 21 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture)).

**Why it is needed.** Recovering everything at once is impossible after a destructive attack. A defined minimum focuses effort on what keeps the business alive.

<a id="sec_19_3_5"></a>

### 19.3.5 Tolerances for Destructive Attacks

**Definition.** Tolerances for destructive attacks state how the impact tolerances apply when recovery must start from clean copies.

**Purpose.** They keep promises to the business honest for the worst scenario.

**What it includes.** Recovery from the vault in about a day, far beyond a 2- or 4-hour tolerance. Manual and offline modes that bridge the gap, such as offline tills and paper picking lists. A recovery order taken from the minimum viable company. Explicit acceptance by the board of the longer scenario ([Chapter 21 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture)).

**Why it is needed.** Tolerances set for outages cannot be met after a destructive attack. Stating the gap and how the business bridges it avoids false comfort.

<a id="sec_19_3_6"></a>

### 19.3.6 Recovery for Sites and Edge

**Definition.** Recovery for sites and edge restores store, warehouse and office infrastructure after an attack or failure.

**Purpose.** It extends isolated recovery to the edge.

**What it includes.** Store kit rebuild from code and images (<a href="ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-stores-workplace">Chapter 8</a>). Local data restored from central copies. Backups of edge configuration in the vault. Courier replacement of compromised nodes. Store procedures for offline trading during recovery.

**Why it is needed.** Attacks often spread to stores through central management tools. Recovering 220 stores needs a plan as much as recovering the cloud.

**Example.** The retailer’s recovery vault ran in a separate cloud organization ([Chapter 21 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture)). It recovered important services in about 22 hours against a 24-hour target. Store backups moved to the vault during the data centre exit (<a href="ch06-data-centre-strategy.md#sec-data-centre-strategy">Chapter 6</a>).

> [!WARNING]
>
> ### Common Pitfall
>
> Backups in the same domain. Backups run in production accounts with production administrator access. Ransomware operators delete them before encrypting systems. Keep immutable copies in a separate domain.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where the isolated recovery environment runs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Separate organization in the same provider | Fast restore with familiar services | Quick recovery; provider concentration |
> | Different provider or regional provider | Provider-level independence is required | Independence; rebuild complexity |
> | Managed recovery service | Little internal capacity | Expertise; contract and dependency |

<a id="sec-continuity-sites-networks"></a>

## 19.4 Continuity of Sites and Networks

Sites and networks need their own continuity plans. This section covers them. <a href="#fig-19-4">Figure 19.4</a> stacks the continuity layers of a site, from links to manual procedures.



<a id="fig-19-4"></a>

![Continuity layers for sites: links, power, offline and manual procedures](../../assets/diagrams/rendered/ch19-sites.png)

*Figure 19.4: Continuity layers for sites: links, power, offline and manual procedures*



<a id="sec_19_4_1"></a>

### 19.4.1 Network Continuity

**Definition.** Network continuity keeps connectivity between sites, hubs and clouds when links, devices or providers fail.

**Purpose.** It protects every service that depends on the network.

**What it includes.** Diverse links per site (<a href="ch11-wide-area-networking.md#sec-wide-area-networking">Chapter 11</a>). Two hubs in different locations (Chapter 12). Interconnects in pairs. Alternative internet paths. Carrier escalation contacts. Tests of failover.

**Why it is needed.** Networks are shared dependencies at tier 0. A single hub or carrier failure can stop many services at once.

<a id="sec_19_4_2"></a>

### 19.4.2 Site Continuity

**Definition.** Site continuity keeps stores, warehouses and offices operating during local and central failures.

**Purpose.** It protects revenue and operations at the edge.

**What it includes.** Offline modes for tills and handhelds. Local backup power. Spare hardware and courier replacement. Store procedures for manual operation. Communication to staff.

**Why it is needed.** Stores trade even when the cloud or network fails, if they are prepared. Unprepared stores close.

<a id="sec_19_4_3"></a>

### 19.4.3 Warehouse and Logistics Continuity

**Definition.** Warehouse continuity keeps picking, packing and shipping running during failures.

**Purpose.** It protects deliveries to stores and customers.

**What it includes.** Redundant site compute and network. Local operation of warehouse management for hours. Paper or handheld fallback procedures. Priority lists for stores. Tests with operations teams.

**Why it is needed.** A warehouse stop affects many stores within a day. Its continuity deserves more than a store’s.

<a id="sec_19_4_4"></a>

### 19.4.4 SaaS and Third-Party Dependencies

**Definition.** SaaS and third-party dependencies are services the enterprise relies on but does not run. Examples are software as a service, DNS, content delivery and payment processing.

**Purpose.** They extend the resilience strategy beyond the estate the enterprise operates.

**What it includes.** Tier assigned to each SaaS application and external service. Backups or exports of SaaS data held outside the provider. Second DNS and content delivery options for customer-facing services. Fallbacks for the payment processor, such as offline card limits. Provider outage history and contract terms (<a href="ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">Chapter 18</a>).

**Why it is needed.** The 27 SaaS applications and the web shop’s external services can stop the business as surely as a region outage. They need tiers, exports and fallbacks too.

<a id="sec_19_4_5"></a>

### 19.4.5 Communication and Coordination

**Definition.** Communication and coordination inform staff, customers and partners during incidents, and organize the response.

**Purpose.** They keep people acting together.

**What it includes.** Incident command structure. Contact lists independent of affected systems. Templates for messages. Status pages. Coordination with providers and carriers.

**Why it is needed.** During large incidents, the enterprise’s own email and chat may be down. Communication plans must not depend on them.

<a id="sec_19_4_6"></a>

### 19.4.6 Supplier Continuity

**Definition.** Supplier continuity ensures that providers and carriers can support the enterprise during their own and the enterprise’s incidents.

**Purpose.** It extends continuity to the supply chain.

**What it includes.** Provider continuity plans reviewed for tier 1. Escalation contacts. Participation in joint tests. Contract terms for incident support.

**Why it is needed.** Recovery often waits for a provider or carrier. Knowing their plans and contacts shortens the wait.

**Example.** The retailer’s stores held offline procedures in a printed card and on handhelds. Warehouses could pick from cached orders for four hours.

> [!WARNING]
>
> ### Common Pitfall
>
> Contacts in the system that failed. The incident contact list lives in the collaboration suite, which is down. Keep contact lists and procedures available offline.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how long stores must operate without central systems.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | 2 hours | Most outages are short and offline limits carry risk | Moderate design; manual procedures beyond |
> | 8 hours | Regional outages could last a trading day | Stronger offline design; more data at the edge |
> | A full day | Provider-wide failure is a credible scenario | Extensive offline design; higher cost and risk |

<a id="sec-proving-resilience"></a>

## 19.5 Proving Resilience

Resilience is only real if tested. This section covers tests, measures and reporting. <a href="#fig-19-5">Figure 19.5</a> orders the resilience tests from components to the whole enterprise.



<a id="fig-19-5"></a>

![Resilience tests from components to the whole enterprise](../../assets/diagrams/rendered/ch19-prove.png)

*Figure 19.5: Resilience tests from components to the whole enterprise*



<a id="sec_19_5_1"></a>

### 19.5.1 Test Types

**Definition.** Resilience tests deliberately cause or simulate failures to check designs and procedures.

**Purpose.** They prove that systems and people can recover within targets.

**What it includes.** Component tests: zone failover, backup restore. Service tests: regional failover of a tier 1 service. Chaos experiments in production with limits. Isolated recovery exercises. Enterprise exercises with business teams. Tabletop exercises for scenarios that cannot be tested live.

**Why it is needed.** Untested recovery fails more often than it succeeds. Each test type finds different problems.

<a id="sec_19_5_2"></a>

### 19.5.2 Test Calendar

**Definition.** A test calendar schedules resilience tests across the year by tier and service.

**Purpose.** It ensures that every important service is tested regularly.

**What it includes.** Tier 1 services: regional failover yearly, restore quarterly. Tier 0 dependencies: yearly. Isolated recovery: yearly. Sites: monthly link failover (<a href="ch11-wide-area-networking.md#sec-wide-area-networking">Chapter 11</a>). Enterprise exercise: yearly. Avoidance of peak trading periods.

**Why it is needed.** Tests that happen when convenient do not happen. A calendar owned by the resilience lead makes them routine.

<a id="sec_19_5_3"></a>

### 19.5.3 Measured Results

**Definition.** Measured results record the times, data loss and issues of each test.

**Purpose.** They show whether targets are met.

**What it includes.** Recovery time achieved against target. Data loss achieved against target. Steps that failed or needed manual work. Actions to fix. Trends over time.

**Why it is needed.** “Test passed” says little. Measured times show margins and trends.

<a id="sec_19_5_4"></a>

### 19.5.4 Reporting to the Board

**Definition.** Resilience reporting shows the board whether important services can stay within tolerances.

**Purpose.** It supports accountability and investment decisions.

**What it includes.** Status per important business service: tested, within tolerance, open actions. Major findings. Scenarios not covered. Investment needed. Links to regulatory obligations, such as NIS2 continuity measures.

**Why it is needed.** Boards are accountable for operational resilience. Clear reporting lets them act.

<a id="sec_19_5_5"></a>

### 19.5.5 Learning and Improvement

**Definition.** Learning and improvement turn test and incident findings into changes.

**Purpose.** It makes resilience grow over time.

**What it includes.** Post-test and post-incident reviews. Actions tracked to closure. Updates to standard designs and tiers. Sharing across teams.

**Why it is needed.** The same failure found twice shows a broken learning loop. Tracking actions closes it.

**Example.** The retailer’s first regional failover test of the order platform took 5 hours 40 minutes against a 4-hour target. Three manual steps and an expired certificate caused the delay.

> [!WARNING]
>
> ### Common Pitfall
>
> Tests that avoid failure. Teams test failover on quiet days with preparation and experts on hand. Real outages happen on Saturdays with the on-call engineer alone. Run some tests unannounced, with the normal on-call team.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how tier 1 regional failover is tested.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Yearly planned failover | Early maturity, risk of disruption | Safe; may not reflect real conditions |
> | Twice yearly, one unannounced | Designs are stable and teams trained | Realistic; some business risk |
> | Continuous active-active with traffic shifts | Active-active designs | Ongoing proof; highest design cost |

*Developed as a case:* [An exit plan the auditors accepted, and a region outage on a Saturday](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/exit-region-outage/index.html).

<a id="sec-region-outage-saturday"></a>

## 19.6 Worked Example — A Region Outage on a Saturday

**Context and constraints.** On a November Saturday in year 3, the retailer’s primary cloud region partly failed for about seven hours. Tier 1 services were designed to fail over to the second EU region within 4 hours. Stores could sell offline for 2 hours. It was one of the busiest trading days before the holiday season.

**Response.** The on-call platform engineer declared a major incident 18 minutes after the first alerts. The incident commander decided to fail over tier 1 services after 45 minutes, when the provider’s status page gave no recovery estimate.

<a id="tbl-19-1"></a>



Table 19.1: Timeline of the regional outage

| Time from first alert | Event |
|:---|:---|
| 0:00 | Alerts on order platform latency and storage errors |
| 0:18 | Major incident declared |
| 0:45 | Decision to fail over tier 1 services |
| 1:10 | Identity, DNS and transit confirmed healthy in second region |
| 2:50 | Order platform, stock service and payment reconciliation running in second region |
| 3:20 | Click and collect running; stores back online with central systems |
| 7:05 | Primary region recovered; failback planned for Tuesday night |



**Decisions.** Stores were told to stay in offline mode until 3:20, beyond the 2-hour design limit. Offline card limits were raised by the payment team for the afternoon after a risk decision. Store replenishment ran with a delay of six hours, within its 24-hour tolerance. <a href="#fig-19-6">Figure 19.6</a> follows the Saturday outage: failover within tolerance, and the stores’ offline limit exceeded.



<a id="fig-19-6"></a>

![The Saturday region outage: failover within tolerance, with the stores’ offline limit exceeded. Dashed arrows: the failure path and its fix](../../assets/diagrams/rendered/ch19-outage.png)

*Figure 19.6: The Saturday region outage: failover within tolerance, with the stores’ offline limit exceeded. Dashed arrows: the failure path and its fix*



**Failure scenario.** Stores ran offline for 3 hours 20 minutes, beyond their 2-hour offline design. The store sales service stayed within its tolerance only because tills kept selling offline; the design limit, not the tolerance, was breached. Price data for the afternoon was cached (<a href="ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-stores-workplace">Chapter 8</a>), but offline card limits had been set for short outages. The payment team raised them under pressure, accepting some fraud risk. The review set the store offline design to 4 hours and the failover trigger to 30 minutes without a provider estimate.

**Outcome.** Online ordering recovered in 2 hours 50 minutes, within its 4-hour tolerance. Store sales continued offline, with an estimated loss of about 3 % of the day’s store revenue from customers who left. The board report praised the failover, recorded that the offline design had been exceeded, and funded the longer offline design. The 2-hour tolerance for store sales was kept.

> [!NOTE]
>
> ### Review Checklist — Infrastructure Resilience Strategy
>
> - □ Important business services have impact tolerances set by business owners.
> - □ Systems are assigned to resilience tiers with standard designs.
> - □ Shared dependencies such as identity, DNS, networks and keys are tier 0.
> - □ Tier 1 services run across zones and can recover in a second region.
> - □ Pipelines, registries and tooling are available in the recovery region.
> - □ Immutable copies sit in an isolated recovery environment with separate identity.
> - □ A minimum viable company defines recovery order after a destructive attack.
> - □ Sites have backup links, backup power, offline modes and offline contact lists.
> - □ Resilience tests follow a calendar, include unannounced tests and report measured times.

*Developed as a case:* [An exit plan the auditors accepted, and a region outage on a Saturday](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/exit-region-outage/index.html).

<a id="sec_19_7"></a>

## 19.7 Chapter Review

<a id="sec_19_7_1"></a>

### 19.7.1 Key Takeaways

- Resilience starts from impact tolerances, mapped to tiers with standard designs.
- Shared dependencies decide real resilience and belong in the top tier.
- Zones handle common failures, regions rarer ones, offline modes and exit plans provider-wide ones.
- Destructive attacks need immutable copies and an isolated recovery environment.
- Sites and networks need continuity designs of their own.
- Only tests with measured times, some unannounced, prove resilience.

<a id="sec_19_7_2"></a>

### 19.7.2 Review Questions

1.  Which shared dependency would stop your most important service if it failed?
2.  Can you deploy a fix when your primary region is down?
3.  Where are your immutable backups, and who can delete them?
4.  How long can your stores or sites operate without central systems?
5.  When did you last fail over a tier 1 service, and how long did it take?

<a id="sec_19_8"></a>

## 19.8 Further Reading

- *Security Architecture Handbook*, [Chapter 21](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture) (Cyber Resilience Architecture).
- *Data Architecture Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery) (Backup, Restore and Disaster Recovery).
- *Solutions Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_ch_12) (Infrastructure and Cloud Architecture), on availability designs.
- <span data-source="iso-22301">ISO 22301</span>, *Business Continuity Management Systems — Requirements*.

---

← [18. Concentration, Exit and Provider Risk](ch18-concentration-exit-and-provider-risk.md) · [Contents](../../README.md) · [20. Infrastructure Standards and Lifecycle](ch20-infrastructure-standards-and-lifecycle.md) →
