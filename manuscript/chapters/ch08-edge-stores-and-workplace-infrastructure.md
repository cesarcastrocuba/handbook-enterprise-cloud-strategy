← [7. Private and Hybrid Cloud](ch07-private-and-hybrid-cloud.md) · [Contents](../../README.md) · [9. Migration and Modernization Portfolio](ch09-migration-and-modernization-portfolio.md) →

<a id="sec-edge-stores-workplace"></a>

# 8. Edge, Stores and Workplace Infrastructure

Much of an enterprise’s infrastructure sits outside data centres and cloud regions. It sits in stores, warehouses, plants and branch offices, and on the desks and in the hands of employees. This infrastructure is numerous, remote and close to the business: when a store server fails, the store feels it at once. It also costs more than many strategies admit. This chapter covers the edge as a place to run workloads, store and warehouse infrastructure, and managing fleets of thousands of nodes. It then covers workplace infrastructure and the lifecycle of edge assets. It closes with the retailer designing a standard kit for its 220 stores.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Stores, branches or plants run a mix of servers and devices bought at different times.
> - Local systems must keep working during network outages.
> - The enterprise plans to run new workloads, such as video analytics or local AI, in its sites.
> - Workplace devices, virtual desktops and their management need a new direction.
> - Field support costs rise and site incidents take days to resolve.

> [!TIP]
>
> ### Key Takeaway
>
> The edge holds only what must run locally, on a standard kit managed centrally like a fleet. Workplace infrastructure is part of the same strategy: devices, virtual desktops and management tools are chosen by user group and lifecycle. Every site asset has an owner, a support model and an end date.

<a id="sec-edge-place-to-run"></a>

## 8.1 Edge as a Place to Run Workloads

The edge is the place nearest to users and devices. This section describes what belongs there and why. <a href="#fig-8-1">Figure 8.1</a> separates what runs at the edge from what stays central.



<a id="fig-8-1"></a>

![What runs at the edge and what stays central](../../assets/diagrams/rendered/ch08-edge.png)

*Figure 8.1: What runs at the edge and what stays central*



<a id="sec_8_1_1"></a>

### 8.1.1 Reasons for the Edge

**Definition.** Reasons for the edge are the needs that a central place cannot meet: autonomy, latency, bandwidth and local data rules.

**Purpose.** They decide which workloads run on site.

**What it includes.** Autonomy: tills that must sell during a WAN outage. Latency: machine control and scanning that need answers in milliseconds. Bandwidth: video and sensor streams too large to send. Local rules: data that must not leave a site or country. <a href="ch05-workload-placement-strategy.md#sec-workload-placement">Chapter 5</a> covers the tests in the placement policy.

**Why it is needed.** Edge sites are expensive to run. Each workload placed there should meet at least one of these reasons.

<a id="sec_8_1_2"></a>

### 8.1.2 Edge Tiers

**Definition.** Edge tiers distinguish the kinds of edge places, from devices to site servers to regional hubs.

**Purpose.** They help place each workload at the right level of the edge.

**What it includes.** Device edge: tills, scanners, cameras, sensors with their own processing. Site edge: servers or small clusters in each store, warehouse or plant. Regional edge: hubs in colocation or provider edge zones that serve many sites. Each tier has different capacity, management and security needs.

**Why it is needed.** Not every local need requires a site server. Some can run on devices, others in a regional hub a few milliseconds away.

<a id="sec_8_1_3"></a>

### 8.1.3 Workloads at the Edge

**Definition.** Edge workloads are the applications and services that run in sites because they meet one of the reasons.

**Purpose.** They define what the edge platform must support.

**What it includes.** Point of sale and payment, with offline operation. Local stock and price data. Warehouse picking and scanning. Machine and building control. Video analytics, such as queue detection. Local AI inference on small models. Each workload has a defined offline behaviour.

**Why it is needed.** A clear list of edge workloads keeps the edge small. Anything not on the list runs centrally.

<a id="sec_8_1_4"></a>

### 8.1.4 Synchronization with the Centre

**Definition.** Synchronization keeps edge data consistent with central systems, before, during and after outages.

**Purpose.** It lets sites run offline and recover cleanly.

