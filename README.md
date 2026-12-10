# GoXVPN

GoXVPN is a private residential VPN for approved devices. An Ubuntu Server VM runs a Tailscale exit node so remote clients can reach the public internet through the residence's ISP connection. Administration is through Hyper-V VMConnect. The guest has no application workloads or LAN routing role.

| VM setting | Target |
| --- | --- |
| Name and hypervisor | `GoXVPN` on Microsoft Hyper-V |
| Guest | Ubuntu Server 24.04 LTS, minimized installation profile |
| CPU and memory | 2 vCPUs, 2 GiB fixed |
| Firmware | Generation 2, Secure Boot with `MicrosoftUEFICertificateAuthority`, enabled vTPM |
| System disk | 20 GiB dynamic VHDX under `D:\GoXVPN\` |
| Lifecycle | Start after host boot, shut down cleanly with host, recover failed VPN service |

P1.2 ends at owner review. The recommended design uses a spare physical port and a separate residential firewall segment. P2 remains gated on upstream firewall verification, representative capacity and a shared-storage growth budget. No deployment has been performed. This public repository holds the design and sanitized findings. Host inventory and private addresses are kept separately.

- [Architecture](docs/architecture.md)
- [Network boundary, implementation and rollback](docs/network-boundary.md)
- [Host readiness](docs/host-readiness.md)
- [Operations and recovery](docs/operations.md)
- [Acceptance criteria](docs/acceptance.md)
- [P1–P6 task register](docs/task-register.md)
- [Security requirements and threat model](SECURITY.md)
