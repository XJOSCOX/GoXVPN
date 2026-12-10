# GoXVPN network boundary

**P1.2 decision:** Recommend a dedicated physical port into an isolated, stateful residential firewall segment. Host-side prerequisites were inventoried. Upstream firewall capabilities, addressing and data-plane behavior still need validation before provisioning. Use this as the design for owner review.

## Proposed topology

```text
Approved remote client
  │  Tailscale WireGuard transport, direct or DERP
  ▼
GoXVPN  ·  tailscale0 and one synthetic uplink
  │  Hyper-V external switch on the verified spare wired port only
  │  Management OS sharing off, SR-IOV off, no other VM attached
  ▼
Dedicated firewall port or isolated access VLAN
  │  Dedicated IPv4 gateway and stateful internet-only policy
  │  Outbound source NAT through the existing residential WAN
  ▼
Public internet
```

The spare wired interface is visible and disconnected, and neither existing virtual switch is externally bound to it. Bind the proposed `GoXVPN-External` switch to the spare interface with management sharing disabled. Keep the primary physical link in its current role. Use an untagged point-to-point segment or an untagged switch access port backed by a dedicated `GoXVPN-Egress` firewall zone. Keep the guest vNIC untagged and avoid a trunk into the VM. Connect a single GoXVPN vNIC, with spoofing disabled and applicable infrastructure guards enabled. Use a static guest IPv4 and a static firewall gateway on a dedicated non-overlapping prefix, preferably a `/30` if the firewall supports it. The gateway is available for ARP and next-hop forwarding only. Reserve concrete values after comparing the upstream and host route inventories, and hold them in owner-restricted records. The host must have no IP interface on the new link. [Microsoft external switch sharing](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/create-a-virtual-switch-for-hyper-v-virtual-machines) · [Microsoft VLAN configuration](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/deploy/configure-virtual-local-area-networks-for-hyper-v)

## Independent enforcement

| Order | Firewall and link requirement |
| --- | --- |
| 1 | Bind the zone to the dedicated port or VLAN. Accept only the assigned guest IPv4 source, drop spoofed and broadcast IP sources, and block all IPv6 routing and router-local access on the zone. Disable IPv6 addressing, advertisements, neighbor services and DHCPv6 there. Where supported, also drop IPv6 frames at the dedicated access port. The isolated link has no other client or host vNIC. |
| 2 | Deny traffic from the zone to edge/router services and to the Windows host, existing workload, residential networks, virtual and overlay networks, special-purpose and non-global addresses, associated public IPs, public aliases and hairpin or reflection paths. Install these denies ahead of WAN allow rules. Confirm coverage as the residence's dynamic WAN address changes. Terminate affected flow state when policy changes. |
| 3 | Admit authorized guest-originated IPv4 WAN flows and tracked responses, including necessary related ICMP for PMTU. Allow outbound Tailscale coordination and DERP over HTTPS and required UDP for STUN/direct transport, plus the approved resolver, time and updates. Permit tunneled public IPv4 traffic over supported protocols. Drop unsolicited WAN inbound and new flows from other zones into GoXVPN. Deny everything outside the explicit policy. |
| 4 | Apply outbound NAT on this firewall zone only, with the existing WAN path and its residential egress address. Disable or exclude this zone from UPnP, PCP and NAT-PMP mapping requests. No port forwarding or public administration listener is required. Use Hyper-V VMConnect for guest administration. |

Use a public resolver selected by the operator. Block conventional external DNS on TCP/UDP 53 and 853 except reviewed resolver paths, and block any DNS service on the firewall itself for this zone. Verify ordinary OS and browser name resolution uses the intended exit path. HTTPS can carry arbitrary encrypted DNS. Preventing a client from choosing an arbitrary DoH service requires managed endpoint/browser policy or tighter web egress controls. The egress firewall applies to traffic arriving at the residence. It cannot catch direct traffic from a remote client that leaves via that client's own internet link. Supported clients must enforce tunnel selection and fail-closed application IPv4, IPv6 and DNS behavior, with limited Tailscale bootstrap and local link control traffic. IPv6 stays available for the overlay where needed, while public IPv6 egress is disabled. [Tailscale firewall guidance](https://tailscale.com/docs/integrations/firewalls) · [Tailscale exit-node DNS and LAN behavior](https://tailscale.com/docs/features/exit-nodes/use?tab=linux)

