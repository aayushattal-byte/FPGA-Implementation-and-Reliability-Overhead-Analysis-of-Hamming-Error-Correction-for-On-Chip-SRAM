# SECDED-protected SRAM on Spartan-7

**Verilog · Block RAM · Python reference model · Fault injection**

How often does a decoder return incorrect data while reporting that it corrected an error? This project compares two extended Hamming codes around an FPGA memory interface. It measures the storage cost of protection and examines decoder behaviour when three bits change in a single codeword.

[RTL](ecc-hamming-secded-fpga/rtl/) · [Testbenches](ecc-hamming-secded-fpga/tb/) · [Reference model](ecc-hamming-secded-fpga/model/) · [Results](ecc-hamming-secded-fpga/results/) · [Build targets](ecc-hamming-secded-fpga/Makefile)

## Key findings

The reported exhaustive model sweeps corrected every single-bit pattern and detected every double-bit pattern in both configurations. With three flipped bits, the decoder returned an incorrect payload for **284 of 286** patterns in the smaller code and **59,625 of 59,640** in the larger code.

| Configuration | Data bits | Check bits | Stored bits | Storage overhead |
| --- | ---: | ---: | ---: | ---: |
| Hamming (13,8) | 8 | 5 | 13 | 62.5% |
| Hamming (72,64) | 64 | 8 | 72 | 12.5% |

Storage overhead is the number of extra check bits divided by the original data width. The wider code stores eight times as much payload with only three additional check bits per word. Physical FPGA resource usage also depends on memory mapping and decoder logic.

## Reproduce the tests

Install GNU Make, Python 3 and Icarus Verilog with `vvp`. From the repository root, run the following commands.

```bash
cd ecc-hamming-secded-fpga
make test
```

A successful run ends with `ALL CHECKS PASSED`. Review the [result logs](ecc-hamming-secded-fpga/results/) for individual checks. The suite includes RTL simulations, model comparisons and a testbench self-test. The self-test deliberately breaks fault injection to check that the verification environment catches the failure.

To regenerate and compile-check the combined Vivado source, run the following optional target from the same directory.

```bash
make single
```

This target regenerates `vivado/ecc_sram_top.v`. Review any local edits to that generated file first.

## Memory and fault-injection paths

```mermaid
flowchart TD
    W[Write payload] --> E[SECDED encoder]
    E --> B[Block RAM]
    F[Selected bit flips] --> B
    B --> V[Stored codeword readback]
    B --> D[Syndrome and overall parity]
    D --> C[Correction decision]
    C --> O[Read payload]
    C --> S[Status counters]
    V --> T[Testbench checks]
    O --> T
    S --> T
```

The testbench checks that the requested fault reached the stored codeword. It then compares the decoded payload with the original data and checks the decoder’s status. Checking both outputs reveals cases where the decoder reports a correction but returns the wrong data.

## Verification results

### Exhaustive reference-model sweeps

Each row covers every distinct choice of one, two or three flipped positions within a codeword. The project also reports agreement between the model and the exhaustive 13-bit RTL sweep.

| Code | One bit corrected | Two bits detected | Three-bit patterns | Wrong payload after correction | Payload preserved |
| --- | ---: | ---: | ---: | ---: | ---: |
| (13,8) | 13/13 | 78/78 | 286 | 284 (99.30%) | 2 |
| (72,64) | 72/72 | 2,556/2,556 | 59,640 | 59,625 (99.975%) | 15 |

### Sampled RTL sweep for Hamming (72,64)

| Flipped bits per word | Trials | Corrected | Flagged uncorrectable | Silently miscorrected |
| --- | ---: | ---: | ---: | ---: |
| 1 | 200 | 200 | 0 | 0 |
| 2 | 200 | 0 | 200 | 0 |
| 3 | 200 | 0 | 0 | 200 |

The 200 three-bit RTL trials all produced incorrect payloads. The exhaustive model found 15 payload-preserving patterns among 59,640 possibilities. A sample of 200 can easily miss those rare cases.

### Why three-bit errors matter

SECDED guarantees single-error correction and double-error detection. In this implementation, both one and three flipped bits cause the overall parity check to fail. The decoder can therefore take its single-error correction path on a three-bit fault. The reported miscorrection percentages apply to the tested three-bit patterns, not to the probability of memory failure in service.

## FPGA implementation

| Item | Status |
| --- | --- |
| Target | RealDigital Boolean Board, Spartan-7 XC7S50CSGA324-1 |
| RTL and model verification | Simulation and model results documented above |
| Board interface | Button-to-LED simulation documented |
| Vivado | Elaboration and synthesis reported in the project documentation |
| Physical board test | Pending hardware confirmation |
| Resource usage and timing | Post-implementation measurements pending |

See the [constraints](ecc-hamming-secded-fpga/constraints/), [Vivado sources](ecc-hamming-secded-fpga/vivado/) and [design notes](ecc-hamming-secded-fpga/docs/). Verify the device and board constraints before building a bitstream.

## Next experiment

Compare unprotected SRAM with each protected configuration at equal payload capacity. Use the same FPGA, tool version and clock constraint. Report LUTs, flip-flops, BRAM blocks, read latency and worst setup slack. This separates the mathematical storage overhead from the cost of implementing protection on the FPGA.

---

**Aayush V. Attal** · Electronics and Telecommunication Engineering · Vidyalankar Institute of Technology, Mumbai
