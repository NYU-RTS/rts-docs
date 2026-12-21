# Identity and Access Management (IAM)

## Least Privilege and Project Roles

NYU Research Technology Services (RTS) follows the principle of **least privilege** for Google Cloud Platform (GCP) projects. Project members are granted only the minimum roles needed for their work and do not receive IAM Admin permissions on their projects.

If you need additional permissions or roles for a specific service or workflow, email [research-cloud-support@nyu.edu](mailto:research-cloud-support@nyu.edu) with your project ID, the user or group email, and the roles requested.

## Service Accounts

Service accounts are permitted for **long-running cloud services** and **machine-to-machine communication** (for example, automated pipelines, Compute Engine VMs, or applications authenticating to GCP APIs).

### Best Practices for Service Accounts

-   **Avoid user-managed service account keys:** Prefer [attached service accounts](https://cloud.google.com/iam/docs/service-account-overview#attached) on GCE VMs, Cloud Run, or GKE, or use short-lived credentials and [Workload Identity Federation](https://cloud.google.com/iam/docs/workload-identity-federation) instead of downloading long-lived JSON key files.
-   **Scope permissions to least privilege:** Grant each service account only the specific predefined or custom roles it needs, scoped to the smallest possible resource (such as a single bucket or dataset rather than the entire project).
-   **Use separate service accounts per workload:** Create dedicated service accounts for distinct applications or pipelines so permissions stay isolated and auditing is straightforward.
-   **Never commit keys to source control:** If a service account key is ever required for an external system, store it in a secure secret manager, rotate it regularly, and delete unused keys immediately.
-   **Audit and clean up unused accounts:** Periodically review service accounts and remove any that are no longer in use.

## Additional Resources

-   [IAM overview](https://cloud.google.com/iam/docs/overview)
-   [Service accounts overview](https://cloud.google.com/iam/docs/service-account-overview)
-   [Best practices for using service accounts](https://cloud.google.com/iam/docs/best-practices-service-accounts)
