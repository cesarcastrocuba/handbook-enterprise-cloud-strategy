← [10. Enterprise Network Strategy](ch10-enterprise-network-strategy.md) · [Contents](../../README.md) · [12. Connecting Sites and Clouds](ch12-connecting-sites-and-clouds.md) →

<a id="sec-wide-area-networking"></a>

# 11. Wide-Area Networking

The wide-area network connects the enterprise’s sites to each other, to its hubs and to the clouds. For years it meant private circuits from a carrier, all leading to the data centre. Cloud and SaaS changed the destination of traffic; broadband and cellular links changed the transport; software-defined WAN changed how links are managed; cloud security services changed where traffic is inspected. A WAN decision now shapes cost, resilience and security for a decade. This chapter covers the move from private circuits to internet transport, SD-WAN and local internet breakout. It then treats SASE and security service edge as architecture choices, and covers branch resilience. It closes with the retailer replacing its store network.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A carrier contract for private circuits approaches its end.
> - Sites reach cloud and SaaS slowly because traffic goes through the data centre.
> - Sites lose sales or production when their single link fails.
> - Security asks to inspect internet traffic from every site.
> - The enterprise adds or acquires sites faster than its carrier can connect them.

> [!TIP]
>
> ### Key Takeaway
>
> Most enterprises now run their WAN over internet links managed by SD-WAN, with cellular backup and traffic sent directly to the cloud through inspection services. Private circuits remain for specific needs. The design starts from site types and their tolerance to outages, not from products.

<a id="sec-mpls-to-internet"></a>

## 11.1 From MPLS to Internet Transport

The transport of the WAN has shifted from private carrier networks to the internet. This section explains why and what remains. <a href="#fig-11-1">Figure 11.1</a> orders the transport options from private circuits to cellular.



<a id="fig-11-1"></a>

![Transport options for site links, from private circuits to cellular](../../assets/diagrams/rendered/ch11-transport.png)

*Figure 11.1: Transport options for site links, from private circuits to cellular*



<a id="sec_11_1_1"></a>

### 11.1.1 Private Circuits

**Definition.** Private circuits are WAN links supplied by a carrier on its own network, such as multiprotocol label switching services, with guaranteed performance.

**Purpose.** They give predictable latency, loss and support from one carrier.

**What it includes.** Carrier-managed routing between sites. Classes of service for voice and critical traffic. Service levels for availability and repair. Higher cost per megabit than internet links. Long contracts and installation times. Often a single carrier for all sites in a country.

**Why it is needed.** Private circuits suited a world where all traffic went to the data centre. They remain useful for sites with strict performance needs, but are costly for traffic bound for the internet.

<a id="sec_11_1_2"></a>

### 11.1.2 Internet Transport

**Definition.** Internet transport uses business broadband or fibre internet links as the WAN, with encryption and overlay management.

**Purpose.** It gives much more capacity for the cost and direct access to cloud and SaaS.

**What it includes.** Fibre, cable or digital subscriber lines from local providers. Encrypted tunnels between sites and hubs. Variable performance managed by SD-WAN. Shorter installation times. Choice of providers per site. Service levels weaker than private circuits, compensated by two links.

**Why it is needed.** Internet links have become reliable enough for most sites, especially with two diverse links. They cost a fraction of private circuits per unit of capacity.

<a id="sec_11_1_3"></a>

### 11.1.3 Cellular and Satellite

**Definition.** Cellular and satellite links use mobile networks or satellites as primary or backup transport.

**Purpose.** They connect sites quickly and provide diverse backup paths.

**What it includes.** 4G and 5G routers with business data plans. Use as backup for fixed links or as primary for temporary and small sites. Low-orbit satellite services for remote sites. Data caps and costs per gigabyte. Antenna placement in buildings.

**Why it is needed.** A cellular backup uses a different physical path from fixed links, so it survives a cut cable. It is the cheapest way to make a site resilient.

<a id="sec_11_1_4"></a>

### 11.1.4 Diversity

**Definition.** Link diversity ensures that a site’s links do not share the same failure points, such as the same cable route, exchange or provider.

**Purpose.** It turns two links into real resilience.

