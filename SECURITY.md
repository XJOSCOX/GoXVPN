# Security

The VPN is for named users on approved phones and laptops. Trust the Hyper-V host, Ubuntu guest, Tailscale control plane and the identity provider. Application encryption such as HTTPS still protects traffic after it leaves the tunnel.

| Risk | Control |
| --- | --- |
| Stolen account, phone or laptop | MFA, device approval, least-privilege exit use, quick user and device revocation |
| Attempt to reach household or host services | No subnet routing, client local-network access off, persistent guest input and forwarding rules, tests against known protected addresses |
| Compromised guest | Patch promptly, use Secure Boot and vTPM, keep guest services minimal and administer locally. The shared network relies on guest filtering, so withdraw the exit and detach its vNIC if compromise is suspected |
| DNS or IPv6 bypass | Use the exit DNS path, block public IPv6 forwarding initially, and test on each supported client and during disconnects |
| Installation media or credential compromise | Verify Canonical's signed SHA256 manifest and ISO hash. Keep node state, keys, credentials, device records, addresses and private evidence outside Git |
| Shared disk reaches capacity | Budget the dynamic VPN disk at full size, watch the volume's free-space warning and stop nonessential VPN work at the storage floor |

Report exposure privately to the operator. Revoke affected access, preserve only necessary local evidence, and revalidate the node before restoring the exit. Secure Boot and vTPM protect boot and key handling. Disk encryption is a separate control.
