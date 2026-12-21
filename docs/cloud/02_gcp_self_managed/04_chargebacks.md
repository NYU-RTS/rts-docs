# Chargebacks and Prepaid Budgets

To provide predictable cloud spending and prevent unexpected overruns while keeping researchers in a centrally supported environment, NYU uses a **managed prepaid chargeback model** for Google Cloud Platform (GCP) projects.

For full policy details, including renewal timelines and budget depletion procedures, see the [NYU GCP Chargeback Policy](https://docs.google.com/document/d/1gnh2JjRhKoDevPyzX3RbJrP_FLX0l2JwXJqM1CChbvk/edit?tab=t.0#heading=h.dtl6j3gmmj1c).

## How Prepaid Chargebacks Work

1.  **Estimate and fund your budget:** Estimate your annual GCP spend for the academic year (September 1 – August 31) using the [Google Cloud Pricing Calculator](https://cloud.google.com/products/calculator) and provide a valid NYU chartfield string to pre-fund your project budget.
2.  **Provisioning and guardrails:** RTS provisions your project under the NYU GCP organization with your budget limit applied and configures automated billing alerts. You can view your budget and track usage in the [Burwood Cloud Billing portal](https://cloudbilling.burwood.com).
3.  **Mid-year adjustments and renewals:** You can request a budget increase mid-year if your needs grow, and unused funds can be returned before the end of the fiscal year. Active projects renew annually prior to August 31.
4.  **Budget depletion:** If a project reaches 100% of its prepaid budget, compute resources are suspended until additional funds are added. During suspension, data is retained for a 30-day grace period before permanent deletion.

## How to Request a Prepaid Chargeback

To request a prepaid chargeback for a new or existing GCP project, or to add funds to an active project, email [research-cloud-support@nyu.edu](mailto:research-cloud-support@nyu.edu) with your requested budget amount and NYU chartfield string.

## Why NYU Uses a Prepaid Chargeback Model

-   **Immediate cost savings:** Managed projects automatically receive NYU's negotiated GCP service discounts (15%) and waived data egress fees, which standalone personal or ad-hoc projects do not receive.
-   **Institutional commitment alignment:** Consolidating spend under NYU's central organization counts toward the university's enterprise GCP commitment, preserving favorable institutional pricing for the research community.
-   **Proactive budget guardrails:** Annual prepayment via a grant or departmental chartfield (aligned with the September 1 – August 31 fiscal cycle) pairs with automated spend alerts and hard budget caps so a single runaway job cannot unexpectedly deplete grant funds or leave year-end deficits after a grant closes.
-   **Budget flexibility:** Budgets can be adjusted mid-year if research needs grow, and unused funds can be returned before the end of the fiscal year.
-   **Security, compliance, and dedicated support:** Projects under the NYU organization benefit from centralized Identity and Access Management (IAM), baseline security and compliance tooling, and direct technical support and vendor escalation from NYU RTS.
