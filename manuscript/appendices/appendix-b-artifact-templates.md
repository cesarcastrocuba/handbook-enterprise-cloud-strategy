← [Appendix A — Worked Cloud Strategy Cases on the Reference Scenario](appendix-a-worked-cloud-strategy-cases.md) · [Contents](../../README.md) · [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) →

<a id="sec_app_b"></a>

# Appendix B — Cloud Strategy Artifact Templates

These templates turn the decisions of the chapters into records that can be reviewed, versioned and found again. Each is short on purpose: one to three pages. Keep them where the decision is governed, with an owner and a review date. Fields marked as required are the minimum for a review (Appendix D).

<a id="tbl-b-1"></a>



Table B.1: Artifacts of cloud and infrastructure strategy

| Artifact | Purpose | Main chapters |
|:---|:---|:---|
| Infrastructure strategy on a page | The direction in one page that leaders read | 1, 23 |
| Estate inventory row | One host, service or site with owner and dependencies | 2 |
| Provider assessment | One provider against the selection criteria | 3, 18 |
| Commitment model | A cloud commitment before signature | 4 |
| Placement record | Where one workload runs and why | 5 |
| Data centre exit plan | How a site closes | 6 |
| Store or edge kit standard | The standard for one kind of site | 8 |
| Network service definition | One network service offered to the enterprise | 10, 12 |
| Address and name allocation | One block of addresses or one zone | 13 |
| Landing zone release | A change to the landing zone | 16 |
| Sovereignty assessment | The answer for one workload or the estate | 17 |
| Exit plan | How the enterprise leaves one provider | 18 |
| Resilience tier record | One application’s tier and proof | 19 |
| Infrastructure scorecard | The quarterly view of the estate | 23 |



<a id="sec_b_1"></a>

## B.1 Infrastructure Strategy on a Page

<a id="tbl-b-2"></a>



Table B.2: Template for an infrastructure strategy on a page

| Field | Content |
|:---|:---|
| Business goals served (required) | Three to six objectives taken from the business strategy |
| Principles (required) | Five to eight principles, each with its rationale and implication |
| Placement defaults | Default place per workload type, with a link to the placement policy |
| Sourcing posture | Primary provider, other providers and the conditions for adding one |
| Network direction | Transport, hubs and security service model in one paragraph |
| Risk posture | Sovereignty levels, exit targets and resilience tiers |
| Roadmap | Initiatives by year, with owners and dependencies |
| Indicators | The scorecard measures and their targets |
| Owner and review date (required) | Accountable executive; next yearly review |



<a id="sec_b_2"></a>

## B.2 Estate Inventory Row

<a id="tbl-b-3"></a>



Table B.3: Template for an estate inventory row

| Field | Content |
|:---|:---|
| Identifier | Unique name, as in monitoring and billing |
| Kind and place | Virtual machine, physical server, cloud resource, store node; site or account |
| Owner (required) | Team and named person who answer for it |
| Applications and services | What runs on it and the business service it supports |
| Contract | Contract or commitment that pays for it |
| Support end | End of vendor support for hardware and software |
| Dependencies | Observed flows in and out, with the date of observation |
| Last checked | Date the row was last reconciled |



<a id="sec_b_3"></a>

## B.3 Provider Assessment

<a id="tbl-b-4"></a>



Table B.4: Template for a provider assessment

| Field | Content |
|:---|:---|
| Provider and offer | Name, offer, regions or sites in scope |
| Thresholds (required) | Pass or fail on mandatory criteria: regions, certifications, services |
| Fit, commercial, risk and exit scores | Weighted scores with evidence for each |
| Concentration | Other services already bought from the same provider or group |
| Jurisdiction and sovereignty | Laws that apply and the sovereignty level the offer supports |
| Exit route | Data formats, notice, assistance and the target provider |
| Tier | Tier 1, 2 or 3 in the third-party register |



<a id="sec_b_4"></a>

## B.4 Commitment Model

<a id="tbl-b-5"></a>



Table B.5: Template for a commitment model

| Field | Content |
|:---|:---|
| Forecast | Expected spend per year from the migration plan, with ranges |
| Commitment size | Share of the forecast committed, usually 70 to 85 % |
| Flexibility clauses (required) | Carry-over, shifting between services, release on retirement |
| Marketplace and licences | What may count toward the commitment |
| Shortfall scenario | What happens if a wave slips by six months |
| Exit terms | Assistance, notice of service retirement, data return |



<a id="sec_b_5"></a>

## B.5 Placement Record

<a id="tbl-b-6"></a>



Table B.6: Template for a placement record

| Field | Content |
|:---|:---|
| Application and owner | Name, owner and business service |
| Placement (required) | Public cloud, SaaS, private, colocation, edge or retire |
| Tests applied | Data and law, autonomy per function, licence, resilience |
| Exception | Reason, approver and review date, if the default does not apply |
| Target date | Wave or quarter of the move |
| Sovereignty level and resilience tier | Values set by Chapters <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-regulation-residency">17</a> and <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-infrastructure-resilience-strategy">19</a> |



