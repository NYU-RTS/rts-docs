# All of Us Researcher Workbench

The [All of Us Researcher Workbench](https://support.researchallofus.org/hc/en-us/articles/360039175232-Intro-to-the-All-of-Us-Researcher-Workbench) is a cloud-based platform (built on Terra.bio and Google Cloud) for analyzing *All of Us* research data.

## Billing Setup and Purchase Orders

Because All of Us projects run outside NYU's Google Cloud organization and infrastructure, they use a separate Purchase Order (PO) billing workflow rather than NYU's prepaid chargeback model:

1.  **Request a quote:** Email [research-cloud-support@nyu.edu](mailto:research-cloud-support@nyu.edu) if you need a quote to create a Purchase Order (PO).
2.  **Create a Purchase Order:** Work with your department or grant administrator to establish a PO for your expected cloud usage.
3.  **Request a billing account ID:** Once your PO is ready, contact [research-cloud-support@nyu.edu](mailto:research-cloud-support@nyu.edu). RTS can request an **NYU Google Cloud Billing Account ID**, or an **NIH Billing Account ID** if your work is funded by an NIH grant.
4.  **Attach the billing account to All of Us:** [Link your All of Us projects to the billing account ID](https://support.researchallofus.org/hc/en-us/articles/29349246123796-Enabling-and-Disabling-a-Google-Cloud-Platform-GCP-Billing-Account). Usage in those projects will be invoiced directly against your PO.

:::warning[Invoice responsibility]
Researchers are responsible for paying their own invoices. All of Us projects exist in All of Us / Terra.bio rather than within NYU's Google Cloud organization, so NYU IT does not centrally manage or absorb those charges.
:::

## Cost Management and Access Control

-   **Prevent runaway spend:** Monitor your cloud usage and delete or suspend compute environments, persistent disks, and other resources when they are not in use.
-   **Audit project and billing access:** Regularly review who has access to your All of Us workspaces, [Google Cloud projects](https://cloud.google.com/iam/docs/granting-changing-revoking-access), and [Cloud Billing account](https://cloud.google.com/billing/docs/how-to/billing-access), and remove collaborators promptly when they leave your team.

## Useful Documentation

-   [Overview of Cloud Billing access control](https://cloud.google.com/billing/docs/how-to/billing-access) (how to add or remove permissions on a Billing Account)
-   [Manage access to projects, folders, and organizations](https://cloud.google.com/iam/docs/granting-changing-revoking-access) (how to add or remove users on a GCP project)
-   [Enabling and Disabling a Google Cloud Platform (GCP) Billing Account](https://support.researchallofus.org/hc/en-us/articles/29349246123796-Enabling-and-Disabling-a-Google-Cloud-Platform-GCP-Billing-Account) (how to attach a billing account to All of Us)
