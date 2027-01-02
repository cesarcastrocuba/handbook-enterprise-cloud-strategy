← [3. Sourcing Models and Provider Selection](ch03-sourcing-models-and-provider-selection.md) · [Contents](../../README.md) · [5. Workload Placement Strategy](ch05-workload-placement-strategy.md) →

<a id="sec-business-cases-contracts-licensing"></a>

# 4. Business Cases, Contracts and Licensing

Infrastructure strategy becomes real when money is committed. A cloud migration needs a business case that the board believes. A cloud provider offers lower prices in exchange for a commitment that binds the enterprise for years. Software licences written for servers in a data centre behave differently on cloud instances. Contracts with AI model providers raise new questions of data use and liability. Each of these is decided by finance, procurement and legal as much as by technology. This chapter covers the cloud business case, commitments and discounts, and the contract terms that matter. It then covers software licensing in the cloud and contracts with AI model providers. It closes with the retailer signing a three-year commitment without locking itself in.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A migration programme or data centre exit needs board approval and funding.
> - A cloud provider offers a discount in exchange for a multi-year spend commitment.
> - A licence audit or renewal could change the cost of running software in the cloud.
> - Legal asks which clauses a cloud or hosting contract must contain.
> - The enterprise starts to buy access to AI models from cloud providers or model developers.

> [!TIP]
>
> ### Key Takeaway
>
> A cloud business case compares full costs and benefits over the same horizon, including migration, dual running and exit. Commitments lower prices only if they match real use and keep room to adapt. Licences and contract terms can cost more than the infrastructure itself, so they are reviewed before migrations, not after.

<a id="sec-cloud-business-case"></a>

## 4.1 Building the Cloud Business Case

A business case for cloud or for a data centre exit must convince people who are not technologists. This section describes how to build one that holds. <a href="#fig-4-1">Figure 4.1</a> shows the full costs compared over one horizon and the benefits added to them.



<a id="fig-4-1"></a>

![A cloud business case compares full costs over one horizon and adds benefits that the board values](../../assets/diagrams/rendered/ch04-case.png)

*Figure 4.1: A cloud business case compares full costs over one horizon and adds benefits that the board values*



<a id="sec_4_1_1"></a>

### 4.1.1 The Baseline

**Definition.** The baseline of a cloud business case is the full cost of running the current estate over the case’s horizon.

**Purpose.** It gives the comparison an honest starting point.

**What it includes.** Hardware depreciation and refresh, data centre rent or depreciation, power and cooling, network, software licences and support, managed services and staff. Costs paid by facilities and finance as well as by technology (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>). Planned refreshes that the current estate would need, such as storage arrays reaching end of support. The baseline covers the same horizon as the target, usually three to five years.

**Why it is needed.** Many business cases compare a cloud bill with a partial data centre budget. When power, rent and refresh are missing, cloud looks expensive; when staff and licences are missing, it looks cheap. A full baseline avoids both errors.

<a id="sec_4_1_2"></a>

### 4.1.2 Target Run Costs

**Definition.** Target run costs are the expected costs of running the migrated workloads in the cloud and the remaining sites.

**Purpose.** They show what the estate will cost once the change is complete.

**What it includes.** Cloud services priced from the inventory, rightsized rather than copied one to one. Discounts from expected commitments. Data transfer and network charges. Licences that move or change. Platform and operations staff. Tools for security, monitoring and cost management. Remaining colocation and edge costs. Growth in demand over the horizon.

**Why it is needed.** One-to-one copies of server sizes usually overstate cloud costs, because data centre servers are oversized for peaks. Rightsizing and managed services lower costs, but only if the plan funds the work to do them.

<a id="sec_4_1_3"></a>

### 4.1.3 One-Off Costs

**Definition.** One-off costs are the costs of making the change: migration work, dual running, training, exit fees and write-offs.

**Purpose.** They show the investment needed before savings arrive.

**What it includes.** Migration labour, internal and external. Dual running, when both old and new environments run during the transition. Training and hiring. Contract exit fees and write-offs of remaining asset value. Tools and landing zone work. A contingency, usually 15 to 25 % of one-off costs for large programmes.

**Why it is needed.** Dual running is the most underestimated cost of migrations. A data centre that cannot be emptied on time keeps costing its full rent while the cloud bill grows. Business cases that ignore it promise savings that come a year late.

