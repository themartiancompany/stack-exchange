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

# How to show keyboard using ADB command?

**Note:** this question is from an anonymous
user.

I know you can use the function below in java:

```java
public static void showKeyboard(EditText mEtSearch, Context context) {
    mEtSearch.requestFocus();
    InputMethodManager imm = (InputMethodManager) context.getSystemService(Activity.INPUT_METHOD_SERVICE);
    imm.toggleSoftInput(InputMethodManager.HIDE_IMPLICIT_ONLY, 0);
}
```
but how to get the same effect using the `adb` command.

## Answer

A person correctly replied with the adb command to do what's asked.
Since those commands are really just inputting arbitrary, seemingly
meaningless numbers, I won't include it here and just add my answer,
which has been deleted and which suggested not to use `adb` at all
to show the keyboard but rather a proper meaningful command.
The same answer can be found in another Q&A.

I was tired of coming back to this
[answer](
  https://stackoverflow.com/a/68715061/9402438)
or
[this other Q&A](
  https://stackoverflow.com/a/63916835/9402438)
to remember about the keyevent for showing the
virtual keyboard,
so first I wrote a `key2keyevent`
command to display all Android keyevents,
then I wrote a SurfaceFlinger version of `xdotool`
called
[`sdotool`](
  https://github.com/themartiancompany/sdotool)
so I could have typed

```bash
sdotool \
  key \
    "button_start"
```

directly.
Then another year has passed and today I have decided
it was too much still to remember about `button_start`
and so I've added a `keyboard-show` and `keyboard-hide`
commands to the
[Android Input Utilities](
  https://github.com/themartiancompany/android-input-utils)
I had found myself having written.

## License

This Q&A is released by Pellegrino Prevete under the terms
of the GNU Affero General Public License version 3.
