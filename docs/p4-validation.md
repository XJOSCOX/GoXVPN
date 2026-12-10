# P4 validation and owner checks

P4 exercised the exit node locally on December 10, 2026. The owner reported successful connectivity from a second authorized laptop. Exact addresses, application endpoints and diagnostic output stay outside this public repository.

## Measurements and scope

| Check | Result |
| --- | --- |
| Residential IPv4 | The guest's observed public IPv4 matched an independent residential host query. The Windows host was not using GoXVPN for that query. The laptop's public-IP comparison was not recorded. |
| DNS and IPv6 | The guest resolved a public name through its configured uplink. It had no IPv6 default route and native IPv6 HTTPS failed. The production forwarding chain permits IPv4 only. The isolated IPv6 fixture failed its unfiltered control, so its packet-drop result is inconclusive. Device-wide DNS and IPv6 bypass still need an independent client test. |
| Protected destinations | In disposable Linux network namespaces, all TCP targets connected before loading a copy of the live firewall. After loading it, six host, two private application, one router, one residential WAN alias and three LAN targets were blocked. The public IPv4 control still connected. The fixture did not send traffic to the real protected endpoints. |
| Unauthorized access | A temporary Tailscale process with fresh in-memory state had no enrollment or active exit. The test did not cover a signed-in user outside the tailnet access grant. |
| Service failure | A deliberate `SIGKILL` of the guest's `tailscaled` process produced a new PID through systemd in 9.1 seconds. The enrolled identity and exit-only preferences remained in place. |
| Guest restart | A new guest boot retained the same Tailscale identity, came online without another key and loaded the production firewall and exit-only preferences. The live forwarding chain recorded IPv4 tunnel traffic in both directions after the restart. |
| Shared host and applications | Both existing private application health endpoints returned HTTP 200 with healthy application responses before and after the VPN tests. The existing VM kept its uptime and healthy heartbeat. Its resource settings, disks and network attachments matched. |
| Automatic VM startup | Hyper-V reported automatic start with a 60-second delay and graceful guest shutdown. The guest shut down gracefully in 1.7 seconds during the restart test. The Windows host stayed running. |
| Direct node performance | The guest measured 81.6 and 48.5 Mbps from two bounded HTTPS range downloads. Three HTTPS time-to-first-byte samples were 154–459 ms, with a median of 346 ms. These are node-to-internet measurements. Remote tunnel throughput and round-trip time remain unmeasured. |
| Resources | The VM retained 2 GiB fixed RAM, with a preflight Hyper-V demand reading of 532 MiB. The VPN daemon used about 41 MiB resident memory after recovery. The guest averaged 3.39% of its two vCPUs during the direct HTTPS baseline. The VHDX occupied about 5.57 GiB. |

## Phone and independent-client checks

Use an approved phone on cellular or a laptop on an unrelated network. Keep **Allow Local Network Access** off. [Tailscale exit-node client instructions](https://tailscale.com/docs/features/exit-nodes/use)

1. Record the client's IPv4 with the exit off. Turn the exit on and confirm its observed IPv4 matches the residence's IPv4. Keep the addresses in private evidence.
2. Run a DNS leak check with the exit on. Check the browser's secure DNS and the phone's Private DNS or equivalent settings. Repeat across a Wi-Fi to cellular transition. Confirm ordinary IPv4 browsing works and an IPv6-only HTTPS endpoint stays unreachable under the IPv4-only policy. If testing tunnel loss, confirm whether the client falls back to its underlying IPv4, IPv6 or DNS path before calling it fail-closed.
3. With the exit on and cellular active, try only known, documented host, cloud and router-management endpoints. Confirm those private endpoints are unreachable while an ordinary public HTTPS site still works.
4. Check from a separate signed-in identity outside the VPN access grant, or from a test device awaiting admin approval. It should be unable to select or use the exit node. Keep the authorized test device independent so it remains a positive control.
5. Use the same nearby speed-test endpoint with the exit off and on. Record client network, time, direct or relayed path if available, download and upload throughput and latency. Treat cellular conditions as part of the result.

Keep these checks with the owner review before broadening VPN access.
