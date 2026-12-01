[comment]: <> (SPDX-License-Identifier: AGPL-3.0)

[comment]: <> (------------------------------------------------------)
[comment]: <> (Copyright © 2024, 2025, 2026  Pellegrino Prevete)
[comment]: <> (All rights reserved)
[comment]: <> (------------------------------------------------------)

[comment]: <> (This program is free software: you can redistribute)
[comment]: <> (it and/or modify it under the terms of the GNU Affero)
[comment]: <> (General Public License as published by the Free)
[comment]: <> (Software Foundation, either version 3 of the License.)

[comment]: <> (This program is distributed in the hope that it will be)
[comment]: <> (useful, but WITHOUT ANY WARRANTY; without even the)
[comment]: <> (implied warranty of MERCHANTABILITY or FITNESS FOR)
[comment]: <> (A PARTICULAR PURPOSE. See the)
[comment]: <> (See the GNU Affero General Public License for)
[comment]: <> (more details.)

[comment]: <> (You should have received a copy of the GNU Affero)
[comment]: <> (General Public License along with this program.)
[comment]: <> (If not, see <https://www.gnu.org/licenses/>.)

# How to prevent user access to devices connected after boot? (*boot-time devices only* security setting)

How to make so desktop environments users can't establish any new system
connection to any device except for those established at boot time?

I want to know because on my laptop with only one USB plug and always
connected to a keyboard this feature allows me to get if somebody has
detached the keyboard and attached something else while I wasn't
looking because when they do the keyboard stops working.

I see my question has been closed when it talked directly about making
a computer safe from simple key logger devices.

I do not get why some people seems not wanting me to talk about this matter.
If the key loggers are simple it should also be simple for people to
protect themselves against them.

## Answer

Run the following in a TTY (`ctrl+alt+F4`) of any of
the pre-built live CDROMs/USB drives GNU/Linux OS distributions,
assuming your system is on `/dev/sda1`:

- If encrypted:

```bash
cryptsetup \
  open \
    "/dev/sda1" \
    "thesystem"
```

- Mount the system at path `/path/to/system`:

```bash
mount \
  -t \
    "thesystemfilesystemtype" \
  "/dev/mapper/thesystem" \        # or "/dev/sda1" if unencrypted
  "/mnt"
```

- Download and run the system in a `systemd-nspawn` container
  using the `chroot-shell` program I've written and included
  in my OS distribution in the `arch-chroot-tools`
  package.

```bash
git \
  clone \
    "https://github.com/themartiancompany/arch-chroot-tools"
bash \
  "arch-chroot-tools/arch-chroot-tools/chroot-shell" \
    "/mnt"
```

If you want the host system to be your own OS install rather
than the one pre-built from the OS distributors just have it
available in a directory (whatever way, an overlayfs,
a bind mount, a `cp`, a `dd` from the partition image onto a file
mounted with a loop device, a network file system, whatever),
boot from it normally (disable the display manager) and repeat
the above procedure.

In some platform bases of my OS distribution the `chroot-shell`
program will probably be launched by a systemd unit part of the
boot sequence for the *boot-time devices only* security setting.

## License

These Q&As are released by Pellegrino Prevete under the terms
of the GNU Affero General Public License version 3.
