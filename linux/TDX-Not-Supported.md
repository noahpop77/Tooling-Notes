# Hiding `TDX not supported by the host platform` on Arch Boot

## What
On boot after GRUB, the console briefly showed `virt/tdx: TDX not supported by the host platform` before booting normally into Hyprland.

## Why
- **Intel TDX** is a Xeon server-only confidential computing feature; desktop CPUs don't have it, so the message is harmless.
- Arch's kernel logs this check at `KERN_ERR` (level `3`), which still prints under the default `quiet` console log level (`4`).
- Editing `/etc/default/grub` had no effect because this system boots a **Unified Kernel Image (UKI)**, which embeds kernel parameters from `/etc/kernel/cmdline` instead of GRUB's config.

## What Was Changed
1. Appended `quiet loglevel=3` (in that order) to `/etc/kernel/cmdline`:
   ```text
   root=PARTUUID=<your-partuuid> zswap.enabled=0 rw rootfstype=ext4 quiet loglevel=3
   ```
2. Rebuilt the UKI images with `sudo mkinitcpio -P` and rebooted.
3. Cleaned up `/etc/default/grub` (`GRUB_CMDLINE_LINUX_DEFAULT="quiet loglevel=3"`, removing `initcall_blacklist=tdx_init`).

## What Is Affected
- Active console log level (`/proc/sys/kernel/printk`) lowered from `4` to `3`, hiding `KERN_ERR` messages like the TDX notice from the boot screen while still showing critical/alert/emergency messages (`0`–`2`).
- No functionality or logs are lost—all kernel errors are still recorded in `dmesg` and `journalctl`.
