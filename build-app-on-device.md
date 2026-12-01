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

# How do I build an Android application on device using an universal recipe (`PKGBUILD`)?

On all operating systems I can (write and) build applications
I have the source available
for a given platform using a device running it.

On Android I'm currently able to build a whole GNU/Linux distribution
bootable ISO image for the same device's architecture using an universal recipe
([Ur](https://github.com/themartiancompany/ur) cross-platform
`PKGBUILD` format), but still
I don't know how to build a simple example AOSP-defined
application (so something like an user containing a chroot which
gets started using some Java glue which AOSP likes, as far as
I get) from source from the device itself easily.

I have published Ur packages which use pre-built APKs
([`open-camera-bin`](
    https://github.com/themartiancompany/open-camera-bin-ur),
[`termux-bin`](
  https://github.com/themartiancompany/termux-bin-ur)),
but can anybody show to me a
working example universal recipe which
builds an Android application from source?

Note: I am the author of the universal recipe
`PKGBUILD` cross-platform format used in Ur packages
as well of the Ur itself.

## License

These Q&A is released by Pellegrino Prevete under the terms
of the GNU Affero General Public License version 3.
