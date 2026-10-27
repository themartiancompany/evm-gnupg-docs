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

# OpenPGP on Ethereum

This document briefly describes the *OpenPGP on Ethereum* specification,
which will soon be proposed as an Ethereum Improvement Proposal.

## Address specification

An OpenPGP key for an
External Owner Account
having address *address* is
a standard OpenPGP key associated
to an user ID of the form

```
username@address
```

## Key validity

An EOA OpenPGP key is defined
valid according to a source
when the the source has published
the key on an
[EVM OpenPGP Key Server](
  https://github.com/themartiancompany/evm-openpgp-keyserver)
deployment.

When the source is the EOA
itself, the key is defined
valid.

## Revisions

Revisions for the OpenPGP on Ethereum specification
must provide
[Ethereum Virtual Machine File System](
  https://github.com/themartiancompany/evmfs)
sources for its reference implementations
sources and binaries.

## License

This specification is released
by Pellegrino Prevete under the terms
of the GNU Affero General Public
License version 3.
