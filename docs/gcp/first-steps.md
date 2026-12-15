---
title: GCP First Steps
description: What to do after your GCP project is provisioned — sign in, verify setup, deploy your first resource.
permalink: /docs/gcp/first-steps
last_reviewed: 2026-12-14
redirect_from:
  - /docs/firststeps/gcpfirststeps
---

<!-- markdownlint-disable-next-line MD022 -->
# Getting Started With Your GCP Project
{:.no_toc}

Your project is ready when you receive the provisioning confirmation from the
Cloud Team. Follow the steps below to get set up.

These steps also work as a checklist for an established project — revisit them
any time, such as after your
[annual check-in]({{ "/docs/general/support#annual-account-check-ins" | relative_url }}),
to verify your contacts, budget, and tags are still the way you want them.

* TOC
{:toc}

---

## Step 1 — Sign In

1. Go to [console.cloud.google.com](https://console.cloud.google.com).
2. Sign in with your UCSB email address (`yournetID@ucsb.edu`).
   * UCSB uses Google Workspace managed through Microsoft Entra ID — your
     UCSB netID and password work here.
   * Complete MFA with Duo if prompted.
3. After signing in, click the project selector at the top of the page (next to
   the Google Cloud logo) and find your project by name or ID.

{% include alert.html type="info" title="Use your @ucsb.edu account" content="Do not sign in with a personal Gmail account. All Campus Cloud resources are in the ucsb.edu Google Workspace domain. Only @ucsb.edu accounts can access Campus Cloud GCP projects." %}

---

## Step 2 — Verify Your Access

1. Go to [Cloud Hub](https://console.cloud.google.com/cloud-hub/) and confirm
   your project appears and opens.
2. If it does, your access is working — it comes from your membership in one of
   the project's access groups (described below).

If you cannot open the project, contact the Cloud Team.

If you are the project owner and need to give colleagues access, **do not add
them under IAM & Admin** — manage membership in the project's Google Groups
instead. See [Adding and Removing Users](#adding-and-removing-users) below.

### Adding and Removing Users

Every project comes with **four Google Groups** that carry the project's
access. Manage access by adding and removing people in these groups — **do not
grant roles to individuals directly** under IAM & Admin → IAM.

| Group | Access it grants |
|---|---|
| `<id>-owners@gcp.cloud.ucsb.edu` | Full project access (Owner), **view billing data**, use of the campus **Shared VPC**, and visibility into the project's **Security Command Center findings** |
| `<id>-editors@gcp.cloud.ucsb.edu` | Create and manage most resources (Editor), and use of the campus **Shared VPC** |
| `<id>-viewers@gcp.cloud.ucsb.edu` | Read-only access (Viewer) |
| `<id>-billing@gcp.cloud.ucsb.edu` | View billing data and read-only project access |

(`<id>` is your project ID. Find the exact group addresses under
**IAM & Admin → IAM**, where the groups are listed as members.)

{% include alert.html type="warning" title="Use the groups, not direct grants" content="Never add someone directly to a project's IAM — always add them to the appropriate group instead. These groups carry extra access that the basic Owner/Editor/Viewer roles do not include — billing-data visibility, use of the campus Shared VPC, and (for owners) the project's Security Command Center findings. Anyone granted straight to project IAM will be missing some or all of it." %}

**To add or remove members**, go to [groups.google.com](https://groups.google.com)
and open the group. Project owners are **Managers** of all four groups, so they
can manage membership for every access level. Only `@ucsb.edu` accounts can be
added — personal Gmail accounts or accounts from other organizations are not permitted.

After someone is added to a group, allow up to **30 minutes** for the new
access to fully propagate before they have all their permissions.

See [Identity & Access]({{ "/docs/general/identity" | relative_url }}) for the
cross-provider picture.

---

## Step 3 — Review Project Contacts

GCP uses **Essential Contacts** to route operational notifications to your team.
**These are configured automatically** when your project is created — they point
at your project's access groups, so there is nothing to set up:

| Group | Notifications it receives |
|---|---|
| `<id>-owners` | Billing, Legal, Security, Suspension, and Technical |
| `<id>-billing` | Billing only |

Because contacts are tied to the groups, you change **who** receives these
notifications by managing group membership — the same way you
[manage access](#step-2--verify-your-access). There is no need to add or verify
contacts manually.

If you also want notifications sent to an address that isn't a group member (for
example, a shared ticketing alias), you can add it under
[Essential Contacts](https://console.cloud.google.com/iam-admin/essentialcontacts)
with your project selected. See [Account Contacts]({{ "/docs/general/contacts" | relative_url }})
for general best practices.

---

## Step 4 — Review Org Policy Constraints

Organization policies are applied at the folder level and inherited by your
project. Before creating resources, review the key constraints on the
[Guardrails]({{ "/docs/gcp/guardrails" | relative_url }}) page to understand what is allowed and
what will be blocked.

Key constraints to know:

* **No external IP addresses** — VMs cannot have public IPs by default
* **Custom-mode VPCs only** — Auto-mode VPC networks are blocked
* **Allowed regions:** us-central1 and us-west1 (other regions may be blocked)

---

## Step 5 — Networking

Your project is automatically attached to the campus Shared VPC at provisioning.
Outbound internet access via Cloud NAT is included — no ticket needed.

Org policy blocks you from creating VPCs yourself — only the Cloud Team's
automation account can provision network resources.

* **Internet egress** is available immediately via Cloud NAT.
* **Access to UCSB campus resources** — not currently available for GCP.
  There is no VPN or Interconnect between GCP and the UCSB campus network at
  this time. Contact the Cloud Team to discuss options.

If your workload uses only managed services (Cloud Storage, BigQuery, Pub/Sub,
Cloud Functions, Cloud Run), you may not need to think about networking at all.

See [GCP Networking]({{ "/docs/gcp/networking" | relative_url }}) for full details.

---

## Step 6 — Enable Required APIs

GCP services must be enabled via the API before you can use them. Most
common APIs are pre-enabled, but check:

1. Navigate to **APIs & Services → Enabled APIs and Services**.
2. Confirm the APIs you need are enabled.
3. To enable a new API: **+ Enable APIs and Services** → search and enable.

Note: Some APIs require billing to be enabled. Org policies may block specific
APIs — if you get a policy error, see [Guardrails]({{ "/docs/gcp/guardrails" | relative_url }}).

---

## Step 7 — Set Required Tags

Unlike your access groups and Essential Contacts, the required Resource
Manager Tags (`environment`, `mission`, `protection-level`,
`availability-level`, `recovery-level`, `dept`) are **not** set automatically
at provisioning — you set them yourself.

1. Navigate to **IAM & Admin → Settings → Tags** (not IAM & Admin → Tags).
2. Bind each of the six tags to your project.

You can update these tags yourself at any time if your project's
classification changes.

See [Tagging & Labels]({{ "/docs/general/tagging" | relative_url }}) for allowed values and how to update them.

---

## Step 8 — Budget Alerts (Funded Projects)

A budget alert emails you when your project's spending reaches a threshold. The
Cloud Team sets one up for every funded project. You can add your own if you
want different alerts.

### The Cloud Team's Budget

When your project is set up, the Cloud Team creates a monthly budget for it.
You can see it in the Google Cloud console under **Billing → Budgets & alerts**,
but you can't edit it.

* **What it covers:** your project's spending each calendar month.
* **Credits:** it counts your costs before credits are applied. That means it
  warns you while a credit is being used up, not only after it runs out.
* **Alerts:** when actual spending reaches 50%, 90%, and 100% of the monthly
  amount. You also get an early warning when your spending is on pace to pass
  100% by the end of the month (a forecast alert).
* **Who gets the emails:** members of your project's owners group and billing
  group, plus anyone with the Owner role on the project. To change who gets
  them, change who is in those groups (see
  [Adding and Removing Users]({{ "/docs/gcp/first-steps#adding-and-removing-users" | relative_url }})).

To change the amount, open a
[ServiceNow ticket](https://ucsb.service-now.com/it?id=it_sc_cat_item&sys_id=c60e6bf2dbf398900c2e38f0ad961908&sysparm_category=eb1eaff2dbf398900c2e38f0ad9619d5)
and give a **monthly** amount in US dollars. If you have a yearly amount or a
credit award, the Cloud Team divides it by 12 and rounds up to the nearest
dollar. The minimum is $1 a month, for projects that expect no spending.

### Optional: Create Your Own Budget

You can add your own budget if you want other thresholds, more forecast alerts,
or other recipients, such as a personal address. Project
Owners and Editors can
[create a budget](https://docs.cloud.google.com/billing/docs/how-to/budgets)
without access to the billing account. In the Google Cloud console, select your
project, then go to **Billing → Budgets & alerts**. As you set it up:

* **Scope it to your project only.** This makes the **Email alerts to project
  owners** option available.
* **Choose who gets the emails.**
  * **Email alerts to project owners** emails people with the Owner role on
    your project. It is a Preview (pre-release) feature, and it may not reach
    people who get the Owner role through your project's owners group. Don't
    rely on it alone.
  * **Cloud Monitoring email channels** let you add up to 5 email addresses,
    such as your own address or a lab mailing list. Add at least one.
* **Decide how to count credits.** By default, a budget subtracts credits from
  your costs. While credits cover your usage, the budget sees $0 of spending and
  sends no alerts.
  * To be warned as you use up a credit, uncheck that credit type under
    **Savings** (usually **Promotional credits**).
  * To be warned only about spending that credits don't cover, leave credits
    checked and set a low budget amount.
* **Check the period if you choose yearly.** Google's yearly period is the
  calendar year, January through December. A yearly budget created mid-year
  counts all spending since January 1. This is why the Cloud Team's budget is
  monthly.

A budget only sends notifications — it does not stop resources.

Google also sends cost anomaly alerts (warnings about unusual spikes in
spending), but only to people who manage the billing account. Don't count on
receiving them. Your project's budget alerts are how you will hear about
unexpected spending.

### Spend Cap Budgets

A [spend cap budget](https://docs.cloud.google.com/billing/docs/how-to/budgets-spend-caps)
does stop resources: it pauses the service when spending passes the cap, taking your
workload offline until the cap is lifted.

**Spend caps are not available for UCSB projects yet.** Google
[made spend caps generally available](https://cloud.google.com/blog/topics/cost-management/google-cloud-spend-caps-now-generally-available)
in October 2026, but they do not yet support the way UCSB's billing accounts
are set up. We will update this page when they do.

See [Costs & Billing]({{ "/docs/general/cost-management" | relative_url }}) for more information.

---

## Getting Help

For all the ways to get help, see the
[Support]({{ "/docs/general/support" | relative_url }}) page. It covers:

* **Contacting the Cloud Team** — open a
  [ServiceNow ticket](https://ucsb.service-now.com/it?id=it_sc_cat_item&sys_id=c60e6bf2dbf398900c2e38f0ad961908&sysparm_category=eb1eaff2dbf398900c2e38f0ad9619d5)
  for anything that needs tracking, or email
  [info@cloud.ucsb.edu](mailto:info@cloud.ucsb.edu).
* **Community and office hours** — the Cloud Impact Hub chat space and weekly
  drop-in office hours.
* **Vendor support** — Google vendor support is not currently available
  through the Campus Cloud.
* **Annual check-ins** — schedule a check-in with the Cloud Team to review
  your project.
