← [21. Sustainable Infrastructure](ch21-sustainable-infrastructure.md) · [Contents](../../README.md) · [23. Measuring and Evolving the Estate](ch23-measuring-and-evolving-the-estate.md) →

<a id="sec-ai-accelerated-infrastructure"></a>

# 22. AI and Accelerated Infrastructure Strategy

AI has turned accelerated compute from a niche of research labs into a strategic infrastructure question. Training and serving models need graphics processing units and other accelerators that are scarce, expensive, power-hungry and changing fast. Most enterprises consume models as services, some fine-tune and serve their own, and a few train. Each path places different demands on capacity, contracts, facilities and networks. Decisions made in a hurry can leave expensive hardware idle or critical services without capacity. This chapter covers demand for accelerated compute and whether to buy, rent or use services. It then covers specialized and sovereign AI clouds, access to models through the clouds, and capacity, power and siting. It closes with the retailer finding capacity for three AI workloads.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - AI use cases move from pilots to production and need predictable capacity.
> - Teams ask to buy accelerator servers or reserve cloud capacity.
> - Model API costs grow quickly with usage.
> - Sovereignty or data rules limit where models may run.
> - Facilities or regions cannot supply the power that accelerators need.

> [!TIP]
>
> ### Key Takeaway
>
> Most enterprises consume models through managed services and reserve accelerators only for proven, steady workloads. Capacity is planned from a portfolio of AI workloads, bought through the cheapest suitable channel and placed where data, power and rules allow. The AI platform governs access; infrastructure strategy secures the capacity and terms underneath.

<a id="sec-demand-accelerated-compute"></a>

## 22.1 Demand for Accelerated Compute

AI demand comes in different shapes. This section describes them and how to forecast them. <a href="#fig-22-1">Figure 22.1</a> compares the kinds of AI demand by infrastructure profile.



<a id="fig-22-1"></a>

![Kinds of AI demand and their infrastructure profile](../../assets/diagrams/rendered/ch22-demand.png)

*Figure 22.1: Kinds of AI demand and their infrastructure profile*



<a id="sec_22_1_1"></a>

### 22.1.1 Training

**Definition.** Training builds or adapts a model’s parameters from data, using many accelerators for hours to weeks.

**Purpose.** It is the most capacity-intensive AI workload.

**What it includes.** Large clusters of accelerators with fast interconnects. High-throughput storage for data sets. Runs that last hours to weeks. Bursty demand: intense during runs, idle between. Few enterprises train foundation models; most train smaller models for forecasting, vision or recommendation.

**Why it is needed.** Training demand is lumpy. Owning capacity for occasional runs leaves it idle most of the time; renting suits most enterprises.

<a id="sec_22_1_2"></a>

### 22.1.2 Fine-Tuning

**Definition.** Fine-tuning adapts an existing model to a task or domain with a smaller amount of data and compute.

**Purpose.** It improves model fit without training from scratch.

**What it includes.** Moderate accelerator use for hours to days. Periodic runs when data or base models change. Managed fine-tuning services or self-managed jobs. Storage of adapted models.

**Why it is needed.** Fine-tuning needs are moderate and periodic. Managed services or short rentals usually suffice.

<a id="sec_22_1_3"></a>

### 22.1.3 Inference

**Definition.** Inference runs a trained model to produce outputs for users or systems.

**Purpose.** It is the AI workload that grows with adoption and runs continuously.

**What it includes.** Steady demand that follows business activity. Latency requirements for interactive use. Throughput for batch use. Serving engines and model sizes that decide efficiency. Costs per request or token. Peaks with business seasons.

**Why it is needed.** Inference becomes the largest AI cost as use grows. Its efficiency, through model choice and serving, decides AI economics.

<a id="sec_22_1_4"></a>

### 22.1.4 Edge Inference

**Definition.** Edge inference runs models on devices or site nodes close to cameras, sensors or users.

**Purpose.** It serves AI where latency, bandwidth or autonomy require local processing.

**What it includes.** Small models on cameras, handhelds or store nodes (<a href="ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-stores-workplace">Chapter 8</a>). Accelerators built into edge hardware. Central model distribution and updates. Limited power and cooling at sites.

**Why it is needed.** Video and sensor AI generate too much data to send centrally. Edge inference keeps it local, with fleet management for models.