<a id="sec_4_1_4"></a>

### 4.1.4 Benefits Beyond Cost

**Definition.** Benefits beyond cost are the gains that the board values but that do not show as lower infrastructure spend.

**Purpose.** They complete the case where cost alone does not justify the change.

**What it includes.** Capacity for peaks without buying hardware. Faster environments and releases. Recovery within impact tolerances. Lower emissions per unit of business. Access to managed services such as analytics and AI. Fewer unsupported systems. Each benefit is stated with a measure and, where possible, a value. The link to objectives comes from the strategy (<a href="ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">Chapter 1</a>).

**Why it is needed.** Many cloud migrations do not save money in their first years. They are justified by agility, resilience or growth. A business case that admits this is more credible than one that promises savings it cannot deliver.

<a id="sec_4_1_5"></a>

### 4.1.5 Risks and Sensitivity

**Definition.** The risks of a business case are the events that could change its result, and sensitivity shows by how much.

**Purpose.** It shows the board which assumptions the case depends on.

**What it includes.** Assumptions such as migration speed, rightsizing gains, discount levels and growth. Sensitivity tables that vary each by a realistic range. Scenarios, such as a migration that runs a year late. Risks that would reverse the case, such as a licence change or a price rise. Mitigations for each.

**Why it is needed.** Boards approve cases they understand. Showing which assumptions matter, and what happens if they are wrong, builds trust and protects the team when reality differs.

<a id="sec_4_1_6"></a>

### 4.1.6 Financial Measures

**Definition.** Financial measures express the business case in the terms that finance uses to compare investments.

**Purpose.** They let the cloud case compete fairly with other uses of capital.

**What it includes.** Net present value and payback period over five years, at the enterprise’s discount rate. Capital and operating expenditure, and how each is reported. Write-offs of hardware and data centre assets retired early. Currency exposure where prices are set in another currency. The effect of commitments on cash flow.

**Why it is needed.** A case that saves money on a yearly view can destroy value once timing, write-offs and currency are counted. Finance trusts a case it can recompute.

<a id="sec_4_1_7"></a>

### 4.1.7 Tracking the Case

**Definition.** Tracking the case compares actual costs and benefits with the approved business case during and after the programme.

**Purpose.** It shows whether the expected value arrives and keeps the programme honest.

**What it includes.** A quarterly report of spend against plan by category. Measures of benefits against targets. Explanations of variances. Updates of the forecast when assumptions change. A final review after the horizon ends. Cloud cost data must be tagged to the programme and the workloads (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>).

**Why it is needed.** Business cases are often forgotten after approval. Tracking shows the board whether the next case deserves trust, and it surfaces problems such as dual running early enough to act.

**Example.** The retailer’s case for the data centre exit covered five years. Its baseline included about 2.1 million euros a year of power and cooling paid by facilities, which earlier technology budgets had never shown.

> [!WARNING]
>
> ### Common Pitfall
>
> Savings from day one. The case shows the cloud bill replacing the data centre budget in year 1. In reality, the data centre runs until the last system moves in year 3, and the enterprise pays twice for two years. Model dual running explicitly, by migration wave.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to justify a data centre exit to the board.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Cost case | Full baseline shows lower costs within the horizon | Clear; credibility depends on dual running and rightsizing assumptions |
> | Risk and resilience case | The data centre carries end-of-life or regulatory risk | Strong for regulated firms; cost may rise and must be stated |
> | Combined case | Cost and risk both matter and neither alone suffices | Most complete; harder to present simply |

<a id="sec-commitments-discounts-marketplaces"></a>

## 4.2 Commitments, Discounts and Marketplaces

Cloud providers reward commitment with lower prices. This section explains the kinds of commitment and how to use them without losing flexibility. <a href="#fig-4-2">Figure 4.2</a> orders the commitments from narrow to broad, each more flexible than the last.



<a id="fig-4-2"></a>

![Kinds of commitment from narrow to broad, each more flexible than the last, with marketplace purchases counted against the agreement](../../assets/diagrams/rendered/ch04-commit.png)

*Figure 4.2: Kinds of commitment from narrow to broad, each more flexible than the last, with marketplace purchases counted against the agreement*



<a id="sec_4_2_1"></a>

### 4.2.1 Reservations and Savings Plans