<a id="sec_b_6"></a>

## B.6 Data Centre Exit Plan

<a id="tbl-b-7"></a>



Table B.7: Template for a data centre exit plan

| Field | Content |
|:---|:---|
| Scope | Halls, hosts, network and shared services in the site |
| Dates (required) | Lease notice, hall closures and handover |
| Disposition per system | Move, rebuild, retire, replace, with the receiving place |
| Shared services | Directory, backup, monitoring, time, print, file transfer: each with a new home |
| People | Staff roles, retention and new roles |
| Decommissioning | Data sanitization, asset disposal and certificates |



<a id="sec_b_7"></a>

## B.7 Store or Edge Kit Standard

<a id="tbl-b-8"></a>



Table B.8: Template for a store or edge kit standard

| Field     | Content                                                    |
|:----------|:-----------------------------------------------------------|
| Workloads | What must run locally and for how long without the network |
| Hardware  | Node models, count per site, spares                        |
| Platform  | Operating system, orchestrator, update rings               |
| Network   | Router, backup link, Wi-Fi                                 |
| Support   | Replacement time, field service, remote recovery           |
| Lifecycle | Refresh period and end-of-support date                     |



<a id="sec_b_8"></a>

## B.8 Network Service Definition

<a id="tbl-b-9"></a>



Table B.9: Template for a network service definition

| Field | Content |
|:---|:---|
| Service | Store connectivity, cloud connectivity, internet, remote access, partner links |
| Levels | Bandwidth, availability and repair targets |
| Design | Transport, hubs, security inspection, backup path |
| Standards | Addressing, naming and reference designs used |
| Supplier | Carrier, provider or internal team |
| Owner and cost | Owner and yearly cost |



<a id="sec_b_9"></a>

## B.9 Address and Name Allocation

<a id="tbl-b-10"></a>



Table B.10: Template for an address and name allocation

| Field                   | Content                                        |
|:------------------------|:-----------------------------------------------|
| Block or zone           | Range or domain                                |
| Use                     | Site, account, environment, region             |
| Owner                   | Team responsible                               |
| Source of truth         | Where the allocation is recorded               |
| Overlaps and exceptions | Known overlaps and translation, with end dates |



<a id="sec_b_10"></a>

## B.10 Landing Zone Release

<a id="tbl-b-11"></a>



Table B.11: Template for a landing zone release

| Field                    | Content                                          |
|:-------------------------|:-------------------------------------------------|
| Version and date         | Release identifier                               |
| Changes                  | Policies, accounts, networks or identity changes |
| Effect                   | Preventive or detective; accounts affected       |
| Rollout rings (required) | Sandbox, non-production, production; dates       |
| Rollback                 | How to revert                                    |
| Communication            | Notes sent to account owners                     |



<a id="sec_b_11"></a>

## B.11 Sovereignty Assessment

<a id="tbl-b-12"></a>



Table B.12: Template for a sovereignty assessment

| Field              | Content                                        |
|:-------------------|:-----------------------------------------------|
| Question           | What the board, a customer or a regulator asks |
| Workloads in scope | Applications and data                          |
| Level (required)   | Level 0 to 3, with the reasons                 |
| Controls           | Region, keys, operations, contracts            |
| Residual risk      | What remains and who accepted it               |



<a id="sec_b_12"></a>

## B.12 Exit Plan

<a id="tbl-b-13"></a>



Table B.13: Template for an exit plan

| Field                 | Content                                             |
|:----------------------|:----------------------------------------------------|
| Provider and services | Scope of the plan                                   |
| Scenarios (required)  | Stressed exit and planned exit, with time targets   |
| Target                | Where workloads and data go                         |
| Data                  | Exports, formats, frequency and location            |
| Dependencies          | Identity, secrets, keys, networks, managed services |
| Test                  | Last test date, result and next test                |



<a id="sec_b_13"></a>

## B.13 Resilience Tier Record

<a id="tbl-b-14"></a>



Table B.14: Template for a resilience tier record

| Field                   | Content                                       |
|:------------------------|:----------------------------------------------|
| Application and service | Name and business service                     |
| Tier (required)         | Tier 0 to 3                                   |
| Tolerance and targets   | Impact tolerance, recovery time and point     |
| Design                  | Zones, regions, edge autonomy, recovery vault |
| Last test               | Date and measured recovery                    |



<a id="sec_b_14"></a>

## B.14 Infrastructure Scorecard

<a id="tbl-b-15"></a>



Table B.15: Template for an infrastructure scorecard

| Field | Content |
|:---|:---|
| Indicator | Name and definition |
| Dimension | Cost, resilience, security, agility, sustainability, modernization |
| Baseline and target | Value at year 0 and target by date |
| Current value | With trend |
| Owner and source | Who reports it and from where |

---

← [Appendix A — Worked Cloud Strategy Cases on the Reference Scenario](appendix-a-worked-cloud-strategy-cases.md) · [Contents](../../README.md) · [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) →