The firewall must cover the existing workload's public endpoints as well as private routes. An externally accessible service on shared public infrastructure may require service-side identity controls or blocking the shared endpoint. If a protected endpoint remains accessible through the egress path, keep the exit disabled until the exposure is resolved or the owner explicitly revises the service scope.

## Mechanisms checked in P1.2

| Mechanism | Evidence and decision |
| --- | --- |
| Hyper-V switching and VLANs | Hyper-V feature enabled, network and VLAN reads succeeded, and a second physical wired interface was visible. External switching with management OS sharing disabled is a documented Windows configuration. No dedicated switch, linked firewall port or end-to-end VLAN was provisioned or verified. |
| Standard and extended Hyper-V port ACLs | Installed query cmdlets returned successfully for current ports with no rules. This confirms the management surface only. Stateful ordering, related ICMP, IPv6 and anti-spoofing coverage have not been exercised on this Windows build. No reliance on port ACLs as the P1.2 egress boundary. |
| Windows Hyper-V firewall | Applied settings were enumerated. WSL was the only registered VM creator found, and the policy store included WSL-specific and wildcard rules. Per-VM applicability and behavior for a future standard Hyper-V guest remain unverified. Existing rules are outside scope. |
| Host IP firewall | All profiles enabled with inbound block and outbound allow as defaults. These host rules are not the proposed transit boundary. |
| Windows NAT and HNS | Explicit WinNAT objects and static mappings were empty. The two existing HNS networks use managed connection sharing. Leave those networks intact. Do not use a new WinNAT for this proposal or infer coexistence from the empty explicit inventory. |
| Upstream firewall | Preferred independent enforcement point. Its port or access VLAN, rule ordering, source NAT, local-service denial, IPv6 behavior and safety for dynamic WAN or hairpin paths still require owner/router evidence and later tests. |

Sources for the Windows enforcement scope and NAT constraints. [Windows Hyper-V firewall](https://learn.microsoft.com/windows/security/operating-system-security/network-security/windows-firewall/hyper-v-firewall) · [Hyper-V extended ACLs](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/create-security-policies-extended-port-access-control-lists) · [Windows NAT](https://learn.microsoft.com/windows-server/virtualization/hyper-v/setup-nat-network)

## Implementation sequence after owner review

1. Record the current workload's application health, topology and resource envelope. Verify spare-port identity, upstream appliance capability, non-overlapping prefix, allowed resolver, public aliases, and WAN reflection controls. Keep an offline copy of the current and proposed zone configuration. Stop if any prerequisite requires moving the existing workload or touching the primary host link.
2. Stage the dedicated firewall zone with deny-first isolation, outbound NAT limited to that zone and no mapping or inbound rule. Keep its port disabled or physically disconnected until reviewed. Use a dedicated unused firewall port or access segment. Do not reassign an existing production port.
3. Create the dedicated external switch on the confirmed spare NIC, with host sharing off. Attach only the new VPN VM. Verify the Windows primary route, existing switch memberships and existing workload health against the baseline before enabling the new physical path. Keep exit approval disabled.
4. Enable the dedicated path. Validate the edge policy with an operator-controlled guest test while the exit remains unapproved. Require IPv4/DNS positive controls, protected-destination and IPv6 failures, no host management vNIC, and continued existing workload health. Install and validate the guest firewall, then enroll and approve test clients in P3.
5. Run remote-client acceptance from an external network, including direct/DERP or relay-only behavior as supported, local and public alias denials, off-tunnel leak checks, and positive application checks for the existing workload. P4 measures impact from shared host CPU, disk, and WAN usage during normal operation.

## Rollback

On any failure, stop traffic at the new zone first by disabling its dedicated firewall port or disconnecting the VPN vNIC. Withdraw only GoXVPN exit approval if it has been granted, preserve local evidence, and stop the new VM if needed after enabling its maintenance interlock. Remove only the newly staged firewall zone, source NAT and GoXVPN switch or vNIC artifacts, using the recorded object identities. Verify the primary host routes, existing VM attachments, existing network policies and application service health against the baseline. Leave the new path disconnected if it cannot be safely isolated.
