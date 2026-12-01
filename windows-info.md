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

# Is there a program which returns the output of `dumpsys window windows` as a JSON?

I would like
to know if it exists a program which
returns the output of Android Debug Bridge's `dumpsys window windows`
as a JSON for easier parsing.

## Answer

I guess there is none, so I've written one.
It's called `windows-info` and now it's included in the
[window manager](
  https://github.com/themartiancompany/android-wm-man).

[![`windows-info`][1]][1]

Some fields are not parsed because I don't need them
at this time. I've left hints in the code on to
how extend the program to do parse those as well.

Some like the `mFullConfiguration` field is shared
with `activities-info` from
[`android-activity-utils`](
  https://github.com/themartiancompany/android-activity-utils)
so if you write a parser please send it to
[`android-utils`](
  https://github.com/themartiancompany/android-utils`).

This is the program's help.

```bash
➜  ~ windows-info -h

Returns informations about currently opened windows.

Usage:

  windows-info
    [options]

  options:

     -m <mode>      How to obtain windows information.
                    It can be 'root' for obtaining them
                    using 'dumpsys window windows'.
                    Default: root
     -o <format>    Output format.
                    It can be 'json' or 'plain'.
                    Default: json
     -s             Strict mode. If enabled
                    will stop if finds
                    an unknown field.
                    Default: n
     -q             Silent mode. If enabled
                    it won't print warnings onto
                    stderr.
                    Default: n

     -h             This message.
     -c             Enable color output.
     -v             Enable verbose output
```


  [1]: https://i.sstatic.net/6Hg77a4B.gif

## License

These Q&A is released by Pellegrino Prevete under the terms
of the GNU Affero General Public License version 3.