**What it includes.** Local copies of reference data, such as prices and products. Queues of transactions sent when the network returns. Conflict rules for data changed in both places. Limits on how long a site may run offline. Monitoring of synchronization backlogs.

**Why it is needed.** Offline operation is only useful if recovery is clean. Poor synchronization creates stock and payment errors that take days to fix.

<a id="sec_8_1_5"></a>

### 8.1.5 Security at the Edge

**Definition.** Security at the edge protects site assets that lack the physical and operational protection of a data centre.

**Purpose.** It prevents sites from becoming entry points.

**What it includes.** Locked cabinets and tamper detection. Disk encryption with keys protected by hardware. Secure boot and signed software. Network segmentation for tills, devices and guests. Central identity and logging. The *Security Architecture Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch18-ot-stores-and-iot.md#sec-ot-stores-iot) (OT, Stores and IoT), covers the controls.

**Why it is needed.** Stores have staff turnover, contractors and public access. Edge assets must assume they can be touched by the wrong people.

**Example.** The retailer’s 220 stores ran tills with offline mode, one or two back-office servers, scanners and label printers. Stores had to keep selling for 2 hours without the network, its impact tolerance for store sales.

> [!WARNING]
>
> ### Common Pitfall
>
> Everything local. Every store system stays on the store server because that was how it was built. Store reporting fails whenever the server fails, though it has no autonomy need. Keep at the edge only the workloads that meet a reason, and move the rest.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the edge tier for a new video analytics workload in stores.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Device edge | Cameras can run the models themselves | No site server load; device capability limits |
> | Site edge | Several cameras feed one local model | Local processing; site capacity to manage |
> | Regional edge or cloud | Network bandwidth and latency allow it | Central operation; network cost and dependency |

<a id="sec-store-warehouse-infrastructure"></a>

## 8.2 Store and Warehouse Infrastructure

Stores and warehouses have specific infrastructure needs. This section describes the components of a typical site. <a href="#fig-8-2">Figure 8.2</a> shows the components of the standard store design.



<a id="fig-8-2"></a>

![Components of store infrastructure in one standard design](../../assets/diagrams/rendered/ch08-store.png)

*Figure 8.2: Components of store infrastructure in one standard design*



<a id="sec_8_2_1"></a>

### 8.2.1 Site Compute

**Definition.** Site compute is the server or small cluster that runs edge workloads in a site.

**Purpose.** It hosts local applications reliably with minimal support.

**What it includes.** One node, or two or three for redundancy in large sites. Small form-factor or ruggedized hardware. Virtual machines or containers. Local storage with replication between nodes, or backup to the centre. Remote management controllers for out-of-band access.

**Why it is needed.** Redundancy at site level costs a second node in every site. It is justified where downtime is expensive; elsewhere, fast replacement and offline modes may be enough.

<a id="sec_8_2_2"></a>

### 8.2.2 Site Network

**Definition.** The site network connects tills, devices, servers and users in a site and links them to the WAN.

**Purpose.** It carries every local and central transaction.

**What it includes.** Switches and wireless access points. Segments for payment, devices, staff and guests. WAN routers or software-defined WAN appliances. Backup connectivity, such as a cellular link. <a href="ch11-wide-area-networking.md#sec-wide-area-networking">Chapter 11</a> covers the WAN and site connectivity.

**Why it is needed.** Many store outages are network outages. A standard site network with backup links reduces them more than any server redundancy.

<a id="sec_8_2_3"></a>

### 8.2.3 Devices

**Definition.** Site devices are the tills, handheld scanners, printers, cameras, sensors and screens used in daily operations.

**Purpose.** They are the infrastructure that staff and customers touch.

**What it includes.** Tills and payment terminals. Handheld devices for stock and picking. Label and receipt printers. Cameras and sensors. Digital signage. Managed centrally for configuration, updates and security.

**Why it is needed.** Devices outnumber servers by far and fail more often. Their management and refresh shape site costs and the employee experience.

<a id="sec_8_2_4"></a>

### 8.2.4 Power and Environment

**Definition.** Power and environment cover the electricity, backup power and climate that site equipment needs.

