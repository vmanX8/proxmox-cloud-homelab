# Proxmox VE Installation and Initial Host Verification

> **Lab 01 — Host setup verified**  
> **Scope:** One repurposed laptop running a single Proxmox VE host. This is a learning homelab, not a production cluster or cloud platform.

## Objective

Prepare a physical machine as a virtualization host and verify that Proxmox VE, the Linux kernel, hardware virtualization, and the management interface are available.

This document records the environment and checks observed during my initial setup. It is **not a verbatim installation transcript**: some installer selections and the original USB preparation steps were not preserved, so I do not present them as verified actions.

## Environment

| Component | Observed configuration |
| --- | --- |
| Host hardware | Toshiba Satellite C75-A (PSCE6E-003002GE) |
| Hypervisor | Proxmox VE 9.2.2 |
| Base operating system | Debian-based Proxmox VE (Debian 13 / Trixie generation) |
| Kernel at initial verification | `7.0.2-6-pve` |
| Management access | Proxmox HTTPS Web UI on TCP port `8006` |
| Physical networking | Wired Ethernet; a Linux bridge named `vmbr0` |
| Virtualization device | `/dev/kvm` present |

The project began with installation media prepared on USB and Proxmox VE installed on the laptop. The host was then administered through its local console and the Web UI from another computer on the same LAN.

## What Proxmox VE provides

Proxmox VE is a **bare-metal virtualization platform**: it runs on the physical host and uses a Linux kernel with KVM/QEMU for virtual machines and LXC for system containers.

A useful distinction for this homelab:

- **Physical host:** the Toshiba laptop and its CPU, memory, storage, and NIC.
- **Hypervisor environment:** Proxmox VE manages virtualized workloads and host resources.
- **VM:** a guest with its own operating-system kernel, typically running through KVM/QEMU.
- **LXC container:** an OS-level isolated environment that shares the host Linux kernel.
- **Web management interface:** the HTTPS application/API exposed by Proxmox on port `8006`.

Installing Proxmox does not by itself constitute building a private cloud: additional capabilities and operational practices would be needed to justify that description.

## Initial verification

The following read-only commands were used or examined during initial setup:

```bash
pveversion
uname -r
ls -l /dev/kvm
ip -br addr
```

Observed software version:

```text
pve-manager/9.2.2 (running kernel: 7.0.2-6-pve)
```

The device `/dev/kvm` existed, indicating that the KVM device interface was available to the host. This is an important prerequisite for hardware-assisted virtual machines, although VM performance and compatibility need their own workload tests.

### Management UI

The Proxmox Web UI was reached from a separate Windows computer on the local network over HTTPS:

```text
https://<management-ip>:8006
```

The machine was kept on Ethernet for this stage. The actual relationship between the physical NIC, bridge, and host management IP is documented in [Lab 02 — Linux Networking](02-linux-networking.md).

## Operating a laptop as a headless host

A laptop normally reacts to lid closure by suspending or sleeping. This is undesirable for a continuously reachable hypervisor, so I configured systemd-logind to ignore lid-close events.

The following **configuration intent** was used in `/etc/systemd/logind.conf.d/10-headless.conf`:

```ini
[Login]
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
```

This allowed the laptop to keep running with the lid closed. It should not be confused with a shutdown or Wake-on-LAN configuration. Laptop thermal management, ventilation, and power supply should still be considered.

## Safe operation and checks

```bash
# Show Proxmox version
pveversion

# Show the kernel currently running
uname -r

# Show a concise view of network interfaces and IP addresses
ip -br addr

# List the KVM device if available
ls -l /dev/kvm
```

Normal reboots and shutdowns should be initiated with guest workloads taken into account (for example, using the Proxmox Web UI and allowing configured guest shutdown procedures to finish). A forced power-off is not an equivalent routine shutdown.

## Result and limitations

**Verified:** Proxmox VE booted on the Toshiba, exposed `/dev/kvm`, and was reachable through its Web UI on the local network. The laptop was configured to continue operating when its lid closed.

**Not claimed:** any specific disk partitioning scheme, installer screenshots, production hardening, completed VM deployments, public Internet access, or a multi-node Proxmox cluster.

## Secondary SATA storage maintenance

