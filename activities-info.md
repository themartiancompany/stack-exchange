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

# What program can parse the output of Android Debug Bridge's `dumpsys activity activities` into JSON?

What program can parse the output of Android Debug Bridge's `dumpsys activity activities` into JSON?

## Answer

I've written the software, it's called
`activities-info` and it's part of the
[`android-activities-utils`](
  https://github.com/themartiancompany/android-activities-utils)
I include in DogeOS.

It only parses some fields but it can be easily extended
if you need all of them. This is the command help.

```bash
➜  ~ activities-info -h

Returns informations about activities.

Usage:

  activities-info
    [options]

  options:

     -m <mode>      How to obtain windows information.
                    It can be 'root' for obtaining them
                    using 'dumpsys window windows'.
                    Default: json
     -o <format>    Output format.
                    It can be 'json' or 'plain'.
                    Default: json
     -s             Strict mode. If enabled
                    will stop if finds
                    an unknown field.
                    Default: n
     -q             Silent mode. If enabled
                    won't print warnings onto
                    stderr. Printing warnings
                    is a time-consuming operation
                    so you may want to use this
                    parameter when calling
                    the program from other
                    programs.
                    Default:

     -h             This message.
     -c             Enable color output.
     -v             Enable verbose output
```

## License

These Q&A is released by Pellegrino Prevete under the terms
of the GNU Affero General Public License version 3.