<a id="sec_22_1_5"></a>

### 22.1.5 Forecasting Demand

**Definition.** Forecasting AI demand estimates capacity needs from the portfolio of AI use cases.

**Purpose.** It lets the enterprise secure capacity and terms before it is short.

**What it includes.** Use cases in the AI portfolio with stages and volumes ([Section 22.2 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-portfolio)). Expected requests, tokens or training runs per period. Model sizes and efficiency. Scenarios for adoption speed. Reviews quarterly, because demand and technology change fast.

**Why it is needed.** AI demand forecasts are uncertain. Ranges and quarterly reviews are more useful than one precise number.

**Example.** The retailer’s AI portfolio in year 2 had three workloads that needed planned capacity: an agent copilot for the 230 contact centre agents, a demand forecasting model retrained weekly, and video analytics for queue detection in stores.

> [!WARNING]
>
> ### Common Pitfall
>
> Buying for the hype. A business unit buys a rack of accelerators for a pilot. The pilot ends, and the hardware runs at 5 % use for two years. Fund owned accelerators only for proven, steady demand.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to forecast AI capacity.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | From the AI portfolio, quarterly | A portfolio with stages exists | Grounded; needs portfolio discipline |
> | From current usage trends | Use is already in production | Simple; misses new use cases |
> | Reserve generously and resell | Capacity is scarce and demand certain | Secures supply; risk of waste |

<a id="sec-buy-rent-use"></a>

## 22.2 Buying, Renting or Using Services

Accelerated capacity can be owned, rented or consumed as a service. This section compares the options. <a href="#fig-22-2">Figure 22.2</a> orders the capacity channels from most control and commitment to least.



<a id="fig-22-2"></a>

![Four channels for accelerated capacity, from most control and commitment to least, with edge accelerators beside them](../../assets/diagrams/rendered/ch22-brs.png)

*Figure 22.2: Four channels for accelerated capacity, from most control and commitment to least, with edge accelerators beside them*



<a id="sec_22_2_1"></a>

### 22.2.1 Model Services

**Definition.** Model services provide inference, and sometimes fine-tuning, of models through APIs, priced per request or token.

**Purpose.** They give access to capable models without infrastructure.

