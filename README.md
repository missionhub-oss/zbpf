<div align="center">

<h1>zBPF</h1>

<p><strong>Clean-room RFC 9669 eBPF runtime for Zephyr RTOS.</strong><br/>
External Zephyr Module · Static-by-Default · ARM64 · RISC-V · Native Sim</p>

<p>
  <img src="https://img.shields.io/badge/Zephyr_RTOS-v4.5%2B-7829D2?style=flat-square&logo=zephyr&logoColor=white" alt="Zephyr RTOS v4.5+" />
  <img src="https://img.shields.io/badge/BPF_ISA-RFC_9669_v1--v4-315879?style=flat-square" alt="RFC 9669 v1-v4" />
  <img src="https://img.shields.io/badge/bpf__conformance-311%2F313_PASS-22C55E?style=flat-square" alt="bpf_conformance 311/313 PASS" />
  <img src="https://img.shields.io/badge/Targets-ARM64_%C2%B7_RISC--V_%C2%B7_Native_Sim-0091BD?style=flat-square" alt="ARM64, RISC-V, Native Sim" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-2563EB?style=flat-square" alt="License: Apache-2.0" /></a>
</p>

<p>
  <a href="#highlights">Highlights</a> ·
  <a href="#conformance">Conformance</a> ·
  <a href="#benchmarks">Benchmarks</a> ·
  <a href="#quick-start">Quick Start</a>
</p>

</div>

---

## Highlights

- **RFC 9669 (`v1`–`v4`) Engine**: Byte-by-byte `bpfel` decoder and pure C interpreter covering `ALU`/`ALU64`, `SDIV`/`SMOD`, `MOVSX`, `END`/`BSWAP`, `JMP`/`JMP32`/`JA32`, `LDX`/`MEMSX`, `ST`/`STX`, 32/64-bit `ATOMIC`, `LD_IMM64`, local `CALL`, and helper `CALL`.
- **Device-Side Static Verifier**: Opcode whitelist, bounded-loop convergence with exit reachability, per-depth local frame isolation, read-only `ctx`/`R10` (with optional `CONFIG_ZBPF_ALLOW_CTX_RW`), and runtime instruction budgets.
- **Static-by-Default Memory**: Uses compile-time pools and `k_mem_slab` (`CONFIG_ZBPF_ALLOC_STATIC=y`) by default, with optional private `k_heap` allocation (`CONFIG_ZBPF_ALLOC_DYNAMIC=y`).
- **Out-of-Tree Zephyr Module**: Freestanding `zephyr/module.yml` module with Clang `bpfel` build integration, `CONFIG_TRACING_USER` hooks, Array maps, and interactive `zbpf` Shell commands.

## Conformance

Evaluated against upstream [`Alan-Jowett/bpf_conformance`](https://github.com/Alan-Jowett/bpf_conformance) (`698e3795`) inside Zephyr via `twister`:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/conformance-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="assets/conformance-light.png" />
  <img alt="zBPF Twister Verification Pass Rate" src="assets/conformance-light.png" width="100%" />
</picture>

<sub>Excluded positive cases: `callx.data` (optional `0x8d` indirect call) and `stack.data` (variable frame-pointer offset rejected by strict frame tracking). `native_sim` and `native_sim/native/64` are also configured for Linux hosts.</sub>

## Benchmarks

Measured with `benchmarks/zbpf_bench` (`clang --target=bpfel -O2 -mcpu=v4`, `warmup=64`, `iters=5000`, interpreter vs `-O2` native C; all outputs verified bit-identical):

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/benchmarks-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="assets/benchmarks-light.png" />
  <img alt="zBPF Interpreter vs Native C Overhead" src="assets/benchmarks-light.png" width="100%" />
</picture>

## Quick Start

From a Zephyr workspace containing `zephyr/` and `zbpf/`:

```bash
export ZEPHYR_BASE=$PWD/zephyr

# Boot ARM64 QEMU Shell demo
west build -p always -b qemu_cortex_a53 -d zbpf/build-demo-arm64 zbpf/samples/shell_demo
west build -t run -d zbpf/build-demo-arm64

# Run Twister verification across ARM64 and RISC-V
west twister -T zbpf \
  -p qemu_cortex_a53 \
  -p qemu_riscv64/qemu_virt_riscv64 \
  -p qemu_riscv32/qemu_virt_riscv32
```

Inside Zephyr Shell:

```text
uart:~$ zbpf list
uart:~$ zbpf run arith 10 4
uart:~$ zbpf run map_counter 2
uart:~$ zbpf attach trace_switch thread_switch
uart:~$ zbpf map dump stats 4
```

To use zBPF in an external Zephyr app, pass `-DZEPHYR_EXTRA_MODULES=/path/to/zbpf` and set `CONFIG_ZBPF=y` in `prj.conf`.

## License

zBPF is licensed under [Apache-2.0](LICENSE). Vendored conformance tests under `tests/conformance/third_party/bpf_conformance/` retain their original MIT / Apache-2.0 licenses (see [NOTICE](tests/conformance/third_party/bpf_conformance/NOTICE)).
