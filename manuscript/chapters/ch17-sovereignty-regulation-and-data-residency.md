← [16. Landing Zones, Identity and Guardrails](ch16-landing-zones-identity-and-guardrails.md) · [Contents](../../README.md) · [18. Concentration, Exit and Provider Risk](ch18-concentration-exit-and-provider-risk.md) →

<a id="sec-sovereignty-regulation-residency"></a>

# 17. Sovereignty, Regulation and Data Residency

Digital sovereignty has moved from political speeches to board agendas. Customers ask where their data is stored and who can reach it. Regulators expect enterprises to understand their dependence on foreign providers. Governments publish frameworks that score cloud offerings on sovereignty, and providers launch sovereign clouds in response. Behind the term lie different concerns: data location, control over operations, legal exposure to foreign laws, and independence from technology one cannot replace. This chapter separates those concerns and describes the European rules that bear on them. It covers sector and country rules, examines sovereign offerings and their limits, and gives a method to assess a sovereignty requirement. It closes with the retailer answering its board’s sovereignty question.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The board or a major customer asks how sovereign the enterprise’s cloud estate is.
> - A public sector or regulated customer requires national hosting or specific qualifications.
> - A new law or framework changes what providers must offer or disclose.
> - A provider proposes its sovereign cloud as an upgrade.
> - The enterprise must decide whether data can be processed by providers subject to foreign law.

> [!TIP]
>
> ### Key Takeaway
>
> Sovereignty is a set of requirements, not a product: where data lives, who operates the services, which laws can reach them, and whether the enterprise could replace the technology. Each workload needs only the level its data and obligations demand. Most enterprise workloads are served by EU regions, encryption with controlled keys and tested exit plans; a few need sovereign offerings or regional providers.

<a id="sec-sovereignty-dimensions"></a>

## 17.1 Sovereignty: Data, Operations and Technology

Sovereignty has several dimensions. This section separates them so each can be assessed. <a href="#fig-17-1">Figure 17.1</a> orders the dimensions of sovereignty, from data location to technological independence.



<a id="fig-17-1"></a>

![Dimensions of sovereignty, from data location to technological independence](../../assets/diagrams/rendered/ch17-dims.png)

*Figure 17.1: Dimensions of sovereignty, from data location to technological independence*



<a id="sec_17_1_1"></a>

### 17.1.1 Data Sovereignty

**Definition.** Data sovereignty is the control over where data is stored and processed, and who may access it.

**Purpose.** It addresses legal duties and customer expectations about data location and access.

**What it includes.** Storage and processing in chosen regions, including backups, logs and support copies. Encryption at rest and in transit. Control over keys, from provider-managed to customer-held outside the provider. Access by provider staff only with approval. Transparency reports on government requests.

**Why it is needed.** Data sovereignty is the most common requirement and the easiest to meet. Regions, encryption and key control answer most questions.

<a id="sec_17_1_2"></a>

### 17.1.2 Operational Sovereignty

**Definition.** Operational sovereignty is the control over who operates, supports and updates the services that hold the enterprise’s data.

**Purpose.** It addresses the risk that staff or systems outside a jurisdiction can access or disrupt services.

**What it includes.** Operations by staff resident in a jurisdiction. Support without remote access from other countries. Control over updates and their timing. Separate control planes for sovereign partitions. Ability to run if links to the parent company are cut.

**Why it is needed.** Data stored in the EU can still be accessed by operators elsewhere. Operational sovereignty closes that gap for workloads that need it.

<a id="sec_17_1_3"></a>

### 17.1.3 Legal Sovereignty

**Definition.** Legal sovereignty is the extent to which the enterprise’s data and services are subject only to the laws it accepts.

**Purpose.** It addresses exposure to foreign laws that can compel providers to disclose data or stop services.

**What it includes.** Jurisdiction of the provider, its parent and its operators. Laws that allow foreign authorities to compel access, such as orders served on parent companies. Sanctions and export controls that could stop services. Contractual commitments to resist and notify. The interaction with data transfer rules under the <span data-source="eu-regulation-2016-679">GDPR</span>.

