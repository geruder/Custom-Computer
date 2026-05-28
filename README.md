# 16-bit Custom CPU

A custom-designed 16-bit CPU with its own instruction set architecture (ISA). The
processor uses 16-bit registers and a fixed 32-bit instruction format, and favors a
small set of orthogonal primitive operations over a large catalogue of specialized
instructions.

---

## Highlights

- **16-bit data path** with sixteen addressable registers (12 general-purpose, 4 special).
- **Fixed 32-bit instruction format** — simple to decode, no variable-length parsing.
- **27 instructions** across 5 categories.
- **No native control-transfer instructions** — jumps and branches are built from
  primitive operations because the program counter is a usable general-purpose register.
- **Conditional variants** for ALU operations via the status register's compare bit.
- **Pass-through opcodes** that hand the function field straight to an internal module,
  keeping the control logic small.

---

## Architecture

### Registers

Registers are 16 bits wide. There are 16 addressable registers: 12 general-purpose
registers with usage conventions and 4 special-purpose registers. Registers `0` and `15`
ignore general-purpose writes.

| Number | Name      | Purpose                     |
|--------|-----------|-----------------------------|
| 0      | `$zero`   | Always zero (special)       |
| 1      | `$at`     | Assembler temporary         |
| 2–7    | `$t0`–`$t5`| Temporaries                |
| 8      | `$s0`     | Saved; return address       |
| 9–12   | `$ar0`–`$ar3` | Argument & return       |
| 13     | `$sp`     | Stack pointer (special)     |
| 14     | `$pc`     | Program counter (special)   |
| 15     | `$status` | Status bits (special)       |

### Status Register

The status register (`$15` / `$status`) is split into a lower byte for execution status
and an upper byte for errors, exceptions, and interrupts.

**Lower byte — execution status:**

| Bit | 4    | 3    | 2     | 1        | 0       |
|-----|------|------|-------|----------|---------|
| Use | zero | sign | carry | overflow | compare |
| Set by | ALU | ALU | ALU | ALU | COMPARE |

**Upper byte — error / exception / interrupt:**

| Bit | 9          | 8         |
|-----|------------|-----------|
| Use | out-of-range | unaligned |
| Set by | MEMORY/PC | MEMORY/PC |

The `compare` bit is written by comparison operations and later consumed by conditional
instructions.

### Instruction Format

Instructions are a fixed 32 bits (two native 16-bit words). The format supports up to 32
opcodes, with an additional 8 functions per opcode. There are two 4-bit register fields
(each able to address any of the 16 registers) and one 16-bit immediate field.

| Field     | immediate | r2    | r1    | function | opcode |
|-----------|-----------|-------|-------|----------|--------|
| Width     | 16-bit    | 4-bit | 4-bit | 3-bit    | 5-bit  |
| Bits      | 31–16     | 15–12 | 11–8  | 7–5      | 4–0    |

- **`r1` (Destination)** — usually where the result is stored.
- **`r2` (Source)** — usually used as an operand.
- The **function** bits are used directly as the opcode for internal subsystems. Using an
  unsupported function results in undefined behaviour.

Any register may be specified as an operand, including special registers and the case
where `r1 == r2`. For example, `ADD($t0, $t0)` computes `$t0 = $t0 + $t0`, and
`SUB($zero, $t0, 5)` sets the status bits for `$t0 - 5` while discarding the result.

### Instruction Types

Three instruction types are currently supported. An `RR(C)` type may be added in the
future.

- **RR — Register-Register**: both operands come from registers; the result is stored back
  in `r1`. (`A = r1`, `B = r2`, `Result → r1`)
- **RI — Register-Immediate**: one operand from a register, the other an immediate; result
  stored in `r1`. (`A = r2`, `B = imm`, `Result → r1`)
- **RI(C) — Register-Immediate (Conditional)**: same as RI, but the result is stored *only
  if the compare bit is set*. (`Result → r1, if status[compare]`)

The conditional type is implemented for all ALU operations to support conditional
calculations, moves, and jumps. These are performed in two instructions: a comparison to
set the compare bit, followed by the conditional operation.

---

## Design Decisions

### Comparison Operations

Eight native comparison operations are provided. Each stores its result in the `compare`
bit of the status register for later use. Operands take the form `A : Register` and
`B : Register or Immediate`.

Greater-than (`GT`) and unsigned greater-than (`GTU`) can be derived from the other six
operations, but only with two register operands. Dedicated `GT`/`GTU` instructions exist
so that greater-than comparisons can be done against immediates. Because the greater-than
comparisons are intended mainly for immediates, `GTE`/`GTEU` were omitted — the immediate
can simply be decremented by one.

### Pass-Through Operations

The lower 8 opcodes pass the instruction's function field directly into one of the
processor's internal modules. This shrinks the control module, broadens the range of
available operations, and abstracts away how each operation is implemented.

The first operand to the module is always the value in register `r1`. The second operand
is either register `r2` or the instruction's immediate: **an even opcode selects a
register operand, an odd opcode selects the immediate.** This makes it easy to support
operations that work with either operand kind.

### Native vs. Derived Instructions

Some operations are implemented natively (single cycle) because they are easy to implement
or expected to be common. Others are left out because they are achievable with an existing
native instruction, uncommon enough to justify extra cycles, too complex, or simply
unnecessary.

Examples:

- **`LI` (load immediate)** — derivable, e.g. `AND $rd, $0, imm` or `OR $rd, $0, imm`.
- **`LUI` (load upper immediate)** — unnecessary, since the instruction format already
  carries a full 16-bit immediate.

### No Native Control-Transfer Instructions

There are no native jump or branch instructions. Because the program counter (`$pc`) is a
usable general-purpose register, control transfer is achieved with primitive operations in
a single clock cycle:

| Operation                          | Encoding                       |
|------------------------------------|--------------------------------|
| Jump register                      | `(RR)  ADD $pc, $zero, $reg`    |
| Jump immediate / label             | `(RI)  ADD $pc, $zero, imm`     |
| Jump PC-relative                   | `(RI)  ADD $pc, $pc, imm`       |
| Branch register (conditional)      | `(RIC) OR $pc, $reg, 0`         |
| Branch immediate / label (cond.)   | `(RIC) OR $pc, $zero, imm`      |
| Branch PC-relative (conditional)   | `(RIC) ADD $pc, $pc, imm`       |

---

## Design Evolution

The original design used a fixed 16-bit instruction with two formats (an R-type with two
4-bit registers and a 3-bit function, and an I-type with one 3-bit register and a
sign-extended 8-bit immediate that could only address the lower 8 registers). This was
later replaced by a single 32-bit instruction type to simplify the design and
implementation and to enable a wider variety of instructions.