A laptop optical bay can accept a secondary SATA drive through a compatible caddy. This host uses a separate GPT partition with ext4 for ordinary files. A host mount keeps those files accessible to Linux. Proxmox Directory Storage is useful when Proxmox needs to manage content such as ISOs, backups, or guest disks on that filesystem. LVM and LVM-thin provide block volumes for guest disks. [Proxmox VE storage reference](https://pve.proxmox.com/pve-docs/pve-admin-guide.pdf#page=168)

### Procedure

1. Inventory the boot disk, root filesystem, guest storage, and running guests. Verify recent backups for important workloads. Shut down the host normally and follow the laptop's service instructions for disconnecting power and fitting the caddy.
2. After boot, map the secondary disk to its persistent `/dev/disk/by-id` link using its model, capacity, and serial. Keep the actual identifier locally. Inspect current-boot kernel messages, the link speed, and SMART attributes. Run an extended SMART self-test if the drive supports it, then check the self-test log and compare sector and CRC counters. Investigate I/O errors, link resets, or new media errors before proceeding. [smartctl manual](https://manpages.debian.org/trixie/smartmontools/smartctl.8.en.html)
3. Confirm that the selected disk and its partitions are unmounted and unused by host processes, guest passthrough, LVM, and Proxmox storage. Check `/etc/fstab` as well. **Partitioning and formatting destroy access to the existing data.** After confirming the exact target and approving the deletion, create a GPT and one aligned Linux partition, then create ext4 on the verified partition link. [Partitioning with sfdisk](https://man7.org/linux/man-pages/man8/sfdisk.8.html) · [Creating ext4](https://man7.org/linux/man-pages/man8/mke2fs.8.html)
4. Back up `/etc/fstab` and choose an empty mount directory. Record the ext4 filesystem UUID from `blkid`. Add an entry like the example below, validate the table with `findmnt --verify`, run `systemctl daemon-reload`, and mount the specific directory. The `nofail` option lets the host boot with the secondary disk absent. Verify the mount before writing files to the directory. [fstab reference](https://man7.org/linux/man-pages/man5/fstab.5.html) · [systemd mount options](https://www.freedesktop.org/software/systemd/man/latest/systemd.mount.html#nofail)

```fstab
UUID=<filesystem-uuid> /mnt/secondary-media ext4 defaults,nofail 0 2
```

After a planned reboot, verify the boot time and check the exact mount point before issuing any manual mount. Check the original Proxmox storage pools separately. The mount path below is an example.

```bash
uptime -s
findmnt --mountpoint /mnt/secondary-media -o TARGET,SOURCE,FSTYPE,UUID
pvesm status
```

**Verified on this host.** Linux detected the secondary caddy drive over SATA. Its extended SMART self-test completed without error. Reallocated, pending, and uncorrectable sector counts stayed at zero. The existing CRC count did not increase during the observed checks. After a controlled reboot, the ext4 filesystem mounted automatically with the configured UUID, and both existing Proxmox storage pools reported active.

**Limits.** The SMART result covers the tested drive and period. At that checkpoint, sustained transfers through the caddy, guest workload startup, and media-server integration had not been tested.

### Subsequent operational verification — 3 December 2026

Following a Proxmox package update to manager 9.3.1, the host booted kernel `7.0.14-31-pve`. The external `alx-wol/3.3` DKMS module was built/installed for that kernel, and module resolution selected `updates/dkms/alx.ko`. The guest used for course labs started, responded to the QEMU Guest Agent, and was then shut down normally.

A guarded 64 MiB write/read check on the mounted ext4 disk completed without reported I/O errors; transfer observations were approximately 68 MB/s writing and 88 MB/s reading. SMART reallocated/pending/uncorrectable sector counts remained zero; the historical UDMA CRC count remained unchanged at 12.

The operator subsequently reported a successful remote shutdown/wake/reconnection using the existing ESP32/Tailscale workflow. A **new host boot** was supported by the boot timestamp and the running kernel; after reconnect, failed systemd units remained zero, both original Proxmox storage pools were active, and the ext4 media filesystem was mounted. `Wake-on: pg` was still reported. An application UDP ACK transcript from the launcher was **not separately supplied** for this run, and the prior failures of default `tailscale ping` to the DERP-only ESP32 do not assess its UDP wake listener. A UDP acknowledgment, when present, indicates submission, not proof of boot; boot was checked independently here.

**Remaining limits:** this was a short 64 MiB disk check rather than a sustained endurance test. No backup restore drill, additional memory test, or media-server deployment was performed.

## RAM and thermal baseline — 12 December 2026

The host recognized **16 GB installed (2 × 8 GB DDR3)** and Linux exposed approximately 15 GiB. Both modules reported 1600 MT/s in SMBIOS. A 10-minute Linux `stress-ng` verification run using 8 GiB passed. The lab guest started, answered a QEMU Guest Agent ping, and shut down cleanly.

The operator reported **one complete Memtest86+ 7.20 pass with zero errors**. It detected 15.8 GB at DDR3-1596 with timings of 11-11-11-28. The second pass reached 39% at the last observation, 50m 05s after the start. Proxmox booted normally afterward. This met the RAM acceptance criterion of one complete pass with zero errors. [Memtest86+ v7.20](https://github.com/memtest86plus/memtest86plus/blob/v7.20/README.md)

**Thermal blocker.** During Memtest86+, the displayed CPU temperature reached 104–105 °C. Intel specifies 105 °C for the Core i5-3230M junction temperature. Overall hardware acceptance is **blocked** pending verification of the readings and cooling performance. Additional stress tests and sustained media-server use remain on hold. The supervised playback check below was limited to one file. The host operates on demand and is shut down normally after use. [Intel Core i5-3230M specifications](https://www.intel.com/content/www/us/en/products/sku/72164/intel-core-i53230m-processor-3m-cache-up-to-3-20-ghz-rpga/specifications.html)

**Post-boot operational check.** The expected kernel was running, the checked Proxmox services and both existing storage pools were active, and the ext4 filesystem was mounted by its expected UUID. Wake-on-LAN was enabled in the NIC settings. A new remote wake was outside this check. With guests stopped, the first CPU package reading was 69 °C and the subsequent samples were 54–56 °C. Linux recorded thermal throttling events earlier in the current boot, and the sampled counter held steady over about two minutes at idle. The operator observed airflow. Thermal acceptance remains **blocked** pending investigation of cooling under load. [Linux thermal throttling counters](https://docs.kernel.org/next/admin-guide/thermal/intel_thermal_throttle.html)

### Read-only media mount and supervised playback — 12–13 December 2026

A Debian unprivileged LXC used its own SSD-backed root volume and a read-only bind mount of one subdirectory on the secondary HDD. Before creating the bind mount, I verified that the host mount point was backed by the expected ext4 filesystem UUID. This matters when an optional disk uses `nofail` in `fstab`. The mount was verified inside the CT, and the media service account could read the sample.

The host and container paths below are examples. Set `ctid` to the intended container ID and use an unused mount slot. Run the `findmnt` check first and compare the UUID with the recorded value before configuring the CT. Run `pct set` with the CT stopped. [Proxmox CT mount point options](https://github.com/proxmox/pve-docs/blob/master/generated/pct.conf.5-opts.adoc#readme)

```bash
findmnt --mountpoint /mnt/secondary-media -o TARGET,SOURCE,FSTYPE,UUID
```

```bash
pct set "$ctid" --mp0 /mnt/secondary-media/sample,mp=/mnt/sample,ro=1
pct start "$ctid"
pct exec "$ctid" -- findmnt --mountpoint /mnt/sample -o TARGET,SOURCE,FSTYPE,OPTIONS
```

The operator verified local Direct Play in Plex for a single 45-second 1080p H.264 video with stereo AAC. Remote Access, Relay, and video stream transcoding were disabled. CPU package readings were 52–53 °C before, during, and after playback. A temperature alert at 85 °C was exercised with a simulated reading. The CT was shut down normally at the end of the session.

The short trial covered the storage path and playback of one file. Sustained transfers, transcoding, and cooling under load remain unverified. The Memtest86+ temperature observation remains open and the host continues to operate on demand.

## Next labs

- [02 — Linux Networking and the `vmbr0` bridge](02-linux-networking.md)
- [04 — Wake-on-LAN with `alx-wol` and DKMS](04-wake-on-lan-alx-dkms.md)