**What it includes.** Different providers. Different physical paths and entry points. Different technologies, such as fibre and cellular. Checks of provider networks, since resellers may share the same infrastructure. Records of diversity per site.

**Why it is needed.** Two links from providers that share the same street duct fail together. Diversity must be verified, not assumed.

<a id="sec_11_1_5"></a>

### 11.1.5 Choosing Transport by Site Type

**Definition.** Choosing transport by site type assigns standard link combinations to each kind of site.

**Purpose.** It makes WAN design repeatable and costs predictable.

**What it includes.** Stores: one fibre or broadband link plus cellular backup, or two fixed links in large stores. Warehouses: two diverse fixed links plus cellular. Offices: two fixed links. Hubs: multiple high-capacity links and carrier interconnects. Exceptions for sites without fibre.

**Why it is needed.** Standard combinations make ordering, support and resilience predictable. They also show where the business accepts lower resilience to save cost.

**Example.** In year 0 the retailer’s stores each used one private circuit from one carrier, with no backup. The circuits gave 20 Mbit/s per store, mostly used by traffic to the internet and cloud through the data centre.

> [!WARNING]
>
> ### Common Pitfall
>
> Two links, one duct. The enterprise orders a second link from another provider for each warehouse. A road works crew cuts the shared duct and both links fail. Verify physical diversity when ordering.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the standard transport for stores.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fibre or broadband plus cellular backup | Most stores sell offline for a while and need cloud access | Low cost, good resilience; cellular coverage needed |
> | Two diverse fixed links | Large stores with heavy traffic or poor coverage | Higher resilience and capacity; higher cost |
> | Private circuit plus internet | Strict performance needs or regulation | Predictable; highest cost |

<a id="sec-sd-wan"></a>

## 11.2 SD-WAN

Software-defined WAN manages many links and sites from a central controller. This section describes how it works and what to decide. <a href="#fig-11-2">Figure 11.2</a> shows the controller setting policy and the edge devices steering traffic.



<a id="fig-11-2"></a>

![SD-WAN: a central controller sets policy; edge devices steer traffic across links](../../assets/diagrams/rendered/ch11-sdwan.png)

*Figure 11.2: SD-WAN: a central controller sets policy; edge devices steer traffic across links*



<a id="sec_11_2_1"></a>

### 11.2.1 What SD-WAN Does

**Definition.** SD-WAN is an overlay that builds encrypted tunnels over any transport and steers traffic by application policy from a central controller.

**Purpose.** It makes a mix of cheap links behave like a managed WAN.

**What it includes.** Edge devices or software in each site. Encrypted tunnels across links. Measurement of loss, latency and jitter per link. Steering of each application to the best link. Central policy, configuration and monitoring. Zero-touch provisioning of new sites.

**Why it is needed.** SD-WAN lets the enterprise use internet links without losing control. It also makes adding sites fast, which matters for acquisitions and new stores.

<a id="sec_11_2_2"></a>

### 11.2.2 Application Policies

**Definition.** Application policies define how SD-WAN treats each kind of traffic: which links, which priority and which path.

**Purpose.** They protect critical traffic and use links efficiently.

**What it includes.** Classes such as payment, till, voice, video, business applications, updates and guest. Preferred and fallback links per class. Priority and bandwidth limits. Direct breakout or tunnel to a hub per class. Policies by site type.

**Why it is needed.** Without policies, a software update can starve payment traffic. With them, the network serves business priorities automatically.

<a id="sec_11_2_3"></a>

### 11.2.3 Topology

**Definition.** SD-WAN topology defines which sites connect to which: through hubs, directly to each other, or to the cloud.

**Purpose.** It shapes paths, latency and the role of hubs.

**What it includes.** Hub and spoke: sites connect to regional hubs. Partial mesh: some sites connect directly. Cloud on-ramps: tunnels to SD-WAN gateways in cloud regions. Regional hubs in colocation (<a href="ch12-connecting-sites-and-clouds.md#sec-connecting-sites-clouds">Chapter 12</a>). Traffic between stores is rare in retail, so hub and spoke usually suffices.

**Why it is needed.** Topology decides where traffic flows when it is not sent to the internet. Simple topologies are easier to secure and troubleshoot.

