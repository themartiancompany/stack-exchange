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

# How do I run a command with a repeated flag argument built from values in a file?

**Note:** This question is from
[Dan Passaro](
  https://github.com/dan-passaro),
I'm including it in this list together
with my answer to it because the mobs
deleted it.

I'm using a command that can take the same flag a variable number of times,
and I have a file with 33 args I want to use with this flag, one value per line.
I would prefer to not copy these args out and write the full command by hand :D

I tried reading `man xargs` but I wasn't able to figure out an answer. Here's where I'm at:

```
$  cat <<'EOF' > args
foo
bar
baz
EOF
$ xargs \
    -a \
      args \
    -I{} -- \
    ruby \
      -e \
        "p ARGV" -- \
    cmd \
      -f \
        {}
["cmd", "-f", "foo"]
["cmd", "-f", "bar"]
["cmd", "-f", "baz"]
```

(with `ruby -e "p ARGV" --` only used here to clearly show the
arguments that would be passed to `cmd`).

But I'm trying to achieve this output from `ruby -e "p ARGV" --`:

```
["cmd", "-f", "foo", "-f", "bar", "-f", "baz"]
```

That is, for the program to only be called once, and for
`cmd` to be passed *two* arguments, `-f` and the arg,
for each arg in the `args` file.

I also tried this:

```
$ xargs \
    -a \
      args \
    -I{} -- \
    'ruby -e "p ARGV" -- cmd' \
     -f \
       {}
xargs: ruby -e "p ARGV" -- cmd: No such file or directory
```

I'm trying to get `xargs` to just repeat the `-f {}` part of the command,
but I'm stumped. I'm thinking `xargs` simply can't do this, at least directly,
since `-I{}` implies `-L 1` which means each argument will always be run separately from the others.

(If you're curious, the actual command in question is
[forgejo-batch-migrate](
  https://codefloe.com/codefloe/forgejo-batch-migrate)
with the
[`--source-repo` flag](
  https://codefloe.com/codefloe/forgejo-batch-migrate#mirror-selected-repos-from-a-single-user))

## Answer

Using the `caja`/`nautilus` file browser and any web browser
(except Chromium it seems) on a MATE/GNOME2 desktop (I'll record
a GIF tomorrow):
- select the code with your mouse;
- drag and drop the text on your Desktop or in file browser
  window;
- rename the newly generated file `run-single-flag-file-args`;
- right click on the file and select properties, then on
  *permissions* tab mark *set executable*.

Using a web browser and a terminal:
- copy the source code in your clipboard with your mouse,
  because there's no easy way to retrieve Stack Exchange
  answers with `wget` or `curl`;
- paste the text into some text editor and save the file
  as `run-single-flag-file-args`;
- make executable with
```bash
  chmod \
    +x \
    "<directory-where-youve-put-it>/run-single-flag-file-args"
```

To display the help supposed you've saved it on your Desktop.

```console
➜  ~ "${HOME}/Desktop/run-single-flag-file-args" -h

Runs a command with a single flag sourced from a file.

usage:
  run-single-flag-file-args
    <command>
    <flag>
    <flags-file-path>

options
   -h     This help.
```

I'd like you to only re-share this program under AGPL3.

```bash
#!/usr/bin/env bash

#  ──────────────────────────────────────────────────────────────────
#  run-single-flag-file-args
#  ──────────────────────────────────────────────────────────────────

#            ┌───────────────────────────────────────────────────────
_run_single_flag_file_args() {       # This is a Bash function.
  local \
    _cmd="${1}" \
    _cmd_flag="${2}" \
    _cmd_flags_file_path="${3}" \
    _flag \
    _flag_parsed \
    _flags=() \
    _cmd_opts=() \
    _mapfile_opts=()  # ┐            # These are variables declares.
  _mapfile_opts+=(    # └────────────────────────────────────────────
       # ┌───────────────────────────────────────────────────────────
    -d # │                           # ANSI-C quoting rather than
      $'\n'                          # single quoting.
  )                                  
  mapfile \
    "${_mapfile_opts[@]}" \
    "_flags" < \
    <(cat \
        "${_cmd_flags_file_path}")
  #    └─────────────────────────────────────────────────────────────
  for _flag in "${_flags[@]}"; do    # The reason for this 'cat' is
    _flag_parsed="${_flag%$'\n'}"    # to show how to use this
    _cmd_opts+=(                     # syntax with any other
      "-${_cmd_flag}"                # command.
        "${_flag_parsed}"
    )
  done   
  if [[ "${quiet}" == "n" ]]; then # ┌───────────────────────────────
    _msg=( # ────────────────────────┘ Strings in arrays are a
      "Running '${_cmd}"             # very practical way to
      "${_cmd_opts[*]}'."            # indent them.
    )
    echo \
      "${_msg[*]}"
  fi
  "${_cmd}" \
    "${_cmd_opts[@]}"                # ──────────────────────────────
}                                    # Considering this is working
                                     # code I'd say this formatting
                                     # is quite appropriate for
                                     # commenting.
_usage() {
  local \
    _exit_code="${1}" \
    _usage_text=()  # └──────────────────────────────────────────────
  _usage_text+=(                     # The '\' character at the end
    ""                               # of a line means 'same line'.
    "Runs a command with a single flag sourced from a file."
    ""
    "usage:"
    "  run-single-flag-file-args"
    "    <command>"
    "    <flag>"
    "    <flags-file-path>"
    ""
    "options"
    "   -h     This help."           # Multi-line calls do not
    ""                               # allow end of line comments.
  )    # ┌───────────────────────────────────────────────────────────
  printf \
    "%s\n" \
    "${_usage_text[@]}"
  exit \
    "${_exit_code}"
}

_set_overrides() {
  if [[ ! -v "override_quiet" ]]; then
    quiet="y"
  else
    quiet="${override_quiet}"        # What's the equivalent for
  fi                                 # double dash options?
}                                    # (i.e. --flag="flag-value")
      # ┌────────────────────────────────────────────────────────────
while \
  getopts \
    'vh?' \
    arg; do
  case \
    "${arg}" in
    v)
      override_quiet="n" ;;
    h|?)
      _set_overrides
      _usage \
        0 ;;
    *)
      _msg=(
        "Invalid argument '${arg}'."
      )
      echo \
        "${_msg[*]}" \
        1>&2
      _set_overrides
      _usage \
        1 ;;                         # Like why one shouldn't use
  esac                               # the same formatting across
done                                 # all languages?
shift \
  $((
    OPTIND - 1 ))
if (( "$#" < 1 )); then
  _msg=(
    "Command argument required."
  )
  echo \
    "${_msg[*]}" \
    1>&2
  _usage \
    1
elif (( "$#" < 2 )); then
  _msg=(
    "Command flag required."
  )
  echo \
    "${_msg[*]}" \
    1>&2
  _usage \
    1
elif (( "$#" < 3 )); then
  _msg=(
    "Flags file path required."
  )
  echo \
    "${_msg[*]}" \
    1>&2
   # └──────────────────────────────────────────────────────────────
                                     # Print standard output
                                     # (stdout, '1') onto standard
                                     # error (stderr, '2').
  _usage \
    1
fi    # ┌───────────────────────────────────────────────────────────
_cmd="${1}"                          # To catch all input arguments
_cmd_flag="${2}"                     # in an array one can write
_cmd_flags_file_path="${3}"          # 
_set_overrides                       #   _args=(
_run_single_flag_file_args_args=(    #     "$@"
  "${_cmd}"                          #   )
  "${_cmd_flag}"
  "${_cmd_flags_file_path}"
)
_run_single_flag_file_args \
  "${_run_single_flag_file_args_args[@]}"
```

**Note**: the above program is written following
          the DogeOS coding style, which aims at
          providing a semantically comprehensible
          and language-independent way to indent
          source code.
          Also the program is written to introduce
          to its constructs if never seen, not
          to be nor the fastest GNU Bash/`coreutils`
          implementation nor the fastest algorithmically.

Again, about the formatting I cannot comprehend how
can you say this is less readable than all the others.
It's the others which are poorly indented, in my opinion.


  [1]: https://i.sstatic.net/fzngikB6.png
  [2]: https://i.sstatic.net/e8s2mBGv.png
  [3]: https://i.sstatic.net/KnFpupxG.png

## License

These Q&A is released by Pellegrino Prevete under the terms
of the GNU Affero General Public License version 3.
