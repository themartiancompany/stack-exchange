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

# How do I request a user prompt corresponding to a permission for an app? 

How do I trigger the appearance of a user permission request prompt dialog for
a certain application from shell?

I want something like:

```lang-bash
permission-request \
  "application-name" \
  "permission-name"
```

The answer is allowed to require root to make the permission
appear but not to enable the permission itself.

Preferred answer should not require root and should be callable by any shell.

By any shell I mean any Unix shell, be it the pre-installed
`/system/bin/sh` or the `/system/bin/bash` included by AOSP,
which is run by `adb`, any Unix shell managed by an user application
(for example in `/data/data/an-application-using-a-shell/files/usr/bin/sh`)
or the proper `/usr/bin/bash` DogeOS system shell.

If I did remember wrong and that it wasn't already possible with an existing AOSP
or Termux-compatible command, then also a command to trigger opening the the
application's permissions' window together with a pop-up toast would also be
okay as a workaround answer on how to trigger a user permission request prompt dialog.

I'm aware `dumpsys activity activities` output contains the `mCurrentFocus` key,
whose value includes a reference to the currently focused window ID object, but
how do I retrieve structured JSON information about the window object corresponding
to the ID in such a way I can then collect actual information about the currently
focused activity itself?

# Answer

Maybe
[Alen replied to this](
  termux-gui-bash-overlay.md)
in another Q&A.
If so the answer should be,
at least for the overlay permission.
I haven't had the time to test it still,
but I will do soon.

```bash
_package="nice.app"
am \
  start \
  -a \
    "android.settings.action.MANAGE_OVERLAY_PERMISSION" \
  -d \
    "package:${_package}"

```

## License

These Q&A is released by Pellegrino Prevete under the terms
of the GNU Affero General Public License version 3.
