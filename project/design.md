<!-- markdownlint-disable MD007 -- Unordered list indentation -->
<!-- markdownlint-disable MD010 -- No hard tabs -->
<!-- markdownlint-disable MD055 -- Table pipe style [Expected: leading_and_trailing; Actual: leading_only; Missing trailing pipe] -->
<!-- markdownlint-disable MD041 -- First line in a file should be a top-level heading -->
# Design

Status: draft, started 2026-12-18.

## Summary

tukz-live-kernel-patch is a service that keeps a machine on the newest stable kernel that ZFS and the other installed kernel modules can build against. It installs that kernel without rebooting, unless it's set to reboot. Until the next reboot, it live-patches the running kernel for security fixes.

It's a standalone product in the tukzedo family, and Tukzedo Linux is the first place it runs.

## Background

- Debian 13 has no live patches for its kernels, so every kernel security fix needs a reboot.

- The live patching services from Canonical, TuxCare, and Oracle use closed clients, and none of them covers Debian 13 for free.

- A new kernel often comes out before ZFS supports it. OpenZFS lists the newest kernel it supports in its META file. Tukzedo Linux keeps the previous kernel as a fallback boot entry for the day a new one has no ZFS module.

- Linux 6.19 added klp-build, which makes a livepatch module from a source patch. It needs `CONFIG_KLP_BUILD`. Debian's 6.12 kernel doesn't have that option, but its 7.x backports kernels have it turned on.

## Goals

- Find the newest stable kernel that passes the ZFS and DKMS checks, install it, and build its signed UKI. Don't reboot unless the machine is set to.

- Build or fetch livepatches for security fixes to the running kernel, sign them with the machine's MOK, and load them.

## Non-goals

- Live patching out-of-tree modules such as ZFS and nvidia. A fix to one of those still needs a reboot or a module reload.

- Live patching userspace. Restarting a service after a library update is the job of needrestart, which already exists.

## Constraints from Tukzedo Linux

- Secure Boot is on, with a local MOK. A livepatch module has to be signed after klp-build is done, since its last step rewrites the module.

- UKIs are built by dracut through `tkz_rebuild-uki`, run from the `zz-rebuild-uki` kernel hook.

- The previous kernel stays as the fallback boot entry.

## Decisions

- Starting fresh was chosen over forking hvpatch or adding Debian support to it, because most of the work is specific to Debian, UKIs, and the MOK. Ideas and code from hvpatch are used where they help, with attribution. hvpatch is GPL-2.0-only.

- Rust was chosen over Bash. The checks done before a patch is loaded are where a bug costs the most, and tukzedo's own apps lead with Rust. hvpatch's agent is written in Rust too, so its code can be borrowed without a rewrite.

- The license is GPL-2.0-or-later. A file taken from hvpatch stays GPL-2.0-only, and its header says so.

## Prior art

No open-source project found on 2026-12-18 does both jobs. These are the ones with something to borrow:

| Project                       | What to borrow
| :---                          | :---
| hvpatch                       | Signed patch manifests with a staged rollout, and checks on the kernel build ID and module hash before a patch is loaded. It targets Proxmox only.
| Debian dlp-tools              | Getting the exact Debian kernel source from snapshot.debian.org, and an archive format for patches. It's a prototype from Google Summer of Code 2026.
| pve-livepatch-kernel          | Signing livepatch modules with the MOK key that DKMS already uses.
| hackman/kernel-livepatches    | Hand-written modules for each CVE, for fixes that klp-build can't handle.
| omarchy-zfs                   | A check that reads the newest kernel from ZFS's META file, and lets a `zfs.ko` that already built for a kernel override it.
| zfs-kinoite-complex           | Going back to the newest kernel ZFS supports, and keeping a record of why a kernel was held back.
| Proxmox `kernel pin`          | A trial boot of a new kernel for one boot only, with `--next-boot`.

## Needs more thought

- Which kernel line to follow on Debian 13. Live patching needs the 7.x backports kernel, and the Debian security team doesn't cover backports.

- How fixes are picked: from Debian security advisories, from upstream stable commits, or by a person reviewing each one, as hvpatch does.

- What to trust when the META file and a DKMS build disagree. Debian's backports zfs-dkms turns off the kernel version check in OpenZFS's own build.

- How a livepatch is judged safe before it's loaded. A fix that changes a data structure can't be applied live.
