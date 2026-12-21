# Google Compute Engine (GCE)

Google Compute Engine (GCE) provides virtual machines (VMs) for research workloads. All GCE VMs provisioned under the NYU organization run on private IPs without external IP addresses (see [Technical FAQ: Networking, Access, and Org Policy Restrictions](03_networking_faq.md)).

## Cost Optimization Best Practices

-   **Stop or delete idle VMs:** GCE charges for vCPU and memory while a VM is running. [Stop or delete VMs](https://cloud.google.com/compute/docs/instances/stopping-or-deleting-an-instance) when you are not actively using them, or configure [instance schedules](https://cloud.google.com/compute/docs/instances/schedule-instance-start-stop) for predictable workloads.
-   **Release unused static IP addresses:** Reserved static IP addresses incur charges when they are not attached to a running instance. Audit and release any [reserved static IP addresses](https://cloud.google.com/vpc/docs/reserve-static-internal-ip-address) you are no longer using.
-   **Delete unattached persistent disks:** [Persistent disks](https://cloud.google.com/compute/docs/disks) continue to accrue storage charges even after a VM is stopped or deleted (unless configured with auto-delete). Regularly audit and delete orphaned disks and unneeded snapshots, or follow [snapshot best practices](https://cloud.google.com/compute/docs/disks/snapshot-best-practices) to archive data before deleting a disk.
-   **Right-size machine types and use Spot or Flex-start VMs:** Match vCPU and memory to your workload's actual needs, and consider [Spot VMs](https://cloud.google.com/compute/docs/instances/spot) or [Flex-start VMs](https://cloud.google.com/compute/docs/instances/about-flex-start-vms) (which use Dynamic Workload Scheduler for short-lived, cost-effective capacity) for fault-tolerant batch jobs.

## GPUs on Compute Engine

Google Cloud offers a range of [GPU types](https://cloud.google.com/compute/docs/gpus) across US regions (see [GPU regions and zones](https://cloud.google.com/compute/docs/gpus/gpu-regions-zones) for exact availability):

-   **Latest AI/ML and high-memory GPUs:** NVIDIA B200, H200, H100, and A100 (for large-scale training and inference).
-   **Inference, visualization, and general-purpose GPUs:** NVIDIA L4, T4, and V100.

Because high-demand GPUs frequently experience capacity constraints with standard on-demand provisioning, the most reliable ways to obtain GPU capacity are:

-   **Dynamic Workload Scheduler (DWS) Calendar mode:** Reserve guaranteed GPU capacity for a specific future time window using [calendar-mode future reservations](https://cloud.google.com/compute/docs/instances/future-reservations-calendar-mode-overview).
-   **Flex-start VMs or Spot VMs:** Use [Flex-start VMs](https://cloud.google.com/compute/docs/instances/about-flex-start-vms) or [Spot VMs](https://cloud.google.com/compute/docs/instances/spot) to acquire discounted, short-term GPU capacity when available without long-term commitments.

:::tip[Prefer a managed HPC workflow?]
If you want to run GPU workloads in GCP without managing your own Google Cloud project, reservations, or billing, consider NYU's [HPC Bursting to Cloud](../03_hpc_bursting_to_cloud/01_intro.md) service. It provides a managed Slurm cluster in GCP so you can submit jobs using familiar HPC workflows.
:::

## Security Agents and Automated Patching (GCE VM Manager)

To maintain security and compliance across NYU's GCP environment, RTS uses **[GCE VM Manager](https://cloud.google.com/compute/docs/vm-manager)** (OS Config) to manage GCE instances centrally:

-   **Endpoint security agents:** VM Manager automatically installs and maintains **Cortex XDR** (endpoint detection and response) and **InsightVM** (vulnerability management) on GCE VMs.
-   **Automated OS patching and reboots:** VM Manager enforces scheduled [OS patch management](https://cloud.google.com/compute/docs/os-patch-management) deployments and automatically reboots instances when required for kernel updates.

:::note
Do not disable the OS Config agent (`google-osconfig-agent`) or remove Cortex XDR or InsightVM from your VMs. Plan long-running jobs or use checkpointing so scheduled patch reboots do not interrupt critical work.
:::
