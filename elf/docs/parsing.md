# Parsing an ELF32 file

## API

```text
parse_elf32(data: list[u8]) -> ElfFile   # raises ValueError on a malformed file

ElfFile.entry: u32          # e_entry
ElfFile.machine: int        # e_machine, e.g. EM_RISCV (243)
ElfFile.segments: list[Segment]   # one per PT_LOAD program header, in file order

Segment.vaddr: u32          # p_vaddr
Segment.mem_size: u32       # p_memsz (>= len(data); the rest is bss, zero in the file)
Segment.flags: u32          # p_flags (bit 0 = PF_X, bit 1 = PF_W, bit 2 = PF_R)
Segment.data: list[u8]      # the segment's p_filesz bytes, copied out of `data`

PT_LOAD: int = 1
EM_RISCV: int = 243
```

Only `PT_LOAD` program headers are returned; every other segment type (`PT_NOTE`, `PT_DYNAMIC`,
`PT_INTERP`, ...) is skipped. Section headers (`e_shoff` and the section header table) are not
read at all — nothing in this module needs them to load and run a flat executable image.

## Errors

`parse_elf32` raises `ValueError` (not a trap) for:

- a file shorter than the 52-byte ELF32 header,
- a bad `e_ident` magic number,
- `EI_CLASS` other than `ELFCLASS32` (this module does not read ELF64 files),
- `EI_DATA` other than `ELFDATA2LSB` (this module does not read big-endian files),
- a program header table (`e_phoff`/`e_phnum`/`e_phentsize`) that runs past the end of the file.

A file that passes those checks but is otherwise malformed (bad `p_offset`/`p_filesz` inside an
individual program header, for example) is not specially checked: an out-of-range segment read
traps through the underlying `list[u8]` bounds check instead of raising `ValueError`. See
[Limitations](limitations.md).

## Example

```tigr
from elf import parse_elf32, PT_LOAD

image = parse_elf32(fs.read_bytes("firmware.elf"))
i: int = 0
while i < len(image.segments):
    segment = image.segments[i]
    executable: bool = (int(segment.flags) & 1) != 0
    print(int(segment.vaddr), len(segment.data), executable)
    i += 1
```
