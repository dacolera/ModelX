# PS5SX2 Helper (`PS5SXHelper.elf`)

This folder carries one third-party binary, `PS5SXHelper.elf`, so that every
channel release can ship it beside the title. It is **not** built from this
source tree, and it is **not** part of the title the updater installs: it is a
convenience for the person setting the console up by hand. See the "Root on the
PS5" section of the top `README.md` for what it does and where it goes.

## What it is

The resident helper from the **PS5SX2** homebrew, based on **OnionHEN** (itself
built on **etaHEN**). Put in the payload autoload, it answers a title's request
for root at cold boot, so Keisho's Model 3 JIT works without launching PS5SX2
first. The title id to elevate is read from `/data/whitelist.txt`; the
`whitelist.txt` shipped in the release already holds `PPSA99640`.

In PS5SX2 2.01 and later this standalone helper was folded into a single
`ps5sx2-aio.elf`, so this file comes from an earlier PS5SX2 release.

| | |
| --- | --- |
| File | `PS5SXHelper.elf` |
| Size | 2,439,576 bytes |
| SHA-256 | `fc14c48b6b91da83f817e21afdef8e00d2a59c588de57b3f6d12d2015acc0654` |
| Type | FreeBSD x86-64 ELF (a PS5 payload) |

## Licence

`PS5SXHelper.elf` is free software under the **GNU General Public License,
version 3**, the licence of the OnionHEN and PS5SX2 projects it comes from. It
is redistributed here under that licence, separately from Keisho's own terms,
with its copyright notices intact. Its corresponding source is that of those
projects:

- OnionHEN: https://github.com/aydencharles/onionHEN
- PS5SX2: the project's own repository and releases (the release this binary
  shipped in).

Credit for the helper belongs to its authors and to the OnionHEN and etaHEN
projects. Keisho claims no authorship of it.
