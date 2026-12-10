# Owner enrollment

Use a private Tailscale network you administer. Require MFA for sign-in and device approval for the VPN devices. Give only the intended users permission to reach `autogroup:internet`. Review overlapping grants and ACLs because a separate broad grant can still permit access. Keep access to unrelated devices and routes outside the GoXVPN grant. [Tailscale grants](https://tailscale.com/docs/reference/syntax/grants) · [Configure an exit node](https://tailscale.com/docs/features/exit-nodes/configure)

1. Open GoXVPN in Hyper-V VMConnect and sign in with the local administrator credential kept on the host outside Git. Run the command below and open the sign-in URL it prints. Sign in to the intended private tailnet. Treat the URL as a credential and keep it out of shared logs.

   ```sh
   sudo tailscale up --hostname=goxvpn --advertise-exit-node --accept-routes=false --accept-dns=false --ssh=false
   ```

2. In the Tailscale admin console, open **Machines**, approve `goxvpn` if it is pending, then open its route settings and approve **Use as exit node**. Verify that the machine advertises exit defaults only. Only enable the exit after reviewing the permission for the intended users. [Tailscale Machines](https://login.tailscale.com/admin/machines) · [Exit-node approval](https://tailscale.com/docs/features/exit-nodes/configure)
3. Install the official Tailscale app on the phone. Sign in to the same tailnet and approve the phone in **Machines** if required. In the phone's Tailscale app, open **Exit Node**, select `goxvpn` and leave **Allow Local Network Access** off. A laptop follows the same process. [Select an exit node](https://tailscale.com/docs/features/exit-nodes/use)

Phone egress and isolation testing are P4. Until those checks pass, keep use limited to the approved test devices. If you need to suspend access, withdraw the exit approval from the admin console.