**Purpose.** They keep site equipment running and within its limits.

**What it includes.** Uninterruptible power supplies sized for a safe shutdown or a short outage. Cabinets with cooling or ventilation. Temperature and humidity monitoring. Power for network equipment during outages, so tills can still reach the cellular link.

**Why it is needed.** Store back rooms are often hot, dusty and shared with stock. Equipment fails early without basic protection.

<a id="sec_8_2_5"></a>

### 8.2.5 Warehouses and Plants

**Definition.** Warehouses and plants have edge needs beyond stores: automation, machine control and higher availability.

**Purpose.** They require stronger edge designs than stores.

**What it includes.** Warehouse management systems with local components. Conveyor and sorter control. Robotics and automated storage. Operational technology networks separated from IT. Redundant site compute and network. Longer equipment lifecycles. The *Solutions Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_ch_12) (Infrastructure and Cloud Architecture), <a href="ch12-connecting-sites-and-clouds.md#sec-one-network-hub">Section 12.6</a> on edge and IoT, covers the design.

**Why it is needed.** A warehouse stop halts deliveries to many stores. Its edge design deserves more redundancy than a single store.

**Example.** In year 0 the retailer’s stores ran 260 servers of seven hardware models, bought over nine years. Its four warehouses each ran a two-node cluster for warehouse management.

> [!WARNING]
>
> ### Common Pitfall
>
> One design for stores and warehouses. The enterprise applies its store kit, with one server, to a warehouse. A disk failure stops picking for a day and delays deliveries to 60 stores. Design warehouse edges for their impact, not as large stores.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the level of site compute redundancy for stores.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Single node with fast replacement | Offline modes cover outages and replacement takes hours | Lowest cost; short outages possible |
> | Two nodes per site | Site downtime is expensive and space allows | High availability; double hardware and licences |
> | Single node with critical functions on devices | Tills can run alone for hours | Low cost; depends on device capability |

<a id="sec-fleets-of-nodes"></a>

## 8.3 Fleets of Thousands of Nodes

Edge infrastructure is managed as a fleet, not as individual servers. This section describes how. <a href="#fig-8-3">Figure 8.3</a> shows one central definition rolled out to many sites in stages.



<a id="fig-8-3"></a>

![Central fleet management: one definition, many sites, staged rollout](../../assets/diagrams/rendered/ch08-fleet.png)

*Figure 8.3: Central fleet management: one definition, many sites, staged rollout*



<a id="sec_8_3_1"></a>

### 8.3.1 Standard Kits

**Definition.** A standard kit is the defined set of hardware, software and configuration installed in every site of a kind.

**Purpose.** It makes sites identical, so they can be managed, supported and replaced alike.

**What it includes.** Hardware models and their spares. Operating system and platform images. Network configuration. Workload versions. Variants for site sizes, kept few. A lifecycle plan for each kit version.

**Why it is needed.** Each different site configuration adds support work and failure modes. A standard kit turns 220 sites into one design deployed 220 times.

<a id="sec_8_3_2"></a>

### 8.3.2 Central Management

**Definition.** Central management controls the configuration and software of all edge nodes from one place.

**Purpose.** It lets a small team run thousands of nodes.

**What it includes.** A fleet management platform. Desired state in code, applied to all sites. Remote updates and rollbacks. Inventory and health reporting per node. Out-of-band access for recovery. The table lists kinds of tools.

<a id="tbl-8-1"></a>



