# Architecture

An approved phone or laptop selects GoXVPN in its Tailscale client. Tailscale carries traffic to the Ubuntu guest over an encrypted tunnel, directly when possible or through a DERP relay. The guest forwards permitted traffic out its single Hyper-V vNIC. The existing Default Switch supplies the guest's IPv4 connectivity through the Windows host, and the residence's ISP connection provides public egress. Compare the remote client's observed IPv4 with the residence's observed IPv4 before release. [Tailscale exit nodes](https://tailscale.com/docs/features/exit-nodes)

Use the official Ubuntu Server 24.04 LTS amd64 ISO and choose the minimized installation profile. Keep Secure Boot enabled with the Microsoft UEFI CA template for Linux, and enable vTPM with a local key protector. Administer the guest through VMConnect. [Ubuntu installer profiles](https://canonical-subiquity.readthedocs-hosted.com/en/latest/reference/autoinstall-reference.html#source) · [Microsoft Linux Secure Boot guidance](https://learn.microsoft.com/en-us/troubleshoot/windows-server/virtualization/hyper-v/linux-virtual-machine-issue-hyper-v)

## Authorization

Use a private tailnet with named sign-ins, MFA, approval of devices and an explicit group of VPN users. Limit exit-node tag administration to designated operators. Remove broad grants that would let clients reach other devices. Approve GoXVPN's exit advertisement manually and grant the group internet access. Allow only the exit-node role. Disable subnet route advertisement and acceptance, Tailscale SSH, Serve and Funnel. Keep client local-network access off. Use separate test identities for positive and negative authorization checks. [Configure exit nodes and grants](https://tailscale.com/docs/features/exit-nodes/configure?tab=linux)

## Traffic policy

Use a persistent guest firewall before enabling IP forwarding. Keep guest administration and service ports closed to the uplink and tailnet. Permit required VPN transport and stateful return traffic. Use deny-first forwarding for protected destinations and allow approved VPN clients to forward permitted public IPv4 via the uplink. Keep Tailscale's managed netfilter rules and verify that guest drops apply with Tailscale running and across reboot. Details and limits are in the [network setup](network-boundary.md). [Tailscale netfilter modes](https://tailscale.com/docs/reference/netfilter-modes)
