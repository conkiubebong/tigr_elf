# Quick start

```sh
daomai install tigr-elf
```

```tigr
from elf import parse_elf32

data: list[u8] = fs.read_bytes("program.elf")
image = parse_elf32(data)

print(int(image.entry), image.machine, len(image.segments))

for segment in image.segments:
    print(int(segment.vaddr), int(segment.mem_size), len(segment.data))
```

`image.entry` is the guest entry point (`u32`). Each `segment` is one `PT_LOAD` program header:
copy `segment.data` into guest RAM at `segment.vaddr`, then zero-fill the remaining
`segment.mem_size - len(segment.data)` bytes (bss) if your guest memory is not already
zero-initialized.

See [Parsing an ELF32 file](parsing.md) for the full API and [Limitations](limitations.md) for
what is out of scope.
