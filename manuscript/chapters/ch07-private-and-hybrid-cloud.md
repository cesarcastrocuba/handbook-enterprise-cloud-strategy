← [6. Data Centre Strategy](ch06-data-centre-strategy.md) · [Contents](../../README.md) · [8. Edge, Stores and Workplace Infrastructure](ch08-edge-stores-and-workplace-infrastructure.md) →

<a id="sec-private-hybrid-cloud"></a>

# 7. Private and Hybrid Cloud

For two decades, server virtualization was the quiet foundation of enterprise data centres. Then the market changed: the leading virtualization vendor was acquired in late 2023, perpetual licences gave way to subscription bundles, and many enterprises faced large price increases at renewal. At the same time, public providers started selling their stacks for installation in customers’ own sites. Private and hybrid cloud became strategic questions again. This chapter covers virtualization after the market changes, private cloud platforms, hyperconverged infrastructure, hybrid stacks from public providers and operating one estate across places. It closes with the retailer leaving a virtualization contract.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A virtualization renewal brings a large price increase or forces a bundle.
> - Workloads must stay on premises for several years, but teams want cloud-like self-service.
> - A public provider proposes its hybrid stack for stores, plants or a data centre.
> - The enterprise runs several virtualization platforms after acquisitions.
> - Operations differ so much between data centre and cloud that teams cannot move between them.

> [!TIP]
>
> ### Key Takeaway
>
> On-premises platforms are now chosen, not inherited. The strategy decides which workloads stay on premises and for how long. It picks the fewest platforms that serve them and keeps one way of operating across places. Leaving a virtualization platform is a migration programme, not a product swap.

<a id="sec-virtualization-market-changes"></a>

## 7.1 Virtualization after the Market Changes

Server virtualization runs most on-premises workloads. This section describes what changed and the options enterprises now have. <a href="#fig-7-1">Figure 7.1</a> orders the responses to a price change, from staying to leaving.



<a id="fig-7-1"></a>

![Responses to a virtualization price change, from staying to leaving](../../assets/diagrams/rendered/ch07-virt.png)

*Figure 7.1: Responses to a virtualization price change, from staying to leaving*



<a id="sec_7_1_1"></a>

### 7.1.1 What Changed

**Definition.** The virtualization market change is the leading vendor’s shift to subscription bundles after its acquisition in 2023.

**Purpose.** Understanding it helps the enterprise judge its exposure and options.

**What it includes.** End of perpetual licences for new purchases. Bundles that include products some customers do not use. Licensing by core with minimum quantities. Changes to partner and support programmes. Price increases at renewal reported by many customers. Other vendors and open-source projects gaining interest as alternatives.

**Why it is needed.** Many enterprises learned that a platform they treated as a utility was a strategic dependency. The lesson applies to any platform with few alternatives in the estate.

<a id="sec_7_1_2"></a>

### 7.1.2 Measuring Exposure

**Definition.** Measuring exposure counts how much of the estate depends on a virtualization platform and what it would cost to stay or leave.

**Purpose.** It gives the facts for a decision.

**What it includes.** Number of hosts, cores and virtual machines on the platform. Licence and support costs now and at renewal. Products used from the bundle. Tools that depend on the platform, such as backup, monitoring and automation. Skills of the operations team. Workloads that will leave anyway through migration to cloud.

**Why it is needed.** Exposure often falls fast once planned migrations are counted. A platform that hosts 1,000 virtual machines today may host 300 in three years, which changes the decision.

<a id="sec_7_1_3"></a>

### 7.1.3 Staying and Negotiating

**Definition.** Staying means renewing with the incumbent vendor, usually with a smaller footprint and a negotiated term.

**Purpose.** It avoids migration risk while other changes run.

**What it includes.** Reducing hosts by consolidation and retirement before renewal. Choosing the smallest bundle that fits. Term length matched to the migration plan. Exit options at the end of the term. Comparing the price with alternatives, which strengthens negotiations.

**Why it is needed.** Staying is often right for estates that are shrinking fast or have deep dependencies. A shorter term buys time to move without locking in for years.

<a id="sec_7_1_4"></a>

### 7.1.4 Alternative Hypervisors

**Definition.** An alternative hypervisor is another virtualization platform, commercial or open source, that can host the same workloads.

**Purpose.** It lets the enterprise leave a platform without moving workloads to cloud.