**Why it is needed.** Location alone does not remove foreign legal reach when the provider’s parent is subject to it. Legal analysis, not marketing, decides the residual risk.

<a id="sec_17_1_4"></a>

### 17.1.4 Technological Sovereignty

**Definition.** Technological sovereignty is the ability to replace a technology or provider within an acceptable time and cost.

**Purpose.** It addresses dependence on technologies that only one supplier controls.

**What it includes.** Use of open standards, formats and interfaces. Open-source software that can be run elsewhere. Availability of alternative providers. Skills to operate alternatives. Tested exit plans (<a href="ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">Chapter 18</a>).

**Why it is needed.** A sovereign partition running proprietary services is still one supplier’s technology. Technological sovereignty is built through portability and alternatives, not through location.

<a id="sec_17_1_5"></a>

### 17.1.5 Levels of Need

**Definition.** Levels of need grade how much sovereignty a workload requires, from none beyond standard terms to full independence.

**Purpose.** They let the enterprise apply sovereignty in proportion.

**What it includes.** Level 0: standard cloud with EU regions where personal data is involved. Level 1: data sovereignty with customer-controlled keys and EU processing. Level 2: operational sovereignty with EU-resident operations. Level 3: legal and technological sovereignty with an EU-controlled provider and no dependence on foreign control. The EU Cloud Sovereignty Framework uses comparable assurance levels for public procurement.

**Why it is needed.** Applying the highest level to every workload is expensive and rarely needed. Levels let most workloads stay on standard services while the few that need more get it.

**Example.** The retailer’s data was mostly customer, order, stock and supplier data. It held no classified data and served no defence customers.

> [!WARNING]
>
> ### Common Pitfall
>
> Sovereignty as one word. The board asks for a “sovereign cloud” and the enterprise moves everything to a sovereign partition. Costs rise, features lag, and the real concern, provider staff access to payroll data, could have been met with key control. Separate the dimensions and ask which one matters.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the default sovereignty level for new workloads.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Level 0: EU regions and standard terms | Most data is commercial and personal data stays in the EU | Lowest cost; residual foreign legal exposure |
> | Level 1: customer-controlled keys | Data is sensitive or customers ask | Good protection; key management effort |
> | Level 2 or 3 for all | Public sector or critical customers dominate | Highest assurance; cost and feature limits |

<a id="sec-european-rules"></a>

## 17.2 European Rules: Data Act, NIS2 and DORA

Several EU rules affect cloud sovereignty and dependence. This section summarizes those that matter for infrastructure strategy. <a href="#fig-17-2">Figure 17.2</a> shows the EU rules on cloud dependence and what each asks.



<a id="fig-17-2"></a>

![EU rules bearing on cloud dependence and what each asks](../../assets/diagrams/rendered/ch17-rules.png)

*Figure 17.2: EU rules bearing on cloud dependence and what each asks*



<a id="sec_17_2_1"></a>

### 17.2.1 GDPR and Data Transfers

**Definition.** The GDPR governs processing of personal data, including transfers to countries outside the European Economic Area.

**Purpose.** It sets the baseline for where personal data may go and under which safeguards.

**What it includes.** Lawful basis and processing agreements with providers. Transfers only with adequacy decisions, standard contractual clauses or other safeguards. Transfer impact assessments. Records of processing and sub-processors. Breach notification.

**Why it is needed.** Most cloud sovereignty questions start with personal data. GDPR compliance requires knowing where data and support access go.

<a id="sec_17_2_2"></a>

### 17.2.2 The Data Act

**Definition.** The <span data-source="eu-regulation-2023-2854">Data Act</span> is an EU regulation that, among other things, requires providers of data processing services to make switching between providers possible.

**Purpose.** It reduces lock-in by law.

**What it includes.** Applicable since 12 September 2025. Switching must be possible on at most two months’ notice, followed by a transition period. Switching charges are reduced to cost and prohibited from 12 January 2027. Obligations on export of data and digital assets, and on interoperability. Provisions on unlawful government access to non-personal data.

