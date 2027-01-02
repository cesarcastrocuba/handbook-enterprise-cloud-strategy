← [19. Infrastructure Resilience Strategy](ch19-infrastructure-resilience-strategy.md) · [Contents](../../README.md) · [21. Sustainable Infrastructure](ch21-sustainable-infrastructure.md) →

<a id="sec-infrastructure-standards-lifecycle"></a>

# 20. Infrastructure Standards and Lifecycle

An estate of thousands of servers, devices and services stays manageable only if built from a few standard parts with known lives. Without standards, every team picks its own operating system, image, monitoring agent and hardware, and each choice brings its own patches, skills and failures. Without lifecycle management, parts quietly pass the end of support and become security and reliability risks. This chapter covers the infrastructure standards catalogue, operating systems and base images, and hardware standards and refresh. It then covers telemetry and management standards, and end of life and obsolescence. It closes with the retailer reducing its server base images from seventeen to four.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The estate runs many versions of operating systems, databases and agents.
> - Audits find servers and devices past their end of support.
> - Teams cannot tell which technologies are allowed for new work.
> - Security patching takes weeks because every image is different.
> - Vendors announce end of support for products the estate depends on.

> [!TIP]
>
> ### Key Takeaway
>
> A standards catalogue states which infrastructure technologies are allowed, preferred, contained or retired, each with an owner and dates. Base images and agents are few, built centrally and rebuilt often. Hardware and software follow refresh plans tied to the placement and migration plans. End of life is tracked from the inventory, and every retirement has a date.

<a id="sec-standards-catalogue"></a>

## 20.1 The Infrastructure Standards Catalogue

The catalogue lists the technologies the estate may use. This section describes its structure and governance. <a href="#fig-20-1">Figure 20.1</a> shows the lifecycle states of a standard in the catalogue.



<a id="fig-20-1"></a>

![Lifecycle states in the standards catalogue](../../assets/diagrams/rendered/ch20-cat.png)

*Figure 20.1: Lifecycle states in the standards catalogue*



<a id="sec_20_1_1"></a>

### 20.1.1 Purpose and Scope

**Definition.** The infrastructure standards catalogue is the list of approved infrastructure technologies, with their lifecycle state, owner and dates.

**Purpose.** It tells teams what to use and tells the enterprise what it runs.

**What it includes.** Categories: operating systems, hypervisors, container platforms, databases, storage, network equipment, security agents, monitoring, backup, edge kits, workplace devices. Products and versions. Lifecycle state. Owner. Support dates. Links to reference designs. The *Enterprise Architecture Handbook*, [Chapter 13](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards), describes the technology reference model behind it.

**Why it is needed.** Without a catalogue, standards live in people’s heads and change with each project. A published catalogue makes them visible and enforceable.

<a id="sec_20_1_2"></a>

### 20.1.2 Lifecycle States

**Definition.** Lifecycle states classify each technology as emerging, preferred, allowed, contained or retired.

**Purpose.** They guide new use and plan removals.

**What it includes.** Emerging: in trial, no production use without approval. Preferred: the default for new work. Allowed: acceptable with a reason. Contained: existing use continues, no new use. Retired: to be removed by a date. Transitions decided by the design authority.

**Why it is needed.** States make direction clear. A team that sees “contained” knows not to start new work on that product, even if it still runs.

<a id="sec_20_1_3"></a>

### 20.1.3 Ownership

**Definition.** Each catalogue entry has an owner responsible for its versions, patches, documentation and lifecycle.

**Purpose.** It ensures someone keeps each standard current.

**What it includes.** Technology owners in platform teams. Duties: track vendor roadmaps, approve versions, publish guidance, plan retirements. Reviews at least yearly.

**Why it is needed.** Standards without owners go stale: approved versions fall out of support and nobody notices.

<a id="sec_20_1_4"></a>

### 20.1.4 Limits on Variety

**Definition.** Limits on variety set the maximum number of products and versions per category.

**Purpose.** They keep skills, patching and support manageable.

**What it includes.** Targets such as two database engines for transactional use, one hypervisor, two Linux distributions, two versions of each in production. Exceptions with expiry. Reports of variety against targets.

**Why it is needed.** Each additional product or version adds work for every patch and incident. Limits force consolidation.

<a id="sec_20_1_5"></a>

### 20.1.5 Enforcement

