← [11. Wide-Area Networking](ch11-wide-area-networking.md) · [Contents](../../README.md) · [13. Addressing, Naming and Network Standards](ch13-addressing-naming-and-network-standards.md) →

<a id="sec-connecting-sites-clouds"></a>

# 12. Connecting Sites and Clouds

Once workloads run in clouds, the network must connect them to stores, offices, data centres, partners and other clouds. Internet tunnels are enough for some traffic; important services need private, predictable paths. Where these paths meet, in colocation hubs and cloud transit networks, the enterprise decides how traffic flows. It also decides where traffic is inspected and how resilient it is. These decisions are hard to change later. This chapter covers dedicated interconnects, cloud exchanges and colocation hubs, transit hubs and network landing zones, multicloud networking, and remote access for people and partners. It closes with the retailer building one network hub for two clouds and a data centre.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Important services move to the cloud and need predictable paths to sites and data centres.
> - A second cloud provider or a SaaS platform needs private connectivity.
> - The data centre that hosts the network hub will close.
> - Partners and suppliers need access to applications in the cloud.
> - Remote access still relies on VPN concentrators in the data centre.

> [!TIP]
>
> ### Key Takeaway
>
> Hubs in colocation, near carriers and cloud on-ramps, connect sites, clouds and partners. Each cloud region in use has a transit hub in the network landing zone. Dedicated interconnects carry important traffic, in pairs for resilience, with internet tunnels as backup. People and partners reach applications by identity, not by joining the network.

<a id="sec-dedicated-interconnects"></a>

## 12.1 Dedicated Interconnects

Dedicated interconnects link the enterprise’s network privately to a cloud provider. This section covers what they are and how to use them. <a href="#fig-12-1">Figure 12.1</a> shows the design that survives the loss of one provider location.



<a id="fig-12-1"></a>

![A resilient interconnect design: two locations, two links each](../../assets/diagrams/rendered/ch12-inter.png)

*Figure 12.1: A resilient interconnect design: two locations, two links each*



<a id="sec_12_1_1"></a>

### 12.1.1 What Interconnects Provide

**Definition.** A dedicated interconnect is a private physical or virtual link between the enterprise’s network and a cloud provider’s network, outside the public internet.

**Purpose.** It gives predictable bandwidth and latency, and lower data transfer charges for large volumes.

**What it includes.** Physical ports at the provider’s edge locations, from 1 Gbit/s to 400 Gbit/s at some providers. Hosted connections through partners at smaller sizes. Routing between the enterprise and the provider’s networks. Lower charges for data leaving the cloud over the interconnect than over the internet, at many providers. Encryption options, which are not always on by default.

**Why it is needed.** Important services need paths whose performance does not depend on the internet. Interconnects also save money once traffic volumes are large.

<a id="sec_12_1_2"></a>

### 12.1.2 Resilience Models

**Definition.** Interconnect resilience models describe how many links and locations protect connectivity to a cloud.

**Purpose.** They match interconnect design to the importance of the traffic.

**What it includes.** Single link: no protection. Two links in one location: protects against device or port failure. Two links in two locations: protects against a location failure. Four links in two locations: maximum protection. Providers publish recommended designs and service levels for each. Internet tunnels as a further backup.

**Why it is needed.** A single interconnect is a single point of failure for every service that crosses it. Important services need at least two locations.

<a id="sec_12_1_3"></a>

### 12.1.3 Encryption over Interconnects

**Definition.** Encryption over interconnects protects traffic on private links, which are otherwise not encrypted by default.

**Purpose.** It meets security policies that require encryption on all links.

**What it includes.** Link-layer encryption (MACsec, IEEE 802.1AE) on supported dedicated ports. Network-layer tunnels over the interconnect. Application-layer encryption. Performance and cost of each option. Network-layer tunnels have a throughput ceiling per tunnel, often a few gigabits per second. Fast links need many tunnels with equal-cost routing, or link-layer encryption on dedicated ports. Policy from security ([Chapter 11 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture)): the retailer encrypts all WAN links, including private ones.

