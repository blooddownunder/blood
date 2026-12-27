# RV64 Linux static libraries

This experimental target lets a Linux C program call Blood functions on RV64GC
hardware using the LP64D hard-float ABI. The compiler runs on a supported build
host. Use scalars, pointers and slices at the C boundary. The target omits
by-value C records, signal-context unwinding, CPU overrides and RVV.

## Build and test

From this checkout with the [seed compiler](../.github/release/seed.json) on
`PATH`, build a compiler and matching standard library:

```sh
out=$(mktemp -d)
blood load --stage-only .
blood build --dev blood.drive.main -o "$out/blood"
BLOOD_STD_STORE=0 "$out/blood" build --std-store "$out/std-store"
```

Run the [standalone regression](../compiler/drive/build/targets_tests.blood)
from the same checkout:

```sh
BLOOD_NO_VERDICT_CACHE=1 blood test -k RV64 compiler/drive/build/targets_tests.blood
```

Put `qemu-riscv64` and `riscv64-linux-gnu-gcc` or `riscv64-linux-musl-gcc`
on `PATH`. Each test builds a temporary package for its toolchain,
compiles a C caller against the generated header, links statically and runs
with `-cpu rv64,v=false`. A test skips if QEMU or its compiler is missing.
Use an RV64GC sysroot: a newer libc built for RVA23 can execute
vector instructions even when the archive uses only RV64GC.

In a package with `@export` functions, replace `app` with the package name:

```sh
"$out/blood" build app --target linux-riscv64 --emit staticlib --emit-header app.h -o libapp.a
```

Use `--target riscv64-linux-musl` for musl. Link the archive with the matching
C compiler using `-march=rv64gc -mabi=lp64d` and `-lm -lpthread -ldl`.

## Independent implementation prompt

> Starting from an unmodified Blood `dev` checkout, implement experimental
> cross-compilation of C-callable static archives for RV64 Linux. Follow the
> existing target tables, CLI, code generation, runtime and test conventions.
> Accept `linux-riscv64` and standard GNU and musl triples. Keep host detection
> unchanged. Reject executable and shared-library links with a useful diagnostic.
>
> Target little-endian ELF64, RV64GC and LP64D in both Clang and libLLVM.
> Avoid vector instructions and host CPU flags. Match the RISC-V psABI for
> scalar, pointer and slice calls, including sign extension of both signed and
> unsigned 32-bit arguments and results. Refuse by-value C records. Check
> Linux futex numbers, TLS, errno and jump-buffer layout against the target
> libc. Omit signal handlers until the register layout is supported.
>
> Bootstrap with the pinned seed. Test parsing, rejection paths, object
> attributes and Clang ABI parity. Link a minimal C caller against the
> generated header and archive for each libc. Exercise a high-bit unsigned
> value, floating point, slice writes and recovery after a trap under QEMU
> with vectors disabled. Document the boundaries and verification commands.
