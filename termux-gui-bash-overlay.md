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

# How do I make appear an overlay using Termux UI Bash bindings?

I think it should be possible to run an overlay using Termux
UI Bash bindings but I currently don't remember how to do it.

I'd like the answer to be an `overlay-launch` command
I can use in another Bash program to display an overlay,
same as I run `activity-launch` from the
[`android-activity-utils`](
  https://github.com/themartiancompany/android-activity-utils)
package (I am the author of the package)
to switch to the camera activity in
[`android-camera`](
  https://github.com/themartiancompany/android-camera/blob/master/android-camera/android-camera),
so with something like

```bash
_app='a.super.camera.app'
_activity_launch_opts=(
  -L                       # Activity duration
    "100"                  # in seconds.
  -p                       # Activity check polling time
    "5"                    # in seconds.
  -d                       # Whether to dim display.
  -t                       # Whether to disable touchscreen.
)
activity-launch \
  "${_activity_launch_opts[@]}" \
  "${_app}" \
  "MainActivity"
```

I don't require the command to run at user level because I need
it in system components which run as root and are
controlled through user-level background services.

So what I'd like to be able to run is the following bash
`nice-app` application together using the `splash.png`
file, placed at current location `${PWD}` as an splashscreen
overlay while `nice-app` is getting ready to be shown
to the user.

```bash
#!/usr/bin/env bash

# ---------------------
# nice-app
# ---------------------

_types_hello_world() {
  local \
    _letter \
    _text=()
  _text+=(
    h e l l o
    " "
    w o r l d
    "\n"
  )
  for _letter in "${_text[@]}"; do
    sdotool \
      key \
        "${_letter}"
  done
}

_nice_app() {
  local \
    _activity_launch_opts=() \
    _overlay_launch_opts=() \
    _bg_app \
    _bg_activity \
    _fg_image \
    _bg_activity_duration
  _bg_app="an.android.app"
  _bg_activity="anAndroidAppActivity"
  _fg_image="${PWD}/splash.png"
  _bg_activity_duration="5"
  _activity_launch_opts+=(
    -L
      "{_bg_activity_duration}"
    -t                             # disable touchscreen
  )
  _overlay_launch_opts+=(
    -L                             # locks onto the activity
      "${_bg_activity_duration}"   # for set duration
  )
  overlay-launch \
    "${_overlay_launch_opts[@]}" \
    "${_fg_image}"
  activity-launch \
    "${_activity_launch_opts[@]}" \
    "${_bg_app}" \
    "${_bg_activity}"
  _types_hello_world
}

_nice_app
```

The above program would show the `splash.png` picture as
an overlay while launching the `an.android.app` application
at the `anAndroidAppActivity` types the `hello world\n` string
into the currently focused text input with touchscreen disabled
and go back to the previous activity after 5 seconds.

The `sdotool` program is an `xdotool` Android replacement
I've written a couple years ago.

More or less I would prefer to show a splashscreen rather than
turning off the screen to signal user the application is booting
before the application is ready.

I won't consider valid answers referring to Tasker for now
as managing that does probably require to write some
`tasker-helper` program of sorts, so unless you have available
that as well it wouldn't be of much help.

## Answer

Termux:GUI supports this directly: `tg_activity_new` takes an `overlay` option
(`${tgc_activity_overlay}`), which opens the Activity as a system overlay drawn
over every other app.

**Requirements**
- The **Termux:GUI** app (same source as your Termux: F-Droid *or* GitHub,
  don't mix them) and `pkg install termux-gui-bash`.
- Grant Termux:GUI **"Display over other apps"**:
  Settings > Apps > Termux:GUI > Display over other apps, or:
  ```sh
  am \
    start \
      -a \
        android.settings.action.MANAGE_OVERLAY_PERMISSION \
      -d \
        package:com.termux.gui
  ```

**`overlay-launch`**

```bash
#!/data/data/com.termux/files/usr/bin/tgui-bash

# usage: overlay-launch [-L seconds] image.png

set \
  -u
_duration=5
while \
  getopts \
    'L:' o; do
  case \
    "$o" in \
    L)
      _duration="$OPTARG" ;;
    *)
      exit \
        1 ;;
esac
done
shift \
  $((OPTIND - 1))
_img="${1:?image path required}"
declare \
  -A \
  aparams=(
    [$tgc_activity_overlay]="true"
  )
declare \
  -a \
  activity=()
tg_activity_new \
  aparams \
  activity
aid="${activity[0]}"
declare \
  -A \
  iparams=()
iv="$(
  tg_create_image \
    "${aid}" \
    iparams)"
tg_view_image \
  "${aid}" \
  "${iv}" \
  "$(base64 \
      -w0 \
      "${_img}")"
# top-left corner of the screen
tg_activity_position \
  "${aid}" \
  0 \
  0
sleep \
  "${_duration}"
tg_activity_finish \
  "${aid}"
```

In `nice-app`, run it in the background so the activity launch isn't blocked:

```bash
overlay-launch \
  -L \
  "${_bg_activity_duration}" \
  "${_fg_image}" &
activity-launch \
  "${_activity_launch_opts[@]}" \
  "${_bg_app}" \
  "${_bg_activity}"
```

Notes:
- tgui-bash cleans up every Activity when the script exits,
  so the `sleep` keeps the overlay up for the requested time.
- Termux:GUI talks to the script over a socket owned by the
  Termux app user. If your caller runs as root, start `overlay-launch`
  as the Termux user (e.g. `su "$(stat -c %u /data/data/com.termux)" -c ...`)
  instead of plain root.
- An overlay can take touch input. If you want touches to reach the app underneath,
  let your `-t` touchscreen lock in `activity-launch` handle that,
  rather than relying on the overlay.

### Comments

I think I have asked another question about how to get
Android permission dialogs to be called from terminal and Alen
seems to have answered to that too I think, I have to check.

The answer is magnificent, even though I still haven't tried
because I have to finish the EVMFS.

## License

The question is released by Pellegrino Prevete under the terms
of the GNU Affero General Public License version 3,
the answer is released by 
[Alen Požun](
  https://github.com/kukirin-ui)
under CC-BY-SA or whatever license Stack Exchange uses.
