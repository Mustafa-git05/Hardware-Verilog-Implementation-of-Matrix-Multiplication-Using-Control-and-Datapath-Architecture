<h1 align="center">Hardware Verilog-Based Implementation of Matrix Multiplication Using Control &amp; Datapath Architecture</h1>

<p align="center">
  <b>A 4×4 matrix multiplier in Verilog, built from an instruction unit, a control unit, a datapath and a small memory.</b><br>
  Verilog HDL | Quartus Prime 21.1 | Questa | Cyclone IV E
</p>

<p align="center">
  COE 424L - American University of Sharjah, Spring 2026
</p>

---

## What it does

The design reads two 4×4 matrices of 16-bit numbers from memory, multiplies them, and writes the result back to the same memory. One 24-bit instruction tells it where the matrices are. Raise `start`, wait for `done`, and matrix C is ready.

- **Control and datapath are separate.** The control unit decides what happens next, and the datapath does the arithmetic. Each one is its own Moore state machine.
- **One multiply-accumulate at a time.** The three loops of matrix multiplication (`i`, `j`, `k`) run in hardware, reusing a single multiplier.
- **148 clock cycles per multiplication**, from the clock edge that sees `start` to `done`. That is 2.96 µs at 50 MHz.

## Architecture

```mermaid
flowchart LR
    IN(["IR_in, start"]) --> IU["<b>Instruction unit</b><br/>stores and decodes<br/>the instruction"]
    IU -- "opp_code_flag" --> CU["<b>Control unit</b><br/>4-state FSM"]
    IU -- "BASE_A, BASE_B, BASE_C" --> DU["<b>Datapath unit</b><br/>6-state FSM, counters,<br/>multiply-accumulate"]
    CU -- "base_ld, exec_en" --> DU
    DU -- "exec_done" --> CU
    DU -- "addrA, addrB, addrC,<br/>wdataC, we" --> MEM[("<b>Memory</b><br/>64 × 16 bits")]
    MEM -- "rdataA, rdataB" --> DU
    CU --> OUT(["done"])
```

| File | Role |
|---|---|
| `matrix_mult_top.v` | Top module, connects the four units |
| `instruction_unit.v` | Stores the instruction, checks the opcode and splits out the base addresses |
| `control_unit.v` | Starts the datapath and raises `done` at the end |
| `datapath_unit.v` | Generates addresses, multiplies, accumulates and writes the results |
| `pseudo_memory.v` | 64-word memory holding A, B and C, preloaded with a test case |
| `matrix_mult_top_tb.v` | Testbench, runs one multiplication and prints the three matrices |

### Ports of the top module

| Port | Direction | Width | Description |
|---|---|---|---|
| `clk` | in | 1 | Clock, 50 MHz in the testbench |
| `reset` | in | 1 | Asynchronous reset, active high |
| `start` | in | 1 | Starts a multiplication when the opcode is valid |
| `IR_in` | in | 24 | Instruction word |
| `done` | out | 1 | High for one clock cycle when matrix C is complete |

If `start` is still high after `done`, the multiplication runs again.

## Instruction format

| Bits | 23–20 | 19–14 | 13–8 | 7–2 | 1–0 |
|---|---|---|---|---|---|
| **Field** | Opcode | Base address of A | Base address of B | Base address of C | Reserved |
| **Testbench value** | `0001` | `000000` (0) | `010000` (16) | `100000` (32) | `00` |

`0001` is the only opcode. Any other value is ignored.

Each matrix is stored row by row, so the datapath finds an element with:

```
A[i][k] = BASE_A + 4i + k
B[k][j] = BASE_B + 4k + j
C[i][j] = BASE_C + 4i + j
```

| Memory address | Contents |
|---|---|
| 0–15 | Matrix A |
| 16–31 | Matrix B |
| 32–47 | Matrix C (result) |
| 48–63 | Unused |

## State machines

**Control unit**

```mermaid
stateDiagram-v2
    direction LR
    [*] --> T0_IDLE
    T0_IDLE --> T1_LOAD: start and opp_code_flag
    T1_LOAD --> T2_EXEC
    T2_EXEC --> T2_EXEC: exec_done = 0
    T2_EXEC --> T3_DONE: exec_done = 1
    T3_DONE --> T0_IDLE
```

**Datapath unit**

```mermaid
stateDiagram-v2
    direction LR
    [*] --> PREP
    PREP --> LOAD: base_ld
    LOAD --> SET: exec_en
    SET --> ACC
    ACC --> SET: k < 3
    ACC --> WRITE: k = 3
    WRITE --> SET: more elements
    WRITE --> DONE: i = 3 and j = 3
    DONE --> PREP
```

| State | What happens |
|---|---|
| `PREP` | Clears the counters and the sum |
| `LOAD` | Stores the three base addresses |
| `SET` | Sends the addresses of `A[i][k]` and `B[k][j]` to memory |
| `ACC` | Adds `A[i][k] × B[k][j]` to the sum |
| `WRITE` | Writes the sum to `C[i][j]` and moves to the next element |
| `DONE` | Tells the control unit that the matrix is finished |

Each element of C needs four `SET` + `ACC` pairs and one `WRITE`, which is 9 cycles. All 16 elements take 16 × 9 = 144 cycles, and loading and finishing add 4 more.

## Simulation results

<p align="center">
  <img src="docs/images/waveform.svg" width="900" alt="Waveform of the first matrix element being computed, and of the end of the run where done goes high at 3010 ns">
</p>

The memory file contains two test cases, and both give the expected result:

<table>
<tr><th>Test case 1: B is the identity matrix</th><th>Test case 2: general matrices</th></tr>
<tr><td>

```
MATRIX A
    1     2     3     4
    5     6     7     8
    9    10    11    12
   13    14    15    16

MATRIX B
    1     0     0     0
    0     1     0     0
    0     0     1     0
    0     0     0     1

MATRIX C
    1     2     3     4
    5     6     7     8
    9    10    11    12
   13    14    15    16
```

</td><td>

```
MATRIX A
    2     1     3     4
    0     1     2     1
    1     0     1     0
    3     2     1     1

MATRIX B
    1     2     0     1
    0     1     3     2
    2     0     1     0
    1     1     0     2

MATRIX C
   12     9     6    12
    5     2     5     4
    3     2     1     1
    6     9     7     9
```

</td></tr>
</table>

## Running it

**In Quartus**

1. Install Quartus Prime Lite with Questa - Intel FPGA Edition. The project was made in version 21.1.
2. Open the `.qpf` file. The device, top module and testbench are already set.
3. Run **Processing → Start → Start Analysis & Synthesis**.
4. Run **Tools → Run Simulation Tool → RTL Simulation**. The matrices are printed in the Questa transcript.

**From a terminal**, with Questa on your PATH:

```
vlib work
vlog control_unit.v datapath_unit.v instruction_unit.v matrix_mult_top.v matrix_mult_top_tb.v pseudo_memory.v
vsim -c matrix_mult_top_tb -do "run -all; quit -f"
```

**To try other matrices**, edit the `initial` block in `pseudo_memory.v`. The second test case is already there, commented out.

## Limitations

- Results keep the lower 16 bits of each sum, so elements above 65,535 wrap around.
- Numbers are unsigned.
- The size is fixed at 4×4, and matrix multiplication is the only operation.
- `done` is the only output, so nothing outside the chip can read matrix C. Quartus therefore removes the memory and the multiplier during synthesis. Running it on a board would need a port to read the results.
