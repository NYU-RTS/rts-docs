# Technical FAQ: Networking, Access, and Org Policy Restrictions

## Why Can't I Assign an External IP Address to a GCE VM?

Organization policy (`constraints/compute.vmExternalIpAccess`) prohibits Compute Engine VMs from having public or external IP addresses.

-   **Google APIs & services:** [Private Google Access](https://cloud.google.com/vpc/docs/private-google-access) is already enabled on your provisioned VPC, so VMs can reach Google Cloud APIs (for example, Cloud Storage or Artifact Registry) without an external IP.
-   **General outbound internet access:** If your VMs need to reach external endpoints (for example, third-party package repositories), configure [Cloud NAT](https://cloud.google.com/nat/docs/overview) with a Cloud Router in your VPC and region.
-   **Reference:** [Organization Policy Constraints](https://cloud.google.com/resource-manager/docs/organization-policy/org-policy-constraints)

## How Do I SSH Into a VM Without an External IP?

All SSH and RDP access must go through **Identity-Aware Proxy (IAP) TCP forwarding**. The required IAP IAM permissions and VPC firewall rules are already provisioned for your project.

Connect using `gcloud`:

```bash
gcloud compute ssh <INSTANCE_NAME> --zone=<ZONE> --project=<PROJECT_ID> --tunnel-through-iap
```

-   **Reference:** [Using IAP for TCP forwarding](https://cloud.google.com/iap/docs/using-tcp-forwarding)

## How Do I Connect to a VM via IAP in VS Code?

You can use the **Remote - SSH** extension in VS Code by configuring `~/.ssh/config` to tunnel SSH through `gcloud compute start-iap-tunnel`.

1.  **Prerequisites:**
    -   Install the [Google Cloud CLI (`gcloud`)](https://cloud.google.com/sdk/docs/install) and authenticate with `gcloud auth login`.
    -   Install the **Remote - SSH** extension (`ms-vscode-remote.remote-ssh`) in VS Code.
    -   Run `gcloud compute ssh <INSTANCE_NAME> --zone=<ZONE> --project=<PROJECT_ID> --tunnel-through-iap` once in your terminal to generate your `~/.ssh/google_compute_engine` key pair if you don't already have it.

2.  **Add an entry to `~/.ssh/config`:**

    ```text
    Host <ALIAS_NAME>
      HostName <INSTANCE_NAME>
      User <YOUR_VM_USERNAME>
      IdentityFile ~/.ssh/google_compute_engine
      ProxyCommand gcloud compute start-iap-tunnel %h %p --listen-on-stdin --project=<PROJECT_ID> --zone=<ZONE>
    ```

    :::note
    On Windows, use `gcloud.cmd` instead of `gcloud` in `ProxyCommand`.
    :::

3.  **Connect in VS Code:**
    -   Open the Command Palette (`Cmd+Shift+P` or `Ctrl+Shift+P`), select **Remote-SSH: Connect to Host...**, and choose `<ALIAS_NAME>`.

-   **Reference:** [`gcloud compute start-iap-tunnel`](https://cloud.google.com/sdk/gcloud/reference/compute/start-iap-tunnel) and [Connect to Linux VMs](https://cloud.google.com/compute/docs/connect/standard-ssh)

## How Do I Expose a Service Externally if VMs Cannot Have External IPs?

Use a **Google Cloud Load Balancer** (such as an External Application Load Balancer or External Network Load Balancer) in front of your private-IP backend VMs via an Instance Group or Network Endpoint Group.

-   The load balancer holds the external IP and forwards traffic to your private backends over the VPC.
-   If you use an Envoy-based load balancer (for example, a Regional External Application Load Balancer), you must also create a dedicated [proxy-only subnet](https://cloud.google.com/load-balancing/docs/proxy-only-subnets) in the region.
-   **Reference:** [Cloud Load Balancing overview](https://cloud.google.com/load-balancing/docs/load-balancing-overview)

## Why Are `0.0.0.0/0` Firewall Rules Blocked, and What Source Ranges Should I Use Instead?

Custom firewall rules must follow least-privilege access and cannot allow `0.0.0.0/0` ingress. Scope every rule to the minimum required source CIDRs, protocols/ports, and target tags or service accounts.

:::note
IAP ingress is already configured for your VPC; the ranges below apply when you add rules for your own services and load balancers.
:::

| Purpose | Source CIDR(s) | Typical Ports | Documentation |
| --- | --- | --- | --- |
| Load Balancer health checks | `130.211.0.0/22`, `35.191.0.0/16` | App health check port (for example, `tcp:80`, `tcp:443`, `tcp:8080`) | [Health check firewall rules](https://cloud.google.com/load-balancing/docs/health-checks#fw-rule) |
| LB proxy-only subnet (Envoy-based LBs) | Your VPC's proxy-only subnet CIDR | Backend service port(s) | [Proxy-only subnets](https://cloud.google.com/load-balancing/docs/proxy-only-subnets#firewall_rules) |
| Internal VPC traffic | Specific VPC subnet CIDRs | Required internal ports only | [VPC firewall rules](https://cloud.google.com/firewall/docs/firewalls) |
