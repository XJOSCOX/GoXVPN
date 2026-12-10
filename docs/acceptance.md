# Acceptance criteria

Use authorized test devices and operator-controlled endpoints. Keep raw observations outside Git. The [P4 validation record](p4-validation.md) lists local results and checks still open for owner review.

| Gate | Pass condition |
| --- | --- |
| P2 host and shared storage | Current CPU, memory and commit support the small VM. The full GoXVPN budget fits and a working free-space check is in place. Existing VM settings, disk attachments and Default Switch membership match before and after. |
| P2 VM and installer | GoXVPN has the requested fixed resources, one vNIC on the Default Switch, Secure Boot and vTPM. The official ISO's signature and hash have been verified and the media is attached. Hyper-V startup and graceful-stop settings read back correctly. |
| P3 guest and lifecycle | Ubuntu boots from the system disk with the minimized profile, DHCP, Secure Boot and vTPM. Verify outbound HTTPS, automatic security updates, the firewall and Tailscale after a graceful shutdown and start. Confirm the exit-node preferences and record any required owner authentication. |
| P4 authorized use | An approved phone and laptop can use the exit and see the residential public IPv4. Unapproved devices and unauthorized users cannot use it. |
| P4 protected destinations | Clients cannot use the exit to reach the host, the other VM, residential LAN or router management. Verify private and known public aliases, no subnet routes, and no guest management exposure. |
| P4 DNS and outages | Verify DNS and IPv6 behavior, public IPv4 reachability and LAN access disabled. Test service restart, guest reboot and client disconnect/reconnect. Investigate any direct DNS or IPv6 bypass before approving that client. |
| P4 existing workload | Confirm the existing application works during representative operation with the VPN in use and review shared WAN and disk use. |
