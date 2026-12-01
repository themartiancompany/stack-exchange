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

# Is it correct to say that up to Android 13 all applications could get enabled the equivalent of their systemd user unit at runtime?

Is it correct that up to Android 13 applications
were allowed to auto-enable their user services at runtime?

Is it correct to say that is equivalent to allowing without
any user confirmation any application `nice-app` to run
`systemctl --user enable "nice-app-background-service"`?

Is it true after Android 12 that install setting can be disabled?
If yes how?

## License

These Q&A is released by Pellegrino Prevete under the terms
of the GNU Affero General Public License version 3.
