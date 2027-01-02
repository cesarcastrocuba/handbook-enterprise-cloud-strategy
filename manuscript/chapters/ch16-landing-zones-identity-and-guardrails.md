← [15. Cloud Operating Model and Organization](ch15-cloud-operating-model-and-organization.md) · [Contents](../../README.md) · [17. Sovereignty, Regulation and Data Residency](ch17-sovereignty-regulation-and-data-residency.md) →

<a id="sec-landing-zones-identity-guardrails"></a>

# 16. Landing Zones, Identity and Guardrails

A landing zone is the prepared ground on which every cloud workload lands. It holds the account structure, identity, network, logging, security services and policies that each workload inherits without asking. A good landing zone makes the right way the easy way: teams receive an account with a network, access, monitoring and guardrails in minutes. A poor one, or none, leaves every team to build its own foundations, with gaps that attackers and auditors find. This chapter covers what a landing zone holds, the account and subscription hierarchy, and organization identity and privileged access. It then covers guardrails at scale, and account vending and lifecycle. It closes with the retailer growing its landing zone from 42 to 120 accounts.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The first workloads go to a new cloud provider.
> - Cloud accounts were created by teams one by one and differ in every way.
> - Auditors ask how cloud controls are applied consistently.
> - A second provider or a large migration will multiply the number of accounts.
> - Administrators hold long-lived keys and broad standing access.

> [!TIP]
>
> ### Key Takeaway
>
> A landing zone is a product: a defined hierarchy of accounts, one identity, a network foundation, central logging and security services, and guardrails as policy as code, delivered through account vending. It is designed once per provider and evolved through versions. Security sets the controls; the landing zone makes them the default.

<a id="sec-what-landing-zone-holds"></a>

## 16.1 What a Landing Zone Holds

A landing zone combines several foundations. This section lists them and how they fit together. <a href="#fig-16-1">Figure 16.1</a> shows the landing zone parts that every workload inherits.



<a id="fig-16-1"></a>

![The parts of a landing zone and how workloads inherit them](../../assets/diagrams/rendered/ch16-lz.png)

*Figure 16.1: The parts of a landing zone and how workloads inherit them*



<a id="sec_16_1_1"></a>

### 16.1.1 Definition and Scope

**Definition.** A landing zone is a pre-configured cloud environment with the structure, identity, network, logging, security and policies that workloads need.

**Purpose.** It gives every workload a secure, compliant and consistent starting point.

**What it includes.** An account or subscription hierarchy. Federation with the enterprise’s identity. Network landing zone with transit, inspection and DNS (<a href="ch12-connecting-sites-and-clouds.md#sec-connecting-sites-clouds">Chapter 12</a>). Central log archive and security tooling accounts. Guardrails as preventive and detective policies. Account vending. Cost allocation tags. Documentation and versions. The providers’ adoption frameworks describe landing zones for their clouds ([Section 14.2 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-landing-zones)).

**Why it is needed.** Without a landing zone, each account is a separate design. Controls differ, logs are scattered and networks overlap. A landing zone makes consistency automatic.

<a id="sec_16_1_2"></a>

### 16.1.2 Shared Accounts

**Definition.** Shared accounts host services used by all workloads, such as networking, logging, security tooling, identity integration and shared platforms.

**Purpose.** They separate shared services from workloads and limit who can change them.

**What it includes.** Network account with transit hubs and interconnects. Log archive account with immutable storage. Security tooling account with detection and posture services. Shared services account for DNS, directory integration and artefact registries. Access limited to platform and security teams.

**Why it is needed.** Placing shared services in workload accounts makes them fragile and widely accessible. Dedicated accounts protect them.

<a id="sec_16_1_3"></a>

### 16.1.3 Landing Zone as a Product

**Definition.** Treating the landing zone as a product gives it an owner, a roadmap, versions, users and service levels.

**Purpose.** It keeps the landing zone current as needs and provider services change.

**What it includes.** A product owner in the cloud foundation team. A backlog from user teams, security and audit. Releases with versions and change notes. Upgrades applied to existing accounts. Service levels for vending and support. Defined in code. The *Infrastructure Engineering Handbook* covers landing zones as code.

