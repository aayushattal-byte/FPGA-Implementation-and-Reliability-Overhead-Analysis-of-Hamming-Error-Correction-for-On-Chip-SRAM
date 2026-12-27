# RV32I single-cycle processor

**Verilog · Icarus Verilog · GTKWave · Spartan-7 XC7S50**

A 32-bit processor that executes RV32I instructions using a single-cycle datapath. Three small programs exercise arithmetic, control flow and memory access. A self-checking testbench compares each program’s result with an expected value.

[Core RTL](rv32i_project/rtl/rv32i_core.v) · [Testbench](rv32i_project/tb/tb_rv32i.v) · [Programs](rv32i_project/programs/) · [FPGA wrapper](rv32i_project/fpga/top_spartan7.v)

## Run the simulation

Use Bash with Python 3, Icarus Verilog (including `vvp`) and, optionally, GTKWave. Start at the repository root. The simulation script runs from the project directory so it can resolve the program image paths.

```bash
cd rv32i_project
python3 programs/make_programs.py
bash run_sim.sh
```

Check the terminal for a pass or failure for each program. The testbench returns a nonzero exit status on failure. To inspect the waveform, stay in the same directory and run the following command.

```bash
gtkwave results/rv32i.vcd
```

### Expected results

| Program | What it exercises | Expected decimal result |
| --- | --- | ---: |
| Sum of 1 through 10 | Accumulator updates, loop counter and branch decisions | 55 |
| Fibonacci F(10) | Register dependencies and repeated updates | 55 |
| Load/store | Byte, halfword and word memory accesses | 123 |

The first two programs produce the same result through different instruction sequences. Inspect their program counters and register updates to distinguish the two runs. These three tests cover selected behaviours. Full ISA compliance remains unverified.

## Datapath

The diagram shows the logical operations within one instruction cycle. The next program counter and register write-back paths feed the following cycle.

```mermaid
flowchart TD
    PC[Program counter] --> IF[Instruction fetch]
    IF --> D[Decode and immediate generation]
    D --> R[Register operands]
    D --> A[ALU and address calculation]
    R --> A
    A --> M[Data memory]
    R -->|Store data| M
    M -->|Load data| W[Write-back selection]
    A -->|Arithmetic result| W
    PC -->|Return address| W
    W --> R
    A --> N[Next PC selection]
    PC --> N
    N --> PC
```

The single-cycle design makes instruction flow easy to trace. It also places the computation for a load, from instruction fetch through data memory and write-back, on one clock path. A post-route timing report is needed to identify the actual limiting path.

## Debugging a simulation

| Signal | What to check |
| --- | --- |
| `pc`, `ins` | Follow the instruction sequence and check the destination after a branch. |
| `regs[10]` | Inspect register x10 when the simulator exposes the register array. |
| `halted`, `fault` | Distinguish a program ending normally from a fault. |
| `debug_result` | Compare the final result with the expected value for the active program. |

If instruction memory appears uninitialised, check the working directory and the relative paths used by `$readmemh`. Regenerate the program images before repeating the simulation.

### Vivado behavioural simulation

1. Add `rv32i_project/rtl/rv32i_core.v` as a design source.
2. Add `rv32i_project/tb/tb_rv32i.v` as a simulation source and set `tb_rv32i` as the simulation top.
3. Add the generated hex images and preserve the relative `programs/` paths in the simulator working directory.
4. Run behavioural simulation and compare the terminal output with the table above.

## Spartan-7 integration

The [board wrapper](rv32i_project/fpga/top_spartan7.v) provides a slow execution demo. Its divider assumes a 100 MHz input and generates a 2 Hz demonstration clock. This rate describes the demo speed, not the maximum achievable core frequency.

1. Select the exact XC7S50 device, package and speed grade in Vivado.
2. Add the core and board wrapper. Set `top_spartan7` as the synthesis top.
3. Include `programs/sum.hex` from the project directory and verify the memory initialisation path.
4. Use the board’s own XDC pin assignments for the oscillator, reset and LEDs. Check input and derived clock constraints.
5. Run synthesis and implementation. Review timing and unconstrained paths before generating the bitstream.
6. Program the board, reset the processor and check the LED result against decimal 55 (hexadecimal `0x37`).

**Validation scope** — The instructions above describe the hardware build and expected output. Board operation, timing closure and resource usage still require measured evidence.

## Further verification

- Exercise signed versus unsigned comparisons, shift boundaries and writes to x0.
- Test sign extension and zero extension using the same byte or halfword.
- Compare instruction traces against an independent reference model before extending the design to a pipeline.

---

**Aayush V. Attal** · Electronics and Telecommunication Engineering · Vidyalankar Institute of Technology, Mumbai
