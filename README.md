# riscv-single-cycle

[![CI](https://github.com/drewbabel/riscv-single-cycle/actions/workflows/ci.yml/badge.svg)](https://github.com/drewbabel/riscv-single-cycle/actions/workflows/ci.yml)

A single-cycle RV32I processor that boots FreeRTOS on a Digilent Basys 3, with:

- One instruction completed every clock cycle.
- Zicsr control registers, machine-mode traps, and a core-local timer interrupt.
- Byte, halfword, and word loads and stores with per-byte write strobes.
- A serial bootloader that streams a program over UART into instruction and data memory, releasing the core without re-synthesis.
- A two-task FreeRTOS demo that drives the LEDs from the switches.

![Single-cycle datapath block diagram](docs/datapath_block.svg)

## Verification

| Method | Scope |
|--------|-------|
| riscv-formal under SymbiYosys | Every retired instruction against RV32I, machine-mode traps, Zicsr, misaligned access |
| SymbiYosys unit proofs | `csr` interrupt path by k-induction, exhaustive `alu` proof against a reference model |
| Spike lockstep co-simulation | Register and memory write of every retired instruction, directed and randomized programs |
| Reference-model testbenches | Every module, plus directed trap sequences |
| Basys 3 | FreeRTOS demo on hardware |

Interrupts are excluded from riscv-formal and proved separately on the `csr` module.

## Performance

CoreMark uses software multiplication because RV32I has no multiply instruction.

| Configuration | Cycles/iteration | Iterations/sec | CoreMark/MHz |
|---|---|---|---|
| Simulation | 718,010 | | 1.39 |
| Basys 3, 25.0 MHz core | 718,005 | 34.82 | 1.39 |

25.0 MHz is the fastest clock setting that completes CoreMark with valid CRCs.

## System-on-chip

`board_top` connects the core to separate instruction and data block RAMs, a timer, GPIO, and a UART on the Basys 3.

![board_top system block diagram](docs/board_top_block.svg)

## Implementation

Utilization comes from AMD Vivado 2026.1 out-of-context synthesis for the Xilinx Artix-7 XC7A35T, reproducible with `vivado/util.tcl`.

| Module | LUTs | Flip-flops |
|--------|------|------------|
| `pc` | 1 | 32 |
| `alu_decoder` | 5 | 0 |
| `control_unit` | 21 | 0 |
| `control_decoder` | 27 | 0 |
| `extend` | 31 | 0 |
| `clint` | 278 | 128 |
| `alu` | 509 | 0 |
| `regfile` | 610 | 992 |
| `csr` | 649 | 383 |
| `riscv_single` | 2202 | 1407 |

## Building and running

```
make MOD=alu                                # run a module's testbench
make wave MOD=alu                           # run the testbench and open the waveform in Surfer
make formal MOD=alu                         # run the module's SymbiYosys proof
make formal wave MOD=alu                    # run the proof and open the waveform if it fails
make formal view MOD=alu                    # open a past formal waveform in Surfer
make trace MOD=alu                          # print a formal counterexample as text
bash formal/rvfi/run.sh                     # run the full riscv-formal proof of the core
make hex PROG=program                       # assemble tests/program.s to a hex image
make cosim PROG=cosim1                      # lockstep-compare a program against Spike
python3 tests/send_prog.py PORT prog.hex    # stream a program to the board over UART
python3 tests/monitor.py PORT               # print the board's serial output
make -C sw/coremark all                     # build the CoreMark image
./synth_stats.sh riscv_single               # report a module's synthesis cost
```

### Tool versions

Icarus Verilog 13.0, Yosys 0.66, SymbiYosys 0.66 with Yices 2, sv2v 0.0.13, the RISC-V GNU toolchain (`riscv64-elf-gcc` 16.1.0), Spike 1.1.1, Python 3.11, and Surfer.
