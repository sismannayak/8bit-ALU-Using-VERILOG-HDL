# 8-bit Arithmetic Logic Unit (ALU) using Verilog HDL

## Project overview

This project implements an 8-bit combinational Arithmetic Logic Unit (ALU) using Verilog HDL. The ALU accepts two 8-bit inputs (`A` and `B`), a 3-bit operation selector (`sel`), and produces an 8-bit result (`R`) along with four status flags: Carry (`C`), Zero (`Z`), Overflow (`V`), and Negative (`N`).

The design uses a combinational `always @(*)` block and a `case` statement to select the operation.

## Supported operations

| `sel` | Operation | Description |
|:---:|---|---|
| `000` | Addition | `R = A + B`; `C` receives the carry-out |
| `001` | Subtraction | `R = A - B`; `C` receives the high bit of the 9-bit subtraction result |
| `010` | AND | Bitwise AND of `A` and `B` |
| `011` | OR | Bitwise OR of `A` and `B` |
| `100` | XOR | Bitwise XOR of `A` and `B` |
| `101` | NOT | Bitwise complement of `A` |
| `110` | Left shift | Logical left shift of `A` by one bit |
| `111` | Right shift | Logical right shift of `A` by one bit |

## Status flags

- **Carry (`C`)**: For addition, this is the carry-out bit. For subtraction, the RTL assigns the most significant bit of the 9-bit result to `C`; interpret it according to the exact unsigned arithmetic convention used by this code.
- **Zero (`Z`)**: Set to `1` when `R` is `8'b00000000`; otherwise `0`.
- **Overflow (`V`)**: Indicates signed 8-bit overflow for the addition and subtraction operations. It is set to `0` for the logical and shift operations.
- **Negative (`N`)**: Copies the most significant bit of the result (`R[7]`). This is the sign bit when interpreting the result as a signed two's-complement number.

## Repository files

- `alu_8bit.v` — RTL source for the 8-bit ALU.
- `alu_8bit_tb.v` — Testbench that applies input combinations and displays results in the simulator console.
- `README.md` — Project description and usage instructions.

## Testbench and observed simulation cases

The supplied testbench applies these arithmetic test cases:

| A | B | `sel` | Operation | Expected 8-bit result |
|---:|---:|:---:|---|---:|
| 20 | 10 | `000` | Addition | 30 |
| 200 | 100 | `000` | Addition | 44 (with carry-out) |
| 50 | 50 | `001` | Subtraction | 0 |
| 5 | 10 | `001` | Subtraction | 251 (8-bit wraparound) |

The testbench also applies AND, OR, and XOR input vectors (`A = 12`, `B = 5`), but the current testbench does not print those three results or check them with assertions.

The provided simulation screenshot shows these displayed cases:
- `20 + 10 = 30`
- `200 + 100 = 44`, with `C = 1`
- `50 - 50 = 0`, with `Z = 1`
- `5 - 10 = 251` in 8-bit unsigned representation
- `100 + 50 = 150`, with `V = 1` and `N = 1`

The last `100 + 50` case appears in the supplied simulator output; it is not present in the uploaded testbench source shown here. Make sure the testbench you run matches the screenshot you publish.

## Running the project in Xilinx Vivado

1. Open **Vivado** and create a new RTL project.
2. Add `alu_8bit.v` under **Design Sources**.
3. Add `alu_8bit_tb.v` under **Simulation Sources**.
4. Set `alu_8bit_tb` as the simulation top module.
5. Select **Run Simulation → Run Behavioral Simulation**.
6. Inspect the simulator console for the `$display` output and the waveform for signal changes.

## Notes and current limitations

- The design is combinational; it does not use a clock.
- The current testbench is a basic directed testbench, not a complete verification suite.
- The testbench has a `$display` before the inputs are initialized, so the first line may show unknown (`X`) values.
- The RTL source does not declare an explicit `` `timescale `` directive. The simulator may therefore report a time-unit/time-precision warning. The testbench declares `` `timescale 1ns/1ps ``.
- The current testbench stops with `$stop`; the simulator may pause at the end rather than terminate automatically.
- The current testbench does not explicitly test NOT, left shift, right shift, or the status flags across all relevant corner cases.

## Suggested next improvements

- Add a display and self-checking assertion for every ALU operation.
- Add test vectors for NOT, left shift, and right shift.
- Test overflow boundaries, carry-out, subtraction underflow, zero results, and negative results.
- Initialize all inputs before the first `$display`.
- Add an explicit time-unit declaration to the RTL source to remove the simulator warning.
- Document the intended carry/borrow convention for subtraction and verify it against the required specification.

## Project status

This README describes the uploaded RTL and testbench files and the supplied simulation output. Update it as you make further changes and run additional tests. Only describe design, verification, and tool usage as completed work if you have personally performed and checked those steps.