**Definition.** Reservations and savings plans commit to capacity or hourly spend on a service for one or three years, for a discount.

**Purpose.** They lower the cost of steady workloads.

**What it includes.** Reservations tie the discount to an instance family, region or service. Savings plans commit to an hourly spend on a broader family of services. Discounts grow with the term and with payment in advance. Each hyperscaler names and structures them differently. They are bought for the steady base of the load, measured over months, not for peaks.

**Why it is needed.** Steady workloads bought at on-demand prices waste money. Commitments for workloads about to be rightsized or retired waste it too. The art is to commit to what will run for the term.

<a id="sec_4_2_2"></a>

### 4.2.2 Enterprise Spend Commitments

**Definition.** An enterprise spend commitment promises a total spend with a provider over several years, for a discount on most services.

**Purpose.** It gives the enterprise its broadest discount and the provider its predictable revenue.

**What it includes.** A total amount over one to five years, sometimes with yearly minimums. A discount applied to eligible services. Credits for migration and training. Penalties or true-ups if spend falls short. Clauses that allow amounts to move between years or services. The contract terms in <a href="#sec-contract-terms-that-matter">Section 4.3</a> apply.

**Why it is needed.** Spend commitments are the main lever for price in large cloud contracts. They are also the main source of lock-in: an unmet commitment is a debt to the provider that makes leaving expensive.

<a id="sec_4_2_3"></a>

### 4.2.3 Marketplaces

**Definition.** A cloud marketplace sells third-party software and services billed through the cloud provider.

**Purpose.** It simplifies purchasing and can let third-party spend count against a commitment.

**What it includes.** Software licences, managed services and data sets from vendors, bought with the cloud account. Billing through the provider, often counted against spend commitments up to a limit. Private offers with negotiated prices. Procurement and legal still need to review terms, which are the vendor’s, not the provider’s.

**Why it is needed.** Marketplaces can help an enterprise meet its commitment with spend it would have made anyway. They can also bypass procurement controls, so purchases need the same approval as any other contract.

<a id="sec_4_2_4"></a>

### 4.2.4 Sizing a Commitment

**Definition.** Sizing a commitment sets the amount and term so that the enterprise is very likely to use it fully.

**Purpose.** It captures the discount without paying for unused capacity.

**What it includes.** Forecast from the migration plan and growth. A confidence level, such as committing to the spend that has a 90 % chance of being reached. Allowance for rightsizing and retirement. Flexibility clauses for delays. A review each quarter of use against commitment. Most enterprises commit below their forecast and add later.

**Why it is needed.** Migration plans slip, and slipped plans leave unused commitments. Committing to a confident minimum and topping up later costs a little discount but avoids paying for nothing.

<a id="sec_4_2_5"></a>

### 4.2.5 Managing Commitments over Time

**Definition.** Managing commitments over time tracks their use, renews them in time and adjusts them as the estate changes.

**Purpose.** It keeps discounts aligned with reality across years.

**What it includes.** A register of all commitments with term, amount and use (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>). Alerts for low use and for expiries. Exchange or resale of reservations where the provider allows it. Renewal decisions three to six months before expiry. Day-to-day optimization of reservations belongs to cloud financial management, which the Platform series of this library will cover.

**Why it is needed.** Commitments expire quietly and costs jump back to on-demand prices. Others sit unused after a workload moves. A small, regular review prevents both.

**Example.** The retailer’s previous three-year commitment had been sized at signing for a web shop and grown by amendments. In its last year, use was 96 %, but several reservations tied to retired instance families had run unused for eight months.

> [!WARNING]
>
> ### Common Pitfall
>
> Committing to the forecast. The enterprise commits to the full spend its migration plan forecasts. The migration slips by six months and the enterprise pays for capacity it does not use. Commit to a confident minimum, with clauses to move amounts across years.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how much of the forecast cloud spend to commit.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Commit 70-80 % of the forecast | The migration plan is uncertain or rightsizing is expected | Smaller discount; little waste |
> | Commit the full forecast | Spend is steady and well understood | Largest discount; waste if plans slip |
> | No commitment | Workloads are new, volatile or may move | Highest prices; full flexibility |

*Developed as a case:* [Choosing the primary provider again and a three-year commitment without lock-in](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/provider-commitment/index.html).

