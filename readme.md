# NIL Assembler

Assemble NIL input and emit native objects through the framework toolchain.

Object generation uses the parent’s compiler core. Enable LLVM to exercise native output, and check the resulting objects with the matching linker.

Use [`--export`](docs/design/NIL-0236-freestanding-export.md) to emit one
callable x86-64 function from standalone textual NIL. The function
must return `i64` and accept at most six `i64` or `ptr<i32>` arguments.
Compile a function named `result` in module `reply` with the matching SDK.

```sh
nilcompiler --unmanaged --no-stdlib --no-bundle -o reply.nil reply.ny
nilassembler --unmanaged --freestanding --no-red-zone --code-model large \
  --export reply__result -o reply.o reply.nil
```

For a [macOS Mach-O object](docs/design/NIL-0237-darwin-freestanding-export.md),
add `--target x86_64-apple-macos11` to the assembler command. Keep the
qualified NIL name `reply__result` in the argument. The external symbol
is `_reply__result` in Mach-O and `reply__result` in ELF.

## Freestanding x86-64 ELF

If the host has not yet enabled floating-point or vector registers, use
[`--general-regs-only`](docs/design/NIL-0315-general-regs-only.md) when
assembling integer code. For the function above, run the following.

```sh
nilassembler --target x86_64-unknown-none-elf --freestanding --unmanaged \
  --no-red-zone --general-regs-only --code-model large \
  --export reply__result -o reply.o reply.nil
```

Omit `--export` for an ordinary freestanding entry. The register option
requires `--freestanding --unmanaged --no-red-zone` and an x86-64 ELF target.
Choose the code model independently for your load addresses. Check separately
compiled startup code and runtime objects against the same host requirements.

## Component references

- [Engineering notes](notebook/README.md)

## Source package

[NIL Framework](https://github.com/exec-software/exec-nilf) mounts this
unit at `nilassembler`. The [Execute project](djinn.nilf-assembler.nildata) and
[version](version) identify the source archive independently of SDK releases.

With the [Execute starter kit](https://github.com/exec-software/exec) CMake
driver installed, set `DJINN` to its `.execute/djinn.an` launcher. Run these
commands from this repository to inspect the unit and package its sources.

```sh
"$DJINN" inspect --project .
"$DJINN" package --project .
```

Find the archive in `.execute/djinn-void/packages/`. For integration testing,
use a framework checkout that pins this revision. The CMake target is `nilassembler`.
Run the following from the framework root with its build prerequisites installed.

```sh
python3 scripts/nilf_units.py verify
cmake -S . -B build -DBUILD_TESTING=ON
cmake --build build --target nilassembler
cmake --build build
ctest --test-dir build --output-on-failure --no-tests=error
```

See the [source packaging decision](docs/design/NIL-0181-version-framework-source-units.md)
for provenance and compatibility checks. Submit source changes here and
update the framework pin in a separate review.

[Contributors](contributors.md) · [MIT license](LICENSE) · [Security](SECURITY.md) · [Support Execute Software on Ko-fi](https://ko-fi.com/execsoftware)
