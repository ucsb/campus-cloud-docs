---
title: AWS Innovation Sandbox
description: Short-term, budget-capped AWS accounts for classes, workshops, and quick experiments — what they are good for, how they differ from a regular account, and how to order one.
permalink: /docs/aws/innovation-sandbox
last_reviewed: 2026-12-14
---

<!-- markdownlint-disable-next-line MD022 -->
# AWS Innovation Sandbox
{:.no_toc}

An **Innovation Sandbox** account is a short-term AWS account with a built-in
spending limit and end date. When the time or the money runs out, the account
is wiped clean and returned to a shared pool for the next person. It is the
quickest way to give a student, a class, or a team a safe place to try AWS
without setting up and maintaining a regular Campus Cloud account.

UCSB runs AWS's
[Innovation Sandbox on AWS](https://docs.aws.amazon.com/solutions/innovation-sandbox-on-aws/)
solution. Each period of use is called a **lease**.

* TOC
{:toc}

---

## What It's Good For

* **Class assignments and labs.** Each student gets their own account for a
  hands-on assignment. Nobody can affect anyone else's work, and the class
  can't run up a large bill.
* **Workshops and hackathons.** Give each participant or team an account for
  the event, then let the accounts clean themselves up afterward.
* **Short experiments.** A developer or research team can try a new AWS service
  — for example [Amazon Bedrock](https://aws.amazon.com/bedrock/) for
  generative AI — before committing to a regular account.
* **Proofs of concept and cost estimates.** Build a quick prototype to see
  whether an idea works and what it might cost, for example before writing a
  grant budget.

Other universities use it the same way — for example, Indiana University's
[research sandbox program](https://research.iu.edu/funding-proposals/funding/opportunities/aws-sandbox/index.html)
for faculty prototyping, and the
[customer stories on AWS's solution page](https://docs.aws.amazon.com/solutions/innovation-sandbox-on-aws/)
for classes and hackathons.

---

## What It's Not Good For

* **Anything you need to keep.** Everything in the account is deleted when the
  lease ends, including files, databases, and servers. Keep your code in a
  repository such as [GitHub](https://github.com/), not only in the sandbox.
* **Sensitive data.** Use only public or internal data
  ([protection level]({{ "/docs/general/security/#protection-level" | relative_url }})
  P1 or P2). Sandboxes do not have the
  [NIST 800-171]({{ "/glossary/" | relative_url }}) controls of a regular
  account, so never use them for P3 or P4 data — for example student records
  (FERPA), health data (HIPAA), or Controlled Unclassified Information (CUI).
* **Production systems** or anything other people depend on.
* **Long-running work**, such as a quarter-long course project or a research
  computation that runs for weeks.
* **Access to campus systems.** Sandboxes are not connected to the campus
  network.

---

## Sandbox vs. Regular Account

| | Innovation Sandbox | Regular account |
|---|---|---|
| **How long it lasts** | Up to 5 days per lease | Until you close it |
| **Spending limit** | Up to $50 per lease; the lease ends when it's reached (see [Costs](#costs)) | None — [budget alerts]({{ "/docs/general/cost-management#budget-alerts" | relative_url }}) warn you but don't stop spending |
| **When it ends** | Everything is deleted automatically | You decide; see [Close an Account]({{ "/docs/general/close-account" | relative_url }}) |
| **Who has access** | One person per lease, assigned by the Cloud Team | Anyone you add through [Identity Manager](https://im.ucsb.edu), with one of four roles |
| **Guardrails** | Sandbox guardrails: about 150 allowed services, us-east-1 and us-west-2 only (no Amazon Bedrock exception), and no reserved-capacity purchases | Full [UCSB guardrails]({{ "/docs/aws/guardrails" | relative_url }}) and NIST 800-171 controls |
| **Data allowed** | P1 and P2 only | Up to the level your account is approved for |
| **Campus network** | No | Available on request |
| **How you get one** | Purchase Order (PO), then a ticket | PO |

For the full list of sandbox restrictions, see AWS's
[allowed services](https://docs.aws.amazon.com/solutions/latest/innovation-sandbox-on-aws/allowed-services-reference.html)
and [account pool guardrails](https://docs.aws.amazon.com/solutions/latest/innovation-sandbox-on-aws/account-pool-org-units.html).

---

## Costs

Your PO pays only for what is used in your sandbox accounts while their leases
are active. There's no setup fee, and you pay nothing for the sandbox service
itself or for accounts waiting in the pool.

* **Each lease can spend up to $50.** You'll get email warnings as a lease
  approaches its limit, and the lease ends when the limit is reached.
* **A lease can go a little over $50.** AWS cost data can be up to a day
  behind, so spending can continue for a while after the limit is crossed. Your
  PO is charged for what was actually spent.
* **Billing works like a regular account.** UC's enterprise discount applies,
  and charges are invoiced monthly against your PO. See
  [Purchase Orders and Invoicing]({{ "/docs/general/cost-management#purchase-orders-and-invoicing" | relative_url }}).

To estimate your PO, multiply the number of leases by $50 and add some room for
overruns. For example, a class of 30 students with one lease each could spend
up to about $1,500. To find out what your sandbox accounts have spent so far,
open a
[ServiceNow ticket](https://ucsb.service-now.com/it?id=it_sc_cat_item&sys_id=c60e6bf2dbf398900c2e38f0ad961908&sysparm_category=eb1eaff2dbf398900c2e38f0ad9619d5).

---

## How to Order

1. **Create one PO** through the
   [Gateway procurement process]({{ "/getting-started" | relative_url }}).
   Fill out one form for your whole sandbox setup, however many accounts it
   includes. To estimate the amount, see [Costs](#costs).
2. **Open a
   [ServiceNow ticket](https://ucsb.service-now.com/it?id=it_sc_cat_item&sys_id=c60e6bf2dbf398900c2e38f0ad961908&sysparm_category=eb1eaff2dbf398900c2e38f0ad9619d5)**
   that says you want Innovation Sandbox accounts, and include:
   * your PO number
   * how many accounts you need
   * the UCSB netID of each person who should get one
   * the dates you need them (for a class, the assignment dates)

The Cloud Team assigns a lease to each person and sends them the sandbox sign-in
link. To add or remove people later, or to end a lease early, open another
ticket.

---

## Using Your Sandbox

Sign in with your UCSB netID and MFA with Duo. While your lease is active, you
have administrator access to the account, within the sandbox guardrails. You
can see your spending and time remaining in the sandbox portal. For details, see
AWS's [user guide](https://docs.aws.amazon.com/solutions/latest/innovation-sandbox-on-aws/user-section.html).

A lease ends when it reaches its time or spending limit, or when you end it
yourself. When it ends, your access is removed and **everything in the account
is deleted**. This can't be undone. Copy anything you want to keep before then.

---

## Moving to a Regular Account

If your work outgrows the sandbox, the Cloud Team can convert your sandbox
account into a regular Campus Cloud account, keeping everything in it. **This
must happen before your lease ends** — after that, the account has already been
wiped.

1. Create a PO for a regular account through the
   [Gateway procurement process]({{ "/getting-started" | relative_url }}).
2. Open a
   [ServiceNow ticket](https://ucsb.service-now.com/it?id=it_sc_cat_item&sys_id=c60e6bf2dbf398900c2e38f0ad961908&sysparm_category=eb1eaff2dbf398900c2e38f0ad9619d5)
   with your PO number and the sandbox account ID, and ask us to convert it.
   Do this as early as you can.

The Cloud Team removes the account from the sandbox pool and applies the
regular-account guardrails and NIST 800-171 controls. After that:

* The spending limit and end date no longer apply.
  [Set up a budget alert]({{ "/docs/aws/first-steps#step-8--set-up-or-verify-a-budget-alert" | relative_url }}).
* Some things that worked in the sandbox may be blocked by the
  [regular-account guardrails]({{ "/docs/aws/guardrails" | relative_url }}).
* Follow [AWS First Steps]({{ "/docs/aws/first-steps" | relative_url }}) to set
  up roles, contacts, and tags.

---

## Getting Help

Open a
[ServiceNow ticket](https://ucsb.service-now.com/it?id=it_sc_cat_item&sys_id=c60e6bf2dbf398900c2e38f0ad961908&sysparm_category=eb1eaff2dbf398900c2e38f0ad9619d5),
or email [info@cloud.ucsb.edu](mailto:info@cloud.ucsb.edu) if you're not sure
whether a sandbox is right for your project.