<a id="sec-contract-terms-that-matter"></a>

## 4.3 Contract Terms That Matter

Cloud and infrastructure contracts are long and mostly standard. A few clauses decide what happens when things go wrong. This section lists them. <a href="#fig-4-3">Figure 4.3</a> groups the contract clauses by the risk each addresses.



<a id="fig-4-3"></a>

![Contract clauses grouped by the risk they address](../../assets/diagrams/rendered/ch04-terms.png)

*Figure 4.3: Contract clauses grouped by the risk they address*



<a id="sec_4_3_1"></a>

### 4.3.1 Service Levels and Credits

**Definition.** Service levels state the availability and performance a provider commits to, and service credits are the compensation when it misses them.

**Purpose.** They set expectations and give a remedy, though rarely a full one.

**What it includes.** Availability targets per service, often 99.9 % to 99.99 % depending on design across zones. Credits as a percentage of the monthly fee for the affected service. Exclusions, such as planned maintenance and customer errors. Support response times by severity. <span data-source="iso-iec-19086-1">ISO/IEC 19086-1</span> gives a framework of terms for cloud service level agreements.

**Why it is needed.** Service credits rarely cover business losses; a one-hour outage of a checkout may cost far more than a month of hosting. Credits are a signal, not insurance. Resilience comes from design (<a href="ch19-infrastructure-resilience-strategy.md#sec-infrastructure-resilience-strategy">Chapter 19</a>), not from the contract.

<a id="sec_4_3_2"></a>

### 4.3.2 Data Location and Processing

**Definition.** Data clauses state where the provider stores and processes data, who may access it and under which law.

**Purpose.** They make the provider’s handling of data match the enterprise’s legal and sovereignty duties.

**What it includes.** Regions where data is stored and processed, including support and backups. Sub-processors and notice of changes to them. Data processing agreement under the <span data-source="eu-regulation-2016-679">GDPR</span>. Rules for government access requests and the provider’s duty to notify. Encryption and who holds keys. <a href="ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-regulation-residency">Chapter 17</a> covers sovereignty.

**Why it is needed.** Data location promises often exclude metadata, logs and support access. Reading the clauses with these in mind shows what really stays in the region.

<a id="sec_4_3_3"></a>

### 4.3.3 Notice of Change

**Definition.** Notice-of-change clauses require the provider to warn in advance before it changes prices, retires services or changes terms.

**Purpose.** They give the enterprise time to adapt.

**What it includes.** Notice periods for price increases, often 30 to 90 days in standard terms and longer when negotiated. Notice of service retirements, ideally twelve months or more. Notice of changes to sub-processors and data locations. Right to terminate without penalty if a change is material and harmful.

**Why it is needed.** Infrastructure built on a service that disappears with three months’ notice must be rebuilt in a rush. Long notice turns an emergency into a planned change.

<a id="sec_4_3_4"></a>

### 4.3.4 Exit and Switching

**Definition.** Exit clauses state what the provider must do when the enterprise leaves, including data export, assistance and charges.

**Purpose.** They make leaving possible at a known cost.

**What it includes.** Export of all data in usable formats. A transition period during which services continue. Assistance with migration, paid or included. Deletion of data after exit, with confirmation. Under the <span data-source="eu-regulation-2023-2854">Data Act</span>, providers of data processing services must allow switching with at most two months’ notice. They must support a transition period and may charge no switching fees from 12 January 2027. Until then, they may charge only reduced fees that do not exceed their direct costs. Some obligations do not apply to custom-built services or to services offered for testing and evaluation. The Digital Operational Resilience Act requires exit strategies for ICT services supporting critical functions of financial entities.

**Why it is needed.** Exit clauses cost nothing to sign and much to lack. Recent law strengthens them in the EU, but an enterprise still needs its own exit plan (<a href="ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">Chapter 18</a>) to use them.

<a id="sec_4_3_5"></a>

### 4.3.5 Assurance and Audit

**Definition.** Assurance clauses give the enterprise and its regulators the right to evidence that the provider meets its commitments.

**Purpose.** They make compliance verifiable rather than assumed.

**What it includes.** Access to certification and attestation reports. Rights of audit and inspection, often pooled for large providers. Notification of security incidents within set times. Cooperation with regulators. Penetration testing rules. Financial entities need specific terms set by the Digital Operational Resilience Act for contracts supporting critical functions.