**Why it is needed.** Private does not mean confidential. Traffic crosses carrier and provider equipment that the enterprise does not control.

<a id="sec_12_1_4"></a>

### 12.1.4 Sizing and Charges

**Definition.** Sizing sets interconnect capacity from expected traffic, and charges are the port, partner and data transfer fees.

**Purpose.** It avoids both congestion and paying for unused capacity.

**What it includes.** Traffic forecast by migration wave. Peak and backup traffic. Port fees per hour or month. Partner fees for hosted connections. Data transfer charges per gigabyte. Growth headroom. Reviews as waves complete. A simple test compares the monthly port and partner fees with the transfer saving per gigabyte times the expected volume. The interconnect pays where the saving exceeds the fees.

**Why it is needed.** Interconnects that are too small congest at peak; too large waste money. Sizing by wave and reviewing often keeps them right.

<a id="sec_12_1_5"></a>

### 12.1.5 Routing between Paths

**Definition.** Routing between paths decides how traffic chooses among interconnects, tunnels and hubs, usually with the Border Gateway Protocol.

**Purpose.** It makes failover between paths automatic and predictable.

**What it includes.** Preferred and backup paths set by route attributes. Failover from interconnects to encrypted internet tunnels. Limits on the number of routes each provider accepts. Summarized address blocks from the address plan (<a href="ch13-addressing-naming-and-network-standards.md#sec-addressing-naming-standards">Chapter 13</a>). Tests that fail a path on purpose.

**Why it is needed.** Two links do not make a resilient design if routing sends all traffic one way or loops on failure. Routing standards set once avoid surprises during outages.

<a id="sec_12_1_6"></a>

### 12.1.6 When Internet Tunnels Suffice

**Definition.** Internet tunnels connect the enterprise to clouds over encrypted links across the internet, without dedicated interconnects.

**Purpose.** They offer a cheap, quick option for less important or lower-volume traffic.

**What it includes.** Encrypted tunnels from sites or hubs to cloud gateways. Variable performance. Throughput limits per tunnel. Use for small sites, test environments and backup paths. SD-WAN gateways in the cloud (<a href="ch11-wide-area-networking.md#sec-wide-area-networking">Chapter 11</a>).

**Why it is needed.** Not all traffic justifies interconnects. Internet tunnels serve small volumes and backup paths at much lower cost.

<a id="tbl-12-1"></a>