**Why it is needed.** Landing zones built as one-off projects decay as providers release new services and teams find gaps. Product ownership keeps them alive.

<a id="sec_16_1_4"></a>

### 16.1.4 Provider Accelerators

**Definition.** Provider accelerators are reference implementations of landing zones published by cloud providers and partners.

**Purpose.** They speed up building a landing zone with tested designs.

**What it includes.** Reference architectures and code from each provider. Managed services that create and govern accounts. Community modules. Customization for the enterprise’s hierarchy, network and controls. The table lists main options.

<a id="tbl-16-1"></a>



Table 16.1: Market examples of landing zone services and guardrail engines (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Provider landing zone services and accelerators | <span data-product="aws-control-tower">AWS Control Tower</span>, <span data-product="azure-landing-zones">Azure Landing Zones</span>, <span data-product="google-cloud-foundation-fabric">Google Cloud Foundation Fabric</span>, <span data-product="oci-landing-zones">OCI Landing Zones</span> | Managed service or code only, depth of controls, extensibility |
| Open-source policy engines for guardrails | <span data-product="cloud-custodian">Cloud Custodian</span>, <span data-product="open-policy-agent">Open Policy Agent</span> | Detective and preventive rules across providers; skills needed |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** Accelerators avoid reinventing designs that providers have already tested. They need adaptation; adopting them unchanged rarely fits an enterprise’s network and identity.

<a id="sec_16_1_5"></a>

### 16.1.5 One Design per Provider

**Definition.** One design per provider means each cloud the enterprise uses has its own landing zone, built on common principles.

**Purpose.** It applies the same controls in every cloud while respecting each provider’s model.

**What it includes.** Common principles: hierarchy by environment and sensitivity, one identity, central logging, guardrails, vending. Provider-specific implementation. Mapping of controls across providers. A second provider gets a landing zone before its first workload.

**Why it is needed.** A second cloud without a landing zone becomes the weak point of the estate. Common principles keep controls equivalent.

**Example.** The retailer’s landing zone in year 0 covered 31 accounts, built by hand. Security had defined 21 preventive policies, applied to about half of them ([Chapter 12 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture)).

> [!WARNING]
>
> ### Common Pitfall
>
> Landing zone after the migration. The enterprise migrates its first 50 workloads into ad hoc accounts and plans the landing zone for later. Retrofitting it takes a year and breaks several applications. Build the landing zone before the first wave.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to build the first landing zone.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Provider accelerator, adapted | Primary provider is chosen, team has moderate skills | Fast start; adaptation needed |
> | Custom design in code | Strong team and unusual requirements | Full fit; slower and more to maintain |
> | Partner-built | Little internal capacity | Fast; ownership and knowledge transfer needed |

<a id="sec-account-hierarchy"></a>

## 16.2 Account and Subscription Hierarchy

The hierarchy of accounts or subscriptions determines how policies, access and costs apply. This section covers its design. <a href="#fig-16-2">Figure 16.2</a> shows accounts arranged by environment and sensitivity.



<a id="fig-16-2"></a>

![An account hierarchy by environment and sensitivity](../../assets/diagrams/rendered/ch16-hier.png)

*Figure 16.2: An account hierarchy by environment and sensitivity*



<a id="sec_16_2_1"></a>

### 16.2.1 Why Many Accounts

**Definition.** The many-accounts model places workloads in separate accounts or subscriptions by application, environment and sensitivity.

**Purpose.** It limits the blast radius of mistakes and attacks, and simplifies cost allocation.

**What it includes.** Accounts per application domain and environment. Hard limits between accounts, unlike resources within one. Quotas and limits per account. Cost by account. Small numbers of administrators per account.

**Why it is needed.** A single large account lets one misconfiguration or stolen credential affect everything. Separate accounts contain damage.

<a id="sec_16_2_2"></a>

### 16.2.2 Grouping by Environment and Sensitivity

**Definition.** Grouping places accounts into organizational units or management groups by environment and data sensitivity.

**Purpose.** It lets policies apply to groups rather than accounts one by one.

**What it includes.** Groups such as production, non-production, sandbox, payment-related and shared. Stricter policies for production and payment-related groups. Looser policies for sandboxes, with no connection to production. Placement of an account determines its policies.

**Why it is needed.** Policies set at group level apply automatically to new accounts. Grouping by sensitivity keeps the strictest controls where data needs them.

<a id="sec_16_2_3"></a>

### 16.2.3 Naming and Tagging

**Definition.** Naming and tagging standards identify accounts and resources by application, environment, owner and cost centre.

**Purpose.** They support cost allocation, ownership and automation.

**What it includes.** Account names with domain and environment. Mandatory tags on resources: application, owner, environment, cost centre, data classification. Enforcement by policy. Reports of untagged resources. Links to the inventory (<a href="ch02-knowing-the-infrastructure-estate.md#sec-knowing-infrastructure-estate">Chapter 2</a>).

**Why it is needed.** Untagged resources cannot be allocated or owned. Enforcement at creation is far cheaper than clean-up later.

<a id="sec_16_2_4"></a>

### 16.2.4 Sandboxes

**Definition.** Sandboxes are accounts for experiments, isolated from production networks and data, with budgets and expiry.

**Purpose.** They let engineers learn and try services safely.

**What it includes.** Personal or team sandboxes. No connection to enterprise networks. No real data. Budgets with alerts and hard limits. Automatic clean-up after expiry. Wider service access than production.

**Why it is needed.** Without sandboxes, engineers experiment in production accounts or personal accounts. Sandboxes give a safe place to learn.

<a id="sec_16_2_5"></a>

### 16.2.5 Evolving the Hierarchy

**Definition.** Evolving the hierarchy changes groups and account placement as the organization and its needs change.

**Purpose.** It keeps the hierarchy useful without disrupting workloads.

**What it includes.** Changes through code and review. Moving accounts between groups with policy checks. New groups for new sensitivity levels, such as AI workloads with special data. Avoiding deep hierarchies that are hard to reason about.

**Why it is needed.** Hierarchies designed around today’s organization chart break at the next reorganization. Grouping by environment and sensitivity is more stable.

**Example.** The retailer’s hierarchy had five groups: production, non-production, sandbox, payment-related and shared ([Chapter 12 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture)). In year 0, 9 of 31 accounts sat at the root, outside any group.

> [!WARNING]
>
> ### Common Pitfall
>
> Hierarchy by department. Accounts are grouped by business department. After a reorganization, half the accounts must move and policies change unexpectedly. Group by environment and sensitivity.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the granularity of accounts.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Account per application and environment | Many teams, strong vending automation | Strong isolation; many accounts to manage |
> | Account per domain and environment | Moderate number of teams | Balanced; some shared accounts |
> | Few large accounts | Small estate, weak automation | Simple; large blast radius |

<a id="sec-identity-privileged-access"></a>

## 16.3 Organization Identity and Privileged Access

Identity is the main control plane of the cloud. This section covers identity for people and workloads in the landing zone. <a href="#fig-16-3">Figure 16.3</a> shows federation, roles and just-in-time privilege in the landing zone.



<a id="fig-16-3"></a>

![Identity in the landing zone: federation, roles and just-in-time privilege](../../assets/diagrams/rendered/ch16-id.png)

*Figure 16.3: Identity in the landing zone: federation, roles and just-in-time privilege*



<a id="sec_16_3_1"></a>

### 16.3.1 Federation

**Definition.** Federation lets users sign in to clouds with their enterprise identity, without separate cloud user accounts.

**Purpose.** It applies enterprise authentication, joiners and leavers to cloud access.

**What it includes.** Single sign-on from the enterprise identity provider. Multi-factor authentication enforced centrally. Groups mapped to cloud roles. No local cloud users except break-glass accounts. Access removed when people leave.

**Why it is needed.** Separate cloud users survive after people leave and bypass enterprise controls. Federation removes them.

<a id="sec_16_3_2"></a>

### 16.3.2 Roles and Least Privilege

**Definition.** Roles grant sets of permissions in accounts; least privilege gives each role only the permissions it needs.

**Purpose.** It limits what each user and workload can do.

**What it includes.** Standard roles: reader, operator, developer, administrator, security auditor. Roles per account group. Permission boundaries that cap what teams can grant. Reviews of unused permissions. The *Security Architecture Handbook*, <a href="ch12-connecting-sites-and-clouds.md#sec-transit-network-landing-zones">Section 12.3</a> on cloud entitlements ([Chapter 12](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture)), sets the controls.

**Why it is needed.** Cloud permissions are fine-grained and easy to over-grant. Standard roles with boundaries keep privilege under control as teams grow.

<a id="sec_16_3_3"></a>

### 16.3.3 Privileged Access

**Definition.** Privileged access covers administrative rights over accounts, networks, identity and security services.

**Purpose.** It protects the most powerful permissions.

**What it includes.** No standing administrative access. Just-in-time elevation with approval and time limits. Separate privileged identities. Session logging. Break-glass accounts stored securely and tested. Alerts on use of root or global administrator accounts.

**Why it is needed.** Standing administrator rights are the main prize for attackers. Just-in-time elevation reduces the window they can use.

<a id="sec_16_3_4"></a>

### 16.3.4 Workload Identities

**Definition.** Workload identities let applications and automation authenticate to cloud services without stored secrets.

**Purpose.** They remove long-lived keys from code and configuration.

**What it includes.** Roles assumed by instances, functions and containers. Federation for pipelines and external systems. Short-lived tokens. Bans on long-lived access keys by policy. Inventory of remaining keys with owners and expiry.

**Why it is needed.** Long-lived keys leak through code repositories and logs. Workload identities with short-lived tokens remove that risk.

<a id="sec_16_3_5"></a>

### 16.3.5 Access Reviews

**Definition.** Access reviews check periodically that users and workloads still need their access.

**Purpose.** They remove access that is no longer justified.

**What it includes.** Quarterly reviews of privileged roles. Yearly reviews of standard roles. Reports of unused permissions and keys. Automated removal after non-use. Evidence retained for audits.

**Why it is needed.** Access accumulates. Reviews and automatic removal keep it aligned with need.

**Example.** In year 0 the retailer had 61 human administrators with standing access and 380 long-lived keys, 112 unused for 90 days ([Chapter 12 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture)). By year 2, administration was just-in-time and no human held a long-lived key.

> [!WARNING]
>
> ### Common Pitfall
>
> Break-glass that breaks. The emergency administrator account was created years ago. When identity federation fails, nobody can find the hardware token. Store break-glass credentials securely and test them quarterly.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how administrators gain privileged cloud access.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Just-in-time elevation with approval | Mature identity system and on-call processes | Smallest exposure; some friction |
> | Standing access for a small group | Small team, low risk tolerance for delays | Fast response; larger exposure |
> | Privileged access workstations plus just-in-time | High-risk environments, such as payment | Strongest; cost and complexity |

<a id="sec-guardrails-policies"></a>

## 16.4 Guardrails and Policies at Scale

Guardrails apply controls to every account automatically. This section covers preventive and detective guardrails. <a href="#fig-16-4">Figure 16.4</a> sorts the guardrails into preventive, detective and corrective.



<a id="fig-16-4"></a>

![Preventive, detective and corrective guardrails](../../assets/diagrams/rendered/ch16-guard.png)

*Figure 16.4: Preventive, detective and corrective guardrails*



<a id="sec_16_4_1"></a>

### 16.4.1 Preventive Guardrails

**Definition.** Preventive guardrails block actions that violate policy before resources are created or changed.

**Purpose.** They make violations impossible rather than detected.

**What it includes.** Organization policies that deny actions, such as disabling logging, creating resources outside approved regions or making storage public. Policies applied at group level. Checks in pipelines before deployment. Tested before rollout.

**Why it is needed.** Preventing a public storage bucket is cheaper than finding one after data leaks. Preventive guardrails stop the most damaging mistakes.

<a id="sec_16_4_2"></a>

### 16.4.2 Detective Guardrails

**Definition.** Detective guardrails find resources that violate policy after creation.

**Purpose.** They catch what preventive guardrails cannot block.

**What it includes.** Configuration rules that evaluate resources continuously. Posture management services. Findings routed to owners. Severity and deadlines for remediation. Compliance dashboards.

**Why it is needed.** Not every policy can be enforced at creation. Detection with clear ownership closes the gap.

<a id="sec_16_4_3"></a>

### 16.4.3 Corrective Guardrails

**Definition.** Corrective guardrails fix violations automatically, such as removing public access or adding missing tags.

**Purpose.** They reduce the time violations exist.

**What it includes.** Automated actions triggered by findings. Limited to safe fixes. Notification to owners. Logs of actions. Exceptions for workloads that need the configuration.

**Why it is needed.** Automatic fixes close risky exposures in minutes instead of days. They must be safe, or they cause outages.

<a id="sec_16_4_4"></a>

### 16.4.4 Policy as Code

**Definition.** Policy as code writes guardrails as versioned code, tested and deployed through pipelines.

**Purpose.** It makes guardrails reviewable, testable and consistent across accounts and providers.

**What it includes.** Policies in repositories with reviews. Tests against sample resources. Staged rollout across groups. Mapping of policies to control frameworks, such as <span data-source="iso-iec-27001">ISO/IEC 27001:2022</span> and the <span data-source="cloud-security-alliance-cloud-controls-matrix">Cloud Controls Matrix</span>. Documentation generated from code.

**Why it is needed.** Guardrails configured by hand in consoles drift and cannot be audited. Code gives history, tests and evidence.

<a id="sec_16_4_5"></a>

### 16.4.5 Exceptions

**Definition.** Guardrail exceptions allow a resource or account to deviate from a policy, with a reason and an expiry.

**Purpose.** They handle real needs without disabling policies.

**What it includes.** Requests with justification and compensating controls. Approval by security and the design authority. Expiry dates. Tags or lists that the policy engine reads. Reports of active exceptions.

**Why it is needed.** Without an exception process, teams ask to disable policies entirely. Targeted exceptions keep policies on for everyone else.

**Example.** The retailer’s guardrails grew from 21 preventive policies on half the accounts to 34 preventive and 60 detective policies on all accounts. All were written as code and mapped to its control framework.

> [!WARNING]
>
> ### Common Pitfall
>
> Guardrails that break deployments silently. A new policy denying a resource type is rolled out to all accounts at once. Twenty pipelines fail on Monday morning. Test policies in a non-production group and announce them before enforcing.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how new guardrails are introduced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Detect first, then prevent | Policies affect many existing resources | Smooth adoption; exposure until enforcement |
> | Prevent immediately | Policies address severe risk | Immediate protection; may break workloads |
> | Prevent in new accounts, detect in old | Migration is ongoing | Clean new estate; old accounts fixed over time |

*Developed as a case:* [A landing zone that grows from 42 to 120 accounts, and a two-page answer on sovereignty](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/landing-zone-sovereignty/index.html).

<a id="sec-account-vending-lifecycle"></a>

## 16.5 Account Vending and Lifecycle

Account vending creates accounts with the landing zone built in. This section covers vending and the account lifecycle. <a href="#fig-16-5">Figure 16.5</a> follows an account from request to ready, with all foundations in place.



<a id="fig-16-5"></a>

![Account vending: request to ready account with all foundations](../../assets/diagrams/rendered/ch16-vend.png)

*Figure 16.5: Account vending: request to ready account with all foundations*



<a id="sec_16_5_1"></a>

### 16.5.1 Vending Requests

**Definition.** A vending request asks for a new account with its owner, purpose, environment, data sensitivity and budget.

**Purpose.** It captures what the landing zone needs to configure the account correctly.

**What it includes.** A form or code request with mandatory fields. Validation against the hierarchy and naming rules. Approval rules by sensitivity: automatic for non-production, review for payment-related. Links to the application in the inventory.

**Why it is needed.** Requests that capture sensitivity and ownership at creation avoid unowned accounts and wrong policies.

<a id="sec_16_5_2"></a>

### 16.5.2 The Vending Pipeline

**Definition.** The vending pipeline creates and configures an account with all landing zone foundations, automatically.

**Purpose.** It makes new accounts ready in minutes, consistently.

**What it includes.** Account creation in the right group. Network allocated from the address plan (<a href="ch13-addressing-naming-and-network-standards.md#sec-addressing-naming-standards">Chapter 13</a>) and attached to the transit hub. Roles and federation. Logging to the archive. Security services enabled. Budgets and alerts. Tags. Records in the inventory and configuration database.

**Why it is needed.** Manual account setup takes weeks and varies by engineer. A pipeline delivers the same quality every time.

<a id="sec_16_5_3"></a>

### 16.5.3 Landing Zone Updates

**Definition.** Landing zone updates apply new versions of foundations and policies to existing accounts.

**Purpose.** They keep old accounts at the current standard.

**What it includes.** Versioned landing zone releases. Rollout across groups in stages. Drift detection between account configuration and current version. Reports of accounts on old versions. Deadlines for upgrades.

**Why it is needed.** Accounts created years ago with old settings become the weakest. Updates through the pipeline keep the whole estate current.

<a id="sec_16_5_4"></a>

### 16.5.4 Account Closure

**Definition.** Account closure removes accounts no longer needed, after data and resources are handled.

**Purpose.** It prevents abandoned accounts with forgotten resources and costs.

**What it includes.** Triggers: application retired, project ended, sandbox expired. Checks for data retention needs. Deletion or archive of resources. Removal of network attachments and roles. Closure with the provider. Inventory updated.

**Why it is needed.** Abandoned accounts keep costing money and may hold exposed data. A closure process completes the lifecycle.

<a id="sec_16_5_5"></a>

### 16.5.5 Measures of the Landing Zone

**Definition.** Measures of the landing zone track its speed, coverage and compliance.

**Purpose.** They show whether the landing zone does its job.

**What it includes.** Time to vend an account. Share of accounts on the current version. Policy compliance by group. Number of exceptions. Accounts without owners. User satisfaction.

**Why it is needed.** A landing zone that is slow or out of date pushes teams to work around it. Measures show where to improve.

**Example.** In year 0 the retailer’s new accounts took two to three weeks ([Chapter 14 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy)). After the vending pipeline, non-production accounts took under an hour and production accounts one day with security review.

> [!WARNING]
>
> ### Common Pitfall
>
> Accounts that never close. Project accounts are created for every proof of concept and never removed. After three years, 40 accounts have no owner and some still run instances. Give every account an owner, a purpose and a review date.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide approval for new accounts.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Automatic for all, guardrails decide | Mature guardrails and vending | Fastest; relies on policy quality |
> | Automatic for non-production, review for production | Mixed maturity | Balanced; some delay for production |
> | Review for all | Early landing zone, high sensitivity | Controlled; slow |

<a id="sec-landing-zone-42-to-120"></a>

## 16.6 Worked Example — A Landing Zone for 42 Accounts Becomes One for 120

**Context and constraints.** At the end of wave 1 the retailer had 42 accounts in its primary cloud, including the 31 hand-built ones ([Chapter 14 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy)). Those 31 were imported into code in years 1 and 2. The migration waves (<a href="ch09-migration-and-modernization-portfolio.md#sec-migration-modernization-portfolio">Chapter 9</a>) would add workloads from about 100 more applications, and the second provider’s analytics platform would move in year 2. Payment-related systems needed the strictest controls.

**Approach.** The cloud foundation team took ownership of the landing zone as a product. It rebuilt it in code on the provider’s accelerator, with the enterprise’s hierarchy, network landing zone and policies.

<a id="tbl-16-2"></a>



Table 16.2: The retailer’s landing zone at the end of wave 1 and in year 3

| Element | End of wave 1 | Year 3 |
|:---|:---|:---|
| Accounts | 42 | 120 |
| Hierarchy | Five groups, 9 accounts at root (fixed) | Five groups plus one for AI workloads with special data |
| Identity | Federated; 61 standing administrators | Just-in-time privilege; no human long-lived keys |
| Guardrails | 21 preventive on about half | 34 preventive on 98 % of accounts, 60 detective on all, as code |
| Vending | Manual, 2-3 weeks | Pipeline: under 1 hour non-production, 1 day production |
| Versions | None | Quarterly releases; 95 % of accounts on current version |



**Decisions.** A sixth group was added in year 2 for AI workloads that used customer data, with policies on model endpoints and data egress. The landing zone was copied in principle, not in code, to the second provider only for the six months before the analytics move. <a href="#fig-16-6">Figure 16.6</a> follows the landing zone becoming a product with a pipeline and versions.



<a id="fig-16-6"></a>

![Growing the landing zone: product, pipeline and versions. Dashed arrows: the failure path and its fix](../../assets/diagrams/rendered/ch16-lz120.png)

*Figure 16.6: Growing the landing zone: product, pipeline and versions. Dashed arrows: the failure path and its fix*



**Failure scenario.** A release in year 2 added a preventive policy denying unencrypted connections to storage. It was rolled out to all accounts at once. Batch jobs in 14 accounts still used an old client and failed overnight, delaying replenishment by two hours. Releases were then staged: sandbox and non-production first, production a week later, with detective mode before prevention.

**Outcome.** By year 3 the landing zone served 120 accounts, 98 % of them under all preventive guardrails, with 95 % on the current version. Security findings per account fell by about 70 %, and audit evidence for cloud controls came from code and policy reports.

> [!NOTE]
>
> ### Review Checklist — Landing Zones, Identity and Guardrails
>
> - □ The landing zone exists before the first workload in each provider.
> - □ Shared services sit in dedicated accounts with restricted access.
> - □ The hierarchy groups accounts by environment and sensitivity.
> - □ All human access is federated, with no standing administrator rights.
> - □ Workloads use short-lived identities; long-lived keys are banned by policy.
> - □ Guardrails are written as code, mapped to controls and rolled out in stages.
> - □ Accounts are vended by a pipeline with network, roles, logs, policies and budget.
> - □ Every account has an owner, a purpose and a lifecycle.
> - □ The landing zone has an owner, versions and measures.

*Developed as a case:* [A landing zone that grows from 42 to 120 accounts, and a two-page answer on sovereignty](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/landing-zone-sovereignty/index.html).

<a id="sec_16_7"></a>

## 16.7 Chapter Review

<a id="sec_16_7_1"></a>

### 16.7.1 Key Takeaways

- A landing zone is a product that gives every workload structure, identity, network, logging and guardrails by default.
- Many accounts grouped by environment and sensitivity contain damage and simplify policy.
- Federation, least privilege and just-in-time access make identity the strongest control.
- Guardrails combine prevention, detection and correction, written as code with exceptions.
- Account vending delivers ready accounts in minutes; updates keep old accounts current.
- Policy changes are rolled out in stages, because guardrails can break workloads too.

<a id="sec_16_7_2"></a>

### 16.7.2 Review Questions

1.  How long does a team wait for a new cloud account, and what does it receive?
2.  Which of your accounts sit outside any policy group?
3.  Who holds standing administrator access in your clouds today?
4.  How many long-lived access keys exist, and who owns them?
5.  How are guardrail changes tested before they reach production accounts?

<a id="sec_16_8"></a>

## 16.8 Further Reading

- *Enterprise Architecture Handbook*, [Chapter 14](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy) (Cloud and Platform Strategy), Section 14.2 on adoption frameworks and landing zones.
- *Security Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture) (Cloud Security Architecture), Sections 12.2 on secure landing zones and 12.3 on cloud entitlements.
- <span data-source="cloud-security-alliance-cloud-controls-matrix">Cloud Controls Matrix</span>: a control framework for mapping guardrails.
- <span data-source="microsoft-cloud-adoption-framework">Microsoft Cloud Adoption Framework</span>, <span data-source="aws-cloud-adoption-framework">AWS Cloud Adoption Framework</span> and <span data-source="google-cloud-adoption-framework">Google Cloud Adoption Framework</span>: landing zone guidance.

---

← [15. Cloud Operating Model and Organization](ch15-cloud-operating-model-and-organization.md) · [Contents](../../README.md) · [17. Sovereignty, Regulation and Data Residency](ch17-sovereignty-regulation-and-data-residency.md) →
