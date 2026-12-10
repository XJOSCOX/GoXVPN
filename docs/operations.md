# Operations and recovery

Hyper-V is configured to start GoXVPN 60 seconds after host boot and request a graceful guest shutdown when the host shuts down. The shutdown integration service is enabled. Test it once Ubuntu is installed. Keep automatic checkpoints disabled on the VPN VM to control disk growth.

## Installation handoff

P2 left the VM off with the blank VHDX first and the verified Ubuntu Server 24.04.5 AMD64 DVD next. Its SHA256 matched Canonical's signed manifest before and after copying the ISO into the deployment directory.

```text
97f3d7ffb032c3eb3b23d2c8be9cc76e60c2c1f2c0146ba5ba9fe01cafae0fd8
```

After owner review, start the VM in VMConnect and select Ubuntu Server (minimized) in the installer. Use the VM's 20 GiB system disk and the Default Switch DHCP lease. Leave optional OpenSSH and extra service packages unselected. [Official Ubuntu 24.04 releases](https://releases.ubuntu.com/24.04/) · [Ubuntu image verification](https://ubuntu.com/tutorials/how-to-verify-ubuntu)

## After installation

After installation, remove the ISO and leave the VHDX first in firmware boot order. Use Ubuntu's normal systemd service for Tailscale and verify it starts at guest boot and recovers after a service failure. Keep firewall rules persistent and verify them before enabling the exit. Patch the guest with signed package updates.

Check the exit from an approved device outside the residence. If the residential link, host or guest is down, first check the failed layer and avoid repeated guest restarts during an ISP outage. Keep client local-network access disabled. Test actual tunnel-loss behavior on each supported platform. Use VMConnect to repair the guest without exposing management to the network.

The host storage check is described in [host readiness](host-readiness.md). Investigate a warning and preserve the free-space floor without editing the existing workload's disks.
