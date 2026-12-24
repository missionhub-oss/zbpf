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

| Suite | Scope | `qemu_cortex_a53` | `qemu_riscv64` | `qemu_riscv32` |
| :--- | :--- | :---: | :---: | :---: |
| `tests/conformance` | Upstream positive corpus (313 `.data`) | **311 / 313** PASS | **311 / 313** PASS | **311 / 313** PASS |
| `tests/conformance` | Upstream negative corpus (60 `.data`) | **60 / 60** PASS | **60 / 60** PASS | **60 / 60** PASS |
| `tests/unit` | Verifier, ISA v4, lifecycle, memory | **13 / 13** PASS | **13 / 13** PASS | **13 / 13** PASS |
| `samples/shell_demo` | Clang eBPF, Shell load/run, tracing | **PASS** | **PASS** | **PASS** |
| `benchmarks/zbpf_bench` | 6 workloads vs native C baseline | **6 / 6** PASS | **6 / 6** PASS | **6 / 6** PASS |

<sub>Excluded positive cases: `callx.data` (optional `0x8d` indirect call) and `stack.data` (variable frame-pointer offset rejected by strict frame tracking). `native_sim` and `native_sim/native/64` are also configured for Linux hosts.</sub>

## Benchmarks

Measured with `benchmarks/zbpf_bench` (`clang --target=bpfel -O2 -mcpu=v4`, `warmup=64`, `iters=5000`, interpreter vs `-O2` native C; all outputs verified bit-identical):

| Workload | Insns | `qemu_cortex_a53` (zBPF / Native) | `qemu_riscv64` (zBPF / Native) | `qemu_riscv32` (zBPF / Native) |
| :--- | ---: | ---: | ---: | ---: |
| `fletcher32` | 1,936 | 1,761.8 / 10.6 µs (`165.58x`) | 7,640.6 / 67.3 µs (`113.59x`) | 7,699.6 / 67.7 µs (`113.70x`) |
| `fletcher16` | 2,322 | 2,076.9 / 20.9 µs (`99.46x`) | 9,024.0 / 83.4 µs (`108.21x`) | 9,148.6 / 84.0 µs (`108.86x`) |
| `pkt_filter` | 52 | 69.1 / 1.0 µs (`70.76x`) | 283.5 / 5.6 µs (`50.90x`) | 290.2 / 5.9 µs (`49.25x`) |
| `sensor_ewma` | 485 | 448.5 / 3.3 µs (`136.72x`) | 1,956.3 / 24.6 µs (`79.38x`) | 1,948.8 / 25.7 µs (`75.92x`) |
| `fnv1a64` | 453 | 424.6 / 5.5 µs (`77.37x`) | 1,811.3 / 22.1 µs (`82.03x`) | 1,897.7 / 42.9 µs (`44.25x`) |
| `map_stats` | 20 | 36.0 / 2.5 µs (`14.26x`) | 140.1 / 10.7 µs (`13.11x`) | 141.3 / 17.5 µs (`8.08x`) |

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