Table 12.1: Market examples of dedicated cloud interconnects (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Provider dedicated interconnects | <span data-product="aws-direct-connect">AWS Direct Connect</span>, <span data-product="azure-expressroute">Azure ExpressRoute</span>, <span data-product="google-cloud-interconnect">Google Cloud Interconnect</span>, <span data-product="oci-fastconnect">Oracle Cloud Infrastructure FastConnect</span> | Port sizes, locations, encryption options, transfer charges |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The retailer’s first interconnect, built for wave 1, was a single 1 Gbit/s link from the data centre to its primary provider. All migrated services that needed the ERP depended on it.

> [!WARNING]
>
> ### Common Pitfall
>
> One link for everything. A single interconnect carries all traffic between the data centre and the cloud. A provider maintenance window at night stops batch jobs and replenishment. Build interconnects in pairs across two locations for important services.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the interconnect design for important services.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Two links in two locations | Services support important business services | Survives location failure; double cost |
> | Two links in one location | Services are important but the provider location is reliable | Survives device failure; location single point |
> | One link with internet backup | Services tolerate degraded performance for hours | Lowest cost; performance drops on failure |

<a id="sec-cloud-exchanges-hubs"></a>

## 12.2 Cloud Exchanges and Colocation Hubs

Colocation facilities are where carriers, clouds and partners meet. This section covers hubs and cloud exchanges. <a href="#fig-12-2">Figure 12.2</a> shows carriers, clouds and partners meeting at one colocation hub.



<a id="fig-12-2"></a>

![A colocation hub: one place where carriers, clouds and partners meet](../../assets/diagrams/rendered/ch12-hub.png)

*Figure 12.2: A colocation hub: one place where carriers, clouds and partners meet*



<a id="sec_12_2_1"></a>

### 12.2.1 Colocation Hubs

**Definition.** A colocation hub is a set of network equipment in a colocation facility where the enterprise’s WAN, cloud interconnects, internet and partner links meet.

**Purpose.** It gives short, controlled paths between all networks the enterprise uses.

**What it includes.** Routers, firewalls and SD-WAN hub devices in racks in the facility. Cross-connects to carriers, cloud on-ramps and partners in the same building. Two hubs in different facilities or metros for resilience. Management and monitoring from the centre.

**Why it is needed.** When data centres close, their network roles must move. Colocation hubs are the natural home because carriers and clouds are already there.

<a id="sec_12_2_2"></a>

### 12.2.2 Cloud Exchanges

**Definition.** A cloud exchange is a service in colocation facilities that provides virtual connections to many clouds and partners through one physical port.

**Purpose.** It makes adding cloud and partner connections fast and flexible.

**What it includes.** One or two physical ports to the exchange. Virtual connections to cloud providers, SaaS providers and partners, provisioned in minutes. Bandwidth changed on demand. Charges per port and per virtual connection. Available in major metros.

**Why it is needed.** Exchanges reduce the time to connect a new cloud or partner from months to days. They suit enterprises with several clouds or many partners.

<a id="sec_12_2_3"></a>

### 12.2.3 Network-as-a-Service Interconnection

**Definition.** Network-as-a-service interconnection provides virtual links between clouds, colocation sites and partners over a provider’s network, without owning equipment.

**Purpose.** It connects places without building hubs in each.

**What it includes.** Virtual routers in the provider’s network. Links between clouds and metros on demand. Usage-based or term pricing. Management through portals and APIs.

**Why it is needed.** For enterprises without colocation hubs, these services provide much of the benefit. They add another provider to manage and assess for exit.

<a id="sec_12_2_4"></a>

### 12.2.4 Choosing Hub Locations

**Definition.** Choosing hub locations selects the metros and facilities for the enterprise’s hubs.

**Purpose.** It places hubs where they shorten paths and add resilience.

**What it includes.** Proximity to cloud regions in use. Presence of carriers and cloud on-ramps. Latency to main sites and users. Two metros or two facilities for resilience. Existing colocation contracts. Sovereignty and data location.

**Why it is needed.** Hub location decides latency for every path that crosses it. Choosing near cloud regions and carrier hubs keeps paths short.

<a id="sec_12_2_5"></a>

### 12.2.5 Partner and Supplier Connectivity

**Definition.** Partner connectivity links the enterprise to suppliers, payment processors, logistics providers and other organizations.

**Purpose.** It supports business processes that cross organizations.

**What it includes.** Private links or exchange connections for high-volume or regulated partners. Internet with mutual authentication for others. API gateways for application integration. Segmented zones for partner traffic. Contracts with security requirements.

**Why it is needed.** Partners often connect through legacy links into the data centre. Moving them to hubs is part of every exit, and often the slowest part, because partners must change too.

<a id="tbl-12-2"></a>



Table 12.2: Market examples of cloud exchanges and network as a service (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Cloud exchanges and NaaS interconnection | <span data-product="console-connect">Console Connect</span>, <span data-product="equinix-fabric">Equinix Fabric</span>, <span data-product="megaport">Megaport</span>, <span data-product="packetfabric">PacketFabric</span> | Metros covered, clouds and partners reachable, virtual routing, pricing model |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** In year 0 the retailer’s payment processors, two logistics providers and its largest suppliers connected over private links into the data centre. There were 14 partner links in all.

> [!WARNING]
>
> ### Common Pitfall
>
> Partners forgotten in the exit. All applications have moved, but the payment processor’s link still ends in the data centre. The processor needs four months to order a new circuit. Contact partners in the first months of the exit.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to connect to clouds and partners after the data centre closes.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Own hubs in colocation | Several clouds, many partners, existing colocation | Control and short paths; equipment and operations |
> | Cloud exchange through a colocation provider | Flexible needs, wish to add clouds quickly | Fast changes; port and connection fees |
> | Network-as-a-service only | No colocation and small network team | No equipment; another provider dependence |
> | Provider-managed global network | Many regions, and possibly sites, in one provider | Simple routing; stronger lock-in to that provider |

<a id="sec-transit-network-landing-zones"></a>

## 12.3 Transit Hubs and Network Landing Zones

Inside each cloud, a transit hub connects workload networks to each other and to the outside. This section describes it as part of the landing zone. <a href="#fig-12-3">Figure 12.3</a> shows traffic passing from the transit hub through inspection to workload networks.



<a id="fig-12-3"></a>

![A network landing zone: transit hub, inspection, shared services and workload networks](../../assets/diagrams/rendered/ch12-transit.png)

*Figure 12.3: A network landing zone: transit hub, inspection, shared services and workload networks*



<a id="sec_12_3_1"></a>

### 12.3.1 The Transit Hub

**Definition.** A transit hub is a central routing service in a cloud region that connects workload networks, shared services and external links.

**Purpose.** It avoids a mesh of direct connections between every network.

**What it includes.** Hub-and-spoke routing between virtual networks. Attachment points for interconnects and SD-WAN gateways. Route tables per environment and sensitivity. Integration with inspection. One hub per region, connected between regions. Providers also offer managed global networks that join regions, and sometimes sites, under one policy. They simplify routing but deepen dependence on one provider’s backbone.

**Why it is needed.** Without a hub, each new network needs connections to many others, and routes become unmanageable. A hub keeps routing simple as accounts grow.

<a id="sec_12_3_2"></a>

### 12.3.2 Network Landing Zone

**Definition.** A network landing zone is the standard network foundation of the cloud landing zone: transit hub, inspection, DNS, address plan and rules for workload networks.

**Purpose.** It gives every workload a ready, compliant network.

**What it includes.** The transit hub and its routing. Central inspection for traffic between zones and to the internet. Private DNS and resolution with on-premises names. Address ranges allocated from the enterprise plan (<a href="ch13-addressing-naming-and-network-standards.md#sec-addressing-naming-standards">Chapter 13</a>). Templates for workload networks. Policies that prevent unapproved internet exposure. <a href="ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">Chapter 16</a> covers the landing zone as a whole; the *Infrastructure Engineering Handbook* covers landing zones as code.

**Why it is needed.** Teams that build their own networks create overlaps, open paths and inconsistent controls. A network landing zone makes the right network the default.

<a id="sec_12_3_3"></a>

### 12.3.3 Inspection in the Cloud

**Definition.** Inspection in the cloud applies firewall and threat controls to traffic between zones, to and from sites, and to the internet.

**Purpose.** It enforces segmentation and egress control for cloud workloads.

**What it includes.** Central firewalls in the transit hub, or distributed controls per network. Inspection of north-south and selected east-west traffic. Egress control through approved paths. Logging to central security tools. Controls set by security ([Chapter 11 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture), [Chapter 12](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture)).

**Why it is needed.** Networks attached to a cloud transit hub often route freely to each other unless route tables and rules restrict them. Central inspection enforces the zones that security defines.

<a id="sec_12_3_4"></a>

### 12.3.4 Private Access to Platform Services

**Definition.** Private access lets workloads reach provider platform services, such as databases, storage and AI models, over private addresses rather than public endpoints.

**Purpose.** It keeps traffic to platform services off the internet and under network control.

**What it includes.** Private endpoints in workload networks. DNS that resolves service names to private addresses. Policies that block public access to the services. Private access for model endpoints of AI services. The *Cloud and Network Architecture Handbook*, <a href="ch11-wide-area-networking.md#sec-wide-area-networking">Chapter 11</a> (Connectivity Patterns), covers the designs.

**Why it is needed.** Platform services with public endpoints are a frequent source of data exposure. Private access, with public access disabled, removes that path.

<a id="sec_12_3_5"></a>

### 12.3.5 Customer-Facing Ingress

**Definition.** Customer-facing ingress is the path by which customers on the internet reach the enterprise’s web shop, apps and APIs.

**Purpose.** It protects and speeds up the services that earn revenue online.

**What it includes.** Content delivery networks and global load balancing in front of cloud regions. Web application firewalls and protection against distributed denial of service, designed with security ([Chapter 11 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture)). Public DNS with health-based routing. Origins reachable only from the delivery network. The *Cloud and Network Architecture Handbook*, <a href="ch13-addressing-naming-and-network-standards.md#sec-addressing-naming-standards">Chapter 13</a> (DNS, CDN and Edge), designs this per solution.

**Why it is needed.** Ingress is where outages and attacks meet customers first. Deciding its services and providers at enterprise level avoids one design per project.

<a id="sec_12_3_6"></a>

### 12.3.6 Regions and Cross-Region Paths

**Definition.** Cross-region paths connect transit hubs in different regions of the same provider.

**Purpose.** They support recovery, replication and multi-region services.

**What it includes.** Peering between hubs in different regions. Bandwidth and latency between regions. Data transfer charges between regions. Routing policies for failover. Recovery designs (<a href="ch19-infrastructure-resilience-strategy.md#sec-infrastructure-resilience-strategy">Chapter 19</a>).

**Why it is needed.** Recovery to a second region fails if the network between regions was never designed. Cross-region paths belong in the landing zone from the start.

**Example.** At the end of wave 1, the retailer’s network landing zone gave each of its 42 accounts a network from its region’s transit hub ([Chapter 14 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy)). Traffic between production and non-production, and all internet egress, was inspected.

> [!WARNING]
>
> ### Common Pitfall
>
> A network per team. Each team builds its own virtual network with internet gateways and peers it to others directly. A year later there are 60 peerings and three networks with public database endpoints. Provide networks only through the landing zone.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where traffic between cloud workloads is inspected.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central firewalls in the transit hub | Strong separation between zones, moderate volumes | Consistent control; capacity and cost of central firewalls |
> | Distributed controls per network | High east-west volumes, mature policy as code | Scales well; harder to audit |
> | Mixed: central for zones, distributed within | Most enterprises with several zones | Balanced; two kinds of controls to run |

<a id="sec-multicloud-networking"></a>

## 12.4 Multicloud Networking

When workloads run in more than one cloud, their networks must connect. This section covers the options. <a href="#fig-12-4">Figure 12.4</a> compares the options for connecting two clouds.



<a id="fig-12-4"></a>

![Options for connecting two clouds](../../assets/diagrams/rendered/ch12-multi.png)

*Figure 12.4: Options for connecting two clouds*



<a id="sec_12_4_1"></a>

### 12.4.1 Through Hubs

**Definition.** Connecting clouds through hubs sends traffic between clouds over interconnects to a colocation hub or exchange.

**Purpose.** It reuses existing connectivity and gives one place for routing and inspection.

**What it includes.** Interconnects from each cloud to the hub. Routing and inspection in the hub. Latency of the path through the hub. Data transfer charges in both clouds.

**Why it is needed.** For enterprises with hubs, this is often the simplest way to connect clouds. It works best when the hub is close to both clouds’ regions.

<a id="sec_12_4_2"></a>

### 12.4.2 Direct Cross-Cloud Interconnects

**Definition.** Direct cross-cloud interconnects link two providers’ networks directly, offered by some providers as a managed service.

**Purpose.** They give private, low-latency paths between clouds without enterprise equipment.

**What it includes.** Managed links between providers in shared metros. Bandwidth options. Charges by both providers. Limited availability by region and provider pair.

**Why it is needed.** Direct links simplify multicloud networks where offered. Coverage is still limited, so designs need a fallback. By December 2026, managed cross-cloud links built on a shared specification were generally available for some provider pairs and in preview for others. Check which provider pairs are generally available, not in preview.

<a id="sec_12_4_3"></a>

### 12.4.3 Multicloud Network Platforms

**Definition.** Multicloud network platforms provide a common overlay and management across several clouds.

**Purpose.** They make networks in different clouds look and behave alike.

**What it includes.** Gateways deployed in each cloud. Common routing, segmentation and policy. Central visibility. Licences and gateway costs. Another vendor to manage.

**Why it is needed.** These platforms help enterprises with many clouds and limited cloud network skills. For a primary provider with a small second cloud, native tools and a hub usually suffice.

<a id="sec_12_4_4"></a>

### 12.4.4 Addressing and Naming across Clouds

**Definition.** Addressing and naming across clouds keeps address ranges unique and names resolvable across all clouds and sites.

**Purpose.** It lets networks connect without translation and services find each other.

**What it includes.** One enterprise address plan covering all clouds (<a href="ch13-addressing-naming-and-network-standards.md#sec-addressing-naming-standards">Chapter 13</a>). DNS forwarding between clouds and on-premises. Naming conventions. Avoiding default ranges that overlap.

**Why it is needed.** Overlapping addresses between clouds force address translation, which breaks some applications and complicates troubleshooting.

<a id="sec_12_4_5"></a>

### 12.4.5 Keeping Multicloud Networks Simple

**Definition.** Keeping multicloud networks simple limits cross-cloud paths to what workloads need.

**Purpose.** It avoids cost and complexity that bring little value.

**What it includes.** Inventory of cross-cloud flows. Placement that keeps chatty workloads in one cloud (<a href="ch05-workload-placement-strategy.md#sec-workload-placement">Chapter 5</a>). Data transfer charges as a design input. One pattern for all cross-cloud connections.

**Why it is needed.** Every cross-cloud path costs money and adds failure points. Placing workloads to minimize them is cheaper than building them.

<a id="tbl-12-3"></a>



Table 12.3: Market examples of multicloud network platforms and cross-cloud interconnects (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Multicloud network platforms | <span data-product="alkira">Alkira</span>, <span data-product="aviatrix">Aviatrix</span> | Delivered as a service or as gateways in each cloud; policy and visibility depth |
| Provider cross-cloud interconnects | <span data-product="aws-interconnect-multicloud">AWS Interconnect – multicloud</span>, <span data-product="google-cross-cloud-interconnect">Google Cross-Cloud Interconnect</span>, <span data-product="oracle-interconnect-azure">Oracle Interconnect for Microsoft Azure</span> | Provider pairs and metros covered |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The retailer connected its primary cloud and the second provider’s analytics platform through its colocation hub until the analytics platform moved in year 2.

> [!WARNING]
>
> ### Common Pitfall
>
> Hairpin through the old data centre. Traffic between two clouds goes through the data centre because that is where both interconnects end. When the data centre closes, the path disappears. Move hubs to colocation near both clouds before the exit.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to connect a second cloud with modest traffic.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Through the colocation hub | Hub exists near both clouds | Reuses links; hub dependency |
> | Direct cross-cloud interconnect | Offered for the provider pair and metro | Simple and fast; limited coverage |
> | Internet tunnels | Traffic is small and tolerant | Cheapest; variable performance |

<a id="sec-remote-access"></a>

## 12.5 Remote Access for People and Partners

People and partners need access to applications from anywhere. This section covers the options. <a href="#fig-12-5">Figure 12.5</a> shows VPN access retired in favour of access by identity per application.



<a id="fig-12-5"></a>

![Remote access: from network VPN to application access by identity](../../assets/diagrams/rendered/ch12-access.png)

*Figure 12.5: Remote access: from network VPN to application access by identity*



<a id="sec_12_5_1"></a>

### 12.5.1 Remote Access VPN

**Definition.** A remote access VPN connects a user’s device to the enterprise network through an encrypted tunnel.

**Purpose.** It lets users reach internal applications from outside.

**What it includes.** VPN concentrators in data centres or clouds. Client software on devices. Access to network ranges once connected. Scaling limits at peak. A frequent target of attacks on exposed concentrators.

**Why it is needed.** VPNs worked when users needed the network. They give too much access and expose concentrators to the internet.

<a id="sec_12_5_2"></a>

### 12.5.2 Zero Trust Application Access

**Definition.** Zero trust application access grants users access to individual applications after checking identity, device and context, without network access.

**Purpose.** It limits each user to what they need.

**What it includes.** Access brokered by a cloud service or an identity-aware proxy. Connectors near private applications. Policies per application and user group. Device posture checks. Logging of each session. <a href="ch11-wide-area-networking.md#sec-wide-area-networking">Chapter 11</a> covers security service edge.

**Why it is needed.** Attackers who steal a VPN credential reach the whole network. With application access, they reach only the applications that account can use.

<a id="sec_12_5_3"></a>

### 12.5.3 Partner Access

**Definition.** Partner access gives external organizations’ staff access to specific enterprise applications.

**Purpose.** It supports collaboration without opening the network.

**What it includes.** Federated identity with the partner’s identity provider, or guest accounts. Application access through zero trust services or portals. Time-limited access with reviews. Separate policies and logging. Contract terms on access.

**Why it is needed.** Partner accounts are often forgotten after projects end. Federation and time limits keep access current.

<a id="sec_12_5_4"></a>

### 12.5.4 Privileged and Administrative Access

**Definition.** Privileged access lets administrators manage infrastructure in clouds, hubs and sites.

**Purpose.** It protects the most powerful access paths.

**What it includes.** Access through privileged access management systems. Just-in-time elevation. Session recording. Separate admin devices or virtual desktops. Access to cloud consoles through federated identity only. The *Security Architecture Handbook* covers the controls.

**Why it is needed.** Administrative access paths are the prime target of attackers. They must not be ordinary VPN connections, except as a time-boxed exception during a migration.

<a id="sec_12_5_5"></a>

### 12.5.5 Retiring VPNs

**Definition.** Retiring VPNs moves user groups from VPN to application access and finally switches off concentrators.

**Purpose.** It removes an exposed and broad access path.

**What it includes.** Inventory of VPN users and the applications they use. Migration by user group. Exceptions for protocols that application access cannot handle yet. Switch-off of concentrators. Monitoring for shadow access paths.

**Why it is needed.** VPN retirement often stalls on the last few applications. Planning those exceptions early lets most users move quickly.

**Example.** In year 0 the retailer’s 2,100 remote users and about 300 partner accounts used VPN concentrators in the data centre.

> [!WARNING]
>
> ### Common Pitfall
>
> VPN as the partner door. A logistics partner’s staff use VPN accounts with access to the whole server network. An attacker uses one stolen account to scan internal systems. Give partners application access only.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the target for remote user access.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Zero trust application access for all | Applications are web-based or reachable through connectors | Least privilege; migration effort |
> | Zero trust plus VPN for exceptions | Some protocols still need network access | Most benefits; two systems for a while |
> | VPN in the cloud | Short-term need before a larger change | Fast; keeps broad access |

<a id="sec-one-network-hub"></a>

## 12.6 Worked Example — One Network Hub for Two Clouds and a Data Centre

**Context and constraints.** In year 0 all the retailer’s network roles sat in the primary data centre: the store WAN hub, internet links, VPN concentrators, 14 partner links and a single 1 Gbit/s interconnect to the primary cloud. The second cloud, used for online analytics, connected over internet tunnels. The data centre would close in month 30.

**Approach.** The network lead moved all hub roles to the existing colocation site and added a second colocation facility in another metro for resilience.

<a id="tbl-12-4"></a>



Table 12.4: Network hub roles before and after the data centre exit

| Role | Before | After (month 24) |
|:---|:---|:---|
| Cloud interconnects | One 1 Gbit/s link from the data centre | Two 10 Gbit/s links from each of two colocation hubs, two provider locations |
| Second cloud | Internet tunnels | Exchange connection from the primary hub, removed after the analytics move in year 2 |
| Store WAN hub | Data centre | SD-WAN hubs in both colocation sites and gateways in two cloud regions |
| Partners | 14 private links into the data centre | 8 through the exchange and the payment processor on a temporary tunnel until month 27; 5 moved to APIs over the internet |
| Remote access | VPN in the data centre | Zero trust access for users; VPN for 40 administrators until month 28 |



**Decisions.** Interconnects used link-layer encryption on the dedicated ports, following the policy that all WAN links are encrypted ([Chapter 11 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture)). Network-layer tunnels would have needed many tunnels per link at 10 Gbit/s. Partners were contacted in month 2 with a deadline of month 20. <a href="#fig-12-6">Figure 12.6</a> follows the network hub from the data centre to two colocation hubs.



<a id="fig-12-6"></a>

![Moving the network hub: from the data centre to two colocation hubs. Dashed arrows: the failure path and its fix](../../assets/diagrams/rendered/ch12-hub6.png)

*Figure 12.6: Moving the network hub: from the data centre to two colocation hubs. Dashed arrows: the failure path and its fix*



**Failure scenario.** The payment processor confirmed its exchange connection only in month 22 and needed five more months to provision it. Without a path, store payments would have stopped when the data centre link closed. The team built a temporary encrypted tunnel from the colocation hub to the processor, approved by the processor and the payment compliance lead. It switched to the exchange in month 27.

**Outcome.** All hub roles left the data centre by month 28, two months before the exit. Port capacity rose from one 1 Gbit/s link to four 10 Gbit/s links. Traffic was planned on 20 Gbit/s, so a location could fail without congestion. Data transfer charges fell by about a third as second-cloud traffic and overflow beyond the old 1 Gbit/s link moved from internet tunnels to interconnects. The VPN concentrators were switched off; 40 administrators moved to privileged access through the identity system. Partner staff moved to federated application access, and accounts without a current contract were closed.

> [!NOTE]
>
> ### Review Checklist — Connecting Sites and Clouds
>
> - □ Important services cross at least two interconnects in two locations.
> - □ All WAN and interconnect links are encrypted as policy requires.
> - □ Network hubs sit in colocation near carriers and cloud on-ramps, in two places.
> - □ Partners are contacted early in any hub move, with deadlines.
> - □ Each cloud has a transit hub and a network landing zone with inspection and private DNS.
> - □ Platform services are reached through private endpoints with public access disabled.
> - □ Cross-cloud paths are few and follow one pattern.
> - □ Users and partners reach applications by identity; VPN remains only for listed exceptions.

*Developed as a case:* [A new WAN for 220 stores, two colocation hubs and addresses that no longer overlap](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/store-network/index.html).

<a id="sec_12_7"></a>

## 12.7 Chapter Review

<a id="sec_12_7_1"></a>

### 12.7.1 Key Takeaways

- Dedicated interconnects give predictable paths and lower transfer charges; build them in pairs across locations.
- Colocation hubs and cloud exchanges are where carriers, clouds and partners meet.
- A network landing zone gives every workload a compliant network with transit, inspection and private DNS.
- Multicloud networking should stay simple, through hubs or direct links, with one address plan.
- Remote access moves from VPN to application access by identity.
- Partners are often the slowest part of a hub move.

<a id="sec_12_7_2"></a>

### 12.7.2 Review Questions

1.  How many interconnects carry your important services, and in how many locations?
2.  Which network roles still sit in a data centre you plan to close?
3.  Which partners connect into your network, and how long would they need to change?
4.  Do your teams build their own cloud networks, or receive them from a landing zone?
5.  Which users could reach your whole network with a stolen VPN credential?

<a id="sec_12_8"></a>

## 12.8 Further Reading

- *Solutions Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_ch_12) (Infrastructure and Cloud Architecture): connectivity choices for solutions.
- *Security Architecture Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture) (Network Security Architecture) and [Chapter 12](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture) (Cloud Security Architecture).
- *Cloud and Network Architecture Handbook*, Chapter 11 (Connectivity Patterns) and Chapter 13 (DNS, CDN and Edge): connectivity and edge designs for solutions.
- *Enterprise Architecture Handbook*, [Chapter 14](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy) (Cloud and Platform Strategy), Section 14.2 on landing zones.
- <span data-source="nist-sp-800-207">NIST SP 800-207</span>, *Zero Trust Architecture*: application access by policy.

---

← [11. Wide-Area Networking](ch11-wide-area-networking.md) · [Contents](../../README.md) · [13. Addressing, Naming and Network Standards](ch13-addressing-naming-and-network-standards.md) →
