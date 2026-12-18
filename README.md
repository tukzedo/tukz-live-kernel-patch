<!-- markdownlint-disable MD007 -- Unordered list indentation -->
<!-- markdownlint-disable MD010 -- No hard tabs -->
<!-- markdownlint-disable MD033 -- No inline html -->
<!-- markdownlint-disable MD055 -- Table pipe style [Expected: leading_and_trailing; Actual: leading_only; Missing trailing pipe] -->
<!-- markdownlint-disable MD041 -- First line in a file should be a top-level heading -->
# tukz-live-kernel-patch

tukz-live-kernel-patch keeps a Debian machine on the newest stable kernel that the machine's ZFS and other DKMS modules can build against. Until the next reboot, it live-patches the running kernel for security fixes. New kernels are installed and their signed UKIs are built, but the machine isn't rebooted unless it's set to.

It's part of [tukzedo](https://github.com/tukzedo/tukzedo-linux), but it's meant to work as a standalone tool too. It's written in Rust.

## Status

There's a design so far, but no code yet. The plan is in [project/design.md](project/design.md).

If your distro already has live patches for its own kernel, this isn't the tool you need. Ubuntu has Canonical Livepatch, for example, and RHEL has kpatch.

## Support

If tukz-live-kernel-patch is useful to you, you can support its development through [GitHub Sponsors](https://github.com/sponsors/t00mietum).

## Copyright and license

> Copyright © 2026 t00mietum (CryptogID: ปʬϝღถɔ4რఠΔթะ9ƾǝu)<br>
> Licensed under [GNU GPL v2.0 or later](https://spdx.org/licenses/GPL-2.0-or-later.html) license. No warranty. See `license.txt`.
