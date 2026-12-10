# Host readiness

**P1.2 decision, December 9, 2026:** Elevated inventory and a low-activity baseline are complete. Current CPU, physical memory and Windows commit have room for the planned VM. Shared storage fails the planning threshold if both existing dynamic disks reach their configured sizes. A representative peak measurement and upstream firewall verification remain open. Stop for owner review before P2.

The findings below are rounded or otherwise sanitized for the public repository. The exact inventory, topology, device counters and performance samples are stored locally outside version control.

## Elevated host inventory

| Check | Finding |
| --- | --- |
| Hypervisor | Hyper-V enabled and running on Windows 11 Pro. The CPU has 16 physical cores and 32 logical processors. The host reports about 62 GiB physical RAM. |
| Existing workload | One Gen 2 VM was running throughout collection, with 8 vCPUs and 16 GiB fixed RAM assigned. Its two dynamic VHDX files both reside on the proposed deployment volume. No differencing parents were reported. It uses one vNIC on the managed Default Switch. |
| Virtual networking | Elevated reads covered switch types, vNIC bindings, VLANs, installed switch extensions, and both port ACL providers. Only the two existing managed internal switches were present. Their inventoried ports were untagged and had no standard or extended ACL entries. Neither switch was attached to the spare physical Ethernet interface. |
| HNS and NAT | Both managed networks use ICS. No explicit WinNAT object or static mapping was returned. Leave both managed networks intact. |
| Host and virtual firewall | All Windows profiles are enabled with default inbound block and outbound allow. The active Hyper-V firewall store returned WSL as the only registered creator, with WSL-specific and wildcard rules. Its behavior for the future guest is unverified. Default routes remain on the primary wired interface. |
| Power | The active plan has automatic sleep and hibernation timeouts disabled. Firmware behavior after power loss remains unverified. |

See the [network boundary](network-boundary.md) for evidence limits and the independent enforcement decision.

## Physical drives

Both NVMe drives and their NTFS volumes reported Healthy. The Windows reliability provider reported current temperatures in the low-to-mid 40s °C and exposed a maximum-temperature field. It omitted error and power-on-hour fields, and its wear values disagreed with the controller's estimates. The direct read-only NVMe SMART/health query supplied wear, power-on, unsafe-shutdown, available-spare and error information. Both drives reported no critical warnings, zero media and data integrity errors, zero error-log entries and 100% available spare. Controller-reported wear was about 2% on the deployment drive and about 21% on the system drive. The direct query measured 44 °C on the deployment drive and 47 °C on the system drive. Both drives had historical unsafe-shutdown counts. Preserve and trend the exact counts in local evidence when validating power recovery. No disk, NVMe or NTFS warnings or errors were returned by the registered System log providers checked over the preceding 14 days. [Windows storage reliability counters](https://learn.microsoft.com/en-us/powershell/module/storage/get-storagereliabilitycounter?view=windowsserver2025) · [Windows NVMe health queries](https://learn.microsoft.com/en-us/windows/win32/fileio/working-with-nvme-devices)

## Passive resource measurements and projections

The first P1 measurement was an eight-sample snapshot. P1.2 collected 37 samples at five-second intervals across about three minutes during low activity, with the existing VM running. A second two-minute window added 25 readings of the Hyper-V logical-processor counters. No load was generated. The VM reported 16 GiB assigned and peaked at about 6.4 GiB demand. Its whole-percent Hyper-V VM CPU reading stayed at 0%. The windows cover a running baseline. A representative peak remains unmeasured.

| Resource | P1.2 measurement | Projection and release decision |
| --- | --- | --- |
| CPU | First-window Windows total-processor average 6.43%, range 4.72–8.28%. Second-window Hyper-V logical-processor total run time averaged 7.04% and peaked at 9.83%. | Two busy vCPUs represent 6.25 percentage points of the logical-processor count. Adding that to the observed hypervisor peak gives about 16.08% before incremental virtualization and networking overhead. Validate performance and CPU headroom during expected simultaneous demand. |
| Available RAM | Minimum 22.48 GiB. The existing VM's fixed RAM is already reflected in host availability. | Allow 2 GiB for GoXVPN plus 0.50 GiB of host overhead. Projected minimum 19.98 GiB, above the 8 GiB floor during this sample. |
| Windows commit | Peak 48.70 GiB of a 119.67 GiB limit. | Estimated peak 51.20 GiB, or 42.78%, using the same 2.50 GiB allowance. Below the 80% threshold at observed load. |
| Drive capacity | About 1,101 GiB free of 1,863 GiB on the deployment volume. Existing VHDX files occupy about 38 GiB against about 884 GiB of combined configured capacity. | Reserve 30 GiB for the new dynamic disk and supporting files. About 1,071 GiB remains against current usage. At maximum existing disk growth, about 226 GiB remains, or 12.1%, before backup or other competing growth. This is about 54 GiB below the 15% floor. |
| Disk I/O | Mean of the sampled transfer-latency readings on the deployment drive was about 0.15 ms, with a maximum sample of about 0.24 ms. | Short, low-activity evidence only. Measure during planned concurrency and compare application and storage behavior. |

The initial gates are projected CPU and commit each below 80% during representative concurrent demand, at least 8 GiB physical memory available, and at least 15% free on the deployment volume after budgeted growth and other reservations. Today's disk footprint passes. The full-growth case fails. Before provisioning, approve a bounded growth budget with a monitored free-space floor, or identify additional storage outside the shared growth envelope. Keep backup, checkpoint, metadata and update needs in the budget.

## Existing workload impact and outstanding checks

The read-only check recorded the existing VM as running throughout collection. No host, network or workload settings changed. The proposed path uses a separate physical NIC, switch and upstream firewall zone. It requires no rebind of the primary uplink, change to managed connection sharing, readdressing, or modification to the existing VM. Compute, storage and the residential WAN remain shared. Application-level non-disruption during deployment has not yet been demonstrated.

Before P2, obtain the upstream firewall and port capability evidence, select a conflict-free subnet, inventory protected public aliases and confirm hairpin handling. Record passive measurements during a known normal peak of the existing workload or use a verified representative historical log. No existing performance collector was listed during inspection. Approve the storage budget and record application-level service checks for before and after staging. The [acceptance criteria](acceptance.md) define the independent boundary and rollback checks.
