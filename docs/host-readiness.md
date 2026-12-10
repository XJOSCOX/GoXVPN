# Host readiness and storage budget

P2 preflight on December 9, 2026 used eight passive Hyper-V and Windows memory samples at two-second intervals with the existing VM running. The target volume and physical disk reported healthy. The sample establishes current headroom under observed load.

| Resource | Measured | With GoXVPN budgeted |
| --- | --- | --- |
| CPU | Hypervisor total runtime averaged 6.74% and peaked at 8.01% | About 14.26% if both planned vCPUs are fully busy, before incremental overhead |
| Physical RAM | 22.60 GiB minimum available | 20.10 GiB minimum estimated after 2 GiB fixed RAM and 0.50 GiB host allowance |
| Windows commit | 48.52 GiB peak of a 119.67 GiB limit | 51.02 GiB, or 42.63%, with the same allowance |
| Deployment volume | 1,101.26 GiB free before creation, 59.11% | About 1,071 GiB free after reserving the full project budget |

Reserve **30 GiB** on the deployment volume for the 20 GiB fully grown dynamic VHDX, verified ISO, VM state and operating margin. Keep a **15% free-space floor**. Existing dynamic disks can grow and remain untouched. If both reach their configured capacity, the projected free volume with GoXVPN fully budgeted would be about **12.1%**. Monitor the shared volume and respond while there is headroom.

A single Windows scheduled task, `GoXVPN-Storage`, checks the volume daily at **9 a.m. host local time** and catches up after a missed start. The Application log records a normal result as event **301**, a warning below **20%** or below the floor plus the full project budget as **302**, and a reading below **15%** or an unreadable volume as **303**. The initial on-demand check completed with a normal event. At warning, investigate growth and avoid adding optional files. At the floor, pause nonessential GoXVPN work and review free space before restarting it. The check only reports. No disk resizing or cleanup is automatic.

After deployment, the volume remained healthy with about 1,097 GiB free. The existing VM was running with continuous uptime and a healthy Hyper-V heartbeat. Its resource and startup settings, disk attachments, vNIC and the existing switch configurations matched before and after. The guest application itself was outside this Hyper-V check.

Exact inventory, volume values, timestamps and before/after configuration evidence are local and ignored by Git.
