← [Introduction](introduction.md) · [Contents](../../README.md) · [1. Cloud and Infrastructure Strategy Foundations](../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md) →

<a id="sec_the_cloud_strategist_role"></a>

# The Cloud Strategist Role

Cloud strategists are often described by a slogan: cloud first, cloud smart, or the exit from the data centre. The slogan matters less than the decisions behind it. The work is deciding, with others, from whom the enterprise buys its infrastructure, where each workload runs and how sites, people and clouds are joined. Then it is keeping those decisions true while providers, prices, laws and the business all change.

This section describes what the role decides, how it works with others and what it takes. It does not describe a job title. In small organizations, an enterprise architect, the head of infrastructure or the chief technology officer carries the role. In large ones, a cloud strategy office or a cloud centre of excellence shares it with the network and data centre leads.

<a id="B_sec_responsibilities_and_ac_a561b91956"></a>

## Responsibilities and Accountabilities

<div class="rc2-list-group">

1.  **Strategy.** Write and maintain the infrastructure strategy, principles and roadmap, tied to business goals (Chapters <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">1</a> and <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-measuring-evolving-estate">23</a>).
2.  **Estate.** Keep a true view of sites, hosts, services, contracts and dependencies (<a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>).
3.  **Sourcing.** Prepare provider selections, commitments, contract terms and licence positions with procurement (Chapters <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec-sourcing-provider-selection">3</a>, <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">4</a> and <a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-network-sourcing-wireless">14</a>).
4.  **Placement.** Own the placement policy and the migration portfolio, including data centre exits and edge standards (Chapters <a href="../chapters/ch05-workload-placement-strategy.md#sec-workload-placement">5</a>–<a href="../chapters/ch09-migration-and-modernization-portfolio.md#sec-migration-modernization-portfolio">9</a>).
5.  **Networks.** Set, with the network lead, the network strategy, connectivity model and addressing and naming standards (Chapters <a href="../chapters/ch10-enterprise-network-strategy.md#sec-enterprise-network-strategy">10</a>–<a href="../chapters/ch13-addressing-naming-and-network-standards.md#sec-addressing-naming-standards">13</a>).
6.  **Governance.** Shape the operating model and the landing zone design, and the guardrails that let teams move fast safely (Chapters <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec-cloud-operating-model">15</a> and <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">16</a>).
7.  **Risk.** Answer sovereignty, concentration, exit and resilience questions with evidence (Chapters <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-regulation-residency">17</a>–<a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-infrastructure-resilience-strategy">19</a>).
8.  **Value.** Keep the estate standard, sustainable, ready for AI and measured in business units (Chapters <a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec-infrastructure-standards-lifecycle">20</a>–<a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-measuring-evolving-estate">23</a>).

</div>

The cloud strategist is accountable for the reasons behind each strategic infrastructure decision, and for recording them. The head of infrastructure or cloud platform is accountable for running the estate. Procurement is accountable for the contract; risk and legal for the assessment of regulation and exit. None of these can be delegated to a provider’s account team.

<a id="B_sec_what_the_role_decides_a_df66381ad4"></a>

## What the Role Decides and What It Does Not

<a id="tbl-0-7"></a>



Table 0.7: What the cloud strategist decides, and with whom

| Question | The cloud strategist | Others |
|:---|:---|:---|
| Which provider is primary? | Prepares the selection and the recommendation | Executive committee decides; procurement negotiates |
| Where does a new workload run? | Owns the placement policy | Solution architect applies it; exceptions to the board |
| How large a commitment do we sign? | Models demand and risk | Finance and procurement decide and sign |
| When does the data centre close? | Plans the exit and its waves | Executive sponsor approves; infrastructure runs it |
| Which network services and carriers? | Sets direction and criteria | Network lead designs and tenders |
| Which guardrails apply to every account? | Proposes the design and its principles | Cloud platform team builds; security approves |
| Is this sovereign enough? | Prepares the assessment | Legal, risk and the data protection officer conclude |
| How are servers and networks built? | Reviews against the standards | Engineers build and run them |



<a id="B_sec_working_with_other_peop_787cd5cfad"></a>

## Working with Other People

<a id="tbl-0-8"></a>



Table 0.8: Typical allocation of activities (R responsible, A accountable, C consulted, I informed)

| Activity | Cloud strategist | Infrastructure, platform and network leads | Procurement and finance | Security and risk |
|:---|:---|:---|:---|:---|
| Infrastructure strategy and roadmap | A/R | C | C | C |
| Provider selection and commitment | R | C | A | C |
| Placement policy and exceptions | A/R | C | I | C |
| Landing zone design | R | A | I | C |
| Network strategy and standards | C | A/R | I | C |
| Sovereignty and exit assessments | R | C | C | A |
| Resilience tiers and tests | C | A/R | I | C |
| Infrastructure scorecard | A/R | C | C | C |



**Business leaders** want speed, cost and no surprises. They rarely want to hear about regions or carriers. The strategist translates their goals into infrastructure choices and tells them honestly what each choice costs and risks.

**Platform and infrastructure teams** run what the strategy decides. They need a small set of providers, standards that hold, and early warning of large demands. The strategist protects them from a fifth provider chosen by one project.

**Procurement and finance** sign the contracts and carry the commitments. They need demand forecasts and clear criteria. Their negotiation is stronger when the exit plan is real.

**Security, risk and legal**, described in the *Security Architecture Handbook* and the *Enterprise AI Governance Handbook*, test the strategy against threats, laws and dependence. Their findings are the most valuable criticism the role receives.

**Architects of solutions**, described in the *Cloud and Network Architecture Handbook*, apply the placement policy and the landing zone to each system. They return what the policy did not foresee.

<a id="B_sec_competencies_and_career_106fc45c70"></a>

## Competencies and Career Paths

- **Economics.** Reading a price list, a commitment and a licence agreement, and estimating total cost over five years.
- **Breadth.** Knowing enough about compute, storage, networks, identity and data to judge a design.
- **Networks.** Understanding how sites, carriers, interconnects and the internet join, and where they break.
- **Regulation.** Knowing which laws apply to where data and services run, and when to call a lawyer.
- **Negotiation.** Holding a position with providers whose account teams are better prepared.
- **Writing.** Stating a strategy on a few pages that leaders read and engineers can apply.
- **Scepticism about slogans.** Asking what “cloud first” or “sovereign” means for a given workload.

<a id="tbl-0-9"></a>



Table 0.9: Paths into the role

| Origin | Brings | Usually needs to develop |
|:---|:---|:---|
| Infrastructure and data centres | Operations, hardware, facilities | Cloud economics, contracts, business language |
| Cloud engineering | Services, automation, landing zones | Networks, sourcing, long-term trade-offs |
| Network engineering | Carriers, routing, security | Cloud services, placement, finance |
| Enterprise architecture | Strategy, capabilities, portfolios | Depth in infrastructure and networks |
| Vendor or sourcing management | Contracts, negotiation, risk | Technology depth |



<a id="B_sec_anti_patterns_manuscrip_2cc0680e34"></a>

## Anti-Patterns

- **The slogan owner.** Declares “all in on cloud” and leaves every placement decision to projects.
- **The collector.** Adds a provider for every project, because each offers one better service.
- **The single-source loyalist.** Treats the primary provider as a partner that cannot fail or raise prices.
- **The gatekeeper.** Approves every account and every network change, and becomes the queue that teams route around.
- **The spreadsheet strategist.** Builds a business case on list prices and discovers egress, licences and staff later.
- **The network afterthought.** Plans migrations and learns about addresses, bandwidth and carriers in the cutover weekend.
- **The exit plan on paper.** Writes an exit plan that has never been tested and would take three years.

The role is rewarding because its decisions last. A provider choice, a data centre exit or a network design shapes the enterprise for a decade. It is demanding for the same reason.

---

← [Introduction](introduction.md) · [Contents](../../README.md) · [1. Cloud and Infrastructure Strategy Foundations](../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md) →