**What it includes.** Commercial platforms with management tools and support. Open-source hypervisors with community or paid support. Tools to convert virtual machine images. Changes to backup, monitoring, automation and networking. Retraining of operations staff. Testing of every workload type.

<a id="tbl-7-1"></a>



Table 7.1: Market examples of virtualization platforms (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Commercial virtualization platforms | <span data-product="microsoft-hyper-v">Microsoft Hyper-V</span>, <span data-product="nutanix-ahv">Nutanix AHV</span>, <span data-product="vmware-vsphere">VMware vSphere</span> | Management suites, ecosystem of backup and monitoring tools, licensing models |
| Open-source virtualization | <span data-product="openstack">OpenStack</span>, <span data-product="proxmox-ve">Proxmox Virtual Environment</span>, <span data-product="xcp-ng">XCP-ng</span> | Free to use with paid support options; tooling and scale differ |
| Virtual machines on Kubernetes | <span data-product="kubevirt">KubeVirt</span>, <span data-product="openshift-virtualization">Red Hat OpenShift Virtualization</span> | Run VMs next to containers with one control plane; maturity for large VM estates varies |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** Alternatives have matured, and many enterprises moved some estates in 2024 and 2025. The migration cost lies less in converting images than in replacing the surrounding tools and skills.

<a id="sec_7_1_5"></a>

### 7.1.5 Virtual Machines on Kubernetes

**Definition.** Virtual machines on Kubernetes run traditional virtual machines as resources of a Kubernetes cluster, beside containers.

**Purpose.** It offers one platform for both, easing the gradual move from virtual machines to containers.

**What it includes.** A Kubernetes add-on that manages virtual machines with the same interfaces as containers. Shared networking, storage and policy. Skills in Kubernetes rather than in a classic hypervisor. Suitability for enterprises that already run Kubernetes at scale. The *Infrastructure Engineering Handbook*, <a href="ch13-addressing-naming-and-network-standards.md#sec-addressing-naming-standards">Chapter 13</a> (Extending and Operating Clusters), covers operators and add-ons of this kind.

**Why it is needed.** This option suits enterprises whose future is containers. For large estates of traditional virtual machines run by classic operations teams, it can add complexity without benefit.

**Example.** In year 0 the retailer ran 980 virtual machines on 46 hosts in its primary data centre, and 140 in colocation, all on the leading platform. The renewal offer raised costs by about 2.7 times.

> [!WARNING]
>
> ### Common Pitfall
>
> Product swap without tools. The enterprise converts its virtual machines to a new hypervisor in a weekend. Backup, monitoring and patch automation do not support it. For three months, systems run without tested backups. Plan the surrounding tools before moving workloads.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the response to a large virtualization renewal increase.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Renew short and shrink | Most workloads will leave for cloud within the term | No migration risk; high price for the shrinking remainder |
> | Move to an alternative hypervisor | Many workloads will stay on premises for years | Lower licence cost; migration and tool replacement effort |
> | Accelerate moves to public cloud | Migration plans exist and the business case holds | Fewer platforms; migration pressure and dual running |

<a id="sec-private-cloud-platforms"></a>

## 7.2 Private Cloud Platforms

A private cloud adds self-service, automation and metering to dedicated infrastructure. This section covers what makes it worth the effort. <a href="#fig-7-2">Figure 7.2</a> stacks the layers a private cloud adds above virtualization.



<a id="fig-7-2"></a>

![Layers of a private cloud above virtualization](../../assets/diagrams/rendered/ch07-private.png)

*Figure 7.2: Layers of a private cloud above virtualization*



<a id="sec_7_2_1"></a>

### 7.2.1 What Makes a Private Cloud

**Definition.** A private cloud is dedicated infrastructure offered to teams through self-service, APIs, quotas and metering, as a public cloud does.

**Purpose.** It distinguishes a cloud from a virtualization platform with a ticket queue.

**What it includes.** Essential characteristics from <span data-source="nist-sp-800-145">NIST SP 800-145</span>: on-demand self-service, broad network access, resource pooling, rapid elasticity and measured service. A catalogue of standard services. APIs usable by infrastructure as code. Quotas per team. Metering and reports of use and cost.

**Why it is needed.** Many “private clouds” are virtualization with a request form. They give none of the speed that teams expect from cloud. Checking the essential characteristics shows which ones are real.

<a id="sec_7_2_2"></a>

### 7.2.2 When a Private Cloud Is Justified

**Definition.** A private cloud is justified when enough workloads must stay on dedicated infrastructure for long enough to repay the platform’s cost.

**Purpose.** It prevents building a platform for a shrinking estate.

**What it includes.** Workloads that must stay on premises for law, latency, licences or cost. Their number and expected lifetime. The cost of building and running the platform team and tools. Alternatives: hosted private cloud from a provider, or a hybrid stack from a public provider.

**Why it is needed.** A private cloud needs a platform team, a roadmap and continuous investment. For a few hundred virtual machines that will shrink, simple virtualization with good automation is usually enough.

<a id="sec_7_2_3"></a>

### 7.2.3 Hosted and Managed Private Cloud

**Definition.** A hosted private cloud is dedicated infrastructure in a provider’s facility, run by the provider, offered to the enterprise as a private cloud.

**Purpose.** It gives private cloud without building the facility or the platform team.

**What it includes.** Dedicated hosts, storage and network in a provider’s data centre. A platform managed by the provider. Contracts with service levels and terms. Often offered by regional providers and managed service providers.

**Why it is needed.** Hosted private clouds suit enterprises that need dedicated infrastructure but not the skills to run it. The exit and lock-in questions of <a href="ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">Chapter 18</a> apply to them as to public providers.

<a id="sec_7_2_4"></a>

### 7.2.4 Platform Ownership

**Definition.** Platform ownership assigns a team responsible for the private cloud as a product, with users, a roadmap and service levels.

**Purpose.** It keeps the platform useful and current.

**What it includes.** A product owner and team. Service catalogue and levels. Roadmap of new services and upgrades. Feedback from user teams. Capacity planning and hardware lifecycle. Costs and charging.

**Why it is needed.** Platforms without owners decay: upgrades are deferred, services stay basic and teams route around the platform. A named owner keeps it alive or decides to retire it.

<a id="sec_7_2_5"></a>

### 7.2.5 Measuring the Platform

**Definition.** Measuring the platform tracks how well the private cloud serves its users and what it costs.

**Purpose.** It shows whether the platform still deserves investment.

**What it includes.** Time to provision a standard environment. Share of requests fulfilled by self-service. Use of capacity. Cost per virtual machine or per core, compared with public cloud. Incidents and availability. User satisfaction.

**Why it is needed.** A private cloud that provisions in weeks, at a higher unit cost than public cloud, is hard to defend. Measures make the comparison visible and guide decisions.

**Example.** The retailer chose not to build a private cloud. Fewer than 60 workloads would stay on premises after year 3, mostly warehouse systems in colocation; the ERP stayed only until its retirement in year 3. Simple virtualization with automation served them.

> [!WARNING]
>
> ### Common Pitfall
>
> Private cloud for a shrinking estate. The enterprise spends two years building a private cloud while migrating to public cloud. When the platform is ready, the workloads it was built for have left. Size the platform to the workloads that will stay.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to offer infrastructure for workloads that stay on premises.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Virtualization with automation | Few workloads, shrinking over time | Low cost; limited self-service |
> | Private cloud platform | Many workloads stay for years and need self-service | Cloud-like operation; platform team and investment |
> | Hosted private cloud | Dedicated infrastructure is needed without in-house skills | No facility or platform team; provider dependence |

<a id="sec-hyperconverged-converged"></a>

## 7.3 Hyperconverged and Converged Infrastructure

Hardware for on-premises platforms has changed too. This section describes converged and hyperconverged options. <a href="#fig-7-3">Figure 7.3</a> compares three-tier, converged and hyperconverged designs.



<a id="fig-7-3"></a>

![Three-tier, converged and hyperconverged designs](../../assets/diagrams/rendered/ch07-hci.png)

*Figure 7.3: Three-tier, converged and hyperconverged designs*



<a id="sec_7_3_1"></a>

### 7.3.1 Three-Tier Infrastructure

**Definition.** Three-tier infrastructure uses separate servers, storage arrays and network switches, integrated by the enterprise.

**Purpose.** It allows each layer to be chosen and scaled independently.

**What it includes.** Servers running the hypervisor. Shared storage arrays over a storage network. Separate network switches. Integration, testing and support across vendors. Specialist skills for each layer.

**Why it is needed.** Three-tier designs suit large estates with specialist teams. They need more integration work and skills than newer designs.

<a id="sec_7_3_2"></a>

### 7.3.2 Converged Infrastructure

**Definition.** Converged infrastructure is a pre-validated combination of servers, storage and network from one or several vendors, sold and supported as one system.

**Purpose.** It reduces integration work and support ambiguity.

**What it includes.** Reference designs or integrated racks. One support contact for the stack. Tested firmware combinations. Upgrades supplied as validated bundles.

**Why it is needed.** Converged systems shorten deployment and simplify support. They are less flexible when one layer needs to change.

<a id="sec_7_3_3"></a>

### 7.3.3 Hyperconverged Infrastructure

**Definition.** Hyperconverged infrastructure combines compute and storage in each node, with software that pools storage across nodes.

**Purpose.** It simplifies operations and lets the platform grow node by node.

**What it includes.** Standard servers with local disks. Software-defined storage spread across nodes. Management of compute and storage together. Growth by adding nodes. Licensing per node or core, sometimes tied to a hypervisor.

**Why it is needed.** Hyperconverged infrastructure suits small and mid-size estates, branch and edge sites, and teams without storage specialists. Its licensing may tie the enterprise to a hypervisor vendor, which the market changes made visible.

<a id="sec_7_3_4"></a>

### 7.3.4 Disaggregated and Software-Defined Designs

**Definition.** Disaggregated designs scale compute and storage separately while managing them through software, often on standard hardware.

**Purpose.** They combine flexibility with simpler operations.

**What it includes.** Compute nodes and storage nodes in separate pools. Software-defined storage and networking. Standard hardware from several vendors. Often used by cloud-like private platforms and Kubernetes clusters.

**Why it is needed.** These designs suit estates where storage and compute grow at different rates. They need software and automation skills more than hardware skills.

<a id="sec_7_3_5"></a>

### 7.3.5 Hardware Lifecycle

**Definition.** The hardware lifecycle covers buying, running, refreshing and disposing of on-premises hardware.

**Purpose.** It keeps platforms supported, efficient and secure.

**What it includes.** Refresh cycles, usually five to seven years for servers and storage. Support contract terms and end-of-support dates. Firmware updates. Secure disposal of storage media. Leasing as an alternative to buying. Hardware as a service offers, paid by use.

**Why it is needed.** Hardware past support creates security and reliability risk (<a href="ch20-infrastructure-standards-and-lifecycle.md#sec-infrastructure-standards-lifecycle">Chapter 20</a>). Aligning refresh with the strategy avoids buying hardware for workloads that will move.

**Example.** The retailer’s colocation estate after the exit used a small hyperconverged cluster of six nodes. It replaced the three-tier storage arrays that had reached end of support.

> [!WARNING]
>
> ### Common Pitfall
>
> Refresh by default. Servers reach five years and are replaced like for like, although half their workloads will move to cloud within a year. Align hardware refresh with the placement plan.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the hardware design for a small, long-lived on-premises estate.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Hyperconverged | A few dozen hosts, generalist staff | Simple operations; licensing ties to check |
> | Converged | The enterprise wants one support contact for a full stack | Faster deployment; less flexibility |
> | Three-tier | Large estate with storage and network specialists | Most flexible; more integration and skills |

<a id="sec-hybrid-stacks-public-providers"></a>

## 7.4 Hybrid Stacks from Public Providers

Public providers sell their stacks for installation in customers’ sites. This section covers what they offer and when they fit. <a href="#fig-7-4">Figure 7.4</a> shows provider hardware or software on site, managed from the provider’s cloud.



<a id="fig-7-4"></a>

![A hybrid stack: provider hardware or software on site, managed from the provider’s cloud](../../assets/diagrams/rendered/ch07-hybrid.png)

*Figure 7.4: A hybrid stack: provider hardware or software on site, managed from the provider’s cloud*



<a id="sec_7_4_1"></a>

### 7.4.1 What Hybrid Stacks Offer

**Definition.** A hybrid stack is a public provider’s hardware or software installed in a customer’s site, running a subset of the provider’s services.

**Purpose.** It brings the provider’s services and tools to places where workloads must stay local.

**What it includes.** Racks or servers delivered by the provider, or software for approved hardware. A subset of compute, storage, container and database services. Management through the provider’s cloud console and APIs. Billing as a subscription. The table lists main offerings.

<a id="tbl-7-2"></a>



Table 7.2: Market examples of provider stacks on premises (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Provider stacks on premises | <span data-product="aws-outposts">AWS Outposts</span>, <span data-product="azure-local">Azure Local</span>, <span data-product="google-distributed-cloud">Google Distributed Cloud</span>, <span data-product="oracle-cloud-at-customer">Oracle Cloud@Customer</span> | Hardware supplied or certified, services offered, connected or disconnected operation |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** Hybrid stacks let teams use one set of tools in the cloud and on premises. They suit enterprises that are already committed to the provider.

<a id="sec_7_4_2"></a>

### 7.4.2 Use Cases

**Definition.** Hybrid stack use cases are the situations where a provider’s stack on premises adds value.

**Purpose.** They help decide whether a hybrid stack fits.

**What it includes.** Data that must stay in a country or site. Low latency to local systems, such as factories. Local processing of large data volumes. Workloads moving to the provider in steps, starting on premises. Disconnected or sovereign operations for some public sector cases.

**Why it is needed.** Outside these cases, the cost and dependence of a hybrid stack rarely pay. Many workloads with location needs are served by a nearby region or a regional provider.

<a id="sec_7_4_3"></a>

### 7.4.3 Dependence on the Control Plane

**Definition.** Dependence on the control plane is the reliance of a hybrid stack on the provider’s cloud for management, updates and sometimes operation.

**Purpose.** It shows what happens when connectivity to the provider fails.

**What it includes.** Management operations that need connectivity. Running workloads that continue during outages, or not. Update schedules set by the provider. Disconnected modes, offered by some providers for limited services. Sovereignty questions on remote access (<a href="ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-regulation-residency">Chapter 17</a>).

**Why it is needed.** A hybrid stack chosen for autonomy may not be autonomous if it needs the provider’s cloud for key operations. Testing disconnection reveals the truth.

<a id="sec_7_4_4"></a>

### 7.4.4 Costs and Commitments

**Definition.** Costs and commitments of hybrid stacks are the subscription fees, minimum terms and site requirements that come with them.

**Purpose.** They show the full cost of bringing a provider on site.

**What it includes.** Subscription for hardware and services, often for three years. Site requirements for power, cooling, space and network. Staff for physical tasks. Minimum sizes that may exceed small sites’ needs.

**Why it is needed.** Hybrid stacks are often sized for data centres, not stores. Their minimum costs can exceed the value they add at small sites.

<a id="sec_7_4_5"></a>

### 7.4.5 Fit with the Strategy

**Definition.** Fit with the strategy checks whether a hybrid stack supports the strategy’s placement, sourcing and exit decisions.

**Purpose.** It prevents tactical adoption that increases dependence unintentionally.

**What it includes.** Alignment with the primary provider choice (<a href="ch03-sourcing-models-and-provider-selection.md#sec-sourcing-provider-selection">Chapter 3</a>). Effect on concentration and exit plans (<a href="ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">Chapter 18</a>). Effect on skills and operations. Comparison with alternatives: regional provider, private cloud, edge kit.

**Why it is needed.** Hybrid stacks extend the primary provider into the enterprise’s buildings. That is helpful where the strategy embraces the provider and risky where it seeks independence.

**Example.** The retailer evaluated a hybrid stack from its primary provider for stores and rejected it. The smallest configuration cost more per store per year than the whole store kit it planned (<a href="ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-stores-workplace">Chapter 8</a>).

> [!WARNING]
>
> ### Common Pitfall
>
> Autonomy that is not. A plant installs a provider stack to keep running during network outages. An outage stops new deployments and some management functions, and a certificate renewal fails. Test disconnection before relying on a hybrid stack for autonomy.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide whether to use a provider’s hybrid stack in a data centre.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Use the hybrid stack | Workloads must stay local and the enterprise is committed to the provider | One way of working; deeper provider dependence |
> | Use a private cloud or virtualization | Local workloads are few or independence matters | Separate tools; more control |
> | Use a nearby region or regional provider | Location needs are national, not site-specific | No on-site hardware; network dependence |

<a id="sec-one-estate-across-places"></a>

## 7.5 Operating One Estate across Places

Workloads run in several places. This section covers how to keep operations consistent across them. <a href="#fig-7-5">Figure 7.5</a> shows the common layers that join several places into one estate.



<a id="fig-7-5"></a>

![Common layers that make several places one estate](../../assets/diagrams/rendered/ch07-one.png)

*Figure 7.5: Common layers that make several places one estate*



<a id="sec_7_5_1"></a>

### 7.5.1 Common Identity and Access

**Definition.** Common identity and access means that administrators and workloads use the same identity system and access model across all places.

**Purpose.** It avoids separate accounts and gaps in control.

**What it includes.** One workforce identity for administrators. Privileged access through one system. Workload identities federated across places. Consistent roles and approvals. <a href="ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">Chapter 16</a> covers landing zones and identity.

**Why it is needed.** Separate identity systems per place create orphan accounts and inconsistent controls, which attackers exploit.

<a id="sec_7_5_2"></a>

### 7.5.2 Common Automation

**Definition.** Common automation provisions and configures infrastructure in all places with the same tools and pipelines.

**Purpose.** It lets teams work the same way wherever a workload runs.

**What it includes.** Infrastructure as code tools that target several places. Shared modules and pipelines. Configuration management for operating systems. Policy as code. The *Infrastructure Engineering Handbook* covers the engineering.

**Why it is needed.** Each place with its own manual process doubles the work and the errors. Common automation makes place a parameter rather than a different job.

<a id="sec_7_5_3"></a>

### 7.5.3 Common Observability

**Definition.** Common observability collects metrics, logs and traces from all places into shared tools and views.

**Purpose.** It lets operators see the whole estate and follow problems across places.

**What it includes.** Agents or collectors in every place. Shared formats and naming. Central storage and dashboards. Alerts routed to the same teams. <a href="ch15-cloud-operating-model-and-organization.md#sec-cloud-operating-model">Chapter 15</a> covers operating models.

**Why it is needed.** Incidents often cross places: a cloud application waits on a colocated database over a congested link. Separate tools hide the cause.

<a id="sec_7_5_4"></a>

### 7.5.4 Common Security Policy

**Definition.** Common security policy applies the same rules for configuration, patching, encryption and network access in every place.

**Purpose.** It prevents weak places from becoming entry points.

**What it includes.** Baselines for operating systems and platforms. Patch timelines. Encryption standards. Network segmentation rules. Compliance checks run in every place. The *Security Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture) (Cloud Security Architecture), covers the controls.

**Why it is needed.** Attackers look for the least protected place. Consistent policy removes the weak spots that separate teams create.

<a id="sec_7_5_5"></a>

### 7.5.5 Reducing the Number of Platforms

**Definition.** Reducing the number of platforms limits the hypervisors, container platforms and management tools the enterprise runs.

**Purpose.** It keeps skills deep and costs low.

**What it includes.** An inventory of platforms (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>). A target list in the technology standards (<a href="ch20-infrastructure-standards-and-lifecycle.md#sec-infrastructure-standards-lifecycle">Chapter 20</a>). Migration of workloads from retired platforms. Exceptions with expiry dates.

**Why it is needed.** Every platform needs skills, upgrades, tools and security work. Fewer platforms mean better operations for each.

**Example.** The retailer ran three hypervisors in year 0, one from an acquisition. By year 3 it ran one, plus Kubernetes in the cloud and at the edge.

> [!WARNING]
>
> ### Common Pitfall
>
> A new place, a new team. The enterprise adds a colocation site run by a separate team with its own tools. Incidents between the site and the cloud take hours to diagnose. Bring each new place into the common identity, automation and observability first.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to operate workloads across cloud, colocation and edge.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One platform team for all places | Places are few and tools are common | Consistent; broad skills needed |
> | Teams per place with common standards | Places differ greatly in technology | Deep skills; coordination needed |
> | Managed provider for minor places | A place is small and stable | Less work; contract and integration to manage |

<a id="sec-leaving-virtualization-contract"></a>

## 7.6 Worked Example — Leaving a Virtualization Contract

**Context and constraints.** In year 0 the retailer’s virtualization renewal raised costs about 2.7 times, to about 1.9 million euros a year. It required a three-year minimum term. The platform hosted 980 virtual machines in the primary data centre, due to close in month 30 (<a href="ch06-data-centre-strategy.md#sec-data-centre-strategy">Chapter 6</a>), and 140 in colocation. After migrations, fewer than 60 workloads would remain on premises.

**Options.** The team compared three options over three years.

<a id="tbl-7-3"></a>



Table 7.3: Options for the retailer’s virtualization renewal

| Option | Three-year licence cost | Migration effort | Risk |
|:---|:---|:---|:---|
| Renew for three years | ~5.7 million euros | None | Paying for a shrinking estate |
| Renew one year, then move remainder | ~1.9 million + ~0.3 million | Moderate, in year 2 | Tight timing |
| Move colocation estate now, data centre by exit | ~0.6 million | High, in year 1 | Tool replacement under pressure |



**Decision.** The retailer cut hosts to the minimum and negotiated a one-year renewal for the data centre hosts only, at about 1.2 million euros. The colocation estate moved to a hyperconverged cluster with another hypervisor in year 1. Data centre workloads left through the migration waves, which ran through year 2. The renewal was extended in short steps for the hosts still needed until the last data centre server left in month 29. <a href="#fig-7-6">Figure 7.6</a> follows the short renewal and the early move of the remaining estate.



<a id="fig-7-6"></a>

![Leaving the virtualization contract: short renewal, early move of the remaining estate. Dashed arrows: the failure path and its fix](../../assets/diagrams/rendered/ch07-leave.png)

*Figure 7.6: Leaving the virtualization contract: short renewal, early move of the remaining estate. Dashed arrows: the failure path and its fix*



**Failure scenario.** The first move of the colocation estate was planned for month 4. A test found that the backup tool did not support the new hypervisor’s snapshots. Moving would have left 140 virtual machines without application-consistent backups. The team paused, replaced the backup tool in two months, and moved in month 7.

**Outcome.** The first renewal and the new hypervisor cost about 1.8 million euros in licences, instead of 5.7 million for a three-year renewal. Short extensions for a shrinking number of data centre hosts came on top. The retailer ran one hypervisor from month 29. The pause showed that tool replacement, not image conversion, set the pace of hypervisor moves.

> [!NOTE]
>
> ### Review Checklist — Private and Hybrid Cloud
>
> - □ Exposure to each virtualization platform is measured in hosts, cores, costs and dependent tools.
> - □ Renewals are shortened and sized to the workloads that will remain.
> - □ A private cloud is built only for enough long-lived workloads to justify it.
> - □ Hardware refresh follows the placement plan.
> - □ Hybrid stacks are tested in disconnected mode before being relied on for autonomy.
> - □ Identity, automation, observability and security policy are common across places.
> - □ The number of platforms is limited by the technology standards.
> - □ Backup, monitoring and automation support is confirmed before a hypervisor move.

*Developed as a case:* [Closing the primary data centre and leaving a virtualization contract](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/datacentre-exit/index.html).

<a id="sec_7_7"></a>

## 7.7 Chapter Review

<a id="sec_7_7_1"></a>

### 7.7.1 Key Takeaways

- The virtualization market changes made on-premises platforms a strategic choice again.
- Exposure falls fast once planned migrations are counted, which shapes the response to renewals.
- A private cloud needs real self-service and a platform team; for small estates, automated virtualization is enough.
- Hyperconverged infrastructure suits small and edge estates; check how its licensing ties to a hypervisor.
- Hybrid stacks extend a provider into the enterprise’s sites, with control-plane dependence to test.
- Common identity, automation, observability and policy make several places one estate.

<a id="sec_7_7_2"></a>

### 7.7.2 Review Questions

1.  How many virtual machines will remain on premises in three years, and on how many platforms?
2.  What surrounding tools would break if you changed hypervisor tomorrow?
3.  Do your private cloud users get self-service, or a request form?
4.  Which workloads would a provider’s hybrid stack truly serve better than a nearby region?
5.  Which operational tools differ between your cloud and your data centre?

<a id="sec_7_8"></a>

## 7.8 Further Reading

- <span data-source="nist-sp-800-145">NIST SP 800-145</span>, *The NIST Definition of Cloud Computing*: essential characteristics of a cloud.
- *Enterprise Architecture Handbook*, [Chapter 14](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy) (Cloud and Platform Strategy), Section 14.3 (Multi-Cloud, Sovereignty and Exit).
- *Security Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture) (Cloud Security Architecture): controls across places.

---

← [6. Data Centre Strategy](ch06-data-centre-strategy.md) · [Contents](../../README.md) · [8. Edge, Stores and Workplace Infrastructure](ch08-edge-stores-and-workplace-infrastructure.md) →