**Definition.** Enforcement makes the catalogue binding through automation and review.

**Purpose.** It turns the catalogue from advice into practice.

**What it includes.** Landing zone policies that allow only approved images and services (Chapter 16). Pipeline checks. Design authority review for exceptions. Reports of non-standard use from the inventory (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>).

**Why it is needed.** Catalogues that rely on goodwill are ignored under deadline pressure. Automated checks keep them real.

**Example.** In year 0 the retailer’s estate used nine database products in 23 versions ([Chapter 13 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards)). The catalogue set a target of six products and eleven versions within three years.

> [!WARNING]
>
> ### Common Pitfall
>
> Catalogue without dates. Products are listed as approved, with no end dates. Years later, half the approved versions are out of support. Record support dates and review entries yearly.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how strictly the catalogue is enforced for new work.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Automated enforcement in landing zones and pipelines | Mature automation | Consistent; exceptions must be fast |
> | Design review only | Early maturity | Flexible; drift likely |
> | Advisory | Small estates | Low effort; little effect |

<a id="sec-operating-systems-base-images"></a>

## 20.2 Operating Systems and Base Images

Operating systems and base images are the foundation of every server and container. This section covers standards for them. <a href="#fig-20-2">Figure 20.2</a> shows a few base images built centrally and rebuilt often.



<a id="fig-20-2"></a>

![A base image pipeline: few images, built centrally, rebuilt often](../../assets/diagrams/rendered/ch20-images.png)

*Figure 20.2: A base image pipeline: few images, built centrally, rebuilt often*



<a id="sec_20_2_1"></a>

### 20.2.1 Operating System Standards

**Definition.** Operating system standards specify which operating systems and versions may run servers, containers and edge nodes.

**Purpose.** They limit variety and align with vendor support.

**What it includes.** One or two Linux distributions with long-term support. One Windows Server version family where needed. Support dates and upgrade paths. Subscription and licensing models. Edge-specific minimal systems.

**Why it is needed.** Each operating system brings its own patching, tools and skills. Two well-run distributions are safer than six poorly run ones.

<a id="sec_20_2_2"></a>

### 20.2.2 Base Images

**Definition.** A base image is a standard, hardened image from which servers or containers are built.

**Purpose.** It gives every workload a secure, consistent starting point.

**What it includes.** Images per operating system and role. Hardening to a baseline. Agents for security, monitoring and management included. Scanning for vulnerabilities. Signing and publishing to a registry. Rebuilt on a schedule and on critical patches.

**Why it is needed.** Teams building their own images produce hundreds of variants, each patched differently. A few central images make patching one job.

<a id="sec_20_2_3"></a>

### 20.2.3 Minimal and Hardened Container Images

**Definition.** Minimal container images include only the packages an application needs, reducing the attack surface and vulnerability count.

**Purpose.** They lower patching effort and risk for containers.

**What it includes.** Distroless and minimal images. Hardened images maintained by vendors with fast vulnerability fixes. Software bills of materials. Signing. Choice between building in house and subscribing. The table lists kinds.

<a id="tbl-20-1"></a>



