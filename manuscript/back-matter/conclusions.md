← [23. Measuring and Evolving the Estate](../chapters/ch23-measuring-and-evolving-the-estate.md) · [Contents](../../README.md) · [Appendix A — Worked Cloud Strategy Cases on the Reference Scenario](../appendices/appendix-a-worked-cloud-strategy-cases.md) →

<a id="sec_conclusions"></a>

# Conclusions

The chapters of this handbook answer different questions, from the choice of a provider to the size of a store’s 5G antenna. Behind them sit a few principles that hold across all of them. This closing chapter states those principles, shows how the chapters connect and follows the retailer’s estate as one story.

<a id="B_sec_cross_cutting_principle_5e3e8f9b1a"></a>

## Cross-Cutting Principles

<div class="rc2-list-group">

1.  **Strategy before slogans.** “Cloud first” decides nothing. A placement policy with criteria, defaults and exceptions decides where each workload runs (Chapters <a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">1</a> and <a href="../chapters/ch05-workload-placement-strategy.md#sec-workload-placement">5</a>).
2.  **Know the estate.** Decisions made on an inventory that is half wrong are half wrong. Keep the inventory true through the processes that change it (<a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>).
3.  **Buy with the exit in mind.** Every provider choice, commitment and contract carries its exit: data formats, terms, notice and a plan that has been tested (Chapters <a href="../chapters/ch03-sourcing-models-and-provider-selection.md#sec-sourcing-provider-selection">3</a>, <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">4</a> and <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">18</a>).
4.  **Place by evidence.** Each workload goes where its data, latency, rules, cost and team fit best. Moving back is a placement decision, not a failure (Chapters <a href="../chapters/ch05-workload-placement-strategy.md#sec-workload-placement">5</a>–<a href="../chapters/ch07-private-and-hybrid-cloud.md#sec-private-hybrid-cloud">7</a>).
5.  **The network is part of the plan.** Addresses, bandwidth, carriers and interconnects decide whether migrations and new sites work on the day (Chapters <a href="../chapters/ch10-enterprise-network-strategy.md#sec-enterprise-network-strategy">10</a>–<a href="../chapters/ch14-network-sourcing-and-wireless.md#sec-network-sourcing-wireless">14</a>).
6.  **Guardrails, not gates.** Landing zones, policies and account vending let teams move fast within limits. Gates that every change must pass become queues (Chapters <a href="../chapters/ch15-cloud-operating-model-and-organization.md#sec-cloud-operating-model">15</a> and <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">16</a>).
7.  **Sovereignty and resilience are specific.** Answer them per workload and per scenario with evidence, not with a label (Chapters <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-regulation-residency">17</a>–<a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-infrastructure-resilience-strategy">19</a>).
8.  **Fewer, better standards.** A small catalogue of images, platforms and products, kept current, beats a large one nobody follows (<a href="../chapters/ch20-infrastructure-standards-and-lifecycle.md#sec-infrastructure-standards-lifecycle">Chapter 20</a>).
9.  **Measure in business units.** Cost, emissions and capacity per order or per store show whether the estate improves; totals alone mislead (Chapters <a href="../chapters/ch21-sustainable-infrastructure.md#sec-sustainable-infrastructure">21</a>–<a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-measuring-evolving-estate">23</a>).

</div>

<a id="B_sec_how_the_chapters_fit_to_27460e5fd1"></a>

## How the Chapters Fit Together

The parts follow the life of an infrastructure strategy. Part I sets the direction, finds out what exists and decides from whom to buy. Part II decides where each workload runs and how it moves. Part III joins sites, people and clouds. Part IV sets the rules and protects the enterprise from providers that fail, laws that change and outages that come. Part V keeps the estate current, sustainable and worth its cost, and tells leaders whether it is.

The chapters also lean on each other. The placement policy of <a href="../chapters/ch05-workload-placement-strategy.md#sec-workload-placement">Chapter 5</a> needs the inventory of <a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a> and the contracts of <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">Chapter 4</a>. The data centre exit of <a href="../chapters/ch06-data-centre-strategy.md#sec-data-centre-strategy">Chapter 6</a> depends on the network hub of <a href="../chapters/ch12-connecting-sites-and-clouds.md#sec-connecting-sites-clouds">Chapter 12</a>. The landing zone of <a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">Chapter 16</a> carries the sovereignty controls of <a href="../chapters/ch17-sovereignty-regulation-and-data-residency.md#sec-sovereignty-regulation-residency">Chapter 17</a>. It also carries the exit exports of <a href="../chapters/ch18-concentration-exit-and-provider-risk.md#sec-concentration-exit-provider-risk">Chapter 18</a> and the recovery accounts of <a href="../chapters/ch19-infrastructure-resilience-strategy.md#sec-infrastructure-resilience-strategy">Chapter 19</a>. The scorecard of <a href="../chapters/ch23-measuring-and-evolving-the-estate.md#sec-measuring-evolving-estate">Chapter 23</a> measures what all the others promised.

The series around this book divides the work further. The *Cloud and Network Architecture Handbook* designs each solution’s compute, storage, networks and recovery within these rules. The *Infrastructure Engineering Handbook* builds them as code and runs them. The security, data and AI books provide the controls, the data platforms and the AI platform that the estate carries.

<a id="B_sec_the_reference_scenario__079e969d32"></a>

## The Reference Scenario as One Story

Read in order, the worked examples tell one story over three years.

In year 0, the retailer wrote a four-page infrastructure strategy and found about 1,900 instances, many without an owner. It ran a competitive selection, stayed with its primary provider on better terms and signed a three-year commitment with exit assistance. It set a placement policy for 150 applications and decided to close its primary data centre. It also left a virtualization contract whose renewal had raised costs about 2.7 times.

In years 1 and 2, it standardized a kit for 220 stores and planned migration waves two to four. It wrote a network strategy for nine countries and replaced the store carrier network with internet transport and SD-WAN. It built one network hub for two clouds and the remaining data centre. It untangled overlapping addresses after the acquisition and re-tendered carriers. The cloud team became a cloud operating model. The landing zone grew from 42 accounts to 120 without losing its guardrails.

In year 2, the board asked whether the estate was sovereign enough, and the answer was specific to each workload. An exit plan for the primary provider was tested and accepted by the auditors. AI workloads found capacity without buying accelerators, after a quota surprise in December. Seventeen server images became four.

In year 3, the data centre closed in month 30. A partial region outage on a Saturday tested the resilience tiers; online ordering came back within its tolerance, but the stores stayed offline longer than designed. Technology emissions per online order fell by about 45 %. The three-year scorecard, reported in January of year 4, showed cost per order down by about 14 % while orders grew by about 30 %.

Each step had a failure: a price-label server switched off as unclaimed, and a commitment sized to a migration plan that slipped. Payment terminals held an old address instead of a name. A quota was hit at peak hour, and the three-year board report led with the wrong number. Most of the rules in this book came from one of them.

<a id="B_sec_putting_the_handbook_to_13525ed02b"></a>

## Putting the Handbook to Work

A reader who wants to start tomorrow can follow a short path:

<div class="rc2-list-group">

1.  Write down the current infrastructure strategy on one page, even if it is only a slogan. Note what it does not decide (<a href="../chapters/ch01-cloud-and-infrastructure-strategy-foundations.md#sec-cloud-infrastructure-strategy-foundations">Chapter 1</a>).
2.  Check the inventory against one recent change: does it show the sites, contracts and dependencies the change touched (<a href="../chapters/ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>)?
3.  Read the main provider contract for exit terms, data return and notice periods (Chapters <a href="../chapters/ch04-business-cases-contracts-and-licensing.md#sec-business-cases-contracts-licensing">4</a> and 18).
4.  Pick ten applications and place them with explicit criteria. Compare with where they run today (<a href="../chapters/ch05-workload-placement-strategy.md#sec-workload-placement">Chapter 5</a>).
5.  Draw the network between the main sites and clouds, with bandwidth and carriers. Mark single points of failure (Chapters <a href="../chapters/ch10-enterprise-network-strategy.md#sec-enterprise-network-strategy">10</a>–<a href="../chapters/ch12-connecting-sites-and-clouds.md#sec-connecting-sites-clouds">12</a>).
6.  List the guardrails every new account inherits, and the ones that are missing (<a href="../chapters/ch16-landing-zones-identity-and-guardrails.md#sec-landing-zones-identity-guardrails">Chapter 16</a>).
7.  Choose the six indicators that would tell the board whether the estate is getting better (Chapter 23).

</div>

<a href="../appendices/appendix-d-review-checklist.md#sec_app_d">Appendix D</a> turns every chapter’s checks into a review list. <a href="../appendices/appendix-b-artifact-templates.md#sec_app_b">Appendix B</a> gives templates for the main artifacts.

<a id="B_sec_what_will_change_and_wh_b6253e56b8"></a>

## What Will Change and What Will Not

Much in this book will date quickly. Providers will merge and launch new offers. Licences will change, as virtualization licences did. New laws will define sovereignty, resilience and the switching of providers in more detail. Accelerators will become more powerful and more power-hungry. Prices in the market tables will be wrong within months.

The method will last longer. Decide from the business outward. Know the estate. Buy with the exit in mind. Place each workload by evidence. Treat the network as part of every plan. Govern with guardrails. Answer risk questions specifically, and measure in business units. Review the strategy every year and change it when the signals say so.

The infrastructure of an enterprise is never finished. It is a set of decisions that must be made again as the business and the market change. This handbook aims to make those decisions faster, better recorded and easier to revisit.

---

← [23. Measuring and Evolving the Estate](../chapters/ch23-measuring-and-evolving-the-estate.md) · [Contents](../../README.md) · [Appendix A — Worked Cloud Strategy Cases on the Reference Scenario](../appendices/appendix-a-worked-cloud-strategy-cases.md) →
