# tigr-elf

Parse ELF32 headers and program headers (little-endian): entry point and loadable (`PT_LOAD`)
segments, for loading flat executables into emulated guest memory.

## Install

```sh
daomai install tigr-elf
```

## Quick start

```tigr
from elf import parse_elf32

image = parse_elf32(fs.read_bytes("program.elf"))
print(int(image.entry), image.machine, len(image.segments))
```

## Status

ELF32, little-endian, `PT_LOAD` segments only — enough to load a flat executable into guest
memory. No ELF64, no section headers, no dynamic linking. See
[elf/docs/limitations.md](elf/docs/limitations.md). Verified on Windows x64.

## Imports

| Import | Gives | Page |
|---|---|---|
| `elf` | `parse_elf32`, `ElfFile`, `Segment`, `PT_LOAD`, `EM_RISCV` | [Parsing an ELF32 file](elf/docs/parsing.md) |

Full index: [elf/docs/README.md](elf/docs/README.md). Module map: [elf/MODULE_MAP.md](elf/MODULE_MAP.md).
Licence: MIT or Apache-2.0.