**Why it is needed.** When a regulator asks for evidence about a provider, the enterprise can only give what the contract lets it obtain. Assurance clauses are negotiated once and used every year.

**Example.** The retailer’s legal team kept a list of eleven clauses it required in every infrastructure contract above 500,000 euros a year. Seven were missing from the old cloud agreement.

> [!WARNING]
>
> ### Common Pitfall
>
> Accepting standard terms for critical services. The enterprise signs the provider’s online terms for a service that will run its checkout. Later it finds the provider may retire the service with 90 days’ notice and offers no exit assistance. Negotiate key clauses for services that support important business services.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to treat a provider’s standard terms.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Accept standard terms | Spend is small and services are not critical | Fast; little protection |
> | Negotiate key clauses | Services support important business services or spend is large | Better protection; legal time and sometimes higher price |
> | Require a full negotiated agreement | Regulation demands specific terms, as for financial entities | Compliant; long negotiations, possible with large providers only at scale |

*Developed as a case:* [Choosing the primary provider again and a three-year commitment without lock-in](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/provider-commitment/index.html).

<a id="sec-software-licensing-cloud"></a>

## 4.4 Software Licensing in the Cloud

Software licences written for physical servers do not always translate to cloud instances. This section covers the main issues. <a href="#fig-4-4">Figure 4.4</a> shows the licence choices open when a workload moves.



<a id="fig-4-4"></a>

![Licence choices when a workload moves to the cloud](../../assets/diagrams/rendered/ch04-licences.png)

*Figure 4.4: Licence choices when a workload moves to the cloud*



<a id="sec_4_4_1"></a>

### 4.4.1 Licence Metrics in the Cloud

**Definition.** A licence metric is the unit by which software is licensed, such as physical cores, virtual cores, sockets, hosts or users.

**Purpose.** Knowing the metric shows how a move to the cloud changes licence needs.

**What it includes.** Per-core licences counted on virtual cores in the cloud, sometimes with a factor for hyper-threading. Per-host licences that apply to dedicated hosts only. Minimum core counts per instance. Rules that some vendors apply differently to some cloud providers. Each vendor publishes its cloud policy, and the policies change.

**Why it is needed.** A database licensed for one large physical server may need many more licences when split across cloud instances. The difference can exceed the infrastructure cost of the move.

<a id="sec_4_4_2"></a>

### 4.4.2 Bring Your Own Licence

**Definition.** Bring your own licence uses licences the enterprise already owns on cloud infrastructure.

**Purpose.** It avoids paying twice for software already bought.

**What it includes.** Licence mobility rights, often tied to active support or subscription. Restrictions to dedicated hosts for some products or providers. Rules on which providers count as eligible. Tracking of where each licence is used. Microsoft, Oracle and other vendors each have their own rules; check them before migration.

**Why it is needed.** Licence mobility can save a large share of cloud costs for software-heavy workloads. Breaking its rules can trigger audit claims larger than the savings.

<a id="sec_4_4_3"></a>

### 4.4.3 Licence-Included Services

**Definition.** Licence-included services bundle the software licence into the price of a cloud instance or managed service.

**Purpose.** They remove licence management and can be cheaper for short or variable use.

**What it includes.** Operating systems and databases offered with licences by the hour. Managed database services where the licence is part of the price. Comparison with bring-your-own costs over the expected life. Effect on existing licence contracts, which may still run.

**Why it is needed.** For variable or short-lived workloads, licence-included prices usually win. For steady workloads with owned licences, bringing them is often cheaper. The comparison must be done per workload.

<a id="sec_4_4_4"></a>

### 4.4.4 Licence Changes by Vendors

**Definition.** Licence changes by vendors are changes in metrics, bundles, prices or terms that affect the cost of running software.

**Purpose.** Planning for them avoids sudden jumps in cost.

**What it includes.** Moves from perpetual licences to subscriptions. Changes in bundles that force buying unused products. Minimum purchase quantities. Changes in eligibility for cloud use. Licence changes to open-source projects, such as moves to source-available licences. <a href="ch07-private-and-hybrid-cloud.md#sec-private-hybrid-cloud">Chapter 7</a> discusses the virtualization market as an example; the *Infrastructure Engineering Handbook*, <a href="ch23-measuring-and-evolving-the-estate.md#sec-measuring-evolving-estate">Chapter 23</a> (Evolving Infrastructure Code), discusses tool licence changes.

