# Acceptance criteria

Use approved test clients and known, operator-controlled targets. Record time, platform, configuration revision, test observation and a pass/fail decision in restricted evidence. Begin with the client on an external network and establish positive control connectivity where feasible before testing denials.

| ID | Acceptance check | Pass condition |
| --- | --- | --- |
| A01 | Host and resource gate | Readable inventory, healthy target disk, verified spare port and upstream zone capabilities, approved growth budget for all dynamic disks sharing the target volume, and passive evidence during the existing workload's representative peak |
| A02 | VM configuration | Generation 2, Ubuntu 24.04 LTS minimized, 2 vCPUs, 2 GiB fixed, dynamic 20 GiB VHDX under the project path, Secure Boot active with the Ubuntu-compatible template, vTPM visible, and one approved vNIC |
| A03 | Allowed access | Approved user and approved remote device can select GoXVPN, reach public TCP and UDP destinations, and observe the same IPv4 egress as the residence. Confirm direct and relayed outcomes where testable |
| A04 | Denied identity and services | Unauthorized users and unapproved devices cannot use the exit. Approved clients cannot connect to guest management or other tailnet devices. No subnet routes, public ingress or sharing are present |
| A05 | Residential isolation | The guest and a remote client cannot reach host uplink or gateway IP services, router interfaces, the existing workload, other LAN/virtual devices, metadata addresses, residential public aliases or hairpin mappings. Verify IPv4 and applicable IPv6 destinations, plus traffic to a permitted public control |
| A06 | Independent control | With exit approval withdrawn and guest policy temporarily removed in a controlled console test, protected and spoofed source paths and IPv6 egress still fail. Verify the WAN, resolver and PMTU positive controls, no host vNIC, and no unsolicited ingress. Restore guest policy before enabling exit approval |
| A07 | DNS and IPv6 | Approved client DNS uses the intended resolver path. Residential DNS and unauthorized conventional DNS are inaccessible. Public IPv6 fails under the IPv4-only policy and does not exit directly. Exercise local-LAN settings, managed browser DNS, client restart and network transitions on each supported platform |
| A08 | Startup, rollback and outage | Guest starts after host boot and uses graceful shutdown. Crash, reboot, restart exhaustion, policy load failure, exit withdrawal and uplink loss yield the documented alert and recovery outcome. Confirm no direct IPv4, IPv6 or DNS fallback during outages on supported clients |
| A09 | Restore and protection | Restore to a controlled disconnected environment. Verify access permissions, secure boot, recovery material, enrollment revocation, no cloned active identity, and repeat A03–A08 before production |
| A10 | Performance and scope | Measure representative latency, WAN throughput and resource use. Agree a service target using the ISP uplink baseline, meet it, and show no breach of host capacity thresholds or regression in existing workloads |
| A11 | Existing workload and rollback | Compare the existing application health, host default routes, VM attachments and applied policies before and after staging. Existing application checks continue to pass. Rehearse removing only the new path and verify the baseline persists |

Production release requires all checks to pass or scope to be narrowed explicitly to supported platforms and connectivity modes. Isolation, authorization and leak checks are hard gates.
