# Limitations

- **ELF32, little-endian only.** No ELF64, no big-endian (`ELFDATA2MSB`) support. Both are
  rejected with `ValueError` rather than silently misread.
- **No section headers.** `e_shoff`/section header table/string table are never read; only the
  program header table. Anything that needs symbol names, `.debug_*` sections, or section-based
  linking (none of that is needed to load and run a flat executable image) is out of scope.
- **Only `PT_LOAD` segments are returned.** `PT_DYNAMIC`, `PT_INTERP`, `PT_NOTE`, `PT_GNU_*` and
  so on are parsed enough to skip over, never exposed. Dynamically linked ELF files are not
  resolved (there is no loader here, only a parser).
- **Individual program headers are not bounds-checked against the file.** A `p_offset`/`p_filesz`
  that points outside the file traps through the underlying `list[u8]` read, not a catchable
  `ValueError`, unlike the header-level checks `parse_elf32` does perform. See
  [Parsing an ELF32 file](parsing.md#errors).
- **No writer.** This module only parses; it does not build or relocate ELF files.
