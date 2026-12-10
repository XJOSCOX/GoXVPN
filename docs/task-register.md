# Phased task register

| Phase | Scope | Status |
| --- | --- | --- |
| P1 | Record host baseline and approval requirements. The owner selected the existing Default Switch for the simplified architecture. | Complete |
| P2 | Current preflight, monitored storage budget, Hyper-V VM, verified Ubuntu media and startup/shutdown configuration. Compare existing VM settings before and after. | Complete. VM off with verified media attached. Owner review before P3. |
| P3 | Install Ubuntu Server minimized, enable automatic security updates, apply the guest firewall, install Tailscale and verify a graceful stop and restart. | Complete. The exit node is enrolled and the owner enabled it. |
| P4 | Test residential IPv4, protected destinations, DNS and IPv6, service and guest recovery, application health and performance. | Local testing complete for owner review. Independent client checks remain in the [P4 validation record](p4-validation.md). |
| P5 | Release to named approved phones and laptops once their tests pass. Record simple console recovery. | Pending |
| P6 | Patch Ubuntu and Tailscale, review approved devices and watch host disk headroom. | Pending |