**Why it is needed.** Several infrastructure vendors have changed licensing in ways that raised costs sharply for some customers. A strategy that depends on one vendor’s licensing should have a plan for such a change.

<a id="sec_4_4_5"></a>

### 4.4.5 Licence Governance

**Definition.** Licence governance tracks entitlements, use and compliance for infrastructure software across all places it runs.

**Purpose.** It keeps the enterprise compliant and spending only what it needs.

**What it includes.** A licence register linked to the inventory (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>). Tools that measure use in data centres and clouds. A review of licence effects in every migration design. Preparation for audits with evidence of use. Ownership by a software asset management function, with architects consulted.

**Why it is needed.** Licence audits find most problems in environments that changed recently, such as during migrations. Governance that follows the migration plan avoids surprise claims.

**Example.** The retailer’s analysis found that moving its two largest database clusters one to one to cloud instances would have doubled their licence cost. It replatformed one to a managed open-source database and moved the other to dedicated hosts with its existing licences.

> [!WARNING]
>
> ### Common Pitfall
>
> Licences discovered after migration. A team moves a database server to cloud instances and the vendor’s audit a year later counts every virtual core. The claim exceeds the infrastructure savings. Include a licence review in every migration design.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to license a commercial database moving to the cloud.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Bring your own licence on dedicated hosts | Licences are owned, supported and eligible | Low added cost; dedicated host capacity to manage |
> | Licence-included managed service | Workload is variable or licences are ending | Simple; may cost more for steady load |
> | Move to an open-source or cloud-native database | Application can change and licence costs are high | Removes licence cost; migration effort and risk |

*Developed as a case:* [Choosing the primary provider again and a three-year commitment without lock-in](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/provider-commitment/index.html).

<a id="sec-contracts-ai-model-providers"></a>

## 4.5 Contracts with AI Model Providers

Enterprises increasingly buy access to AI models through clouds and directly from model developers. This section covers the contract and access questions that belong to infrastructure sourcing. <a href="#fig-4-5">Figure 4.5</a> shows the channels for buying model access and the check for each.



<a id="fig-4-5"></a>

![Channels for buying model access and what to check in each](../../assets/diagrams/rendered/ch04-ai.png)

*Figure 4.5: Channels for buying model access and what to check in each*



<a id="sec_4_5_1"></a>

### 4.5.1 Channels for Model Access

**Definition.** Channels for model access are the ways an enterprise obtains use of AI models: a developer’s own service, a cloud provider’s catalogue or models it runs itself.

**Purpose.** The channel decides which contract, region and controls apply.

**What it includes.** A developer’s service under the developer’s terms. A cloud catalogue under the enterprise’s cloud agreement, often with regional processing and the cloud’s identity and network controls. Open-weight models run on the enterprise’s infrastructure under the model’s licence. The *Enterprise AI Governance Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch18-sourcing-models-and-vendors.md#sec-sourcing-models-vendors), compares the channels in detail.

**Why it is needed.** The same model family can come under very different terms depending on the channel. Infrastructure sourcing decides which channels the enterprise supports and under which contracts.

<a id="sec_4_5_2"></a>

### 4.5.2 Data Use and Retention Terms

**Definition.** Data use terms state whether the provider stores prompts and outputs, for how long, and whether it may use them to train models.

**Purpose.** They protect confidential and personal data sent to models.

**What it includes.** Retention period for prompts and responses, including for abuse monitoring. Use for training, usually excluded in enterprise terms. Processing region. Access by provider staff. Zero-retention options and their conditions. Data processing agreements where personal data is involved.

**Why it is needed.** Prompts often contain customer and business data. Terms that allow retention or training can turn a productivity tool into a data leak. These terms differ by channel and by product tier.

<a id="sec_4_5_3"></a>

### 4.5.3 Quotas, Capacity and Regions

**Definition.** Quotas and capacity terms state how much model use the enterprise may consume, in which regions, and with what guarantee.

**Purpose.** They decide whether AI workloads can grow and run where required.

**What it includes.** Rate limits and token quotas per account and region. Provisioned capacity bought for steady use. Availability of each model in each region. Priority during shortages. Chapter 22 covers capacity strategy for accelerated compute.

