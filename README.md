[comment]: <> (SPDX-License-Identifier: AGPL-3.0)

[comment]: <> (-------------------------------------------------------------)
[comment]: <> (Copyright © 2024, 2025  Pellegrino Prevete)
[comment]: <> (All rights reserved)
[comment]: <> (-------------------------------------------------------------)

[comment]: <> (This program is free software: you can redistribute)
[comment]: <> (it and/or modify it under the terms of the GNU Affero)
[comment]: <> (General Public License as published by the Free)
[comment]: <> (Software Foundation, either version 3 of the License.)

[comment]: <> (This program is distributed in the hope that it will be useful,)
[comment]: <> (but WITHOUT ANY WARRANTY; without even the implied warranty of)
[comment]: <> (MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the)
[comment]: <> (GNU Affero General Public License for more details.)

[comment]: <> (You should have received a copy of the GNU Affero General Public)
[comment]: <> (License along with this program.)
[comment]: <> (If not, see <https://www.gnu.org/licenses/>.)

# Ethereum Virtual Machine GNU Privacy Guard (EVM GNUPG) documentation

# OpenPGP on Ethereum specification

The EVM GNUPG program is the reference implementation of
the *OpenPGP on Ethereum* specification, which can
be read at this
[page](
  https://themartiancompany.github.io/evm-gnupg-docs/openpgp-on-ethereum.html).

## Programs supporting the specification

Both the
  [Ur](
    https://github.com/themartiancompany/ur)
undeletable application store and the
[EVM Source Contracts Index](
  https://github.com/themartiancompany/evm-source-contracts-index)
support the OpenPGP on Ethereum specification.

# Implementations

Reference implementations are available
for PC (C (GnuPG) + GNU Bash, Javascript,
node.js compatible ES6 module) and
browsers (ES6 module), using
almost the same codebase.

The reference client implementations are written
using the Crash libraries
([Crash Bash](
    https://github.com/themartiancompany/crash-bash)
and
[Crash Javascript](
  https://github.com/themartiancompany/crash-js))
for ease of reading by as most
readers as possible.

The OpenPGP on Ethereum aims to be neutral and does
so in in particular supporting both the FreePG
(GNU Bash, *GnuPG >=v2.5*) and IETF OpenPGP quantum
resistant (Javascript,
[OpenPGP.js](
  https://github.com/openpgpjs/openpgpjs))
cipher schemes.

The OpenPGP on Ethereum specification by The Martian
Company does not foresee providing OpenPGP
algorithms implementations directly unless
required by circumstances.

The Martian Company reference clients implementation
relies on the
[DogeOS](
  https://github.com/themartiancompany/dogeos)
operating system superset to produce and
distribute packages for the Android, GNU/Linux
and Windows operating systems.

## Documentation

Documentation in HTML format is available on the
[Github pages](
  https://themartiancompany.github.io/evm-gnupg-docs)
of the
[`docs`](
  https://github.com/themartiancompany/evm-gnupg-docs)
submodule documentation source repository.

## Command manuals

The commands manuals are available on the
[Github pages](
  https://themartiancompany.github.io/evm-gnupg-man)
of the
[`man`](
  https://github.com/themartiancompany/evm-gnupg-man)
submodule directory.

Upon installation, manuals can be consulted
with your preferred manual pages viewer using
the `man` command.

## License

This documentation is released by Pellegrino Prevete under the terms
of the GNU Affero General Public License version 3.
