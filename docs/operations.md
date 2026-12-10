# Operations and recovery

## Startup and health

Configure Hyper-V to always start GoXVPN when the host starts. Begin with a 60-second delay, then validate startup with the firewall and selected egress path ready. Set automatic stop to guest shutdown and verify Hyper-V guest shutdown integration. Disable automatic checkpoints and plan recovery through approved backups. Host sleep and hibernation interrupt service. Verify the approved host power policy, and confirm firmware power-return behavior separately if recovery after a power loss is required. [Hyper-V startup and shutdown behavior](https://learn.microsoft.com/en-us/windows/win32/hyperv_v2/msvm-virtualsystemsettingdata)

Enable `tailscaled` at boot and require validated firewall policy before enabling forwarding and starting the daemon. Use systemd restart-on-failure with an initial 10-second retry delay and a limit of five attempts in five minutes. Keep enrollment across restarts. When rate-limited or when a firewall dependency fails, alert the operator and recover via console after correcting the cause. Keep VPN forwarding disabled until both boundaries are confirmed. Never recover by bypassing an isolation rule or by publishing an inbound management port.

Use an operator-controlled check from outside the residence with an approved client. Check exit availability, expected residential IPv4 and DNS, alongside host/guest service state and disk headroom. Alert after three consecutive one-minute failures, or immediately upon evidence of an isolation breach. Collect bounded service and denial logs. Keep identities and public addresses in restricted evidence. Initial recovery targets are service usable within five minutes of a normal host start and within two minutes of a single `tailscaled` crash. Measure from the relevant start event with residential connectivity available.

## Failure handling

| Condition | Expected behavior and recovery |
| --- | --- |
| Firewall absent, rules invalid or independent enforcement unverified | Keep forwarding disabled and the exit unavailable. Disconnect its vNIC if the independent boundary is in doubt. Use VMConnect to restore known-good policy and retest |
| Tailscale service crash or guest reboot | Retry via systemd and keep existing enrollment. Escalate on restart exhaustion. Keep managed clients from silently using direct IPv4, IPv6 or DNS |
| VM unexpectedly stopped | Alert from the external check. Use a bounded, GoXVPN-only host-side restart mechanism for unexpected stops, with a maintenance interlock, backoff and escalation on recurrence. Never start a deliberately stopped VM outside the maintenance policy |
| Host reboot, power outage or ISP loss | On recovery, resume through the normal boot and service sequence. During outage, preserve client leak protection. Avoid repeatedly restarting the guest for an upstream outage |
| Key expired, revoked or device removed | Keep client traffic blocked. Re-enroll from the console using an approved credential only when authorized, manually approve, and retest. Verify product behavior across each supported client |
| Isolation violation or suspicious guest changes | Withdraw exit approval and disconnect the guest vNIC. Preserve restricted evidence, revoke affected credentials, rebuild from verified media and repeat acceptance |
| Restore or replacement | Restore reviewed configuration and data from approved encrypted backup. Re-enroll a rebuilt guest and remove the old identity. Restore vTPM-protected material only through a tested recovery procedure. Keep restored instances offline until identity duplication and network isolation are resolved |

Use no residential LAN fallback and enable no alternate exit automatically. Tailscale documents fail-closed behavior for expired connectors. Verify actual behavior during service stop, client restart, node withdrawal, sleep/resume and network transitions. Managed OS controls may be needed to enforce lockdown. [Tailscale exit-node failure behavior](https://tailscale.com/docs/features/exit-nodes/troubleshooting)
