# Security

GoXVPN provides private internet egress for named users on approved devices. The trust boundary includes the Hyper-V host and its administrators, the Linux guest, the residential firewall, the identity provider and Tailscale's control plane. Treat the host and router as privileged infrastructure. Traffic leaves the encrypted tunnel at the VM. Application encryption such as HTTPS remains necessary between clients and public destinations.

| Threat | Required controls |
| --- | --- |
| Stolen account, enrollment secret or client | MFA, device approval, least-privilege grants, short-lived one-time enrollment, remove stale devices and promptly revoke compromised identities |
| Approved client attempting lateral access | Internet-only grants, no subnet routing, guest input/forward filtering and an independent routed firewall segment, with negative tests for Windows, the existing workload, residential devices and public aliases |
| Guest compromise or firewall reset | Independently enforced protected-destination and IPv6 blocks, limited uplink, console administration, fail-closed boot ordering and controlled boundary testing |
| VM disk, backup or node identity theft | Restricted NTFS and guest file permissions, encrypted host volume or equivalent at-rest protection with verified recovery, encrypted backups, no reusable enrollment secrets in Git or automation logs |
| Supply-chain or boot tampering | Verify the official ISO checksum and its signature, use signed package repositories, enable Secure Boot and vTPM, patch the guest and host, validate recovery before credential enrollment |
| DNS leakage or direct client egress | Exit resolver path, no local LAN access, client-specific outage tests and managed lockdown where needed. Unsupported clients stay out of production |
| Access abuse or unexpected residential exposure | No WAN forwarding or additional application services, restricted membership, change audit and prompt revocation. Monitor service health and resource use |
| Single-host, router, ISP or control-plane failure | Startup and bounded restart policy, external health signal, local console recovery, encrypted rebuild materials and periodic restore exercises |
| Firewall zone misbinding, hairpin NAT or dynamic WAN change | Bind a dedicated spare link, verify a unique source prefix, enforce router-local and inter-zone denies, cover public aliases as WAN addresses change, and verify the boundary independently with the exit disabled |
| Shared capacity exhausted by dynamic storage, VPN load or WAN contention | Agree growth and free-space thresholds, measure existing application health at normal peak, and halt rollout if the shared host or WAN regresses |

Secure Boot and vTPM protect boot integrity and enable guest key protection. Disk encryption requires its own configuration and recovery plan. Restrict access to `D:\GoXVPN\`, backup copies, VM key protection material and all evidence. Keep host and other workload identifiers, device and firewall inventories, private and public IPs, credentials, packet captures, and Tailscale state in restricted storage. Commit only sanitized findings, operating requirements and reviewable configuration templates.

Report suspected exposure privately to the project operator through the established private channel. Include the observed behavior, time and affected components. Keep credentials and raw captures out of the report unless a protected transfer channel is available. For an active incident, withdraw exit approval or disable the VM uplink, revoke compromised devices or keys, preserve minimal evidence, then rebuild and re-run acceptance before re-enabling.
