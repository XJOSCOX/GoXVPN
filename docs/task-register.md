# Phased task register

| Phase | Scope | Status |
| --- | --- | --- |
| P1 | Record host baseline and approval requirements. The owner selected the existing Default Switch for the simplified architecture. | Complete |
| P2 | Current preflight, monitored storage budget, Hyper-V VM, verified Ubuntu media and startup/shutdown configuration. Compare existing VM settings before and after. | Complete. VM off with verified media attached. Owner review before P3. |
| P3 | Install Ubuntu Server minimized, enable automatic security updates, apply the guest firewall, install Tailscale and verify a graceful stop and restart. | Local configuration and restart validation complete. Owner sign-in, device approval and exit approval pending. |
| P4 | Test residential IPv4, protected destinations, DNS and IPv6, client disconnects and existing workload behavior. | Pending owner review |
| P5 | Release to named approved phones and laptops once their tests pass. Record simple console recovery. | Pending |
| P6 | Patch Ubuntu and Tailscale, review approved devices and watch host disk headroom. | Pending |