**What it includes.** Models from developers and cloud catalogues. Pay per token or per request. Provisioned throughput options for steady use. Terms on data use, retention and region (<a href="ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a>). Access through the model gateway of the AI platform ([Chapter 16 of the *Enterprise AI Governance Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch16-shared-ai-platform-strategy.md#sec-shared-ai-platform-strategy)).

**Why it is needed.** For most enterprises, model services are the fastest and cheapest path for most use cases. Their costs grow with use, which calls for monitoring and efficiency.

<a id="sec_22_2_2"></a>

### 22.2.2 On-Demand and Spot Capacity

**Definition.** On-demand and spot capacity rents accelerator instances from clouds by the hour, with spot capacity cheaper but interruptible.

**Purpose.** It suits training, fine-tuning and variable inference.

**What it includes.** Accelerator instance families in cloud regions. Availability limits in many regions. Spot capacity for interruptible jobs with checkpointing. Quotas that must be requested ahead.

**Why it is needed.** On-demand capacity is flexible but may not be available when needed. Spot capacity is cheap for jobs that can resume.

<a id="sec_22_2_3"></a>

### 22.2.3 Reserved Capacity

**Definition.** Reserved capacity commits to accelerator instances or clusters for a period, from weeks to years.

**Purpose.** It guarantees supply and lowers prices for steady or planned demand.

**What it includes.** Capacity blocks for training runs. One- to three-year reservations for inference. Commitments within the enterprise agreement (<a href="ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a>). Specialized providers offering reserved clusters.

**Why it is needed.** Reservations secure scarce capacity. They carry the risk of paying for idle accelerators if demand or technology shifts.

<a id="sec_22_2_4"></a>

### 22.2.4 Owned Accelerators

**Definition.** Owned accelerators are servers with accelerators bought and run by the enterprise, usually in colocation.

**Purpose.** They give lowest cost per hour at very high, steady use, and full control.

**What it includes.** Capital purchase. Dense racks needing liquid cooling and high power (Chapter 6). Specialized networking. Skills to operate. Fast obsolescence as new generations arrive every one to two years.

**Why it is needed.** Owned accelerators pay only with high, steady use and strong operations. For most enterprises, the risk of idle or outdated hardware outweighs the savings.

<a id="sec_22_2_5"></a>

### 22.2.5 Choosing the Channel

**Definition.** Choosing the channel matches each AI workload to the cheapest suitable way to obtain capacity.

**Purpose.** It balances cost, availability, control and risk.

**What it includes.** Model services for most inference with standard models. Reserved or provisioned throughput for steady high-volume inference. On-demand or spot for training and fine-tuning. Owned accelerators only for proven, very steady, large demand or strict control needs. Edge accelerators in site kits. Reviewed as costs and technology change. To decide whether to own, compare the full cost per accelerator-hour: purchase over three years, power, space, staff and idle time. Set it against reserved and on-demand prices. Owning pays only above the utilization where these lines cross. The enterprise records that utilization and checks actual use against it.

**Why it is needed.** One channel for everything is either too expensive or too risky. Matching per workload optimizes the whole.

**Example.** The retailer’s agent copilot used a model service through its gateway. Demand forecasting trained weekly on spot capacity with checkpoints. Video analytics ran on accelerators built into the store kit.

> [!WARNING]
>
> ### Common Pitfall
>
> Paying per token forever. A high-volume classification task runs on a large model service at per-token prices. Costs grow tenfold in a year. A small self-hosted model on reserved capacity would cost a fraction. Review high-volume workloads for cheaper channels.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the channel for a steady, high-volume inference workload.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Model service with provisioned throughput | Needs a top model, little operations capacity | Simple; higher unit cost |
> | Self-hosted open-weight model on reserved instances | A smaller model meets quality needs | Lower unit cost; serving to operate |
> | Owned accelerators in colocation | Very large, steady volume and strong team | Lowest unit cost at full use; capital and obsolescence risk |

<a id="sec-specialized-sovereign-ai-clouds"></a>

## 22.3 Specialized and Sovereign AI Clouds

New providers specialize in accelerated compute, and some offer sovereign AI capacity. This section covers them. <a href="#fig-22-3">Figure 22.3</a> shows the sources of accelerated capacity beyond the primary cloud.



<a id="fig-22-3"></a>

![Sources of accelerated capacity beyond the primary cloud](../../assets/diagrams/rendered/ch22-neo.png)

*Figure 22.3: Sources of accelerated capacity beyond the primary cloud*



<a id="sec_22_3_1"></a>

### 22.3.1 Specialized GPU Clouds

**Definition.** Specialized GPU clouds are providers focused on renting accelerators, often with newer hardware or lower prices than general clouds.

**Purpose.** They add capacity when the primary cloud is short or expensive.

**What it includes.** Clusters of current-generation accelerators. Bare metal or managed Kubernetes. Reserved and on-demand offers. Fewer managed services. Data transfer from the enterprise’s data platform. The table lists examples.

<a id="tbl-22-1"></a>



Table 22.1: Market examples of accelerator capacity sources (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Specialized GPU clouds | <span data-product="coreweave">CoreWeave</span>, <span data-product="lambda-cloud">Lambda</span>, <span data-product="nebius">Nebius</span> | Hardware generations, cluster sizes, regions, managed services |
| Accelerators in hyperscaler clouds | <span data-product="aws-trainium">AWS Trainium</span>, <span data-product="google-cloud-tpu">Google Cloud TPU</span>, <span data-product="nvidia-data-center-gpus">NVIDIA data centre GPUs</span>, offered by all major clouds | Custom chips versus general accelerators; software support |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** Specialized clouds can provide capacity quickly. Each adds a provider with its own contract, security assessment and exit plan.

<a id="sec_22_3_2"></a>

### 22.3.2 Sovereign AI Capacity

**Definition.** Sovereign AI capacity is accelerated compute offered under European or national control, by providers or public initiatives.

**Purpose.** It serves AI workloads whose data or rules require sovereignty.

**What it includes.** European providers offering accelerators. Sovereign partitions of hyperscalers with AI services (<a href="ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-regulation-residency">Chapter 17</a>). Public AI factories and supercomputing centres open to companies under conditions. Model availability in each. As of December 2026, the EuroHPC Joint Undertaking oversees the 19 AI Factories selected by October 2025, a network of AI Factory Antennas, and is selecting AI Gigafactories through a call launched in July 2026. The proposed <span data-source="european-commission-2026-proposal-cloud-ai">Cloud and AI Development Act</span> would create data centre acceleration zones with faster permitting (<a href="ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-regulation-residency">Chapter 17</a>). Both may widen sovereign capacity after 2027.

**Why it is needed.** Sovereign AI capacity is growing but limited. Workloads that need it must plan earlier.

<a id="sec_22_3_3"></a>

### 22.3.3 Assessing AI Providers

**Definition.** Assessing AI infrastructure providers applies third-party risk management to them (<a href="ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">Chapter 18</a>).

**Purpose.** It avoids adding risk with capacity.

**What it includes.** Security certifications and controls. Data handling and isolation between customers. Financial stability, important for young providers. Contract terms on capacity, exit and data. Location and jurisdiction.

**Why it is needed.** Fast-growing providers can change owners or terms quickly. Assessment and contracts protect the enterprise.

<a id="sec_22_3_4"></a>

### 22.3.4 Data Movement

**Definition.** Data movement brings training data and models to where the accelerators are.

**Purpose.** It decides whether remote capacity is practical.

**What it includes.** Volume of training data. Transfer time and charges. Data location rules. Caching and staging. Model artefacts moved back.

**Why it is needed.** Cheap accelerators far from the data can cost more once data transfer is counted. Placement follows data gravity.

<a id="sec_22_3_5"></a>

### 22.3.5 Portability of AI Workloads

**Definition.** Portability of AI workloads keeps training and serving able to move between providers.

**Purpose.** It keeps the enterprise able to follow price and capacity.

**What it includes.** Containers and open serving engines. Open model formats. Infrastructure as code for clusters. Avoiding provider-specific accelerators for workloads that must move. The *Infrastructure Engineering Handbook*, <a href="ch21-sustainable-infrastructure.md#sec-sustainable-infrastructure">Chapter 21</a>, covers self-hosted serving.

**Why it is needed.** The accelerator market changes every year. Portable workloads can follow the best offer.

**Example.** The retailer evaluated a specialized GPU cloud for demand forecasting training. Spot capacity in its primary cloud proved sufficient, so it kept one provider for that workload.

> [!WARNING]
>
> ### Common Pitfall
>
> A new provider for one job. A team signs with a GPU cloud for a single training run, moving customer data without a security assessment. Assess AI providers like any infrastructure provider.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where to obtain training capacity when the primary cloud is short.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Specialized GPU cloud | Capacity needed fast, data can move | Fast; another provider to manage |
> | Wait for primary cloud capacity | Timeline is flexible | Simplicity; delay |
> | Smaller model or fewer runs | Quality allows | No new capacity; possible quality trade-off |

<a id="sec-access-models-clouds"></a>

## 22.4 Access to Models through the Clouds

Clouds offer catalogues of models from many developers. This section covers what infrastructure strategy decides about them. <a href="#fig-22-4">Figure 22.4</a> shows cloud model catalogues reached through the enterprise gateway.



<a id="fig-22-4"></a>

![Model access: catalogues in the clouds behind the enterprise gateway](../../assets/diagrams/rendered/ch22-access.png)

*Figure 22.4: Model access: catalogues in the clouds behind the enterprise gateway*



<a id="sec_22_4_1"></a>

### 22.4.1 Cloud Model Catalogues

**Definition.** Cloud model catalogues offer models from several developers through the cloud provider’s APIs and contracts.

**Purpose.** They give access to many models under one contract and set of controls.

**What it includes.** Models from the provider and from third-party developers. Regional availability per model. Private networking to model endpoints (<a href="ch12-connecting-sites-and-clouds.md#sec-connecting-sites-clouds">Chapter 12</a>). Identity and logging from the cloud. Billing under the enterprise agreement and commitments (<a href="ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a>).

**Why it is needed.** Catalogues simplify contracts and controls. The newest models may arrive later than through their developers.

<a id="sec_22_4_2"></a>

### 22.4.2 Regions and Data Processing

**Definition.** Regions and data processing for models determine where prompts and outputs are processed.

**Purpose.** They decide whether model use complies with data rules.

**What it includes.** Models available per region. Options that route processing across regions for capacity. Commitments to keep processing in a geography. Data retention terms. Sovereignty levels (<a href="ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-regulation-residency">Chapter 17</a>).

**Why it is needed.** A model available only in a distant region may break data rules. Checking region availability before design avoids surprises.

<a id="sec_22_4_3"></a>

### 22.4.3 Quotas and Throughput

**Definition.** Quotas and throughput limits cap how many requests or tokens an account may use.

**Purpose.** They decide whether production loads can run.

**What it includes.** Default quotas per account and region. Requests to raise quotas, with lead times. Provisioned throughput purchases. Load spread across regions or accounts. Monitoring of throttling.

**Why it is needed.** Many AI launches fail on quotas, not models. Capacity planning includes quota requests weeks ahead.

<a id="sec_22_4_4"></a>

### 22.4.4 Network Paths to Models

**Definition.** Network paths to models connect applications and agents to model endpoints privately and securely.

**Purpose.** They keep prompts and data off the public internet and under control.

**What it includes.** Private endpoints to model services. Egress through inspection for external model APIs. Gateway in the path for policy and logging. Bandwidth for large inputs, such as images.

**Why it is needed.** Model traffic carries sensitive data. Private paths and a gateway keep it governed.

<a id="sec_22_4_5"></a>

### 22.4.5 Governance Interface

**Definition.** The governance interface divides responsibilities between the AI platform and infrastructure strategy.

**Purpose.** It avoids duplication and gaps.

**What it includes.** The AI platform and AI governance decide which models, use cases and policies ([Chapter 16 of the *Enterprise AI Governance Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch16-shared-ai-platform-strategy.md#sec-shared-ai-platform-strategy), [Chapter 18](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch18-sourcing-models-and-vendors.md#sec-sourcing-models-vendors)). Infrastructure strategy secures capacity, regions, contracts, networks and landing zone controls. The *AI Systems Architecture Handbook*, [Section 4.4](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch04-model-selection-and-sourcing.md#sec-hosted-self-hosted-edge), covers hosted, self-hosted and edge models for solutions.

**Why it is needed.** Without a clear split, AI teams sign capacity deals and infrastructure teams set model policies. A defined interface keeps each in its lane.

**Example.** The retailer’s AI workloads accessed models through its gateway, which routed to its primary cloud’s catalogue and one developer’s enterprise service. Landing zone policies blocked direct calls to other model endpoints.

> [!WARNING]
>
> ### Common Pitfall
>
> Quota surprise at launch. The contact centre assistant launches on Monday and hits the default token quota by 10 a.m. Agents fall back to manual work. Request quotas and test at production load before launch.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how applications reach models.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Through the AI platform gateway only | Several teams use models | Governed and observable; gateway to run |
> | Directly to cloud catalogues with landing zone policies | Few teams, one provider | Simple; less visibility |
> | Mixed by sensitivity | Some workloads need extra controls | Flexible; two paths |

<a id="sec-capacity-power-siting"></a>

## 22.5 Capacity, Power and Siting

Accelerators change power and siting needs. This section covers capacity planning and facility constraints. <a href="#fig-22-5">Figure 22.5</a> shows power, cooling and data location deciding where accelerated compute runs.



<a id="fig-22-5"></a>

![Siting accelerated compute by power, cooling and data location](../../assets/diagrams/rendered/ch22-power.png)

*Figure 22.5: Siting accelerated compute by power, cooling and data location*



<a id="sec_22_5_1"></a>

### 22.5.1 Capacity Planning

**Definition.** Capacity planning for AI matches forecast demand with secured capacity across channels.

**Purpose.** It ensures AI workloads have capacity when they need it.

**What it includes.** Forecast by workload and channel. Secured capacity: reservations, provisioned throughput, quotas. Buffers for growth and peaks. Quarterly reviews. Reports of use against reserved capacity.

**Why it is needed.** Capacity planned too tightly fails at launch; too loosely wastes money. Quarterly reviews keep it balanced.

<a id="sec_22_5_2"></a>

### 22.5.2 Power and Cooling

**Definition.** Power and cooling for accelerators are the electrical and thermal capacity that dense AI hardware needs.

**Purpose.** They decide where owned accelerators can run.

**What it includes.** Racks drawing tens to over a hundred kilowatts. Liquid cooling. Grid connection limits and lead times. Colocation offers designed for AI densities (<a href="ch06-data-centre-strategy.md#sec-data-centre-strategy">Chapter 6</a>). Large facilities and AI clusters also carry energy and water reporting duties: in the EU, yearly data centre indicators from 500 kW of IT power (Section 6.2.4), and emissions reporting (<a href="ch21-sustainable-infrastructure.md#sec-sustainable-infrastructure">Chapter 21</a>).

**Why it is needed.** Most enterprise facilities cannot host dense AI hardware. Siting follows power more than preference.

<a id="sec_22_5_3"></a>

### 22.5.3 Siting Choices

**Definition.** Siting choices decide where accelerated workloads run: cloud regions, specialized colocation or edge.

**Purpose.** They balance power, latency, data and cost.

**What it includes.** Cloud regions with accelerator capacity and allowed data processing. Specialized colocation for owned clusters. Edge for local inference. Region choice by grid intensity where flexible (<a href="ch21-sustainable-infrastructure.md#sec-sustainable-infrastructure">Chapter 21</a>).

**Why it is needed.** The best site for training is rarely the best for inference. Siting per workload type gives the best result.

<a id="sec_22_5_4"></a>

### 22.5.4 Efficiency of AI Infrastructure

**Definition.** Efficiency of AI infrastructure gets more useful work per accelerator and per kilowatt.

**Purpose.** It lowers costs and emissions.

**What it includes.** Right-sized models. Batching and caching. Efficient serving engines. Quantization where quality allows. High utilization of reserved capacity. Measures per request.

**Why it is needed.** The same use case can cost ten times more with a poor model choice. Efficiency is the largest lever on AI costs.

<a id="sec_22_5_5"></a>

### 22.5.5 Reviewing the AI Infrastructure Strategy

**Definition.** Reviewing the AI infrastructure strategy updates channels, capacity and siting as the market and portfolio change.

**Purpose.** It keeps decisions current in a fast-moving field.

**What it includes.** Quarterly capacity reviews. Yearly strategy review with the AI platform owner. Signals: new accelerator generations, price changes, new providers, new rules. Updates to the standards catalogue.

**Why it is needed.** Decisions made a year ago may be wrong today. Frequent reviews are cheaper than locked-in mistakes.

**Example.** The retailer’s AI capacity review met quarterly with the AI platform owner, the head of cloud platform and finance. It tracked reserved throughput use, quota headroom and unit costs per request.

> [!WARNING]
>
> ### Common Pitfall
>
> Owned cluster, no power. The enterprise orders an accelerator cluster for its colocation cage. The operator cannot supply the power for nine months. Confirm power and cooling before ordering dense hardware.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where to run a steady inference workload with customer data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Primary cloud region with provisioned throughput | Region has the model and data rules allow | Simple; provider concentration |
> | Self-hosted in primary cloud on reserved instances | Smaller model suffices, team can operate | Lower unit cost; serving to run |
> | Sovereign or European AI capacity | Sovereignty level requires it | Compliance; fewer models and more design work |

<a id="sec-capacity-three-ai-workloads"></a>

## 22.6 Worked Example — Capacity for Three AI Workloads

**Context and constraints.** In year 2 the retailer moved three AI workloads to production: an agent copilot for the 230 contact centre agents ([Chapter 7 of the *Enterprise AI Governance Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch07-ai-in-the-business-architecture.md#sec-ai-business-architecture)), weekly retraining of its demand forecasting model, and queue detection from store cameras. Customer data in the copilot needed EU processing. The store kit (<a href="ch08-edge-stores-and-workplace-infrastructure.md#sec-edge-stores-workplace">Chapter 8</a>) had a small accelerator.

**Approach.** The AI platform owner and the head of cloud platform planned capacity per workload and channel.

<a id="tbl-22-2"></a>



Table 22.2: The retailer’s AI capacity plan per workload

| Workload | Demand | Channel | Siting |
|:---|:---|:---|:---|
| Agent copilot | ~2.6 million contacts a year handled by agents; peaks in December | Model service in primary cloud catalogue with provisioned throughput for the base, on-demand for peaks | EU region, private endpoint, through gateway |
| Demand forecasting | Weekly retraining, about 6 hours on 8 accelerators | Spot capacity with checkpoints; weekly reserved blocks in peak season | Primary region, next to the data platform |
| Queue detection | Stores with the kit (about 150 in year 2, all 220 in year 3), cameras at checkouts | Accelerator in store kit; small model updated monthly | Edge; only counts sent centrally |



**Decisions.** No accelerators were bought. Provisioned throughput covered about 70 % of expected copilot load. Four weekly capacity blocks of 8 accelerators secured retraining before Christmas, when spot capacity was scarce. Retraining used 8 accelerators for about 6 hours a week, under 4 % of the hours in a week. That is far below the break-even utilization at which owning pays (Section 22.2). The platform team put that break-even at about half of all hours in use, with a three-year purchase, colocation power and space, and the staff to run the cluster. Even the copilot’s base load would not have reached it with owned accelerators. <a href="#fig-22-6">Figure 22.6</a> gives each workload its channel and follows the December quota problem.



<a id="fig-22-6"></a>

![Capacity for three AI workloads: channel per workload, and the December quota problem. Dashed arrows: the failure path and its fix](../../assets/diagrams/rendered/ch22-ai3.png)

*Figure 22.6: Capacity for three AI workloads: channel per workload, and the December quota problem. Dashed arrows: the failure path and its fix*



**Failure scenario.** In the second week of December, on-demand requests for the copilot hit the regional quota at peak hours. Responses slowed and some agents worked without suggestions for about two hours. The fix raised the quota, which took five days, and added a route through the gateway to the same model in the second EU region.

**Outcome.** The three workloads ran within budget for the year. The copilot’s unit cost per contact fell by about a third after the team moved summarization to a smaller model. Forecasting retraining never missed a weekly run. The quarterly capacity review added quota headroom per region as a standing item.

> [!NOTE]
>
> ### Review Checklist — AI and Accelerated Infrastructure Strategy
>
> - □ AI demand is forecast from the AI portfolio, by workload type, and reviewed quarterly.
> - □ Each AI workload uses the cheapest suitable channel.
> - □ Owned accelerators are bought only for proven, steady, large demand with power secured.
> - □ AI infrastructure providers are assessed like other providers of their tier (<a href="ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">Chapter 18</a>).
> - □ Model access runs through the gateway with private network paths.
> - □ Region availability and quotas are checked and raised before launch.
> - □ Unit costs per request or run are measured.
> - □ Siting follows data, power and rules.

<a id="sec_22_7"></a>

## 22.7 Chapter Review

<a id="sec_22_7_1"></a>

### 22.7.1 Key Takeaways

- AI demand has different shapes: bursty training, periodic fine-tuning, steady inference and edge inference.
- Most enterprises use model services and rented capacity; owned accelerators pay only with high, steady use.
- Specialized and sovereign AI clouds add capacity and choice, with new provider risks.
- Infrastructure strategy secures capacity, regions, networks and terms; the AI platform governs model use.
- Power, cooling and quotas are common bottlenecks; plan them early.
- Efficiency through model choice and serving is the largest lever on AI cost.

<a id="sec_22_7_2"></a>

### 22.7.2 Review Questions

1.  Which of your AI workloads are steady enough to justify reserved capacity?
2.  Where would you find accelerators if your primary cloud ran short?
3.  Are your AI quotas sized for your busiest week?
4.  Which teams can reach model endpoints outside your gateway?
5.  Could your facilities power a rack of accelerators today?

<a id="sec_22_8"></a>

## 22.8 Further Reading

- *Enterprise AI Governance Handbook*, [Chapter 16](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch16-shared-ai-platform-strategy.md#sec-shared-ai-platform-strategy) (Shared AI Platform Strategy) and [Chapter 18](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch18-sourcing-models-and-vendors.md#sec-sourcing-models-vendors) (Sourcing Models and Vendors).
- *Enterprise Architecture Handbook*, [Chapter 22](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-enterprise-ai) (Enterprise AI Strategy and Governance).
- *AI Systems Architecture Handbook*, [Chapter 4](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch04-model-selection-and-sourcing.md#sec-model-selection-sourcing) (Model Selection and Sourcing), Section 4.4 on hosted, self-hosted and edge models.
- *Cloud and Network Architecture Handbook*, Chapter 8 (Infrastructure for AI Accelerators and Agent Sandboxes): accelerator clusters and sandboxes in solution designs.

---

← [21. Sustainable Infrastructure](ch21-sustainable-infrastructure.md) · [Contents](../../README.md) · [23. Measuring and Evolving the Estate](ch23-measuring-and-evolving-the-estate.md) →
