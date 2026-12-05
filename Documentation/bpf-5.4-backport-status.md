# A31 eBPF 5.4 backport — verified baseline and blocking gaps

**Status: INCOMPLETE — audit only; no kernel source patch has been applied by this branch yet.**

This document separates the A31 kernel's existing eBPF implementation from the additional BPF 5.4-era interfaces present in the Lucreticus donor. A successful system-image build or a disabled `bpfloader` reboot policy is not evidence that eBPF programs load or that tethering/CLAT works.

## Exact source baselines

| Role | Repository / ref | Revision | Kernel release |
|---|---|---|---|
| Target | `SN-Abdullah-Al-Noman/SM-A315F:A315FXXS5DXB1` | `66a5095b691ea5df4c416eedc6fa11890e6ce622` | `4.14.186` |
| Writable working fork | `Mouhamad10/SM-A315F:a31-bpf-5.4-port` | branched from `7094c6dc05cfe30576d0f01bf0109bcc1c369ed5` | `4.14.186` |
| Donor | `Mouhamad10/kernel_samsung_mt6768-lucreticus:bpf-5.4-phoenix` | `d90c09ebf7d4793ebf728ede91ce3994c75f5799` | `4.14.356-openela` |

The working-fork copies of the A31 `Makefile`, `kernel/bpf/verifier.c`, `kernel/bpf/core.c`, `arch/arm64/net/bpf_jit_comp.c`, `include/uapi/linux/bpf.h`, and `arch/arm64/configs/a31_defconfig` were checked against the target source; their blob SHAs match exactly. The fork branch is therefore an isolated work area, not a different kernel baseline.

## Confirmed target capabilities

A31 `a31_defconfig` currently enables:

- `CONFIG_BPF=y`
- `CONFIG_BPF_SYSCALL=y`
- `CONFIG_BPF_JIT=y`
- `CONFIG_BPF_JIT_ALWAYS_ON=y`
- `CONFIG_CGROUP_BPF=y`
- `CONFIG_BPF_EVENTS=y`
- `CONFIG_NET_CLS_BPF=y`

The target already contains core BPF maps, verifier, BTF, cgroup hooks, helpers, classic/extended socket filtering, and the ARM64 JIT. This is not a blank BPF implementation.

## Proven 5.4-era gaps and incompatibilities

### 1. JMP32 is absent from the A31 UAPI/verifier/interpreter path

- A31 `include/uapi/linux/bpf.h` does not define `BPF_JMP32`.
- Donor UAPI defines `BPF_JMP32` (opcode class `0x06`).
- A31 `kernel/bpf/verifier.c` only accepts `BPF_JMP` in its instruction-class validation at the corresponding control-flow pass.
- Donor verifier explicitly accepts both `BPF_JMP` and `BPF_JMP32`, and contains 32-bit jump-specific state handling.
- A31 `kernel/bpf/core.c` interpreter jump dispatch is keyed to `BPF_JMP`; donor adds `BPF_JMP32` dispatch cases.

**Consequence:** copying the donor UAPI/verifier alone would create an incomplete instruction path.

### 2. ARM64 JIT is a hard blocker for enabling JMP32 with current config

The A31 ARM64 JIT already handles the 32-bit ALU class (`BPF_ALU`) as well as `BPF_ALU64`; ordinary ALU32 arithmetic is not the missing piece. However, both the inspected A31 JIT and the inspected donor `bpf-5.4-phoenix` ARM64 JIT contain `BPF_JMP` cases but no explicit `BPF_JMP32` cases. The A31 config has `CONFIG_BPF_JIT_ALWAYS_ON=y`.

**Consequence:** do not enable JMP32 acceptance until the ARM64 JIT implements the required 32-bit comparison/jump semantics and passes instruction-level tests. Do not rely on interpreter fallback while JIT-always-on is configured. This donor branch is not, by itself, proof of complete ARM64 JMP32 support.

### 3. Donor is not a drop-in replacement

