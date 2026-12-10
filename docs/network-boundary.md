# Network setup

```text
Approved phone or laptop → Tailscale tunnel → GoXVPN
  → single vNIC → existing Hyper-V Default Switch → residential WAN
```

Use the Default Switch's DHCP and gateway. The switch is shared and may change its internal prefix. Keep its options, bindings and existing VM attachments intact. Use one synthetic vNIC on GoXVPN. The Tailscale node identity stays consistent as the underlying DHCP address changes.

Keep filtering inside Ubuntu. The underlay uses DHCP, public DNS, signed updates, time synchronization and Tailscale transport. Tailscale uses outbound HTTPS for coordination and DERP, and UDP for NAT discovery or direct connections. Public port forwarding is unnecessary. [Tailscale firewall guidance](https://tailscale.com/docs/integrations/firewalls)

Deny forwarded traffic from the tunnel to the switch prefix, host, other VMs, residential LANs and router IP services, and to private, overlay, link-local, loopback and other unsuitable destinations. Include the observed residential public address and any known public aliases or reflection paths. Permit only tracked return traffic from the uplink. Retain DHCP and ARP for the guest itself. Keep the protected destinations current as routes or WAN addresses change. This shared-switch design relies on the guest firewall and the tailnet policy, and a compromised guest can bypass its own rules.

The Ubuntu configuration uses a dedicated `nftables` table with a default-drop forwarding chain evaluated before Tailscale's normal filtering. The daemon depends on the loaded firewall and forwarding service. The guest input policy permits WireGuard transport and the high-port Tailscale PeerAPI needed for exit-node DNS. Keep other network services off the guest. [Tailscale netfilter modes](https://tailscale.com/docs/reference/netfilter-modes)

Initially allow public IPv4 egress only. Keep IPv6 on the Tailscale overlay if needed, while blocking IPv6 WAN forwarding in the guest. Use the exit node's DNS path with public resolvers. Keep client local-network access disabled and test both IPv6 and DNS for direct bypass on each supported client, including when the VPN disconnects. Client-side behavior must be verified separately from guest filtering. [Tailscale exit-node DNS and LAN behavior](https://tailscale.com/docs/features/exit-nodes/use?tab=linux)

If setup fails, detach the GoXVPN vNIC or leave the VM off. If the exit has already been approved, withdraw only its approval. The shared switch and existing VM configuration remain in place.