**Why it is needed.** The Data Act gives enterprises legal rights to leave. Using them still requires exit plans and portable designs (<a href="ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">Chapter 18</a>).

<a id="sec_17_2_3"></a>

### 17.2.3 NIS2

**Definition.** The <span data-source="eu-directive-2022-2555">NIS2 Directive</span> sets cybersecurity obligations for essential and important entities in specified sectors.

**Purpose.** It makes supply chain security, including cloud providers, a management duty.

**What it includes.** Risk-management measures, including supply chain security and business continuity. Management accountability. Incident reporting with early warnings within 24 hours. National transposition with varying details. Cloud providers are themselves in scope as digital infrastructure. The *Security Architecture Handbook*, [Chapter 22](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation) (Security Governance, Compliance and Regulation), covers the obligations.

**Why it is needed.** For entities in scope, provider dependence is no longer only a business risk; supervisors can ask how it is managed.

<a id="sec_17_2_4"></a>

### 17.2.4 DORA

**Definition.** The Digital Operational Resilience Act, <span data-source="eu-regulation-2022-2554">Regulation (EU) 2022/2554</span>, sets ICT risk rules for financial entities, including third-party risk.

**Purpose.** It obliges financial entities to manage cloud dependence and gives EU supervisors oversight of critical providers.

**What it includes.** Registers of ICT third-party arrangements. Contract requirements for services supporting critical functions. Exit strategies. Concentration assessments. Oversight of critical ICT third-party providers, the first of which were designated on 18 November 2025.

**Why it is needed.** DORA applies to financial entities directly. Its practices, such as registers, contract terms and exit strategies, are becoming the reference for other regulated sectors.

<a id="sec_17_2_5"></a>

### 17.2.5 Emerging Rules

**Definition.** Emerging rules are proposals and frameworks that may change sovereignty requirements in the coming years.

**Purpose.** They let the strategy anticipate change.

**What it includes.** The <span data-source="european-commission-2026-proposal-cloud-ai">Cloud and AI Development Act</span> proposed by the European Commission in June 2026. The proposal would let Member States designate acceleration zones for data centres, with faster permitting, which matters for siting decisions (<a href="ch06-data-centre-strategy.md#sec-data-centre-strategy">Chapter 6</a>). The <span data-source="european-commission-cloud-sovereignty-framework">EU Cloud Sovereignty Framework</span>, used in public procurement, which scores offerings on eight groups of criteria. National qualification schemes. Possible EU-level certification schemes for cloud services.

**Why it is needed.** Rules change faster than infrastructure. A strategy that tracks them can adjust placements before deadlines.

**Example.** The retailer was an important entity under NIS2 as the operator of an online marketplace ([Chapter 22 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation)). It was not a financial entity, but its auditors used DORA practices as a reference for exit strategies.

> [!WARNING]
>
> ### Common Pitfall
>
> Law read as marketing. A provider claims its sovereign region makes the enterprise “compliant with NIS2”. NIS2 obligations fall on the enterprise’s own risk management, which no region provides. Read the obligations, then map provider features to them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to track regulatory change affecting cloud.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Legal and compliance track, architecture assesses impact | Several rules apply and change | Timely; needs regular joint reviews |
> | Provider updates as the main source | Small enterprise, limited legal capacity | Cheap; biased and incomplete |
> | External advisers on demand | Rules apply rarely | Expert input; reactive |

<a id="sec-sector-country-rules"></a>

## 17.3 Sector and Country Rules

Beyond EU-wide rules, sectors and countries add their own requirements. This section covers the main kinds. <a href="#fig-17-3">Figure 17.3</a> stacks the EU, country, sector and customer requirements.



<a id="fig-17-3"></a>

![Layers of requirements: EU, country, sector and customer](../../assets/diagrams/rendered/ch17-sector.png)

*Figure 17.3: Layers of requirements: EU, country, sector and customer*



<a id="sec_17_3_1"></a>

### 17.3.1 Country Qualifications

**Definition.** Country qualifications are national schemes that certify cloud services for sovereignty and security, such as SecNumCloud in France.

**Purpose.** They give public and regulated buyers a recognized assurance.

