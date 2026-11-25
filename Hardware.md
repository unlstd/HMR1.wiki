# HMR1 CPU Architecture Reference

**Document Type:** Hardware Architecture Reference  
**Architecture:** HMR1  
**Revision:** 0.5  
**Author:** Unlstd  
**Status:** Draft

---

# 1. Introduction

## 1.1. Overview

HMR1 is a custom-built 16-bit computer architecture based on discrete logic integrated circuits and dedicated hardware modules.

The CPU uses a non-pipelined architecture and operates at a clock frequency of 4 MHz. Its internal data width is 16 bits, and its physical memory addressing system provides a 20-bit address space.

The CPU consists of multiple independent hardware modules connected through shared buses and controlled by a microcode-based Control Unit.

The Control Unit uses four AT28C64B EEPROM chips to generate control signals. These signals are distributed through decoders located on the mainboard, allowing the microcode to control individual CPU components.

## 1.2. Main Specifications

| Specification | Value |
|---|---|
| Data width | 16 bits |
| Physical address width | 20 bits |
| Addressing model | Word-addressed |
| Clock frequency | 4 MHz |
| General-purpose registers | 8 × 16-bit |
| Control Unit | Microcode-based |
| Microcode storage | 4 × AT28C64B EEPROM |
| Interrupt inputs | 8 |
| Pipeline | None |

## 1.3. Main Components

The CPU is composed of the following components:

1. [Program Counter (PC)](#42-program-counter-pc)
2. [Heap Pointer (HP)](#43-heap-pointer-hp)
3. [Stack Pointer (SP)](#44-stack-pointer-sp)
4. [Memory Address Register (MAR)](#45-memory-address-register-mar)
5. [Memory Controller (MC)](#5-memory-controller-mc)
6. [Interrupt Controller (IC)](#9-interrupt-controller-ic)
7. [Memory Data Register (MDR)](#46-memory-data-register-mdr)
8. [Instruction Register (IR)](#8-instruction-register-ir)
9. [Control Unit (CU)](#11-control-unit-cu)
10. [Control Logic (CL)](#10-control-logic-cl)
11. [Arithmetic Logic Unit (ALU)](#6-arithmetic-logic-unit-alu)
12. [Flag Register (FR)](#7-flag-register-fr)
13. [General-Purpose Registers (GPR)](#41-general-purpose-registers-gpr)
14. [External Device Port (EXDP)](#15-external-device-port-exdp)

Some components are physically divided into multiple PCBs to simplify construction and reduce individual board dimensions.

---

# 2. Signal Naming Convention

HMR1 uses a consistent signal naming convention.

Signals are generally named using the following pattern:

`[COMPONENT]_[BUS]_[OPERATION]`

Examples:

- `PC_DATA_OUT`
- `PC_DATA_IN`
- `PC_ADDR_OUT`

A `#` prefix indicates an active-low signal.

For example:

- `#PC_DATA_IN` is asserted when its electrical level is LOW.
- `#RESET` is asserted when its electrical level is LOW.

Unless otherwise specified, signals without the `#` prefix are active-high.

---

# 3. Bus Architecture

## 3.1. Data Bus

The data bus is 16 bits wide and is used to transfer data between CPU components.

Components connected to the data bus include:

- GPR
- MDR
- IR
- FR
- ALU
- Memory Controller
- PC
- HP
- SP

The mainboard contains decoders that determine which component may read from or write to the data bus.

Only the intended source should drive the data bus during a transfer.

## 3.2. Address Bus

The address bus provides the 16-bit address portion used by the Memory Controller.

The MAR supplies its current 16-bit value directly to the Memory Controller.

The complete physical address consists of the 16-bit MAR value and a 4-bit BANK value.

## 3.3. Physical Address

The physical address is constructed as follows:

`PHYSICAL_ADDRESS = BANK[3:0] + MAR[15:0]`

This provides a 20-bit physical address.

The address space is divided into four regions according to the BANK register.

| BANK | Device |
|---|---|
| `0000` | ROM (EEPROM) |
| `0001`–`1110` | RAM |
| `1111` | MMIO |

The system uses word addressing. One address identifies one 16-bit word.

---

# 4. Registers

## 4.1. General-Purpose Registers (GPR)

HMR1 contains eight 16-bit general-purpose registers.

The registers are used for temporary data storage and instruction execution.

The GPR module has two control signals:

| Signal | Function |
|---|---|
| `#GPR_DATA_OUT` | Places the selected register's contents onto the data bus. |
| `#GPR_DATA_IN` | Loads data from the data bus into the selected register. |

Register selection is handled by dedicated decoders on the mainboard.

The GPR module provides the standard 16-bit connection to the data bus.

## 4.2. Program Counter (PC)

The Program Counter is a 16-bit register containing the address of the next instruction to be executed.

### Signals

| Signal | Function |
|---|---|
| `#RESET` | Asynchronously resets the PC to `0x0000`. While LOW, the PC remains reset. |
| `#PC_COUNT_EN` | Enables counting when LOW. |
| `#PC_DATA_IN` | Loads data from the data bus. |
| `#PC_DATA_OUT` | Places the PC value onto the data bus. |
| `#PC_ADDR_OUT` | Places the PC value onto the address bus. |

At the end of every instruction, the Control Unit asserts `#PC_COUNT_EN`, causing the PC to increment by exactly one.

Because HMR1 uses word addressing, this advances the PC by one 16-bit word.

## 4.3. Heap Pointer (HP)

The Heap Pointer is a 16-bit register containing the address of the last occupied heap element.

The heap grows toward higher addresses.

### Signals

| Signal | Function |
|---|---|
| `#HP_COUNT_EN` | Enables counting when LOW. |
| `HP_COUNT_DIR` | Selects the counting direction. |
| `#HP_DATA_IN` | Loads data from the data bus. |
| `#HP_DATA_OUT` | Places the HP value onto the data bus. |
| `#HP_ADDR_OUT` | Places the HP value onto the address bus. |

The direction signal supports:

- `U` – increment.
- `#D` – decrement.

## 4.4. Stack Pointer (SP)

The Stack Pointer is a 16-bit register containing the address of the last occupied stack element.

The stack grows toward lower addresses.

### Signals

| Signal | Function |
|---|---|
| `#SP_COUNT_EN` | Enables counting when LOW. |
| `SP_COUNT_DIR` | Selects the counting direction. |
| `#SP_DATA_IN` | Loads data from the data bus. |
| `#SP_DATA_OUT` | Places the SP value onto the data bus. |
| `#SP_ADDR_OUT` | Places the SP value onto the address bus. |

The direction signal supports:

- `U` – increment.
- `#D` – decrement.

HP and SP use opposite growth directions.

Both pointers identify the last occupied element.

## 4.5. Memory Address Register (MAR)

The MAR is a 16-bit register that supplies the address portion of the physical memory address to the Memory Controller.

Unlike a conventional register connected only to the data bus, MAR can load data from either the data bus or the address bus.

Its current contents are continuously available to the Memory Controller through a dedicated connection.

### Signals

| Signal | Function |
|---|---|
| `#MAR_IN` | Enables loading when LOW. |
| `MAR_GATE` | Selects the input bus. |

`MAR_GATE` selection:

| Value | Input |
|---|---|
| `0` | Data bus |
| `1` | Address bus |

When `#MAR_IN` is HIGH, MAR does not load data from either bus.

When `#MAR_IN` is LOW, MAR loads data from the bus selected by `MAR_GATE`.

## 4.6. Memory Data Register (MDR)

MDR is a 16-bit register with an interface equivalent to the GPR interface.

Its control signals follow the same naming convention, using the MDR prefix.

| Signal | Function |
|---|---|
| `#MDR_DATA_OUT` | Places MDR contents onto the data bus. |
| `#MDR_DATA_IN` | Loads data from the data bus into MDR. |

MDR is used as temporary storage during instruction execution.

Its role is not restricted exclusively to buffering memory transfers.

---

# 5. Memory Controller (MC)

## 5.1. Overview

The Memory Controller manages access to ROM, RAM and MMIO devices.

It combines the 16-bit address supplied by MAR with its internal 4-bit BANK register to construct the complete 20-bit physical address.

The BANK register is physically located inside the Memory Controller.

It is not a separate register on the MAR PCB.

## 5.2. Signals

| Signal | Function |
|---|---|
| `#RESET` | Resets the Memory Controller. |
| `#BANK_DATA_OUT` | Places the BANK register value onto the data bus. |
| `#BANK_DATA_IN` | Loads the BANK register from the data bus. |
| `#MEMORY_DATA_OUT` | Transfers data from the selected memory device onto the data bus. |
| `#MEMORY_DATA_IN` | Transfers data from the data bus to the selected memory device. |

All signals with the `#` prefix are active-low.

## 5.3. Memory Map

| BANK | Address range | Memory type |
|---|---|---|
| `0000` | `0x00000`–`0x0FFFF` | ROM |
| `0001` | `0x10000`–`0x1FFFF` | RAM |
| `0010` | `0x20000`–`0x2FFFF` | RAM |
| `0011` | `0x30000`–`0x3FFFF` | RAM |
| `0100` | `0x40000`–`0x4FFFF` | RAM |
| `0101` | `0x50000`–`0x5FFFF` | RAM |
| `0110` | `0x60000`–`0x6FFFF` | RAM |
| `0111` | `0x70000`–`0x7FFFF` | RAM |
| `1000` | `0x80000`–`0x8FFFF` | RAM |
| `1001` | `0x90000`–`0x9FFFF` | RAM |
| `1010` | `0xA0000`–`0xAFFFF` | RAM |
| `1011` | `0xB0000`–`0xBFFFF` | RAM |
| `1100` | `0xC0000`–`0xCFFFF` | RAM |
| `1101` | `0xD0000`–`0xDFFFF` | RAM |
| `1110` | `0xE0000`–`0xEFFFF` | RAM |
| `1111` | `0xF0000`–`0xFFFFF` | MMIO |

Each bank contains 65,536 addressable 16-bit words.

---

# 6. Arithmetic Logic Unit (ALU)

## 6.1. Physical Organization

The ALU is divided into four physical PCBs to keep individual board dimensions manageable.

The modules are:

1. `ALU_ARITHMETIC_MODULE`
2. `ALU_REGISTER_MODULE`
3. `ALU_LOGIC1_MODULE`
4. `ALU_LOGIC2_MODULE`

### ALU_REGISTER_MODULE

Handles loading operands into the internal A and B registers.

### ALU_ARITHMETIC_MODULE

Performs arithmetic operations on the values stored in the A and B registers.

### ALU_LOGIC1_MODULE and ALU_LOGIC2_MODULE

Together implement the logical operations.

The logic circuitry is divided into two PCBs to reduce physical board size.

## 6.2. Control Signals

| Signal | Function |
|---|---|
| `ALU_MODE0–2` | Selects the ALU operation. |
| `ALU_CARRY_SEL0–1` | Selects the carry-in source. |
| `ALU_INV_B` | Inverts the contents of the B register. |
| `#ALU_B_IN` | Loads the B register from the data bus. |
| `#ALU_A_IN` | Loads the A register from the data bus. |
| `FR_CARRY_IN` | External carry-in input connected to FR. |

## 6.3. ALU Operation Selection

The operation is selected using `ALU_MODE0–2`.

| ALU_MODE | Operation |
|---|---|
| `000` | ADD / SUB |
| `001` | XOR |
| `010` | AND |
| `011` | OR |
| `100` | NOT(A) |
| `101` | SHR(A) |
| `110` | SHL(A) |
| `111` | Unspecified / reserved |

The ADD/SUB operation depends on the carry configuration and `ALU_INV_B`.

`ALU_INV_B` inverts the contents of the B register and is used as part of the two's complement subtraction mechanism.

## 6.4. Carry-In Selection

`ALU_CARRY_SEL0–1` select the source of the arithmetic carry-in.

| CARRY_SEL | Source |
|---|---|
| `00` | Constant 0 (GND) |
| `01` | Constant 1 (5V) |
| `10` | External `FR_CARRY_IN` |
| `11` | GND |

The `11` configuration also results in GND, but normal operation uses `00` for a constant zero.

The external carry input is connected to the Carry flag output of FR.

## 6.5. ALU Flag Outputs

The ALU provides four flag outputs to the mainboard:

| Signal | Flag |
|---|---|
| `ALU_FR_ZERO` | Zero |
| `ALU_FR_CARRY` | Carry |
| `ALU_FR_OV` | Overflow |
| `ALU_FR_SIGN` | Sign |

These outputs are connected to the Flag Register input-selection circuitry.

---

# 7. Flag Register (FR)

## 7.1. Overview

FR is a 4-bit register containing the CPU status flags.

It is connected to the data bus and can receive flag values from either the ALU or the data bus.

## 7.2. Data Bus Mapping

The four lowest data bus lines are connected to the FR input pins.

| Data bus bit | FR input |
|---|---|
| D0 | `FR_DATA_C` |
| D1 | `FR_DATA_Z` |
| D2 | `FR_DATA_S` |
| D3 | `FR_DATA_OV` |

The flag bit layout is therefore:

| FR bit | Flag |
|---|---|
| Bit 0 | Carry |
| Bit 1 | Zero |
| Bit 2 | Sign |
| Bit 3 | Overflow |

## 7.3. Control Signals

| Signal | Function |
|---|---|
| `#FR_DATA_OUT` | Places the FR value onto the data bus. |
| `#FR_IN` | Loads FR from the selected input source. |
| `FR_SEL_SRC` | Selects the input source. |

`FR_SEL_SRC` selection:

| Value | Source |
|---|---|
| `0` | ALU flag outputs |
| `1` | Data bus |

When `#FR_IN` is asserted, FR loads data from the source selected by `FR_SEL_SRC`.

## 7.4. Flag Outputs

FR exposes four individual flag outputs:

| Signal | Flag |
|---|---|
| `FR_C_OUT` | Carry |
| `FR_Z_OUT` | Zero |
| `FR_S_OUT` | Sign |
| `FR_OV_OUT` | Overflow |

These signals are connected to the mainboard and Control Logic.

`FR_C_OUT` is also connected directly to the ALU's `FR_CARRY_IN` input.

---

# 8. Instruction Register (IR)

## 8.1. Overview

The Instruction Register is structurally equivalent to a GPR.

Its primary difference is that its stored value is exposed to the mainboard and Control Unit through dedicated output pins rather than a standard D0–D15 interface.

The IR is 16 bits wide.

## 8.2. Instruction Fields

The following table lists the IR fields from least significant to most significant bit.

| Bits | Width | Name | Function |
|---|---:|---|---|
| 0 | 1 | `BIT0` | Unused |
| 1–3 | 3 | `JCC0–2` | Conditional jump selector |
| 4–6 | 3 | `RS20–RS22` | Second source register selector |
| 7–9 | 3 | `RS/RD0–2` | Shared source/destination register selector |
| 10–15 | 6 | `OP0–OP5` | Operation code |

The `BIT0` pin is not used.

## 8.3. Register Selection

Register selection is handled by three decoders on the mainboard.

### SRC2_OUT

The `RS20–RS22` pins connect to a decoder named `SRC2_OUT`.

The decoder selects one of the eight GPRs and activates its `#GPR_DATA_OUT` signal.

### DST_IN

The `RS/RD0–2` pins connect to a decoder named `DST_IN`.

The decoder selects the destination GPR and activates its `#GPR_DATA_IN` signal.

### SRC1_OUT

The same `RS/RD0–2` pins also connect to a second decoder named `SRC1_OUT`.

This decoder selects a source GPR and activates its `#GPR_DATA_OUT` signal.

### Shared GPR Control

Both `DST_IN` and `SRC1_OUT` can affect signals associated with the same GPR.

Their outputs are combined using NAND gates to manage the shared register-control connections.

Each decoder has a Chip Select input connected to the Control Unit.

The corresponding signals are:

- `REG_DST_IN`
- `REG_SRC1_OUT`
- `REG_SRC2_OUT`

These signals are generated by the register-selection circuitry and connected to the CU.

---

# 9. Interrupt Controller (IC)

## 9.1. Overview

The Interrupt Controller manages eight interrupt request inputs.

It consists of eight internal SR latches, a hierarchical priority encoder, a decoder and a tri-state buffer.

## 9.2. Interrupt Inputs

The controller provides eight interrupt inputs:

`IRQ_IN0–IRQ_IN7`

Each input is connected to the corresponding SET input of one internal SR latch.

The interrupt inputs are also connected to the EXDP connectors, allowing expansion cards to request CPU interrupts.

## 9.3. Interrupt Request Signal

The output of every SR latch is connected to a hierarchical priority encoder.

If at least one interrupt latch is set, the encoder asserts the `IRQ` output.

`IRQ` informs the Control Unit that an interrupt request is pending.

The exact priority ordering of simultaneous requests is implementation-specific and is not defined in this document.

## 9.4. Interrupt Number Output

The priority encoder provides a binary-encoded interrupt number.

Its outputs are connected to:

1. A decoder named `CLEAR_IRQ`.
2. A tri-state buffer controlled by `#IC_DATA_OUT`.

When `#IC_DATA_OUT` is asserted, the tri-state buffer places the encoded interrupt number onto the data bus.

For example:

| Interrupt latch | Binary value |
|---|---|
| IRQ 0 | `000` |
| IRQ 1 | `001` |
| IRQ 2 | `010` |
| IRQ 3 | `011` |
| IRQ 4 | `100` |
| IRQ 5 | `101` |
| IRQ 6 | `110` |
| IRQ 7 | `111` |

## 9.5. Clearing Interrupt Requests

The `CLEAR_IRQ` decoder has its outputs connected to the RESET inputs of the eight interrupt latches.

When enabled, it selects and clears the corresponding interrupt latch.

The decoder is used after an interrupt has been handled.

The decoder and tri-state buffer have separate Chip Enable inputs.

The Control Unit controls the interrupt output and clearing mechanism through:

- `#IC_DATA_OUT`
- `IRQ_CLEAR` (connected to the `CLEAR_IRQ` decoder)

---

# 10. Control Logic (CL)

## 10.1. Overview

Control Logic is a separate circuit located on the same PCB as the Control Unit.

It functions as a selector for conditional jump operations.

It does not execute instructions or generate the main CPU control sequences.

Its purpose is to evaluate the condition selected by the instruction and provide the result to the CU.

## 10.2. Inputs

CL receives:

- `JCC0–JCC2` from the Instruction Register.
- `FR_Z_OUT`
- `FR_C_OUT`
- `FR_S_OUT`
- `FR_OV_OUT`

Each flag is available in both its normal and inverted form.

## 10.3. Condition Selection

The `JCC0–JCC2` value selects one of eight conditions.

| JCC value | Selected condition |
|---|---|
| `000` | `FLAG_Z` |
| `001` | `NOT(FLAG_Z)` |
| `010` | `FLAG_C` |
| `011` | `NOT(FLAG_C)` |
| `100` | `FLAG_S` |
| `101` | `NOT(FLAG_S)` |
| `110` | `FLAG_OV` |
| `111` | `NOT(FLAG_OV)` |

The selected condition is available at the `JUMP_TAKEN` output.

## 10.4. Example

Consider a conditional jump that should execute when the Zero flag is clear.

The instruction selects:

`JCC = 001`

This corresponds to:

`NOT(FLAG_Z)`

Therefore:

- If `FLAG_Z = 1`, `JUMP_TAKEN = 0`.
- If `FLAG_Z = 0`, `JUMP_TAKEN = 1`.

The resulting `JUMP_TAKEN` signal is connected to the Control Unit and participates in microcode address generation.

---

# 11. Control Unit (CU)

## 11.1. Overview

The Control Unit is responsible for generating the control signals required to execute CPU instructions.

It uses four AT28C64B EEPROM chips connected in parallel.

Each EEPROM provides an 8-bit output, resulting in a combined 32-bit microinstruction.

The CU also contains:

- A microstep counter.
- A Supervisor latch.
- A CPU mode latch.
- Address-generation circuitry.
- Connections to Control Logic and the Interrupt Controller.

The Control Unit uses the current instruction, microstep counter, CPU operating state and conditional jump result to select the appropriate microinstruction.

## 11.2. Microcode Address

The EEPROM address is 13 bits wide.

The address bits are arranged from least significant to most significant as follows:

| Address bit | Source |
|---|---|
| A0 | `JUMP_TAKEN` |
| A1 | Supervisor latch output |
| A2 | `INTERRUPT_ACTIVE` |
| A3 | `Q0` |
| A4 | `Q1` |
| A5 | `Q2` |
| A6 | `Q3` |
| A7 | `OP0` |
| A8 | `OP1` |
| A9 | `OP2` |
| A10 | `OP3` |
| A11 | `OP4` |
| A12 | `OP5` |

The address is therefore constructed from:

- 1 conditional jump bit.
- 1 Supervisor state bit.
- 1 interrupt state bit.
- 4 microstep counter bits.
- 6 operation code bits.

Total:

`1 + 1 + 1 + 4 + 6 = 13 bits`

The AT28C64B has an 8K × 8 organization, providing exactly 13 address bits.

Four EEPROMs operate in parallel to provide the 32-bit microinstruction output.

## 11.3. Microstep Counter

The CU contains a microstep counter with four output bits:

`Q0–Q3`

The counter determines the current microstep of instruction execution.

It has two reset signals:

| Signal | Function |
|---|---|
| `#RESET` | Resets the counter unconditionally. |
| `#END_INSTRUCTION` | Resets the counter on a clock edge. |

Both signals reset the counter to zero.

The difference is that `#RESET` performs the reset independently of normal instruction timing, while `#END_INSTRUCTION` is synchronized to a clock edge.

The CU uses `#END_INSTRUCTION` to reset the microstep counter before the next instruction begins.

## 11.4. Supervisor Latch

The Supervisor latch stores the CPU's Supervisor privilege state.

Its output is connected to the microcode address input.

The latch is controlled by:

- `SET_SUPERVISOR`
- `QUIT_SUPERVISOR`
- `#RESET`

`SET_SUPERVISOR` is connected to the latch SET input through an OR gate.

The other input of this OR gate is:

`NOT(#RESET)`

This produces an active-high reset-derived signal.

As a result, the Supervisor latch is set during system reset and can also be set by the Control Unit during normal operation.

`QUIT_SUPERVISOR` is connected to the latch RESET input, allowing the Control Unit to leave Supervisor mode.

The Supervisor latch therefore allows the microcode to distinguish between privileged and non-privileged execution states.

## 11.5. CPU Mode Latch

The second latch is named `CPU_MODE_LATCH`.

It distinguishes between the boot process and normal CPU operation.

| Latch value | CPU mode |
|---|---|
| `0` | `BOOT` |
| `1` | `NORMAL_OPERATION` |

Its inputs are:

- SET: `SET_NORMAL_OPERATION`
- RESET: `NOT(#RESET)`

During system reset, the latch is reset to zero, selecting BOOT mode.

The Control Unit can set the latch using `SET_NORMAL_OPERATION`, switching the CPU into NORMAL_OPERATION.

## 11.6. Interrupt Qualification

The output of `CPU_MODE_LATCH` is connected to an AND gate.

The other input is the interrupt qualification condition:

`IRQ AND NOT(#END_INSTRUCTION)`

The output of the AND gate is:

`INTERRUPT_ACTIVE`

Its logical expression is:

`INTERRUPT_ACTIVE = CPU_MODE_LATCH AND IRQ AND NOT(#END_INSTRUCTION)`

This means that an interrupt is considered active only when:

1. The CPU is in `NORMAL_OPERATION`.
2. An interrupt request is pending.
3. The instruction-ending signal is asserted.

The purpose is to accept interrupts at instruction boundaries rather than during the execution of an instruction.

It also prevents interrupt processing during the initial BOOT state.

`INTERRUPT_ACTIVE` is one of the EEPROM address bits, allowing the microcode to select an interrupt-handling sequence.

---

# 12. Control Unit Microinstruction Outputs

## 12.1. Output Organization

The four EEPROMs provide 32 output bits.

The following table lists the outputs from least significant to most significant bit.

Two previously unnamed outputs are given descriptive names in this document:

- `SET_SUPERVISOR`
- `SET_NORMAL_OPERATION`

These names replace the temporary identifiers `SYGNALBEZNAZWY1` and `SYGNALBEZNAZWY2`.

## 12.2. Complete Output Mapping

| Bit | Signal | Function |
|---:|---|---|
| 0 | `SET_SUPERVISOR` | Sets the Supervisor latch. |
| 1 | `SET_NORMAL_OPERATION` | Sets `CPU_MODE_LATCH` to NORMAL_OPERATION. |
| 2 | `#FR_IN` | Loads the Flag Register from the selected source. |
| 3 | `FR_SEL_SRC` | Selects the FR input source. |
| 4 | `ALU_MODE0` | ALU operation selection bit 0. |
| 5 | `ALU_MODE1` | ALU operation selection bit 1. |
| 6 | `ALU_MODE2` | ALU operation selection bit 2. |
| 7 | `ALU_CARRY_SEL0` | Carry source selection bit 0. |
| 8 | `ALU_CARRY_SEL1` | Carry source selection bit 1. |
| 9 | `ALU_INV_B` | Inverts the B register contents. |
| 10 | `#ALU_B_IN` | Loads the ALU B register. |
| 11 | `#ALU_A_IN` | Loads the ALU A register. |
| 12 | `DATA_OUT1_0` | Decoder `#_DATA_OUT1` address bit 0. |
| 13 | `DATA_OUT1_1` | Decoder `#_DATA_OUT1` address bit 1. |
| 14 | `DATA_OUT_SRC` | Selects between the two data-output decoders. |
| 15 | `DATA_IN0` | Decoder `#_DATA_IN` address bit 0. |
| 16 | `DATA_IN1` | Decoder `#_DATA_IN` address bit 1. |
| 17 | `DATA_IN2` | Decoder `#_DATA_IN` address bit 2. |
| 18 | `#DATA_IN_EN` | Enables or disables the data-input decoder. |
| 19 | `DATA_OUT2_0` | Decoder `#_DATA_OUT2` address bit 0. |
| 20 | `DATA_OUT2_1` | Decoder `#_DATA_OUT2` address bit 1. |
| 21 | `DATA_OUT2_2` | Decoder `#_DATA_OUT2` address bit 2. |
| 22 | `ADDR_OUT0` | Address-output decoder address bit 0. |
| 23 | `ADDR_OUT1` | Address-output decoder address bit 1. |
| 24 | `COUNT_EN0` | Counter-enable decoder address bit 0. |
| 25 | `COUNT_EN1` | Counter-enable decoder address bit 1. |
| 26 | `COUNT_DIR` | Selects the direction of HP/SP counting. |
| 27 | `#MAR_IN` | Enables MAR loading. |
| 28 | `MAR_GATE` | Selects the MAR input bus. |
| 29 | `IRQ_CLEAR` | Controls the interrupt-clear decoder. |
| 30 | `QUIT_SUPERVISOR` | Resets the Supervisor latch. |
| 31 | `#END_INSTRUCTION` | Ends the instruction and resets the microstep counter on a clock edge. |

---

# 13. Mainboard Decoders

## 13.1. Overview

The mainboard contains five 3-to-8 decoders.

These decoders translate the selection bits generated by the Control Unit into individual control signals for CPU components.

The five decoders are:

1. `#_DATA_OUT1`
2. `#_DATA_IN`
3. `#_DATA_OUT2`
4. `#_ADDR_OUT`
5. `#_COUNT_EN`

Their purpose is to reduce the number of direct control connections required between the CU and individual CPU modules.

## 13.2. Data Output Decoder 1

Name:

`#_DATA_OUT1`

This decoder selects one of four data sources.

Only two address bits are used. The most significant decoder address bit is connected to GND.

| Effective address | Selected source |
|---|---|
| `00` | IC |
| `01` | IR |
| `10` | `REG_SRC2_OUT` |
| `11` | `REG_SRC1_OUT` |

The register selections activate the corresponding GPR output circuitry through the register decoder Chip Select inputs.

## 13.3. Data Input Decoder

Name:

`#_DATA_IN`

This decoder selects the destination component that receives data from the data bus.

| Address | Selected destination |
|---|---|
| `000` | PC |
| `001` | HP |
| `010` | SP |
| `011` | BANK |
| `100` | `#MEMORY_DATA_IN` |
| `101` | MDR |
| `110` | IR |
| `111` | `#REG_DST_IN` |

The decoder has an enable input connected to `#DATA_IN_EN`.

This allows the Control Unit to disable the decoder completely.

Without this enable mechanism, a destination would always be selected, even when no component should receive data.

## 13.4. Data Output Decoder 2

Name:

`#_DATA_OUT2`

This decoder selects the following data sources:

| Address | Selected source |
|---|---|
| `000` | PC |
| `001` | HP |
| `010` | SP |
| `011` | `#BANK_DATA_OUT` |
| `100` | `#MEMORY_DATA_OUT` |
| `101` | MDR |
| `110` | FR |
| `111` | Unused |

The `111` address is deliberately unused.

The enable arrangement of this decoder is coupled to the enable of `#_DATA_OUT1`.

The signal `DATA_OUT_SRC` acts as a selector between the two decoder groups:

| `DATA_OUT_SRC` | Selected decoder |
|---|---|
| `0` | `#_DATA_OUT2` |
| `1` | `#_DATA_OUT1` |

### Idle State

When no component should drive the data bus:

- `#_DATA_OUT2` receives address `111`.
- `DATA_OUT_SRC` is set to `0`.

This selects `#_DATA_OUT2`, but its unused address prevents any source from being selected.

Consequently, no component drives the data bus.

## 13.5. Address Output Decoder

Name:

`#_ADDR_OUT`

This decoder selects the component that drives the address bus.

Only two address bits are used. The most significant decoder address bit is connected to GND.

| Effective address | Selected source |
|---|---|
| `00` | PC |
| `01` | HP |
| `10` | SP |
| `11` | None |

The `11` combination is used to disable all outputs.

A separate enable signal is therefore unnecessary.

## 13.6. Counter Enable Decoder

Name:

`#_COUNT_EN`

This decoder selects which counter is enabled.

Only two address bits are used. The most significant decoder address bit is connected to GND.

| Effective address | Selected counter |
|---|---|
| `00` | PC |
| `01` | HP |
| `10` | SP |
| `11` | None |

The `11` combination disables all counter outputs.

A separate enable signal is therefore unnecessary.

## 13.7. Counter Direction

The direction signals from HP and SP are combined into one shared signal:

`COUNT_DIR`

This signal is connected to the Control Unit.

The CU therefore controls the counting direction of the selected pointer using a shared direction output.

---

# 14. Reset System

## 14.1. Power-On Reset Generator

The mainboard contains a power-on reset pulse generator.

It consists of:

- A capacitor.
- A resistor.
- Two consecutive 74HC14 Schmitt-trigger inverters.

The output of this circuit is connected to the `#RESET` inputs of the CPU components described in this document.

The circuit generates the reset signal when the computer is powered on.

## 14.2. Reset Behavior

The reset system initializes the CPU components.

Known reset behavior includes:

| Component | Reset behavior |
|---|---|
| PC | Resets to `0x0000`. |
| Supervisor latch | Enters Supervisor state. |
| CPU mode latch | Enters BOOT state. |
| Microstep counter | Resets to zero. |
| Memory Controller | Receives reset. |

The reset signal is active-low.

---

# 15. External Device Port (EXDP)

The EXDP connectors provide an expansion interface for external devices.

The exact EXDP bus protocol and register map are outside the scope of this CPU architecture document.

One confirmed connection is the interrupt interface.

The interrupt request inputs `IRQ_IN0–IRQ_IN7` are connected to the EXDP connectors.

This allows expansion cards to request CPU interrupts through the Interrupt Controller.

---

# 16. Signal Reference

This section summarizes the principal control signals described in the architecture.

## 16.1. Register Signals

| Signal | Component | Function |
|---|---|---|
| `#PC_DATA_IN` | PC | Load PC from data bus |
| `#PC_DATA_OUT` | PC | Output PC to data bus |
| `#PC_ADDR_OUT` | PC | Output PC to address bus |
| `#HP_DATA_IN` | HP | Load HP |
| `#HP_DATA_OUT` | HP | Output HP to data bus |
| `#HP_ADDR_OUT` | HP | Output HP to address bus |
| `#SP_DATA_IN` | SP | Load SP |
| `#SP_DATA_OUT` | SP | Output SP to data bus |
| `#SP_ADDR_OUT` | SP | Output SP to address bus |
| `#MAR_IN` | MAR | Enable MAR input |
| `MAR_GATE` | MAR | Select MAR input bus |
| `#MDR_DATA_IN` | MDR | Load MDR |
| `#MDR_DATA_OUT` | MDR | Output MDR |
| `#GPR_DATA_IN` | GPR | Load selected GPR |
| `#GPR_DATA_OUT` | GPR | Output selected GPR |

## 16.2. ALU Signals

| Signal | Function |
|---|---|
| `ALU_MODE0–2` | Select ALU operation |
| `ALU_CARRY_SEL0–1` | Select carry-in source |
| `ALU_INV_B` | Invert B register |
| `#ALU_A_IN` | Load A register |
| `#ALU_B_IN` | Load B register |
| `FR_CARRY_IN` | External carry-in |
| `ALU_FR_ZERO` | ALU Zero output |
| `ALU_FR_CARRY` | ALU Carry output |
| `ALU_FR_OV` | ALU Overflow output |
| `ALU_FR_SIGN` | ALU Sign output |

## 16.3. Flag Register Signals

| Signal | Function |
|---|---|
| `#FR_IN` | Load FR |
| `#FR_DATA_OUT` | Output FR |
| `FR_SEL_SRC` | Select FR input source |
| `FR_C_OUT` | Carry flag output |
| `FR_Z_OUT` | Zero flag output |
| `FR_S_OUT` | Sign flag output |
| `FR_OV_OUT` | Overflow flag output |

## 16.4. Interrupt Signals

| Signal | Function |
|---|---|
| `IRQ_IN0–IRQ_IN7` | External interrupt requests |
| `IRQ` | Pending interrupt indication |
| `#IC_DATA_OUT` | Enable interrupt number output |
| `IRQ_CLEAR` | Control interrupt clearing |
| `CLEAR_IRQ` | Interrupt latch selection decoder |

## 16.5. Control Unit Signals

| Signal | Function |
|---|---|
| `SET_SUPERVISOR` | Set Supervisor latch |
| `SET_NORMAL_OPERATION` | Set normal operation mode |
| `QUIT_SUPERVISOR` | Leave Supervisor mode |
| `INTERRUPT_ACTIVE` | Qualified interrupt condition |
| `#END_INSTRUCTION` | End current instruction |
| `JUMP_TAKEN` | Conditional jump result |
| `COUNT_DIR` | Shared counter direction |

---

# 17. Implementation Notes and Unspecified Details

This document describes the known hardware architecture and signal connections of HMR1.

The following details are intentionally not specified because their exact implementation or behavior has not been established in the current architecture description:

- The complete instruction set and opcode definitions.
- The complete microcode contents.
- Exact clock-cycle timing for every instruction.
- The exact priority ordering of simultaneous interrupt requests.
- Detailed EXDP bus protocol and register mapping.
- The precise timing of HP and SP updates relative to individual stack and heap memory transfers.
- The behavior of the unused ALU mode `111`.

These details should be documented when their implementation is finalized.

---

# 18. Revision History

| Revision | Description |
|---|---|
| 0.1 | Initial CPU architecture documentation. |
| 0.2 | Previous architecture reference revision. |
| 0.3 | Expanded documentation covering registers, ALU, memory controller, interrupts, Control Logic, Control Unit, mainboard decoders and reset system. |
| 0.4 | Skipped for repo synchronization. |
| 0.5 | Fixed bugs, and added links to each element. |

**End of Document**