**Why it is needed.** AI services are capacity-constrained in many regions. An application that works in a test may fail in production when quotas are low or the model is missing in the required region.

<a id="sec_4_5_4"></a>

### 4.5.4 Indemnity and Liability

**Definition.** Indemnity terms state whether the provider defends the enterprise against claims arising from model outputs, such as copyright claims.

**Purpose.** They allocate legal risk between enterprise and provider.

**What it includes.** Copyright indemnities offered by some providers for outputs, with conditions such as using content filters. Exclusions for modified models or misuse. Liability caps. Terms for open-weight models, which usually offer no indemnity. Documentation duties of general-purpose model providers under the <span data-source="eu-regulation-2024-1689">AI Act</span>, which apply since August 2025, as an input to due diligence ([Chapter 18 of the *Enterprise AI Governance Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch18-sourcing-models-and-vendors.md#sec-sourcing-models-vendors)).

**Why it is needed.** Legal risk around generated content is still evolving. Indemnities reduce it but come with conditions that architecture and operations must meet.

<a id="sec_4_5_5"></a>

### 4.5.5 Access Control to Model Providers

**Definition.** Access control to model providers decides who in the enterprise may use which models, through which channels and accounts.

**Purpose.** It prevents unmanaged spending and data exposure through shadow use.

**What it includes.** Model access through approved accounts only, linked to the enterprise’s identity. A model gateway that enforces policy, logs use and allocates cost. Network rules that block unapproved model endpoints. Budgets and alerts per team. The *Enterprise AI Governance Handbook*, [Chapter 16](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch16-shared-ai-platform-strategy.md#sec-shared-ai-platform-strategy), covers shared platforms and gateways.

**Why it is needed.** Without control, teams sign up for model services with cards and send data under consumer terms. Central accounts and a gateway make the approved path the easy one.

**Example.** The retailer offered model access only through its cloud provider’s catalogue and one model developer’s enterprise service, both behind its model gateway. Enterprise terms excluded training on its data in both.

> [!WARNING]
>
> ### Common Pitfall
>
> Consumer terms in the enterprise. Employees use a model service through personal accounts, whose terms allow retention and training. Confidential pricing data appears in prompts. Provide an approved channel under enterprise terms and block the rest at the network.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the main channel for model access.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Cloud provider’s catalogue | The enterprise already has a cloud agreement and needs regional processing | Familiar controls and billing; newest models may arrive later |
> | Model developer’s enterprise service | The newest models matter most | Earliest access; another contract and data flow to govern |
> | Open-weight models run in house | Data must not leave the enterprise or costs at scale favour it | Most control; infrastructure and operations to provide |

<a id="sec-three-year-commitment"></a>

## 4.6 Worked Example — A Three-Year Commitment without Lock-In

**Context and constraints.** After the provider selection (<a href="ch03-sourcing-models-and-provider-selection.md#sec-sourcing-provider-selection">Chapter 3</a>), the retailer had to sign a new agreement with its primary provider. Cloud spend was about 11 million euros a year, of which about 8.5 million fell under the primary agreement. The rest went to the second provider and to purchases outside the agreement. The forecast rose to about 19 million in year 3. The migration plan had three more waves. The board wanted the discount but feared a commitment that would make the exit plans of <a href="ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">Chapter 18</a> impossible to use.

**Approach.** Finance, procurement, legal and the head of cloud platform built three commitment options from the migration forecast, with sensitivity to a six-month delay.

<a id="tbl-4-1"></a>



Table 4.1: The retailer’s commitment options

| Option | Committed over three years | Discount | Expected unused if six months late |
|:---|:---|:---|:---|
| Full forecast | ~47 million euros | Highest | ~3.5 million euros |
| Confident minimum (80 %) | ~38 million euros | About 2 points lower | Nil over three years (yearly gaps carried over) |
| No commitment | None | None | Nil |



**Decision.** The retailer committed about 38 million euros over three years, with yearly minimums of 10, 13 and 15 million. Unused amounts could move to the next year once, and marketplace purchases could count for up to a fifth of the total. The commitment would be released in part if the provider retired a service the retailer used or changed data location terms. Exit assistance and data export terms were attached as a schedule. <a href="#fig-4-6">Figure 4.6</a> follows the commitment from forecast to the year-1 shortfall and the carry-over fix.



<a id="fig-4-6"></a>

![Sizing the commitment: the confident minimum, the licence check before migration, and the year-1 shortfall. Dashed arrows: the failure path and its fix](../../assets/diagrams/rendered/ch04-commit6.png)

*Figure 4.6: Sizing the commitment: the confident minimum, the licence check before migration, and the year-1 shortfall. Dashed arrows: the failure path and its fix*



**Licences.** The commitment model at first assumed that the two largest database clusters would move to standard instances. A licence review found that this would double their licence cost, about 900,000 euros a year more. The design changed before the contract was signed: one cluster moved to dedicated hosts with existing licences, the other was replatformed to a managed open-source database in wave three.

**Failure scenario.** Wave three slipped by five months, because the new store network reached most stores later than the wave needed (Chapters <a href="ch09-migration-and-modernization-portfolio.md#sec-migration-modernization-portfolio">9</a> and <a href="ch11-wide-area-networking.md#sec-wide-area-networking">11</a>). In year 1 the retailer used about 9.1 million euros against a minimum of 10 million. The carry-over clause moved the gap to year 2, and no money was lost.

**Outcome.** The effective discount was about two points lower than with the full commitment. The retailer kept the right to use its exit plans and paid no penalty when the plan slipped. The commitment register and quarterly reviews became part of the cloud platform team’s routine.

> [!NOTE]
>
> ### Review Checklist — Business Cases, Contracts and Licensing
>
> - □ The business case uses a full baseline, including facilities, staff and planned refreshes.
> - □ Dual running is modelled by migration wave.
> - □ Benefits beyond cost have measures and owners.
> - □ Sensitivity shows which assumptions decide the case.
> - □ Commitments are sized to a confident minimum, with carry-over clauses.
> - □ Every infrastructure contract above a threshold contains the enterprise’s required clauses.
> - □ Exit, data location and notice-of-change terms are negotiated for important services.
> - □ Every migration design includes a licence review.
> - □ Model access runs through approved channels under enterprise terms.

*Developed as a case:* [Choosing the primary provider again and a three-year commitment without lock-in](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/provider-commitment/index.html).

<a id="sec_4_7"></a>

## 4.7 Chapter Review

<a id="sec_4_7_1"></a>

### 4.7.1 Key Takeaways

- A credible cloud business case compares full costs over one horizon and admits dual running and one-off costs.
- Many migrations are justified by agility and resilience rather than by early savings.
- Commitments lower prices but are the main source of lock-in; size them to a confident minimum.
- A few clauses decide outcomes: service levels, data location, notice of change, exit and assurance.
- EU law now limits switching charges, but the enterprise still needs its own exit plan.
- Licence metrics can cost more than infrastructure, so licences are reviewed before migration.
- AI model access is sourced through approved channels with terms on retention, training, region and quotas.

<a id="sec_4_7_2"></a>

### 4.7.2 Review Questions

1.  Which costs of your current data centre are paid outside the technology budget?
2.  How much of your forecast cloud spend would you commit, and what would make you commit more?
3.  Which of your critical infrastructure contracts lack exit or notice-of-change clauses?
4.  Which licensed products in your estate would cost more if moved one to one to the cloud?
5.  Through which channels do your teams access AI models today, and under whose terms?

<a id="sec_4_8"></a>

## 4.8 Further Reading

- <span data-source="iso-iec-19086-1">ISO/IEC 19086-1:2016</span>, *Cloud Computing — Service Level Agreement (SLA) Framework — Part 1: Overview and Concepts*.
- <span data-source="eu-regulation-2023-2854">Data Act</span>, Chapter VI on switching between data processing services.
- <span data-source="storment-2023-cloud-finops">Cloud FinOps</span>: commitments and cost allocation in cloud financial management.
- *Enterprise AI Governance Handbook*, Chapter 18 (Sourcing Models and Vendors): model channels and terms.
- *Enterprise Architecture Handbook*, Chapter 17 (Investment Portfolio and Value Management): business cases in the portfolio.

---

← [3. Sourcing Models and Provider Selection](ch03-sourcing-models-and-provider-selection.md) · [Contents](../../README.md) · [5. Workload Placement Strategy](ch05-workload-placement-strategy.md) →
