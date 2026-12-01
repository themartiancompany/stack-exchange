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

# Is there an Android shell program to switch to any open application according to some criteria?

I'd like to get recommended an Android program to switch to any open
application window according to a set of criteria.

For example I'd like to be able to type

```bash
window-select \
  "throw google out of the window"
```

or more like

```bash
wm \
  focus \
    "throw google out of the window"
```

to bring to focus the last focused browser window opened 
on any webpage whose browser window title contains the text
*throw google out of the window*.


I am aware Google puts its `wm` window manager command,
which of course has no `focus` sub-command,
in `/system/bin/wm`, so I suppose a proper `wm`
program to be placed in
`/data/data/why-on-hell/bin/wm` or *GASP* in
`/usr/bin/wm` could very
much be appropriate as an answer to this question.

## License

These Q&A is released by Pellegrino Prevete under the terms
of the GNU Affero General Public License version 3.
