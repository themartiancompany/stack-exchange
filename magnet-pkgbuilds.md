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

# Is it possible to use the magnet URI scheme in PKGBUILDs?

Is it possible to use resources exchanged with the BitTorrent
protocol in `pacman`'s `PKGBUILD`s?

## Answer

Yes.

You just need to specify a magnet uri scheme download agent like
[`transmission-dlagent`](
  https://github.com/themartiancompany/transmission-dlagent)
(note: I authored this package) in the `makepkg` configuration file:

```bash
/etc/makepkg.conf
‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾
DLAGENTS+=('magnet::/usr/bin/transmission-makepkg %u %o')
```

**Note**:
[Didier Courty](
  https://github.com/europrimus),
has reminded me to update the answer (`transmission-dlagent`
was previously named `transmission-makepkg`) with a new answer.

## License

These Q&As are released by Pellegrino Prevete under the terms
of the GNU Affero General Public License version 3.
