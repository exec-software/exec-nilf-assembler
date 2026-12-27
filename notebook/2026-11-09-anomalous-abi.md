# Freestanding entry and code inspection · 9 November 2026

`nilassembler --freestanding` emits `__ny_entry()` without a C `main` or
argument-vector code. The sequence checks the runtime ABI, begins a context,
initializes globals, calls the user entry and ends the context. Emitting a
string helper only on demand prevents an unused operation from introducing
libc imports.

`--no-red-zone` is independent. With `--emit-llvm <path>`, inspect the
attribute group of every definition for `noredzone`. The object alone
cannot prove that attribute. The symbol test checks hosted and freestanding
entry names plus the import difference between a plain program and one
that concatenates text.

---

Source record · NIL Framework `22516aa` · `notebook/2026-11-09-anomalous-abi.md`
