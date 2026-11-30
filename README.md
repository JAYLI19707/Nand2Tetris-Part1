# NAND2TETRIS PART1

<a href="README.zh-CN.md"><img src="https://img.shields.io/badge/简体中文-切换-blue" alt="简体中文"></a>

This directory contains a complete implementation of **Nand2Tetris Part I (Projects 01–06)**. Starting with **NAND gates as the only primitive, it builds a Hack computer capable of running programs, implements machine-language programs, and builds an assembler that translates assembly into machine code.**

## Overview

| Project | Topic | Highlights | Language |
|---|---|---|---|
| [01](01/) | Boolean logic | Build basic gates, multiplexers, and their multi-bit and multi-way variants from NAND | HDL |
| [02](02/) | Boolean arithmetic | Half adder, full adder, 16-bit adder, incrementer, ALU | HDL |
| [03](03/) | Sequential logic | DFF-based bit/register, RAM hierarchy, program counter | HDL |
| [04](04/) | Machine language | Multiplication and screen-filling programs in Hack assembly | Hack assembly |
| [05](05/) | Computer architecture | CPU, memory map, and complete ROM + CPU + Memory computer | HDL |
| [06](06/) | Toolchain | Two-pass assembler translating `.asm` into `.hack` | Java |

```
NAND2TETRIS PART1/
├── README.md
├── 01/   Combinational logic gates (15 .hdl files)
├── 02/   Boolean arithmetic (5 .hdl files)
├── 03/   Sequential logic (8 .hdl files)
├── 04/   Hack assembly programs (Mult.asm, Fill.asm)
├── 05/   Complete computer (CPU.hdl, Memory.hdl, Computer.hdl)
└── 06/   Assembler (Assembler.java, Parser.java, Code.java)
```

> Each project directory contains two README files: `README.md` (English, default) and `README.zh-CN.md` (Chinese). Use the language button at the top of each page to switch between them.

---

## Projects: implementation and concepts

### 01 — Combinational logic

**Implementation:** NOT, AND, OR, XOR, Mux / DMux, and their 16-bit variants (Not16, And16, Or16, Mux16) and multi-way variants (Or8Way, Mux4Way16, Mux8Way16, DMux4Way, DMux8Way), all built using only NAND gates.

**Key concepts:**