Table 20.1: Market examples of operating systems and base images (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Enterprise Linux distributions | <span data-product="debian">Debian</span>, <span data-product="rhel">Red Hat Enterprise Linux</span>, <span data-product="sles">SUSE Linux Enterprise Server</span>, <span data-product="ubuntu">Ubuntu</span> | Support length, subscription model, ecosystem certification |
| Hardened and minimal container images | <span data-product="chainguard-containers">Chainguard Containers</span>, <span data-product="docker-hardened-images">Docker Hardened Images</span>, <span data-product="red-hat-hardened-images">Red Hat Hardened Images</span> | Base distribution, update speed, licence and price |
| Open-source minimal images | <span data-product="distroless">Distroless</span> | Community-maintained minimal runtimes |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** Minimal images can cut known vulnerabilities by an order of magnitude. Vendor-maintained ones shift patch work to the vendor, at a price.

<a id="sec_20_2_4"></a>

### 20.2.4 Rebuild and Redeploy

**Definition.** Rebuild and redeploy replaces running servers and containers with new ones built from current images, instead of patching in place.

**Purpose.** It keeps the estate current and consistent.

**What it includes.** Image rebuilds weekly and on critical patches. Redeployment of cloud workloads within a set window, such as 14 days. Immutable infrastructure for most workloads. Patching in place only for long-lived systems that cannot be redeployed.

**Why it is needed.** Patching in place lets servers drift from their images. Rebuilding keeps them identical and makes drift impossible.

<a id="sec_20_2_5"></a>

### 20.2.5 Edge and Workplace Images

**Definition.** Edge and workplace images apply image standards to store nodes, handhelds and laptops.

**Purpose.** They extend consistency to the edge.

**What it includes.** Store node images managed by the fleet platform (<a href="ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-stores-workplace">Chapter 8</a>). Device images and configuration profiles managed by endpoint management. Update rings. Rollback images.

**Why it is needed.** Edge devices are often the least patched part of the estate. Standard images and rings make updates routine.

**Example.** In year 0 the retailer had 17 server base images and 41 container base images in use ([Chapter 13 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security)). Cloud workloads were patched in place, some not for months.

> [!WARNING]
>
> ### Common Pitfall
>
> Images built by each team. Every team maintains its own base image. A critical vulnerability needs 41 rebuilds by 41 teams, and some never happen. Build images centrally and let teams extend them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the source of container base images.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Build in house from a minimal distribution | Strong platform team | Control; patch work in house |
> | Subscribe to vendor-hardened images | Limited capacity, many images | Fast fixes; cost and vendor dependence |
> | Mix: vendor images for runtimes, in house for special cases | Most enterprises | Balanced; two sources to govern |

<a id="sec-hardware-standards-refresh"></a>

## 20.3 Hardware Standards and Refresh

Hardware remains in colocation, edge sites and the workplace. This section covers its standards and refresh. <a href="#fig-20-3">Figure 20.3</a> aligns hardware refresh with the placement and migration plans.



<a id="fig-20-3"></a>

![Hardware refresh aligned with placement and migration plans](../../assets/diagrams/rendered/ch20-hw.png)

*Figure 20.3: Hardware refresh aligned with placement and migration plans*



<a id="sec_20_3_1"></a>

### 20.3.1 Hardware Standards

**Definition.** Hardware standards specify approved models for servers, storage, network equipment, edge nodes and devices.

**Purpose.** They simplify support, spares and automation.

**What it includes.** Approved models per role. Configurations by size. Vendor support terms. Energy efficiency criteria. Firmware baselines. Lifecycle dates.

**Why it is needed.** Mixed hardware multiplies spares, firmware and support contracts. Standards keep them few.

<a id="sec_20_3_2"></a>

### 20.3.2 Refresh Cycles

**Definition.** Refresh cycles set the expected life of each hardware type before replacement.

**Purpose.** They plan replacement before failures and support ends.

**What it includes.** Servers and storage: five to seven years. Network equipment: seven to ten years. Edge nodes: five to seven years. Laptops: four to five years; handhelds five ([Chapter 23 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainable-responsible-ea)). Adjusted for failure rates and support dates.

**Why it is needed.** Refreshing too early wastes money and raises emissions; too late raises failures and security risk. Cycles based on evidence balance both.

<a id="sec_20_3_3"></a>

### 20.3.3 Aligning Refresh with Placement

**Definition.** Aligning refresh with placement replaces hardware only for workloads that will stay where they are.

**Purpose.** It avoids buying hardware for workloads about to move.

**What it includes.** Placement plan per workload (<a href="ch05-workload-placement-strategy.md#sec-workload-placement">Chapter 5</a>). Hardware due for refresh mapped to workloads. Extended support or temporary measures for workloads leaving soon. Purchases only for what stays.

**Why it is needed.** Many enterprises buy servers for applications that migrate a year later. Alignment saves that money.

<a id="sec_20_3_4"></a>

### 20.3.4 Extending Life Safely

**Definition.** Extending life safely keeps hardware longer than its standard cycle when support and risk allow.

**Purpose.** It reduces costs and emissions.

**What it includes.** Third-party support contracts. Spare pools from retired hardware. Monitoring of failure rates. Limits for security: no extension past firmware security support. <a href="ch21-sustainable-infrastructure.md#sec-sustainable-infrastructure">Chapter 21</a> covers circularity.

**Why it is needed.** Hardware often runs well beyond its accounting life. Extending life where safe is one of the cheapest ways to cut costs and emissions.

<a id="sec_20_3_5"></a>

### 20.3.5 Procurement

**Definition.** Hardware procurement buys standard hardware on terms that support the lifecycle.

**Purpose.** It secures prices, support and sustainability commitments.

**What it includes.** Framework agreements for standard models. Support terms matched to cycles. Take-back and recycling commitments. Lead times and stock. Leasing or hardware-as-a-service as alternatives.

**Why it is needed.** Procurement that buys the cheapest model each time breaks standards. Frameworks keep them.

**Example.** The retailer’s store server refresh was replaced by the standard store kit (<a href="ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-stores-workplace">Chapter 8</a>). Its colocation hardware was refreshed once, for the systems staying after year 3.

> [!WARNING]
>
> ### Common Pitfall
>
> Refresh by budget cycle. Every year the remaining budget buys new servers, wherever the oldest ones sit. Some go into the data centre that closes next year. Drive refresh from the placement plan.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to handle servers past their standard life that host workloads leaving within a year.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Extend with third-party support | Workloads leave soon, risk acceptable | Low cost; support quality varies |
> | Replace with temporary capacity | Failure risk is high | Safe; short-lived spend |
> | Accelerate migration | Migration capacity exists | Avoids spend; programme pressure |

<a id="sec-telemetry-management-standards"></a>

## 20.4 Telemetry and Management Standards

Common telemetry and management tools let the estate be operated as one. This section covers their standards. <a href="#fig-20-4">Figure 20.4</a> shows standard agents and formats feeding common tools.



<a id="fig-20-4"></a>

![Standard agents and formats feed common tools](../../assets/diagrams/rendered/ch20-tele.png)

*Figure 20.4: Standard agents and formats feed common tools*



<a id="sec_20_4_1"></a>

### 20.4.1 Agents and Collectors

**Definition.** Agents and collectors are the software components on servers, nodes and devices that gather telemetry and apply management.

**Purpose.** They make every system observable and manageable.

**What it includes.** A standard set: security, monitoring, configuration, backup. Included in base images. Versions managed centrally. Resource limits. Avoidance of duplicate agents doing the same job.

**Why it is needed.** Each additional agent costs resources, licences and patching. Many estates run five agents per server where two would do.

<a id="sec_20_4_2"></a>

### 20.4.2 Open Telemetry Formats

**Definition.** Open telemetry formats are vendor-neutral standards for metrics, logs and traces, such as <span data-source="opentelemetry-specification">OpenTelemetry</span>.

**Purpose.** They keep telemetry portable between tools.

**What it includes.** Instrumentation and collectors using open standards. Export to one or more back ends. Common naming and attributes. Freedom to change tools without re-instrumenting.

**Why it is needed.** Telemetry tied to one vendor’s agent makes changing tools expensive. Open formats keep options open.

<a id="sec_20_4_3"></a>

### 20.4.3 Management Interfaces

**Definition.** Management interfaces are the APIs and protocols through which infrastructure is configured and controlled.

**Purpose.** They make automation possible across the estate.

**What it includes.** Cloud APIs. Network device APIs and models. Out-of-band management for hardware. Standards for remote access to systems. Requirements in procurement for automatable interfaces.

**Why it is needed.** Equipment that can only be managed through a graphical console cannot be automated. Procurement should require APIs.

<a id="sec_20_4_4"></a>

### 20.4.4 Naming and Tagging

**Definition.** Naming and tagging standards identify systems and resources consistently across tools.

**Purpose.** They let telemetry, inventory and costs be joined.

**What it includes.** Mandatory tags: application, owner, environment, cost centre, tier, data classification. Consistent hostnames. Tags propagated to telemetry. Enforced in landing zones (<a href="ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">Chapter 16</a>).

**Why it is needed.** Telemetry without consistent tags cannot be grouped by application or service. Tagging makes dashboards meaningful.

<a id="sec_20_4_5"></a>

### 20.4.5 Retention and Cost of Telemetry

**Definition.** Telemetry retention sets how long metrics, logs and traces are kept, at which level of detail.

**Purpose.** It balances investigation needs, compliance and cost.

**What it includes.** Retention by data type and tier. Sampling and aggregation. Archive tiers for compliance logs. Cost per gigabyte ingested and stored. Reviews of noisy sources.

**Why it is needed.** Telemetry costs can rival the infrastructure they observe. Retention standards keep them proportional.

**Example.** The retailer’s servers ran up to six agents in year 0. The standard set was cut to three, with telemetry in open formats.

> [!WARNING]
>
> ### Common Pitfall
>
> Agent sprawl. Each tool purchase adds an agent to every server. Servers spend a tenth of their CPU on agents. Review agents yearly and remove duplicates.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how telemetry is collected across the estate.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Open-standard collectors to chosen back ends | Several tools or likely changes | Portable; integration work |
> | Single vendor’s agents | One observability platform | Simple; tied to the vendor |
> | Provider-native tools per cloud | Single cloud, simple needs | Cheap; fragmented across places |

<a id="sec-end-of-life-obsolescence"></a>

## 20.5 End of Life and Obsolescence

Every technology reaches its end. This section covers how to manage end of life. <a href="#fig-20-5">Figure 20.5</a> shows end of life tracked, planned and acted on before the date.



<a id="fig-20-5"></a>

![Managing end of life: track, plan, act before the date](../../assets/diagrams/rendered/ch20-eol.png)

*Figure 20.5: Managing end of life: track, plan, act before the date*



<a id="sec_20_5_1"></a>

### 20.5.1 Tracking Support Dates

**Definition.** Tracking support dates records the end of mainstream and extended support for every product and version in the estate.

**Purpose.** It gives early warning of obsolescence.

**What it includes.** Vendor support dates linked to catalogue entries. Inventory counts per version (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>). Reports of systems by months to end of support. Feeds from vendors where available.

**Why it is needed.** Support dates are public, but nobody looks until an audit finds systems already past them.

<a id="sec_20_5_2"></a>

### 20.5.2 Planning Upgrades and Replacements

**Definition.** Planning upgrades and replacements schedules the work to move off products before their end of support.

**Purpose.** It turns warnings into funded work.

**What it includes.** Plans 18 to 24 months ahead for major platforms. Upgrade paths tested. Budget and capacity in the roadmap. Alignment with migration waves. Owners for each plan.

**Why it is needed.** Large upgrades, such as operating system major versions, take a year or more across an estate. Starting late leaves systems unsupported.

<a id="sec_20_5_3"></a>

### 20.5.3 Extended Support

**Definition.** Extended support is paid support beyond the standard end date, offered by vendors or third parties.

**Purpose.** It buys time when upgrades cannot finish on time.

**What it includes.** Costs, often rising each year. Limited scope: security fixes only. Use only with a dated exit plan. Approval by the design authority.

**Why it is needed.** Extended support is expensive and temporary. Without a dated exit plan, it becomes permanent.

<a id="sec_20_5_4"></a>

### 20.5.4 Risk of Obsolete Systems

**Definition.** The risk of obsolete systems is the security, reliability and compliance exposure of systems past support.

**Purpose.** It informs decisions to accept, isolate or replace.

**What it includes.** Unpatched vulnerabilities. Lack of vendor help in incidents. Incompatibility with new tools. Audit findings. Compensating controls, such as isolation and extra monitoring.

**Why it is needed.** Obsolete systems are favourite targets. Accepting their risk must be explicit and temporary.

<a id="sec_20_5_5"></a>

### 20.5.5 Reporting Obsolescence

**Definition.** Reporting obsolescence shows the number of systems past or near end of support, by area and owner.

**Purpose.** It makes obsolescence visible to leaders.

**What it includes.** Monthly counts. Trends. Top risks. Plans and progress. Part of the infrastructure scorecard (<a href="ch23-measuring-and-evolving-the-estate.md#sec-measuring-evolving-estate">Chapter 23</a>).

**Why it is needed.** Obsolescence falls only when leaders see it. A simple count, reported monthly, drives action.

**Example.** Discovery in year 0 found 118 servers past extended support, 74 of them in the data centre due to close (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>).

> [!WARNING]
>
> ### Common Pitfall
>
> Extended support forever. The enterprise buys extended support for an operating system version, then again the next year. Five years later it pays more for support than a new platform would cost. Allow extended support only with an exit date.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to handle a platform reaching end of support next year.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Upgrade in place | Applications support the new version | Lowest change; testing effort |
> | Replace during migration | Workloads are due to move | One change instead of two; timing risk |
> | Buy extended support with exit date | Upgrade cannot finish in time | Time bought; rising cost |

<a id="sec-four-base-images"></a>

## 20.6 Worked Example — Four Base Images instead of Seventeen

**Context and constraints.** In year 0 the retailer had 17 server base images and 41 container base images ([Chapter 13 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security)). Cloud workloads were patched in place. A critical vulnerability in a common library took 37 days to patch across the cloud estate. The migration waves would add hundreds of workloads.

**Approach.** The cloud foundation team and security set a target of four server images and six container base images, rebuilt weekly. Cloud workloads would be redeployed within 14 days.

<a id="tbl-20-2"></a>



Table 20.2: The retailer’s base images and lifecycle in year 0 and year 2

| Element | Year 0 | Year 2 |
|:---|:---|:---|
| Server base images | 17 | 4 (two Linux distributions, one Windows Server, one edge node) |
| Container base images | 41 | 6, from a vendor-hardened source plus one in-house |
| Rebuild | Ad hoc | Weekly, and within 48 hours for critical patches |
| Redeploy | Patch in place | Cloud workloads redeployed within 14 days |
| Agents | Up to six | Three standard, in images |
| Time to patch a critical vulnerability | 37 days | 6 days |



**Decisions.** The landing zone allowed only images from the central registry. Teams extended base images in their own pipelines but could not replace them. Long-lived systems in colocation stayed on patch-in-place with monthly windows. <a href="#fig-20-6">Figure 20.6</a> follows seventeen images reduced to four through one pipeline.



<a id="fig-20-6"></a>

![From seventeen images to four: central pipeline, registry and redeploy. Dashed arrows: the failure path and its fix](../../assets/diagrams/rendered/ch20-imgs.png)

*Figure 20.6: From seventeen images to four: central pipeline, registry and redeploy. Dashed arrows: the failure path and its fix*



**Failure scenario.** The 14-day redeploy rule failed for 23 stateful services whose instances held local data. Teams kept them patched in place, outside the rule. The fix moved their data to separate volumes and added rolling replacement to their designs over two quarters.

**Outcome.** By year 2, a critical vulnerability was patched across the cloud estate in six days. Security findings for outdated packages fell by about 80 %. Image maintenance took two engineers instead of work spread across every team.

> [!NOTE]
>
> ### Review Checklist — Infrastructure Standards and Lifecycle
>
> - □ The standards catalogue lists every infrastructure technology with its state, owner and dates.
> - □ Variety limits exist per category and are reported.
> - □ Landing zones and pipelines enforce the catalogue.
> - □ Base images are few, built centrally, hardened, scanned and signed.
> - □ Cloud workloads are redeployed from current images within a set window.
> - □ Hardware refresh follows the placement plan.
> - □ A standard set of agents uses open telemetry formats.
> - □ Support dates are tracked and plans start 18 to 24 months ahead.
> - □ Extended support has an exit date.

<a id="sec_20_7"></a>

## 20.7 Chapter Review

<a id="sec_20_7_1"></a>

### 20.7.1 Key Takeaways

- A standards catalogue with lifecycle states, owners and dates keeps the estate coherent.
- Few base images, rebuilt often and redeployed quickly, make patching one job.
- Minimal and hardened images reduce vulnerabilities; vendors can maintain them at a price.
- Hardware refresh follows placement and evidence, and life is extended where safe.
- Standard agents and open telemetry formats keep operations portable.
- End of life is tracked from the inventory and acted on before support ends.

<a id="sec_20_7_2"></a>

### 20.7.2 Review Questions

1.  How many operating system images and versions run in your estate?
2.  How long does it take to patch a critical vulnerability everywhere?
3.  Which systems are past end of support, and who owns their plans?
4.  How many agents run on a typical server, and which overlap?
5.  Which hardware purchases next year serve workloads that will move?

<a id="sec_20_8"></a>

## 20.8 Further Reading

- *Enterprise Architecture Handbook*, [Chapter 13](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards) (Technology Architecture and Standards).
- *Security Architecture Handbook*, [Chapter 13](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security) (Platform and Workload Security): hardened images and patching.
- <span data-source="opentelemetry-specification">OpenTelemetry</span> specification: vendor-neutral telemetry.

---

← [19. Infrastructure Resilience Strategy](ch19-infrastructure-resilience-strategy.md) · [Contents](../../README.md) · [21. Sustainable Infrastructure](ch21-sustainable-infrastructure.md) →
