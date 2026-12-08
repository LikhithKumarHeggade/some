<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1d16,50:1f4d38,100:8ee6b0&height=200&section=header&text=MIPS-32&fontSize=70&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Beyond%20Instructions&descAlignY=60" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=2200&pause=700&color=8EE6B0&center=true&vCenter=true&width=650&lines=FETCH+%E2%86%92+DECODE+%E2%86%92+EXECUTE;BUILDING+A+PROCESSOR+IN+VERILOG;EVERY+SIGNAL+HAS+A+PURPOSE."/>

<br/>

<img src="https://img.shields.io/badge/ARCHITECTURE-32_BIT-1F4D38?style=for-the-badge"/>
<img src="https://img.shields.io/badge/HDL-VERILOG-2F7D5B?style=for-the-badge"/>
<img src="https://img.shields.io/badge/STATUS-IN_DEVELOPMENT-F2C879?style=for-the-badge"/>

<br/><br/>

<img src="assets/mips32-core.svg" width="100%" alt="MIPS-32 instruction moving through fetch, decode, execute, memory and write back"/>

[Project](#-the-project) &nbsp;|&nbsp; [Architecture](#-architecture) &nbsp;|&nbsp; [Instructions](#-instruction-set) &nbsp;|&nbsp; [Roadmap](#-roadmap)

</div>

---

## ⚡ The Project

A 32-bit MIPS processor design in **Verilog HDL**, built to understand how instructions are fetched, decoded and executed in hardware: datapaths, control logic and memory operations, with architectural enhancements added step by step.

## 🧠 Architecture

```mermaid
flowchart LR
    subgraph IF [Fetch]
        PC[Program Counter] --> IM[Instruction Memory]
    end
    subgraph ID [Decode]
        CU[Control Unit]
        RF[Register File]
    end
    subgraph EX [Execute]
        ALU[ALU]
    end
    subgraph MEM [Memory]
        DM[Data Memory]
    end
    IM --> CU
    IM --> RF
    CU --> ALU
    RF --> ALU
    ALU --> DM
    DM -- write back --> RF
    ALU -- branch target --> PC
```

## 🧩 Instruction Set

| Category | Instructions |
|:---|:---|
| Arithmetic | `ADD` `SUB` |
| Logical | `AND` `OR` |
| Memory | `LW` `SW` |
| Control | `BEQ` `J` |

*To be documented against the verified RTL.*

<details>
<summary><b>🔬 How instruction formats are laid out</b></summary>

```text
         31     26 25   21 20   16 15   11 10    6 5      0
R-type  | opcode  |  rs   |  rt   |  rd   | shamt | funct  |
I-type  | opcode  |  rs   |  rt   |         immediate      |
J-type  | opcode  |               address                  |
```

</details>

## 🚀 Pipeline Vision

```text
CYCLE    1     2     3     4     5     6     7
I1      IF    ID    EX    MEM   WB
I2            IF    ID    EX    MEM   WB
I3                  IF    ID    EX    MEM   WB
```

*Pipelining is a planned extension.*

## 🛠 Toolchain

**Verilog HDL** for design, **Icarus Verilog** for simulation, **GTKWave** for waveforms, **Python** for the assembler and analysis, and **Git** for version control.

## 🗺 Roadmap

**Phase 1: Core**
- [ ] ALU
- [ ] Register file
- [ ] Instruction decoder
- [ ] Control unit
- [ ] Single-cycle processor
- [ ] Functional verification

**Phase 2: Pipeline**
- [ ] Five-stage pipeline
- [ ] Hazard detection
- [ ] Data forwarding

**Phase 3: Extensions**
- [ ] Custom MAC instruction
- [ ] Hardware performance counters
- [ ] Python-based assembler

---

<div align="center">

**UNDERSTAND THE LOGIC. ENGINEER THE ARCHITECTURE.**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1d16,40:1f4d38,100:8ee6b0&height=120&section=footer" width="100%"/>

</div>