- **NAND is universal:** any Boolean function can be expressed using NAND alone—the starting point for building a computer from first principles.
- Deriving circuits from truth tables to Boolean expressions (sum of products and De Morgan's laws).
- **Mux is a hardware `if`; DMux is an address decoder.** They are essential to RAM read/write selection in later projects.
- Multi-bit buses, bitwise parallel operations, and multiplexer trees.
- Declarative HDL: chip instances, internal connections, and bus slicing (for example, `out[0..7]`).

### 02 — Boolean arithmetic

**Implementation:** HalfAdder → FullAdder → Add16 (ripple-carry adder), Inc16, and a complete **ALU** (supporting 18 operations, with `zr` and `ng` output flags).

**Key concepts:**

- Binary addition and carry propagation through a chain of full adders.
- **Two's complement:** negative-number representation, subtraction by adding the two's complement, and an intuition for overflow.
- **ALU control-bit pipeline:** `zx → nx → zy → ny → f → no` successively transforms the inputs; `zr` and `ng` are derived from the output.
- Control bits as instruction fields—a design idea used by the CPU in Project 05.

### 03 — Sequential logic and memory

**Implementation:** Starting with DFFs, build Bit (one bit of storage with load), Register (16-bit), RAM8 / RAM64 / RAM512 / RAM4K / RAM16K, and a **PC program counter** with `inc`, `load`, and `reset`.

**Key concepts:**

- **Combinational vs. sequential logic:** clocks, state, and the semantics of time steps `t` and `t-1`.
- How a DFF feedback loop stores state and how the `load` enable works.
- **Mux/DMux trees for address decoding**, scaling a register bank into a large RAM hierarchically.
- PC operation priority: `reset` > `load` (jump) > `inc` (sequential execution).

### 04 — Machine language

**Implementation:** Two Hack assembly programs:

- [Mult.asm](04/Mult.asm): computes `R2 = R0 * R1` by repeated addition in a loop.
- [Fill.asm](04/Fill.asm): polls the keyboard, fills the screen when a key is pressed, and clears it when released.

**Key concepts:**

- Hack instruction set: **A-instructions** (load a constant/address) and **C-instructions** (computation, assignment, and jump combined).
- The three operands `A`, `D`, and `M`; `@` and the A register as a pointer for addressing.
- Labels and conditional jumps (`JGT` / `JEQ` / …) for branches and loops—no `for` loop or multiplication instruction, just jumps and addition.
- **Memory-mapped I/O:** `SCREEN = 16384`, `KBD = 24576`; reading and writing these memory addresses accesses the screen and keyboard.
- Low-level programming: manually managing registers, loop counters, and memory addresses.

### 05 — Computer architecture

**Implementation:** [CPU.hdl](05/CPU.hdl) (fetch–decode–execute), [Memory.hdl](05/Memory.hdl) (unified address space), and [Computer.hdl](05/Computer.hdl) (the complete system assembled from ROM32K + CPU + Memory).

**Key concepts:**

- **Stored-program architecture:** instructions are stored in ROM32K and fetched using the PC; data resides in Memory and is accessed through `addressM`. Hack uses separate address spaces for instructions and data, while one CPU fetches, decodes, and executes instructions sequentially.
- Instruction bits act directly as control signals: `instruction[15]` distinguishes A- and C-instructions; the `a` / `c` / `d` / `j` bits control the ALU, destination registers, and jumps.
- **The A register has two roles:** a general-purpose data register and a pointer to data memory.
- Memory map: `0x0000–0x3FFF` RAM16K, `0x4000–0x5FFF` Screen, `0x6000` Keyboard.
- The fetch–execute cycle, `reset`, and how the components work together under the clock.

### 06 — Assembler

**Implementation:** A Java assembler: `Parser` parses each line, `Code` encodes mnemonics into binary fields, and `Assembler` translates the source using **two passes** and a symbol table. The repository includes test programs such as Add, Max, Rect, and Pong.

**Key concepts:**

- **Two-pass assembly:** the first pass records ROM addresses for labels; the second translates instructions and resolves undefined symbols (variables).
- **Symbol table:** predefined symbols (`R0–R15`, `SP/LCL/ARG/THIS/THAT`, `SCREEN/KBD`), user labels, and variables allocated starting at `RAM[16]`.
- Instruction encoding: A-instruction = `0` + 15-bit address; C-instruction = `111` + `a` + `c1..c6` + `d1..d3` + `j1..j3`.
- Text processing: remove comments and whitespace, parse the `dest=comp;jump` fields, and look up machine-code encodings.
- The assembler is the boundary between software and hardware: its `.hack` output (16 binary digits per line) can be loaded into Project 05's ROM.

---

## Diagrams

### Build sequence: from NAND to a complete computer

```mermaid
flowchart TD
    NAND(["NAND gate (only primitive)"])

    subgraph P1["01 · Combinational logic"]
        direction LR
        G1["NOT / AND / OR / XOR"] --> G2["Mux / DMux and multi-bit/multi-way variants"]
    end

    subgraph P2["02 · Boolean arithmetic"]
        direction LR
        A1["HalfAdder → FullAdder"] --> A2["Add16 / Inc16"] --> A3["ALU<br/>zx nx zy ny f no → zr ng"]
    end

    subgraph P3["03 · Sequential logic"]
        direction LR
        M1["DFF → Bit → Register"] --> M2["RAM8 → … → RAM16K"]
        M1 --> M3["PC<br/>inc / load / reset"]
    end

    subgraph P4["04 · Machine language"]
        S1["Mult.asm · Fill.asm<br/>Hack assembly programs"]
    end

    subgraph P5["05 · Computer"]
        direction LR
        C1["CPU"] --> C3["Computer<br/>ROM32K + CPU + Memory"]
        C2["Memory<br/>RAM16K + Screen + Keyboard"] --> C3
    end

    subgraph P6["06 · Assembler"]
        direction LR
        T1[".asm source"] --> T2["Assembler.java<br/>two passes + symbol table"] --> T3[".hack machine code"]
    end

    NAND --> G1
    G2 --> A3
    G2 --> M2
    A3 --> C1
    M2 --> C2
    M3 --> C1
    S1 --> C3
    T3 -->|"load into ROM32K"| C3
    C3 --> RUN(["Runnable Hack computer"])
```

### Program execution: one CPU cycle

```mermaid
flowchart LR
    F["Fetch<br/>instruction = ROM[PC]"] --> D{"instruction[15] == 1?"}
    D -->|"No: A-instruction"| A["A = 15-bit address/constant from instruction"]
    D -->|"Yes: C-instruction"| C["Execute using a / c / d / j bits<br/>ALU operation, write D/M, jump"]
    A --> N["PC ← PC + 1<br/>(or jump / reset)"]
    C --> N
    N --> F
```

---

## Verification

The official course test scripts, Hardware Simulator, and CPU Emulator are not included in this directory; obtain them from [nand2tetris.org](https://www.nand2tetris.org/).

- **01 / 02 / 03 / 05:** Open the relevant `.hdl` files in Hardware Simulator and run the official `.tst` scripts.
- **04:** Load `Mult.asm` / `Fill.asm` in CPU Emulator (observe the screen and keyboard in the emulator when testing `Fill`).
- **06:** Requires a JDK:

  ```bash
  cd 06
  javac Assembler.java Parser.java Code.java
  java Assembler Pong.asm   # generates Pong.hack
  ```

  Load the generated `.hack` file in CPU Emulator to verify it.

> Note: `projectN.zip` files in the project directories are archives for submission to the Coursera grader; they are not required to run the projects.

---

## Sources and license

- Course: [Nand2Tetris](https://www.nand2tetris.org/) — Noam Nisan & Shimon Schocken.
- Repository structure and some course starter code are based on [pzuehlke/NAND2Tetris](https://github.com/pzuehlke/NAND2Tetris) (GPL-3.0).
- The bilingual project READMEs in this repository are original additions; see [LICENSE](LICENSE) for the license.
