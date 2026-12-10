# GoXVPN

GoXVPN is a private Tailscale exit node for authorized phones and laptops. It routes their internet traffic through the residential connection. The project runs only the VPN and its supporting operating system.

| Setting | Configuration |
| --- | --- |
| Virtual machine | Hyper-V Generation 2, named GoXVPN |
| Guest OS | Ubuntu Server 24.04 LTS, minimized profile |
| Resources | 2 vCPUs, 2 GiB fixed RAM, 20 GiB dynamic VHDX |
| Storage | `D:\GoXVPN\` |
| Network | One vNIC on the existing Hyper-V Default Switch |
| Firmware | Secure Boot with Microsoft UEFI CA, vTPM enabled |
| Lifecycle | Automatic start after host boot and guest shutdown on host shutdown |

**P3 local setup.** Ubuntu Server 24.04.5 LTS is installed and GoXVPN is configured as a Tailscale exit node. Owner sign-in, exit approval, and device enrollment are pending. [Owner enrollment](docs/enrollment.md)

- [Architecture](docs/architecture.md) and [network setup](docs/network-boundary.md)
- [Host readiness and storage budget](docs/host-readiness.md)
- [Operations and recovery](docs/operations.md)
- [Owner enrollment](docs/enrollment.md)
- [Security](SECURITY.md) and [acceptance criteria](docs/acceptance.md)
- [P1–P6 task register](docs/task-register.md)

Use Hyper-V VMConnect for local administration. Keep host evidence, addresses and credentials outside this public repository.
