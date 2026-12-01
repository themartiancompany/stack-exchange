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

# Do Github rules allow one to connect via SSH to their continuous integration machines?

I was wondering if Github rules allow me to connect via a reverse
SSH to their continous integration virtual machines and obtain a
shell prompt in order to for example debug a failing release
continuous integration build task.

I think it's very useful and handy; at the same though I'd like to
know so to avoid the target namespace being banned.

I'm also asking because Microsoft providing CI machines makes really
easy way to produce very high bandwith botnets with very little
effort so I was wondering why nobody seems to ever talk about it.

## Answer

Did you mean the ability to connect to GitHub Actions Hosted Runners
using SSH? Officially not supported out of the box, but there are
Actions on the marketplace you can include in your workflow to enable
SSH as one of the first steps when a workflow job starts:

 * https://github.com/marketplace?query=debug+ssh&type=actions

As to the botnet question, the team that manages Actions (and Azure
Pipelines) does a lot of monitoring to close accounts abusing GitHub
Actions. The runner also times out after 1h by default to prevent
sustained abuse.

## License

This Q&A is released by Pellegrino Prevete under the terms
of the GNU Affero General Public License version 3.
The reported answer is from
[Jesse Houwing](
  https://github.com/jessehouwing) and it's released under
CC-BY-SA or whatever license Stack Exchage uses.
