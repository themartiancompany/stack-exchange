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

# Stack Overflow censorship and targeted Q&As

This repository contains questions or answers
I have published on Stack Exchange or Stack
Overflow which have been deleted by mobs.

- [How to get real size (not the "apparent" one, according to GNU du) of a file using Node.js?](
    stat-lstat.md)

## Installation

The Q&As in this source repo
can be installed from source using GNU Make.

```bash
make \
  install
```

The collection has been officially published
on the the uncensorable
[Ur](
  https://github.com/themartiancompany/ur)
user repository and application store as
`stack-overflow`.
The Q&As are published on the
[Ethereum Virtual Machine File System](
  https://github.com/themartiancompany/evmfs)
so they can't possibly be taken down.

To install it from there just type

```bash
ur \
  stack-overflow
```

A censorable HTTP Github mirror of the recipe published there,
containing a full list of the software dependencies needed to run the
tools is hosted on
[stack-overflow-ur](
  https://github.com/themartiancompany/stack-overflow-ur).

Be aware the mirror could go offline any time as Github and more
in general all HTTP resources are inherently unstable and censorable.

## License

These Q&As are released by Pellegrino Prevete under the terms
of the GNU Affero General Public License version 3.
