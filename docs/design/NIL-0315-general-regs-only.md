# NIL-0315: Request general-purpose registers for freestanding x86-64 ELF

**Status:** Implemented for freestanding x86-64 ELF objects.

## Problem

A freestanding host may call a function before enabling floating-point
and vector registers or arranging to save their state. Integer-only
source still gives a native optimizer opportunities to use vector
registers. Disabling the red zone controls stack use and leaves register
selection independent.

## Decision

Accept one `--general-regs-only` on the native assembler route. Require
`--freestanding`, `--unmanaged` and `--no-red-zone`. Pass the request to
native code generation before target initialization. The backend resolves
the host default or explicit target triple and enforces x86-64 ELF.
Reject the option on every Hivemind source operation.

Permit either a regular freestanding entry or a single
[exported function](NIL-0236-freestanding-export.md). Existing export limits
still apply. Keep code model selection separate from register selection.
If LLVM IR is also requested, require distinct input, object and IR paths.

## Tradeoffs

The explicit option leaves normal assembly unchanged. Restricting register
choices can reduce optimization opportunities. The option applies only to
the emitted object. A freestanding integrator must also check startup code,
runtime dependencies and any other linked objects. The restriction does
not extend to [Mach-O exports](NIL-0237-darwin-freestanding-export.md).

## Verification

Use the textual `reply.nil` example in the [assembler guide](../../readme.md)
and an LLVM-enabled SDK.

```sh
nilassembler --target x86_64-unknown-none-elf --freestanding --unmanaged \
  --no-red-zone --general-regs-only --code-model large \
  --export reply__result --emit-llvm reply.ll -o reply.o reply.nil
llvm-readobj --file-headers --symbols reply.o
llvm-objdump --disassemble reply.o
```

Check the ELF machine type, exported symbol and generated instructions.
Repeat with the small code model and with an ordinary freestanding program
that defines `main` in place of the selected export. Verify refusals for a
missing prerequisite, a repeated switch, a Hivemind operation, an ARM64
target and an x86-64 Mach-O target. Existing output must survive each refusal.
