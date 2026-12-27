# From executable NIL to a host object · 13 September 2026

The Linux checkpoint replaced the unconsumed marker format with a real
relocatable object. Before LLVM lowering, the assembler checks section
ownership, function ABI metadata, instruction shape and limits. It stages
output beside the destination so a rejected input preserves the old file.

Textual NIL carried signatures, schemas, annotations and line data. The
binary v1 route could only assemble programs independent of omitted metadata.
Test both a common-subset success and a schema-dependent refusal. Library
v2 had a distinct purpose. Changes to executable metadata need their own
version and round-trip fixtures.

---

Source record · NIL Framework `22516aa` · `notebook/2026-09-13-toolchain-debugger-milestone.md`
