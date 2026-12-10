# Operations and recovery

Hyper-V is configured to start GoXVPN 60 seconds after host boot and request a graceful guest shutdown when the host shuts down. The shutdown integration service is enabled. Keep automatic checkpoints disabled on the VPN VM to control disk growth.

## Installation record

The Ubuntu Server 24.04.5 AMD64 DVD matched Canonical's signed manifest before and after copying the ISO into the deployment directory. P3 used its minimized profile and installed to the existing VHDX. Both installation DVDs were disconnected before booting the installed guest.

```text
97f3d7ffb032c3eb3b23d2c8be9cc76e60c2c1f2c0146ba5ba9fe01cafae0fd8
```

The VM uses the Default Switch's IPv4 DHCP lease. OpenSSH Server was left out. [Official Ubuntu 24.04 releases](https://releases.ubuntu.com/24.04/) · [Ubuntu image verification](https://ubuntu.com/tutorials/how-to-verify-ubuntu)

## Service startup and patching

Ubuntu starts `nftables` and the forwarding service before `tailscaled`. Tailscale is enabled at boot and set to restart on failure. A systemd drop-in reapplies the exit-only preferences after daemon start, including before owner authentication. The network wait is limited to IPv4 on the DHCP uplink. Ubuntu received security updates during setup. The unattended-upgrade timer is enabled for Ubuntu security and the signed Tailscale APT repository. [Tailscale's signed Ubuntu packages](https://pkgs.tailscale.com/stable/)

## P3 local validation

The minimized Ubuntu guest booted from its VHDX and reported Secure Boot and vTPM. OpenSSH Server was absent. After a graceful Hyper-V shutdown and restart, the new guest boot reported a DHCP default route, working outbound HTTPS, the loaded firewall and protected-address set, and the enabled patch timer. Tailscale 1.106.4 reported `NeedsLogin` with exit defaults staged and Tailscale SSH disabled. A local `tailscale netcheck` succeeded before restart, and no Serve or Funnel configuration was present. The host reboot policy was read back from Hyper-V. The host itself was left running.

Owner sign-in and exit approval are covered in [owner enrollment](enrollment.md). P4 covers traffic through a signed-in phone or laptop, including residential egress and protected-destination tests.

Check the exit from an approved device outside the residence. If the residential link, host or guest is down, first check the failed layer and avoid repeated guest restarts during an ISP outage. Keep client local-network access disabled. Test actual tunnel-loss behavior on each supported platform. Use VMConnect to repair the guest without exposing management to the network.

The host storage check is described in [host readiness](host-readiness.md). Investigate a warning and preserve the free-space floor without editing the existing workload's disks.

For local diagnosis in VMConnect, check `sudo nft list chain inet goxvpn forward`, `systemctl is-active nftables tailscaled`, `systemctl list-timers apt-daily-upgrade.timer`, and `tailscale status`. Keep resolver outputs, protected address sets and authentication URLs out of public logs.