**What it includes.** Requirements on location, operations, ownership and protection from foreign laws. Lists of qualified services. Use in public procurement and some regulated sectors. Different schemes in different countries.

**Why it is needed.** A workload sold to a public customer in one country may need a service qualified in that country. Knowing the schemes avoids late surprises.

<a id="sec_17_3_2"></a>

### 17.3.2 Health and Personal Data Rules

**Definition.** Health and special-category data rules add location, certification and access requirements for sensitive personal data.

**Purpose.** They protect the most sensitive personal data.

**What it includes.** National hosting certifications for health data in some countries. Stricter access and logging. Data protection impact assessments. Restrictions on secondary use.

**Why it is needed.** Enterprises that handle health data, such as pharmacies in a retail group, inherit these rules for those workloads.

<a id="sec_17_3_3"></a>

### 17.3.3 Public Sector Customers

**Definition.** Public sector customers often require sovereignty levels, qualifications and contract terms beyond the law.

**Purpose.** They make sovereignty a sales requirement.

**What it includes.** Tender requirements on location, qualification and operators. Scoring by frameworks such as the EU Cloud Sovereignty Framework. Security clearances for operators. Exit and audit rights.

**Why it is needed.** For enterprises that sell to governments, sovereignty decides revenue, not only risk.

<a id="sec_17_3_4"></a>

### 17.3.4 Payment and Card Data

**Definition.** Payment and card data rules, such as those of the payment card industry, set security requirements for systems handling card data.

**Purpose.** They define controls for the card data environment.

**What it includes.** Segmentation and scope. Encryption and key management. Provider attestations of compliance. Shared responsibility documents. Location is not usually restricted, but controls are.

**Why it is needed.** Card data rules rarely require sovereignty, but they require evidence from providers. Contracts and attestations must provide it.

<a id="sec_17_3_5"></a>

### 17.3.5 Contractual Requirements

**Definition.** Contractual requirements are commitments to customers and partners about data location, processing and operations.

**Purpose.** They often exceed legal requirements and are enforceable.

**What it includes.** Data location clauses in customer contracts. Commitments in privacy notices. Franchise and partner agreements. Insurance requirements. A register of commitments linked to data and workloads.

**Why it is needed.** Enterprises often promise more than the law requires, then forget. A register prevents breaches of contract during migrations.

**Example.** The retailer’s pharmacy concessions in two countries held prescription data under national health data rules. Those workloads needed a certified hosting service in each country.

> [!WARNING]
>
> ### Common Pitfall
>
> Forgotten promises. A privacy notice states that customer data never leaves the country. The new analytics platform replicates to a second EU region abroad. Keep a register of commitments and check placements against it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where health data of a retail pharmacy business is hosted.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Certified national service | National rules require it | Compliant; another provider and integration |
> | Primary cloud region with certification | The primary provider holds the national certification | Fewer providers; check scope of certification |
> | Keep in colocation | No certified cloud service fits | Control; ages with the colocation estate |

<a id="sec-sovereign-offerings-limits"></a>

## 17.4 Sovereign Offerings and Their Limits

Providers offer sovereign clouds in several forms. This section examines what they provide and what they do not. <a href="#fig-17-4">Figure 17.4</a> compares the sovereign offerings by what each changes.



<a id="fig-17-4"></a>

![Forms of sovereign offering and what each changes](../../assets/diagrams/rendered/ch17-offers.png)

*Figure 17.4: Forms of sovereign offering and what each changes*



<a id="sec_17_4_1"></a>

### 17.4.1 EU Regions and Data Boundaries

**Definition.** EU regions with data boundaries are standard cloud regions with commitments to keep data and some processing in the EU.

**Purpose.** They meet data sovereignty needs with the full service catalogue.

**What it includes.** Storage and processing in EU regions. Commitments for support data and logs. Customer-managed keys. Transparency on remaining transfers. The parent company remains subject to its home laws.

**Why it is needed.** For most enterprise workloads, data boundaries with key control are enough and cost nothing extra.

<a id="sec_17_4_2"></a>