<a id="sec_11_2_4"></a>

### 11.2.4 Managed or Self-Run

**Definition.** The SD-WAN operating choice decides whether the enterprise runs SD-WAN itself, buys it as a managed service, or mixes both.

**Purpose.** It matches the operating model to skills and scale.

**What it includes.** Self-run: the enterprise buys the platform and operates it. Co-managed: a provider runs the platform, the enterprise sets policy. Fully managed: the provider delivers the WAN as a service. <a href="ch14-network-sourcing-and-wireless.md#sec-network-sourcing-wireless">Chapter 14</a> covers managed network services.

**Why it is needed.** Self-run gives control and lower cost at scale but needs skills. Managed services suit enterprises with small network teams, but must leave the enterprise able to set policy and see performance.

<a id="sec_11_2_5"></a>

### 11.2.5 Choosing an SD-WAN Platform

**Definition.** Choosing an SD-WAN platform selects the product and supplier for the overlay, its devices and its controller.

**Purpose.** It sets a dependency that lasts as long as the devices.

**What it includes.** Support for the enterprise’s transports and site types. Integration with security service edge services. Cloud on-ramp support for the enterprise’s providers. Management and automation interfaces. Device lifecycle and licensing. The table lists main products.

<a id="tbl-11-1"></a>



Table 11.1: Market examples of SD-WAN platforms (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| SD-WAN platforms | <span data-product="cisco-catalyst-sd-wan">Cisco Catalyst SD-WAN</span>, <span data-product="fortinet-secure-sd-wan">Fortinet Secure SD-WAN</span>, <span data-product="hpe-aruba-edgeconnect">HPE Networking EdgeConnect</span>, <span data-product="prisma-sd-wan">Prisma SD-WAN</span>, <span data-product="velocloud-sd-wan">VeloCloud SD-WAN</span> | Integrated security, cloud on-ramps, management and licensing |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** SD-WAN platforms differ less in basic function than in security integration, management and commercial terms. The choice is often tied to the security service edge decision.

**Example.** The retailer’s new WAN used SD-WAN devices in all stores, warehouses and offices. Hubs sat in the colocation site, with SD-WAN gateways in both cloud regions. The managed service provider operated it; the retailer’s network team owned the policies.

> [!WARNING]
>
> ### Common Pitfall
>
> Policies left at defaults. The enterprise deploys SD-WAN with the vendor’s default application classes. Till traffic is classed as generic web and competes with video. Define policies from the enterprise’s own traffic classes before rollout.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to operate SD-WAN.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Self-run | Large estate, strong network team | Control and lower cost; needs skills and tools |
> | Co-managed | Medium team that wants to own policy | Shared work; clear responsibilities needed |
> | Fully managed | Small team, many sites | Least internal work; less control and visibility |

<a id="sec-local-internet-breakout"></a>

## 11.3 Local Internet Breakout

Local breakout sends internet and SaaS traffic from each site directly to the internet. This section covers how to do it safely. <a href="#fig-11-3">Figure 11.3</a> compares the store’s traffic paths before and after local breakout.



<a id="fig-11-3"></a>

![Traffic paths from a store: before and after local breakout](../../assets/diagrams/rendered/ch11-breakout.png)

*Figure 11.3: Traffic paths from a store: before and after local breakout*



<a id="sec_11_3_1"></a>

### 11.3.1 Why Local Breakout

**Definition.** Local breakout lets sites send internet-bound traffic directly from the site rather than through a central data centre.

**Purpose.** It shortens paths to cloud and SaaS, and removes load from central links.

**What it includes.** Traffic to SaaS and cloud services goes out at the site. Central internet links no longer carry all sites’ traffic. Latency to cloud services drops. Central firewalls and proxies are replaced by cloud inspection or site firewalls.

**Why it is needed.** Sending SaaS traffic through a data centre adds latency and cost, and creates a bottleneck. As SaaS and cloud become the main destinations, breakout becomes necessary.

<a id="sec_11_3_2"></a>

### 11.3.2 Inspecting Breakout Traffic

**Definition.** Inspecting breakout traffic applies security controls to internet traffic leaving sites, at the site or in a cloud service.

**Purpose.** It keeps protection when traffic no longer passes central firewalls.

**What it includes.** Cloud security services reached through tunnels from each site. Or firewalls in each site, with central policy. Web filtering, malware inspection and data loss controls. Inspection of encrypted traffic where policy allows. Logs sent centrally. Controls set by security ([Chapter 11 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture)).

**Why it is needed.** Breakout without inspection opens every site to the internet. Cloud inspection services give consistent controls without a firewall in every store.

<a id="sec_11_3_3"></a>

### 11.3.3 Which Traffic Breaks Out

**Definition.** Breakout policy decides which traffic leaves at the site and which still goes to a hub.

**Purpose.** It balances performance with control and compliance.

**What it includes.** SaaS and cloud traffic through inspection: break out. Trusted, high-volume services such as collaboration and updates: break out with lighter inspection, where policy allows. Payment and regulated traffic: to specified destinations or hubs. Guest traffic: direct, isolated.

**Why it is needed.** Not all traffic should follow the same path. A clear policy per class keeps the network simple while meeting rules.

<a id="sec_11_3_4"></a>

### 11.3.4 Payment and Regulated Traffic

**Definition.** Payment and regulated traffic has specific rules for paths, encryption and segmentation, such as those of the payment card industry.

**Purpose.** It keeps the card data environment and similar scopes controlled.

**What it includes.** Separate segments for payment terminals. Encryption from terminal to processor. Paths to payment processors defined and documented. Scope reduction by point-to-point encryption. Compliance evidence for audits. The *Security Architecture Handbook*, [Section 11.6](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-worked-example), covers the payment case.

**Why it is needed.** Breakout changes payment paths. Designing them with security and compliance avoids widening audit scope to the whole store network.

<a id="sec_11_3_5"></a>

### 11.3.5 Measuring the Effect

**Definition.** Measuring the effect of breakout compares latency, capacity and user experience before and after.

**Purpose.** It confirms the benefit and finds problems.

**What it includes.** Latency from sites to key SaaS and cloud services. Use of central internet links. Application response times. Incidents and complaints. Costs of central internet and inspection.

**Why it is needed.** Measurements justify the change and reveal sites or services that need different treatment.

**Example.** Before breakout, the retailer’s store traffic to its collaboration suite travelled to the data centre and back out, adding about 40 ms. Central internet links ran at 90 % in peak hours.

> [!WARNING]
>
> ### Common Pitfall
>
> Breakout of payment traffic. The new WAN breaks out all store traffic locally, including payment terminals, which the auditor had scoped as isolated. The audit scope expands to every store network. Design payment paths with security before rollout.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where breakout traffic is inspected.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Cloud security service | Many small sites, mostly SaaS traffic | Consistent controls without site firewalls; subscription per user or site |
> | Firewall in each site | Sites need local control or have poor internet | Local enforcement; many devices to manage |
> | Regional hubs | Few large sites and strict central control | Familiar; longer paths |

<a id="sec-sase-sse-choices"></a>

## 11.4 SASE and Security Service Edge as Architecture Choices

SASE and security service edge combine network and security services delivered from the cloud. This section treats them as architecture choices, not products. <a href="#fig-11-4">Figure 11.4</a> shows SD-WAN joined with security functions delivered from the cloud.



<a id="fig-11-4"></a>

![SASE combines SD-WAN with security service edge functions delivered from the cloud](../../assets/diagrams/rendered/ch11-sase.png)

*Figure 11.4: SASE combines SD-WAN with security service edge functions delivered from the cloud*



<a id="sec_11_4_1"></a>

### 11.4.1 What SASE and SSE Are

**Definition.** Secure access service edge combines WAN connectivity and security services in a cloud-delivered architecture; security service edge is its security part alone.

**Purpose.** They deliver consistent access and protection to users and sites wherever they are.

**What it includes.** Security service edge: secure web gateway, cloud access security broker, zero trust network access, and often firewall as a service and data loss prevention. SASE: those services plus SD-WAN under one policy and often one vendor. Points of presence in many regions. Policies based on identity and device state.

**Why it is needed.** Users and sites no longer sit behind one perimeter. Delivering security from the cloud follows them. The architecture can be built from one vendor or several.

<a id="sec_11_4_2"></a>

### 11.4.2 Single Vendor or Best of Breed

**Definition.** The vendor choice for SASE decides whether SD-WAN and security service edge come from one vendor or from separate vendors.

**Purpose.** It balances integration against choice.

**What it includes.** Single vendor: one policy, one console, simpler operations, deeper dependence. Two vendors: SD-WAN from one, security service edge from another, integrated by tunnels and policy. Existing investments and contracts. Market maturity of each vendor’s parts.

**Why it is needed.** Single-vendor SASE simplifies operations, but ties network and security to one supplier. Two vendors keep options but need integration work. Both are valid; the choice should be deliberate.

<a id="sec_11_4_3"></a>

### 11.4.3 Zero Trust Network Access

**Definition.** Zero trust network access grants users access to specific applications, not to networks, after verifying identity and device.

**Purpose.** It replaces broad VPN access with least-privilege access.

**What it includes.** Agents on managed devices or browser-based access. Policies per application. Connectors near private applications. Logging of each access. Gradual replacement of remote access VPNs. The *Cloud and Network Architecture Handbook* covers VPN and zero trust access designs.

**Why it is needed.** VPNs give users the whole network once connected, which attackers exploit. Zero trust access limits each user to what they need.

<a id="sec_11_4_4"></a>

### 11.4.4 Points of Presence and Sovereignty

**Definition.** Points of presence are the provider’s locations where user and site traffic is inspected.

**Purpose.** Their location affects latency and where data is processed.

**What it includes.** Points of presence near the enterprise’s sites and users. Countries where traffic and logs are processed and stored. Options for local processing. Contract terms for data location (<a href="ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a>). Sovereignty assessment (<a href="ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-regulation-residency">Chapter 17</a>).

**Why it is needed.** Inspection means decrypting traffic in the provider’s location. The enterprise must know where that happens and under which law.

<a id="sec_11_4_5"></a>

### 11.4.5 Adoption Path

**Definition.** The adoption path sequences the move to SASE or security service edge.

**Purpose.** It delivers benefits early and limits risk.

**What it includes.** Start with secure web gateway for breakout traffic. Add zero trust access for remote users and partners. Add SaaS controls. Integrate SD-WAN sites. Retire VPNs and central proxies. Measure at each step.

**Why it is needed.** Big-bang moves to SASE disrupt users and sites at once. A path by function and user group spreads the change.

<a id="tbl-11-2"></a>



Table 11.2: Market examples of security service edge and SASE platforms (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Security service edge and SASE platforms | <span data-product="cloudflare-one">Cloudflare One</span>, <span data-product="netskope-one">Netskope One</span>, <span data-product="prisma-sase">Prisma SASE</span>, <span data-product="zscaler-zero-trust-exchange">Zscaler Zero Trust Exchange</span> | Breadth of functions, own SD-WAN or partner, points of presence, data location options |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The retailer chose two vendors: SD-WAN from its managed service provider’s platform and security service edge from another vendor, to keep network and security sourcing separate.

> [!WARNING]
>
> ### Common Pitfall
>
> One vendor by default. The enterprise buys SASE from its firewall vendor because it was in the renewal. Later it finds the vendor’s points of presence lack two of its countries. Assess coverage, functions and data location before choosing.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide whether to source SD-WAN and security service edge together.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Single SASE vendor | Small teams, wish for one policy and console | Simpler operations; deep dependence |
> | Separate SD-WAN and SSE vendors | Existing investments or wish to keep options | Choice and leverage; integration effort |
> | SSE only, keep private WAN | WAN contracts are long and stable | Security benefits now; network change later |

<a id="sec-branch-resilience"></a>

## 11.5 Branch Resilience and Offline Operation

Sites must keep working when their links fail. This section covers resilience for branches and stores. <a href="#fig-11-5">Figure 11.5</a> stacks the layers of branch resilience, from links to offline applications.



<a id="fig-11-5"></a>

![Layers of branch resilience, from links to offline applications](../../assets/diagrams/rendered/ch11-resil.png)

*Figure 11.5: Layers of branch resilience, from links to offline applications*



<a id="sec_11_5_1"></a>

### 11.5.1 Link and Device Redundancy

**Definition.** Link and device redundancy provides more than one link and, where needed, more than one network device per site.

**Purpose.** It keeps sites connected when a component fails.

**What it includes.** Two links with automatic failover by SD-WAN. Second edge device for large sites. Cellular router with its own power supply. Spares and fast replacement for single-device sites.

**Why it is needed.** Most site outages come from a single link or device. Redundancy at the cheapest point, usually a cellular backup, removes most of them.

<a id="sec_11_5_2"></a>

### 11.5.2 Power and Environment

**Definition.** Power for network equipment keeps links and switches running during local power failures.

**Purpose.** It lets offline functions and backup links work.

**What it includes.** Uninterruptible power supplies for routers, switches and access points. Runtime matched to the site’s tolerance. Monitoring of batteries. Environmental protection in cabinets.

**Why it is needed.** A store whose switch lacks backup power loses tills powered over Ethernet, even if each till has a battery.

<a id="sec_11_5_3"></a>

### 11.5.3 Offline Operation

**Definition.** Offline operation is the ability of site applications to keep critical functions running without the WAN.

**Purpose.** It turns network failures into degraded service rather than outages.

**What it includes.** Local processing for tills and payment, with store-and-forward. Local reference data with enough horizon (<a href="ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-stores-workplace">Chapter 8</a>). Defined limits, such as offline card payment floor limits. Synchronization and reconciliation on reconnection. Tests of offline mode.

**Why it is needed.** No network is perfect. Applications that work offline protect sales when every network measure fails.

<a id="sec_11_5_4"></a>

### 11.5.4 Monitoring and Response

**Definition.** Monitoring and response detect site link problems and restore service.

**Purpose.** It shortens outages and informs the business.

**What it includes.** SD-WAN telemetry of link health. Alerts on failover and degraded links. Carrier tickets opened automatically. Site staff notified. Reports of outages by site and carrier.

**Why it is needed.** A site running on backup may not notice. Monitoring ensures the primary link is fixed before the backup fails too.

<a id="sec_11_5_5"></a>

### 11.5.5 Testing Resilience

**Definition.** Testing resilience deliberately fails links and devices to check failover and offline modes.

**Purpose.** It proves that resilience works when needed.

**What it includes.** Scheduled link failover tests per site type. Offline mode tests during quiet hours. Tests after changes. Records of results. Fixes tracked to closure.

**Why it is needed.** Untested failover often fails: wrong routes, missing configuration, expired cellular plans. Regular tests find these before a real outage does.

**Example.** In year 0 the retailer’s stores had no backup links. A carrier outage of five hours in one country stopped card payments in 31 stores, because offline card limits were set to zero.

> [!WARNING]
>
> ### Common Pitfall
>
> Backup that was never tested. Cellular routers are installed in all stores. A year later a fibre cut shows that half the SIM plans were cancelled for non-use. Test failover monthly and monitor backup links.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the resilience level for store WAN connectivity.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fixed link plus cellular, offline mode | Stores sell offline for a few hours | Good resilience at low cost |
> | Two fixed links, cellular, offline mode | Large stores with high revenue per hour | Highest resilience; higher cost |
> | Single link, offline mode only | Small stores with low revenue | Lowest cost; outages handled by offline mode |

<a id="sec-replacing-store-mpls"></a>

## 11.6 Worked Example — Replacing the Store MPLS Network

**Context and constraints.** In year 0 the retailer’s 180 own stores used private circuits from one carrier per country, at 20 Mbit/s, without backup; the 40 acquired stores had separate contracts ending in year 1. The main contract ended at the end of year 2, with an early exit fee of about 1.2 million euros. Store traffic went through the data centre, which would close in month 30. Stores had to sell for 2 hours without the network.

**Approach.** The network lead designed a standard store WAN with security and store operations. Payment paths were designed with the deputy CISO and the payment card compliance lead.

<a id="tbl-11-3"></a>



Table 11.3: The retailer’s standard store WAN

| Element | Standard |
|:---|:---|
| Transport | Fibre or broadband (100-500 Mbit/s) plus 5G cellular backup; two fixed links in the 12 largest stores |
| Overlay | SD-WAN, co-managed: provider runs platform, retailer owns policy |
| Breakout | Local, through security service edge for web and SaaS; payment to processors by defined paths |
| Hubs | Colocation hubs, two metros by month 24 (<a href="ch12-connecting-sites-and-clouds.md#sec-connecting-sites-clouds">Chapter 12</a>), and SD-WAN gateways in two cloud regions |
| Resilience | Network equipment on UPS; offline card limits set per country; monthly failover tests |



**Rollout.** The 40 acquired stores moved first in year 1, then 60 stores early for wave 3 (Chapter 10), then refurbished stores. The remaining stores moved in the last four months of year 2. <a href="#fig-11-6">Figure 11.6</a> follows the phased rollout and the failure found in the first stores.



<a id="fig-11-6"></a>

![Replacing the store network: phased rollout and the failure found in the first stores. Dashed arrows: the failure path and its fix](../../assets/diagrams/rendered/ch11-wan.png)

*Figure 11.6: Replacing the store network: phased rollout and the failure found in the first stores. Dashed arrows: the failure path and its fix*



**Failure scenario.** In the first stores, the failover test showed that cellular routers in back rooms had too little signal in 9 of 40 stores. Backup would have failed in those stores. The fix added external antennas and a signal survey to the site checklist; it cost about 600 euros per affected store.

**Outcome.** All 220 stores used the new WAN by the end of year 2, with no early exit fee. Capacity per store rose from 20 Mbit/s to between 100 and 500 Mbit/s, and latency to the collaboration suite fell by about 40 ms. The store WAN cost fell from about 4.1 to about 2.9 million euros a year. Over the following year, stores lost card payments only once, for 20 minutes, when a regional cellular outage coincided with a fibre cut.

> [!NOTE]
>
> ### Review Checklist — Wide-Area Networking
>
> - □ Transport is standard per site type, with verified diversity.
> - □ Every site has a backup path, usually cellular, tested monthly.
> - □ SD-WAN policies are defined from the enterprise’s traffic classes.
> - □ Breakout traffic is inspected, at the site or in a cloud service.
> - □ Payment paths are designed with security and compliance before rollout.
> - □ The choice of SASE or separate vendors is deliberate and recorded.
> - □ Points of presence and data processing locations are known.
> - □ Network equipment has backup power, and critical applications have offline modes.
> - □ Rollout is phased by contract dates and migration needs.

*Developed as a case:* [A new WAN for 220 stores, two colocation hubs and addresses that no longer overlap](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/store-network/index.html).

<a id="sec_11_7"></a>

## 11.7 Chapter Review

<a id="sec_11_7_1"></a>

### 11.7.1 Key Takeaways

- Internet transport with SD-WAN and cellular backup now serves most sites; private circuits remain for specific needs.
- Link diversity must be verified, not assumed.
- SD-WAN policies protect critical traffic; topology stays simple.
- Local breakout shortens paths to cloud and SaaS and needs inspection.
- SASE and security service edge are architecture choices: one vendor or two, with known points of presence.
- Branch resilience combines diverse links, backup power and offline operation, all tested.

<a id="sec_11_7_2"></a>

### 11.7.2 Review Questions

1.  How much of your site traffic goes to the internet and SaaS, and by which path?
2.  Which of your sites have a backup link, and when was it last tested?
3.  Who defines your SD-WAN application policies, the vendor or you?
4.  Where is your breakout traffic inspected, and under which country’s law?
5.  How long can each site type operate without its network?

<a id="sec_11_8"></a>

## 11.8 Further Reading

- *Security Architecture Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture) (Network Security Architecture): Section 11.5 on egress control and inspection, Section 11.6 on the cardholder data environment.
- <span data-source="nist-sp-800-207">NIST SP 800-207</span>, *Zero Trust Architecture*.
- <span data-source="nist-sp-800-215">NIST SP 800-215</span>, *Guide to a Secure Enterprise Network Landscape*: SD-WAN and cloud-delivered security.

---

← [10. Enterprise Network Strategy](ch10-enterprise-network-strategy.md) · [Contents](../../README.md) · [12. Connecting Sites and Clouds](ch12-connecting-sites-and-clouds.md) →