Table 8.1: Market examples of edge platforms and fleet tools (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Lightweight Kubernetes for the edge | <span data-product="k3s">K3s</span>, <span data-product="k0s">k0s</span>, <span data-product="microk8s">MicroK8s</span> | Footprint, packaging and support options |
| Edge platforms from vendors and providers | <span data-product="azure-arc">Azure Arc</span>, <span data-product="red-hat-device-edge">Red Hat Device Edge</span>, <span data-product="suse-edge">SUSE Edge</span> | Central management, integration with a cloud or a Linux distribution |
| Fleet GitOps and configuration | <span data-product="ansible">Ansible</span>, <span data-product="rancher-fleet">Fleet</span>, <span data-product="flux">Flux</span> | Pull-based reconciliation at scale versus push-based configuration |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** Manual management does not scale past a few dozen sites. Central management with desired state makes changes consistent and repeatable.

<a id="sec_8_3_3"></a>

### 8.3.3 Staged Rollouts

**Definition.** A staged rollout applies a change to a few sites first, then to larger groups, with checks between stages.

**Purpose.** It limits the effect of a bad change.

**What it includes.** Rings: a lab, pilot sites, then the other sites in waves, for example by country. Health checks after each ring. Automatic pause on failure. Rollback plans. Windows that avoid trading hours and peak seasons.

**Why it is needed.** A change pushed to every site at once can stop every store at once. Rings turn a fleet-wide outage into a pilot incident.

<a id="sec_8_3_4"></a>

### 8.3.4 Zero-Touch Provisioning

**Definition.** Zero-touch provisioning lets a new or replacement node configure itself when plugged in, without skilled staff on site.

**Purpose.** It makes site installation and replacement fast and cheap.

**What it includes.** Nodes shipped with a secure identity. Automatic enrolment with the fleet platform on first boot. Download of the current configuration and workloads. Restore of local data from the centre. Instructions simple enough for store staff or a courier.

**Why it is needed.** Sending a technician to every store for each replacement is slow and costly. Zero-touch provisioning turns a failure into a parcel.

<a id="sec_8_3_5"></a>

### 8.3.5 Fleet Observability

**Definition.** Fleet observability collects health, performance and security data from all nodes and devices.

**Purpose.** It shows problems before sites call.

**What it includes.** Agents on nodes and devices. Metrics on hardware, software versions and synchronization. Central logging with limited bandwidth use. Dashboards by region and site. Alerts that group site-wide problems.

**Why it is needed.** Without fleet observability, support learns of failures from phone calls. With it, many failures are fixed before the site notices.

**Example.** In the retailer’s pilot of central management in 12 stores, a till software update took two days to roll out instead of three weeks.

> [!WARNING]
>
> ### Common Pitfall
>
> Big bang update. A new till version goes to all stores on a Friday evening. A printer driver fault stops receipts nationwide on Saturday. Use rings and avoid peak trading days.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how edge nodes receive configuration and software.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Pull-based GitOps from the centre | Many identical sites, connectivity is mostly available | Consistent at scale; needs platform skills |
> | Push-based configuration management | Fewer sites, existing automation skills | Familiar; harder to keep sites converged |
> | Vendor edge platform | The enterprise wants a supported product with its cloud | Faster start; vendor dependence |

<a id="sec-workplace-devices-vdi"></a>

## 8.4 Workplace: Devices, Virtual Desktops and Management

Workplace infrastructure serves every employee. This section covers devices, virtual desktops and their management. <a href="#fig-8-4">Figure 8.4</a> maps each user group to its workplace option.



<a id="fig-8-4"></a>

![Workplace options by user group](../../assets/diagrams/rendered/ch08-work.png)

*Figure 8.4: Workplace options by user group*



<a id="sec_8_4_1"></a>

### 8.4.1 User Groups

**Definition.** User groups divide the workforce by how people work and what devices they need.

**Purpose.** They let the enterprise give each group the right devices at the right cost.

**What it includes.** Office staff with personal laptops. Store and warehouse staff with shared devices and handhelds. Engineers with powerful machines. Contractors and partners with limited access. Executives with mobile needs. Each group has standard devices, applications and support.

**Why it is needed.** One device standard for all wastes money on some groups and frustrates others. User groups make the standard fit.

<a id="sec_8_4_2"></a>

### 8.4.2 Endpoint Management

**Definition.** Endpoint management configures, updates and secures devices centrally across their lifecycle.

**Purpose.** It keeps devices compliant and usable without manual work.

**What it includes.** Enrolment of devices at purchase. Configuration and application deployment. Patching and updates. Encryption and remote wipe. Compliance reporting tied to access decisions. Management of shared and rugged devices.

**Why it is needed.** Unmanaged devices cannot be trusted for access to enterprise systems. Central management makes zero trust access decisions possible (<a href="ch13-addressing-naming-and-network-standards.md#sec-addressing-naming-standards">Chapter 13</a>).

<a id="sec_8_4_3"></a>

### 8.4.3 Virtual Desktops

**Definition.** Virtual desktops run users’ desktops in a data centre or cloud and stream them to any device.

**Purpose.** They provide controlled access without managing the end device.

**What it includes.** Desktop as a service from cloud providers or hosted platforms run by the enterprise. Use for contractors, call centres, secure administration and legacy applications. Costs per user per month, plus network and storage. Performance limits for graphics and video. The table lists main options.

<a id="tbl-8-2"></a>



Table 8.2: Market examples of virtual desktop and endpoint management tools (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Desktop as a service from cloud providers | <span data-product="amazon-workspaces">Amazon WorkSpaces</span>, <span data-product="azure-virtual-desktop">Azure Virtual Desktop</span>, <span data-product="windows-365">Windows 365</span> | Pricing per user or per hour, integration with the provider’s cloud |
| Virtual desktop platforms | <span data-product="citrix-daas">Citrix DaaS</span>, <span data-product="omnissa-horizon">Omnissa Horizon</span> | Hybrid deployment, protocol performance, management depth |
| Endpoint management | <span data-product="jamf-pro">Jamf Pro</span>, <span data-product="microsoft-intune">Microsoft Intune</span>, <span data-product="omnissa-workspace-one">Omnissa Workspace ONE</span> | Platforms supported, rugged device support, integration with identity |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** Virtual desktops solve access problems for specific groups. For most office staff, managed laptops with cloud applications cost less and perform better.

<a id="sec_8_4_4"></a>

### 8.4.4 Workplace and the Data Centre Exit

**Definition.** Workplace dependencies on data centres are the file servers, print servers, directory services and desktop images that sit in facilities due to close.

**Purpose.** Moving them is part of every data centre exit.

**What it includes.** File shares moved to cloud storage or collaboration services. Print services moved to cloud print or local queues. Directory and device management moved to cloud identity. Virtual desktop hosts moved to desktop as a service or to the cloud.

**Why it is needed.** Workplace services are rarely in the application inventory, yet every employee notices when they break. They belong in the exit plan from the start (<a href="ch06-data-centre-strategy.md#sec-data-centre-strategy">Chapter 6</a>).

<a id="sec_8_4_5"></a>

### 8.4.5 Workplace Footprint

**Definition.** The workplace footprint is the cost, energy and emissions of devices over their lifecycle.

**Purpose.** It makes device decisions part of cost and sustainability goals.

**What it includes.** Purchase and support costs per device. Refresh cycles and their extension. Energy use. Emissions from manufacturing, which dominate a device’s footprint. Reuse, resale and recycling. <a href="ch21-sustainable-infrastructure.md#sec-sustainable-infrastructure">Chapter 21</a> covers the sustainability targets.

**Why it is needed.** Extending device life by a year reduces costs and emissions at once. Devices are about half the technology footprint of many enterprises.

**Example.** The retailer managed about 5,400 laptops and desktops, 2,900 store handhelds and 1,300 tills. Its virtual desktops served 600 call centre and contractor users from the primary data centre. The exit plan replaced them with a cloud desktop service in wave 4.

> [!WARNING]
>
> ### Common Pitfall
>
> Virtual desktops for everyone. The enterprise moves all office staff to virtual desktops to simplify management. Video calls stutter and costs rise above managed laptops. Use virtual desktops for groups that need them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the home for virtual desktops when the data centre closes.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Desktop as a service | Users are few to moderate and need standard desktops | No infrastructure; per-user costs |
> | Virtual desktop platform in the cloud | Many users, custom images and existing skills | Control; platform to run |
> | Managed laptops instead | Users can work with cloud applications | Lower cost for most; device logistics |

<a id="sec-edge-lifecycle-support"></a>

## 8.5 Edge Lifecycle and Support

Edge and workplace assets are many, spread out and often forgotten. This section covers their lifecycle and support. <a href="#fig-8-5">Figure 8.5</a> follows an edge kit version from pilot to retirement.



<a id="fig-8-5"></a>

![Lifecycle of an edge kit version, from pilot to retirement](../../assets/diagrams/rendered/ch08-life.png)

*Figure 8.5: Lifecycle of an edge kit version, from pilot to retirement*



<a id="sec_8_5_1"></a>

### 8.5.1 Support Models

**Definition.** Support models state who fixes site infrastructure and how fast.

**Purpose.** They match support cost to site importance.

**What it includes.** Remote support by a central team. Field engineers from a managed service provider. Replacement by courier with zero-touch provisioning. Store staff guided for simple tasks. Service levels by site type and function.

**Why it is needed.** Field visits are the most expensive part of edge support. Designs that allow remote fixes and replacement by courier cut costs and outage times.

<a id="sec_8_5_2"></a>

### 8.5.2 Spares and Logistics

**Definition.** Spares and logistics keep replacement parts and devices where they are needed.

**Purpose.** They make fast replacement possible.

**What it includes.** Spare pools by region. Pre-configured nodes ready to ship. Return and repair flows. Tracking of spares in the inventory. Contracts for next-day delivery.

**Why it is needed.** A spare that takes a week to arrive turns a minor failure into a long outage. Spares sized to failure rates and kept close to sites keep outages short.

<a id="sec_8_5_3"></a>

### 8.5.3 Refresh Planning

**Definition.** Refresh planning decides when edge and workplace assets are replaced, by kit version and site group.

**Purpose.** It spreads cost and avoids running unsupported assets.

**What it includes.** Expected life by asset type. End-of-support dates. Failure rates. Budget per year. Grouping of refresh with other site work, such as store refurbishments. Extension of life where safe and supported.

**Why it is needed.** Refreshing all sites at once creates cost peaks and large projects. Spreading refresh and aligning it with store works lowers cost and disruption.

<a id="sec_8_5_4"></a>

### 8.5.4 Secure Disposal

**Definition.** Secure disposal removes data and returns, resells or recycles edge and workplace assets.

**Purpose.** It prevents data leaks from discarded devices.

**What it includes.** Remote wipe before collection. Certified data destruction for storage. Records per asset. Recycling under environmental rules. Reuse or resale where possible.

**Why it is needed.** Devices from stores and offices hold customer and business data. Disposal without wiping is a common source of leaks.

<a id="sec_8_5_5"></a>

### 8.5.5 Measuring the Edge

**Definition.** Measuring the edge tracks the health, cost and support of site infrastructure.

**Purpose.** It shows where design or support needs to change.

**What it includes.** Incidents per site and per kit. Time to restore by failure type. Field visits per month. Cost per site per year. Share of sites on the current kit. Age of assets.

**Why it is needed.** Edge costs hide in many budgets: stores, facilities, networks, support contracts. Measuring them as one shows what the edge really costs.

**Example.** Before the new kit, the retailer’s managed service provider made about 310 field visits a month to stores for server and network issues.

> [!WARNING]
>
> ### Common Pitfall
>
> Kits that never retire. The enterprise rolls out a new store kit but never removes the old one. After four years, stores run three kit versions, each with its own spares and support. Retire each kit version on a schedule.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how replacement of failed store nodes is handled.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Courier with zero-touch provisioning | Kit supports automatic enrolment and restore | Fast, cheap; needs a mature fleet platform |
> | Field engineer from a provider | Kits are complex or staff cannot plug in hardware | Reliable; costly and slower |
> | Second node takes over | Two nodes per site | No urgent replacement; double hardware |

<a id="sec-standard-kit-220-stores"></a>

## 8.6 Worked Example — A Standard Kit for 220 Stores

**Context and constraints.** In year 0 the retailer’s 220 stores ran 260 servers of seven models, three of them out of support. Store systems would have caused 9 of the 14 exceptions to the “cloud by default” principle, until the edge principle of year 0 (<a href="ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">Chapter 1</a>). Stores had to sell for 2 hours without the network. The managed service provider made about 310 field visits a month.

**Approach.** The edge platform team, store operations and the network lead designed one kit. Only till back end, local stock and prices, label printing and handheld scanning stayed at the edge (<a href="ch05-workload-placement-strategy.md#sec-workload-placement">Chapter 5</a>). Other store workloads moved to the cloud.

<a id="tbl-8-3"></a>



Table 8.3: The retailer’s store infrastructure kit

| Component | Standard | Notes |
|:---|:---|:---|
| Compute | One small node with lightweight Kubernetes | Two nodes in the 12 largest stores |
| Storage | Local disk, encrypted; synchronization to the cloud | No local backups; restore from the centre |
| Network | Standard switch and Wi-Fi, SD-WAN router, cellular backup | <a href="ch11-wide-area-networking.md#sec-wide-area-networking">Chapter 11</a> |
| Management | Central GitOps with rings: lab, 12 pilot stores, regions | Zero-touch provisioning |
| Support | Courier replacement next day; remote first | Field visits only for network faults |



**Rollout.** The kit was piloted in 12 stores in year 1 and rolled out with store refurbishments and region by region over 18 months. The 40 acquired stores went first, because their servers were the oldest. <a href="#fig-8-6">Figure 8.6</a> follows the store kit rollout and the failure it met.



<a id="fig-8-6"></a>

![Rolling out the standard store kit. Dashed arrows: the failure path and its fix](../../assets/diagrams/rendered/ch08-kit.png)

*Figure 8.6: Rolling out the standard store kit. Dashed arrows: the failure path and its fix*



**Failure scenario.** In the pilot, a store lost its network on the morning of a price change. Tills kept selling, but at old prices, because the node cached only the current day’s prices. The store sold for 90 minutes at prices that no longer matched the shelf labels. The kit was changed to hold scheduled prices for 72 hours ahead.

**Outcome.** After rollout, store server models fell from seven to one, and field visits from about 310 to about 90 a month. No store system needed an exception to the cloud principle, as the edge principle added to the strategy foresaw (<a href="ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">Chapter 1</a>). Edge cost per store fell by about a quarter.

> [!NOTE]
>
> ### Review Checklist — Edge, Stores and Workplace Infrastructure
>
> - □ Each edge workload meets at least one reason: autonomy, latency, bandwidth or local rules.
> - □ Every edge workload has a defined offline behaviour and a tested synchronization.
> - □ Stores, warehouses and plants each have a standard kit sized to their impact.
> - □ Edge nodes are managed centrally from desired state, with staged rollouts.
> - □ Replacement nodes provision themselves without skilled staff on site.
> - □ Workplace user groups have their own device standards.
> - □ Workplace services in closing facilities are in the exit plan.
> - □ Each kit version has a retirement date.
> - □ Edge costs are measured as one, across budgets.

<a id="sec_8_7"></a>

## 8.7 Chapter Review

<a id="sec_8_7_1"></a>

### 8.7.1 Key Takeaways

- The edge holds only workloads that need autonomy, low latency, local bandwidth or local data rules.
- Standard kits turn many sites into one design deployed many times.
- Fleets are managed centrally from desired state, with rings and zero-touch provisioning.
- Warehouses and plants need stronger edge designs than stores.
- Workplace infrastructure is chosen by user group, with one endpoint management and identity.
- Edge lifecycle, spares and support models decide outage times and costs.

<a id="sec_8_7_2"></a>

### 8.7.2 Review Questions

1.  Which of your site workloads meet a reason for the edge, and which only stayed there?
2.  How many hardware models and kit versions run in your sites today?
3.  How long does a till or store software update take to reach all sites?
4.  Which workplace services still depend on a data centre you plan to close?
5.  How many field visits a month does your site infrastructure need, and why?

<a id="sec_8_8"></a>

## 8.8 Further Reading

- *Solutions Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_ch_12) (Infrastructure and Cloud Architecture), Section 12.6 on edge and IoT architecture.
- *Security Architecture Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch18-ot-stores-and-iot.md#sec-ot-stores-iot) (OT, Stores and IoT): securing stores and devices.
- *Security Architecture Handbook*, [Chapter 13](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security) (Platform and Workload Security), Section 13.5 on end-user devices.

---

← [7. Private and Hybrid Cloud](ch07-private-and-hybrid-cloud.md) · [Contents](../../README.md) · [9. Migration and Modernization Portfolio](ch09-migration-and-modernization-portfolio.md) →
