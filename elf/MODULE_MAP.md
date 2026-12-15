# Module map

## Capabilities

Distribution `tigr_elf` exposes `import elf`.

| Capability | Public API | Verified targets |
| --- | --- | --- |
| Parse an ELF32, little-endian file's header and PT_LOAD program headers | `parse_elf32(data) -> ElfFile`, `ElfFile`, `Segment`, `PT_LOAD`, `EM_RISCV` | windows-x64 |

## Source ownership

- `_elf.tg` — ELF32 header and program-header parsing.
- `__init__.tg` — re-exports the public API.

## Dependencies

- No import edges found.
