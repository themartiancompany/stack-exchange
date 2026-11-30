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

# How to get real size (not the "apparent" one, according to GNU du) of a file using Node.js? 

I've just written a
[`du` function](
  https://github.com/themartiancompany/crash-js/tree/master/crash-js/fs-utils)
for the
[senzacoreutils](
  https://github.com/themartiancompany/senzacoreutils)
GNU Coreutils Javascript implementation
using `_stat` but the results differ from default
`du` output and rather it seems to return around
the same of `du -A`.

For how it isn't really a problem because the outputs
only differ less than 1% on 100 megabytes directories,
I'd like to know how to make it return exactly the same
output as `du` when run with `-b` which includes
the `--apparent-size` switch.

**EDIT**:
I've been asked to provide a reproducible example run.
I've chosen GCC 2.95, which with `du -bs` returns
exactly the same result as the javascript `_du`.

```bash
npm \
  install \
  "crash-js"
wget \
  "https://gcc.gnu.org/pub/gcc/releases/gcc-2.95.1/gcc-2.95.1.tar.gz"
tar \
  xf \
  "gcc-2.59.1.tar.gz"
```
To get GNU `du` result then you do

```bash
du \
  --summarize \
  --apparent-size \
  --block-size \
    1 \
  "gcc-2.95.1"
53518719	gcc-2.95.1
```
without `--apparent-size` the output is this instead:

```bash
du \
  --summarize \
  --block-size \
    1 \
  gcc-2.95.1
60698624	gcc-2.95.1
```

Senzacoreutils `du` has still no `du.js` command
because I've just written the function so I'll
do that later so you must run the function from
into `node`

```javascript
> const
    _libcrash =
      await import(
        "crash-js");
> const
    _echo =
      _libcrash._echo;
> const
    _du =
      _libcrash._du;
> const
    _output =
      _du(
        "gcc-2.95.1");
> _echo(
    _output);
[53518719, "temp/gcc-2.95.1"]
```

**EDIT 2:**
It seems to me the function works. To obtain
same `du` output I just have to divide by 1024,
which seems to be default GNU `du` block size.
So the `_du` function should include a `_block_size`
parameter as well and divide the result by that.

I'd say is still relevant to get to know why
there's a difference in the bytes counted,
but SO users seem to do not want to answer it
and want the question closed and deleted unless
I was to post GNU and Senzacoreutils `du` code
on here, which seems pretty crazy to me honestly.

I mean, go read it, because If I wanted to do that
myself I wouldn't have opened the question.

**EDIT 3**:
I think I've found the answer to my question thanks
to a neural net. It said using `lstatSync` instead
of `statSync` will give me the same size of `du`
when used it without the `--apparent-size` option.
I'd like to add it as an answer but the community
seems very intentioned to delete the question
altogether, let alone let it have an answer.

What a shame.
Now the Q&A has been deleted altogether.
I don't know how this is legit behavior.
I don't know how the users doing it are not
thrown out from the website because this is
mob behavior.

**EDIT 4:**
I've even opened an
[issue](
  https://github.com/JiangJie/happy-opfs/issues/10)
about implementing `lstatSync` in browsers, yet
this question is considered not good.

This is basically insanity, same as the user
closing this Q&A literally behaving as a racist on his
own profile linking to users Q&As they can't read.
He even mocks users he abuses on the profile.
And this user is active and it's welcome on here,
it's not sanctioned nor thrown out.
This is total absolute insanity.
This website is totally controlled by mobs and
there's no way to fix it.

The users who had this question closed are so
dishonest they upvoted their own comments.
It's simply disgusting. Whomever manages this
website is just plain evil.

## License

These Q&A is released by Pellegrino Prevete under the terms
of the GNU Affero General Public License version 3.