The donor is Linux 4.14.356-openela; A31 is 4.14.186 with Samsung/MediaTek changes. The donor BPF directory contains additional subsystems and objects (including iterator, ring buffer, dispatcher, trampoline, LSM, struct-ops, and queue/stack-map code) which are not present in the A31 BPF directory. Their dependencies cross BPF core, trace/perf, cgroups, networking, security, BTF, sysfs, and architecture code.

**Consequence:** no wholesale `kernel/bpf/` replacement and no broad cherry-pick of the donor branch. Each feature needs a dependency closure, conflict review, config gating, ARM64 validation, and a clean build.

### 4. Existing BPF configuration is not equivalent to Android 17 compatibility

A31 already enables the principal BPF syscall/JIT/cgroup options, but that does not establish support for every helper, map type, program type, attach type, verifier semantic, BTF feature, or kernel hook requested by the exact Android 17 userspace. The actual `netbpfload` verifier logs and extracted BPF ELF/program metadata must drive the required feature set.

## Existing build workflow warning

The repository's existing `.github/workflows/build-a31-kernel.yml` is named for a **BPF 5.15** port, not this BPF 5.4 target. Its current implementation clones the A32 repository without pinning the donor ref, infers a base commit from commit-message text, selects BPF patches by broad grep, defaults `skip_failed=true`, and chooses the first matching defconfig alphabetically. Therefore it is **not an acceptable validation gate** for this 5.4 backport and must not be treated as proof that a complete, coherent BPF patch stack was applied. The new branch's preflight workflow only gathers environment/source evidence; no kernel build or BPF runtime test has yet been recorded for this branch.

## Next implementation gates

1. Capture and inventory the exact Android 17 BPF objects/programs/maps/helpers/attach types, including verifier rejection logs. Classify mandatory versus optional programs.
2. Build a symbol/config/dependency matrix against A31 4.14.186 and donor 4.14.356. Keep A31 hardware/vendor/DT/config as the target authority.
3. Backport prerequisite commits in dependency order, one coherent feature at a time. Preserve commit provenance and record adapted patches separately from exact cherry-picks.
4. Implement ARM64 JIT support for any newly accepted instruction class before enabling that class. Add interpreter/JIT parity tests and reject unsupported opcodes deterministically.
5. Add kernel selftests or equivalent targeted BPF_PROG_LOAD / map / helper / attach tests; compile with the exact A31 defconfig and toolchain.
6. Run the A31 kernel build and inspect the final config, symbols, verifier behavior, and BPF selftests. Then test on device and capture `netbpfload`, tethering, IPv4/IPv6, and CLAT behavior.

## Completion criteria

BPF work is **not complete** until all required Android userspace programs load (or any intentionally unsupported optional programs are documented with verified impact), the A31 ARM64 JIT and verifier agree on supported semantics, the exact A31 defconfig kernel builds, the relevant BPF tests pass, and on-device networking/CLAT tests pass. A system-image-only CI pass, static source audit, or boot-only bpfloader stopgap does not satisfy these criteria.

## Evidence snapshot

- A31 `Makefile`: `4.14.186`
- Donor `Makefile`: `4.14.356-openela`
- A31 `kernel/bpf/verifier.c` blob: `c769bfd9e55abe71325bc2d5e198d7fa3b6fd62b`
- Donor `kernel/bpf/verifier.c` blob: `013b9062c47c384a439d6b28ffd0cc573ae60386`
- A31 `kernel/bpf/core.c` blob: `4b09cf6b5e5206d2ebf55ee09b7654be9ed40d44`
- Donor `kernel/bpf/core.c` blob: `ff6abe9cb4d0498ce9024795d0e948be2ca888c3`
- A31 ARM64 JIT blob: `a5301c5d26066306fbc62eb4785c3d12552ddfed`
- Donor ARM64 JIT blob: `2c4476f86e70afd078995c1d8424ce6fdc3983e5`
- A31 UAPI BPF blob: `9e6816912da1c737b7844275e8b4031e3dad7249`
- Donor UAPI BPF blob: `d4fd6970a7ca6fa46181ac128247f88a0e85d675`
- A31 defconfig blob: `9849f31fc26d57dd1ecb7fd448ad83d182d6a98b`

