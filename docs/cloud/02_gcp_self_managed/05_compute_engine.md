# Google Compute Engine (GCE)

Google Compute Engine (GCE) provides virtual machines (VMs) for research workloads. All GCE VMs provisioned under the NYU organization run on private IPs without external IP addresses (see [Technical FAQ: Networking, Access, and Org Policy Restrictions](03_networking_faq.md)).

## Cost Optimization Best Practices

-   **Stop or delete idle VMs:** GCE charges for vCPU and memory while a VM is running. Stop VMs when you are not actively using them, or delete VMs you no longer need. Consider setting up instance schedules or automated shutdown scripts for predictable workloads.
-   **Release unused static IP addresses:** Reserved static IP addresses (internal or external) incur charges when they are not attached to a running instance. Release any static IP addresses you are no longer using.
-   **Delete unattached persistent disks:** Persistent disks continue to accrue storage charges even after a VM is stopped or deleted (unless configured with auto-delete). Regularly audit and delete orphaned disks and unneeded snapshots, or create a snapshot and delete the disk for long-term archival.
-   **Right-size machine types and use Spot VMs:** Match vCPU and memory to your workload's actual needs, and consider Spot VMs for fault-tolerant batch jobs.

## Security Agents and Automated Patching (GCE VM Manager)

To maintain security and compliance across NYU's GCP environment, RTS uses **GCE VM Manager** (OS Config) to manage GCE instances centrally:

-   **Endpoint security agents:** VM Manager automatically installs and maintains **Cortex XDR** (endpoint detection and response) and **InsightVM** (vulnerability management) on GCE VMs.
-   **Automated OS patching and reboots:** VM Manager enforces scheduled OS patch deployments and automatically reboots instances when required for kernel updates.

:::note
Do not disable the OS Config agent (`google-osconfig-agent`) or remove Cortex XDR or InsightVM from your VMs. Plan long-running jobs or use checkpointing so scheduled patch reboots do not interrupt critical work.
:::