### 17.4.2 Separate Sovereign Partitions

**Definition.** A separate sovereign partition is a cloud operated by a provider’s EU entity, with EU-resident staff and separate control systems.

**Purpose.** It adds operational sovereignty while keeping the provider’s technology.

**What it includes.** Separate identity, billing and control planes. Operations by EU residents. Governance by an EU entity. A smaller service catalogue that grows over time. Higher prices in some cases.

**Why it is needed.** Partitions reduce operational exposure. Their legal independence depends on governance and on the parent’s obligations, which must be assessed case by case.

<a id="sec_17_4_3"></a>

### 17.4.3 Joint Ventures and Licensed Operators

**Definition.** Joint ventures and licensed operators run a provider’s technology under the control of a local company.

**Purpose.** They aim to combine hyperscaler technology with local legal control.

**What it includes.** Local ownership and operations. Technology licensed from the hyperscaler. National qualifications in some cases. Dependence on the licensor for updates and features. Service catalogues that lag.

**Why it is needed.** These offerings can meet national qualification schemes. They remain dependent on the licensor’s technology, which affects technological sovereignty.

<a id="sec_17_4_4"></a>

### 17.4.4 European Providers

**Definition.** European providers are cloud providers headquartered and controlled in Europe.

**Purpose.** They give the strongest legal sovereignty for workloads that need it.

**What it includes.** EU ownership and jurisdiction. Often open-source based services. Smaller catalogues and regions. Some hold national qualifications. <a href="ch03-sourcing-models-and-provider-selection.md#sec-sourcing-provider-selection">Chapter 3</a> lists examples.

**Why it is needed.** For the few workloads that need full sovereignty, European providers are often the most credible option.

<a id="sec_17_4_5"></a>

### 17.4.5 Limits to Check

**Definition.** Limits to check are the questions that reveal what a sovereign offering does not provide.

**Purpose.** They prevent paying for sovereignty that is not delivered.

**What it includes.** Who can push software updates, and can the enterprise delay them? Can the service run if links to the parent are cut, and for how long? Who holds keys, and where are key services operated? Which services are missing compared with the global cloud? What do contracts say about foreign orders? What would exit cost?

**Why it is needed.** Sovereign labels differ greatly in substance. These questions reveal the substance.

**Example.** The retailer’s primary provider offered a sovereign partition in the EU. Its catalogue lacked two managed services the order platform used.

> [!WARNING]
>
> ### Common Pitfall
>
> Sovereignty by label. The enterprise moves workloads to a sovereign offering, then finds that updates and key services still depend on the parent’s global systems. Ask the limit questions before choosing.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where workloads with operational sovereignty needs run.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Provider’s sovereign partition | Services needed are in its catalogue | Familiar tools; residual dependence on parent technology |
> | Joint venture or licensed operator | National qualification is required | Qualified; catalogue lag and licensor dependence |
> | European provider | Legal sovereignty is essential | Strongest control; more design work |

<a id="sec-assessing-sovereignty"></a>

## 17.5 Assessing a Sovereignty Requirement

A sovereignty requirement must be turned into concrete controls. This section gives a method. <a href="#fig-17-5">Figure 17.5</a> follows a sovereignty requirement from question to controls.



<a id="fig-17-5"></a>

![Assessing a sovereignty requirement, from question to controls](../../assets/diagrams/rendered/ch17-assess.png)

*Figure 17.5: Assessing a sovereignty requirement, from question to controls*



<a id="sec_17_5_1"></a>

### 17.5.1 Clarifying the Question

**Definition.** Clarifying the question identifies which sovereignty dimension the requester cares about and why.

**Purpose.** It avoids answering a different question from the one asked.

**What it includes.** Who asks: board, customer, regulator, works council. What they fear: foreign access, disruption, lock-in, publicity. Which data and services they mean. Deadline and form of answer.

**Why it is needed.** “Is our cloud sovereign?” can mean five different things. Asking first saves months of work on the wrong answer.

<a id="sec_17_5_2"></a>

### 17.5.2 Classifying Data and Obligations

**Definition.** Classifying data and obligations maps each workload’s data to the laws, contracts and sector rules that apply.

**Purpose.** It shows where sovereignty is required and where it is preference.

**What it includes.** Data classes from the data governance policy. Legal obligations by class and country. Contractual commitments. Sector rules. Results recorded per workload in the inventory.

**Why it is needed.** Most data carries no sovereignty obligation beyond the GDPR. Classification shows how small the demanding part often is.

<a id="sec_17_5_3"></a>

### 17.5.3 Choosing Levels and Controls

**Definition.** Choosing levels and controls assigns a sovereignty level to each workload and the controls to meet it.

**Purpose.** It turns requirements into designs.

**What it includes.** Level per workload. Controls per level: region, key control, provider partition, provider choice, portability. Placement updates (<a href="ch05-workload-placement-strategy.md#sec-workload-placement">Chapter 5</a>). Costs per level.

**Why it is needed.** Explicit levels make the cost of sovereignty visible and proportional.

<a id="sec_17_5_4"></a>

### 17.5.4 Residual Risk

**Definition.** Residual risk is the sovereignty exposure that remains after controls, accepted by the accountable owner.

**Purpose.** It makes the board’s decision explicit.

**What it includes.** Description of remaining exposure, such as parent company legal reach. Likelihood and impact. Mitigations such as exit plans and encryption. Formal acceptance with a review date.

**Why it is needed.** No control removes all exposure. Recorded acceptance shows the board decided knowingly.

<a id="sec_17_5_5"></a>

### 17.5.5 Reviewing the Position

**Definition.** Reviewing the sovereignty position updates assessments as laws, offerings and the enterprise change.

**Purpose.** It keeps the answer current.

**What it includes.** Yearly review with the strategy. Triggers: new laws, new offerings, new customers, incidents. Updates to levels and placements.

**Why it is needed.** Sovereignty answers age quickly as rules and offerings change.

**Example.** The retailer’s assessment classified its workloads: 128 at level 0, 19 at level 1 with customer-managed keys, 3 at level 2 (pharmacy data), none at level 3.

> [!WARNING]
>
> ### Common Pitfall
>
> A once-only answer. The board receives a sovereignty assessment and files it. Two years later a new customer contract requires national operations, and nobody knows which workloads are affected. Keep levels in the inventory and review yearly.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how sovereignty is managed across the estate.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Levels per workload in the inventory | Many workloads with mixed needs | Proportional and auditable; needs classification |
> | Enterprise-wide level | Needs are uniform | Simple; over- or under-protection |
> | Case by case | Questions are rare | Low effort; inconsistent answers |

*Developed as a case:* [A landing zone that grows from 42 to 120 accounts, and a two-page answer on sovereignty](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/landing-zone-sovereignty/index.html).

<a id="sec-board-sovereignty-question"></a>

## 17.6 Worked Example — Answering the Board’s Sovereignty Question

**Context and constraints.** In year 1, after press reports on foreign access to cloud data, the retailer’s board asked: “Is our data safe from foreign governments, and could a foreign decision stop our business?”

About 75 % of workloads were heading to one hyperscaler (<a href="ch03-sourcing-models-and-provider-selection.md#sec-sourcing-provider-selection">Chapter 3</a>). The retailer was an important entity under NIS2 as the operator of an online marketplace ([Chapter 22 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation)). Two countries’ pharmacy concessions held health data.

**Approach.** The chief architect, the data protection officer and the general counsel ran the assessment in six weeks. They split the question into two: data access, and continuity.

<a id="tbl-17-1"></a>



Table 17.1: The retailer’s sovereignty assessment

| Concern | Finding | Control |
|:---|:---|:---|
| Foreign access to data | Parent company subject to foreign orders; data in EU regions | Customer-managed keys for 19 workloads with sensitive data; contract notification commitments |
| Disruption by foreign decision | Unlikely but high impact for 19 important-service applications | Exit plans and annual restore test in an alternative environment (<a href="ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">Chapter 18</a>) |
| Health data | National rules apply | Certified national hosting for 3 workloads |
| Lock-in | Data Act switching rights from 2025; no switching charges from 2027 | Portable formats for order, stock and payment data |



**Decisions.** The board accepted the residual legal exposure with these controls, and asked for a yearly review. It rejected moving everything to the provider’s sovereign partition, which lacked two managed services and would have cost about 15 % more. <a href="#fig-17-6">Figure 17.6</a> follows the two concerns to their levels and controls.



<a id="fig-17-6"></a>

![Answering the sovereignty question: two concerns, levels and controls. Dashed arrows: the failure path and its fix](../../assets/diagrams/rendered/ch17-sov.png)

*Figure 17.6: Answering the sovereignty question: two concerns, levels and controls. Dashed arrows: the failure path and its fix*



**Failure scenario.** The first design for customer-managed keys used the provider’s key service. Counsel noted that the provider could still be compelled to use keys it operated. For the five most sensitive workloads, the design moved to an external key manager held by the retailer. The provider’s service called out to it. This added latency to some operations and required a new operations runbook.

**Outcome.** The board received a two-page answer with levels, controls and accepted risk. The assessment became an appendix of the infrastructure strategy, reviewed each January (<a href="ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">Chapter 1</a>). Customers asking similar questions received a summary.

> [!NOTE]
>
> ### Review Checklist — Sovereignty, Regulation and Data Residency
>
> - □ Sovereignty questions are clarified by dimension: data, operations, law, technology.
> - □ Each workload has a sovereignty level recorded in the inventory.
> - □ Personal data transfers and sub-processors are known for every provider.
> - □ Data Act switching rights are reflected in contracts and exit plans.
> - □ NIS2 and, where relevant, DORA obligations are mapped to provider controls.
> - □ Country qualifications and sector rules are known for each country served.
> - □ Sovereign offerings are tested with the limit questions before adoption.
> - □ Residual sovereignty risk is accepted by the accountable owner and reviewed yearly.

*Developed as a case:* [A landing zone that grows from 42 to 120 accounts, and a two-page answer on sovereignty](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/landing-zone-sovereignty/index.html).

<a id="sec_17_7"></a>

## 17.7 Chapter Review

<a id="sec_17_7_1"></a>

### 17.7.1 Key Takeaways

- Sovereignty has four dimensions: data, operations, law and technology; each needs different controls.
- Levels per workload apply sovereignty in proportion; most workloads need EU regions and key control.
- EU rules such as the GDPR, the Data Act, NIS2 and DORA shape cloud dependence and exit.
- Country qualifications, sector rules and customer contracts add requirements beyond the law.
- Sovereign offerings differ in substance; a few questions reveal their limits.
- The board decides residual risk knowingly, with a yearly review.

<a id="sec_17_7_2"></a>

### 17.7.2 Review Questions

1.  What does your board mean when it asks about sovereignty?
2.  Which of your workloads hold data with legal or contractual location requirements?
3.  Who holds and operates the keys to your most sensitive cloud data?
4.  What would happen to your business if a foreign decision stopped your primary provider?
5.  Which sovereign offerings have you assessed, and what did the limit questions reveal?

<a id="sec_17_8"></a>

## 17.8 Further Reading

- *Enterprise Architecture Handbook*, [Chapter 14](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy) (Cloud and Platform Strategy), Section 14.3 (Multi-Cloud, Sovereignty and Exit).
- *Security Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture) (Cloud Security Architecture), Section 12.5 on multi-cloud and sovereignty controls.
- *Security Architecture Handbook*, [Chapter 22](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation) (Security Governance, Compliance and Regulation), Section 22.2 on the regulatory landscape.
- <span data-source="eu-regulation-2023-2854">Data Act</span>, Chapter VI on switching and Chapter VII on unlawful international government access.
- <span data-source="european-commission-cloud-sovereignty-framework">EU Cloud Sovereignty Framework</span>: criteria and assurance levels.

---

← [16. Landing Zones, Identity and Guardrails](ch16-landing-zones-identity-and-guardrails.md) · [Contents](../../README.md) · [18. Concentration, Exit and Provider Risk](ch18-concentration-exit-and-provider-risk.md) →
