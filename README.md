# CPU Emulator

A software model of a simple 32-bit CPU, written in C. Every value is stored as an array of individual bits, and all arithmetic (including incrementing the program counter and computing branch targets) goes through the ALU, which is built from bit-level logic.

The CPU runs machine-code programs produced by the companion assembler in `../Assembler`.

## Files

| File | Purpose |
|------|---------|
| `main.c` | Entry point: loads the program and starts the CPU |
| `cpu.c` / `cpu.h` | Registers, stack, and the fetch / decode / execute / store loop |
| `alu.c` / `alu.h` | Add, subtract, and, or, multiply, left shift, right shift |
| `memory.c` / `memory.h` | 1024 words of 32-bit memory, `load`, `store`, and program loading |
| `word32.c`, `word16.c`, `bit.c` | Bit, 16-bit, and 32-bit word helpers |

## Building

```
gcc -g *.c -o cpu
```

## Running

First assemble a program. The assembler writes `<name>.out` next to the source file:

```
cd ../Assembler
gcc -g *.c -o assembler
./assembler testFactorial        # creates testFactorial.out
```

Copy `.out` file to the CPU:

```
cp testFactorial.out ../CPU
```
Run the file:

```
./cpu testFactorial.out
```

```
Value in register 4: 120
```

A `.out` file has one 16-bit instruction per line, written as `0`s and `1`s. Two instructions are packed into each 32-bit memory word, starting at address 0.

## Machine overview

- 32 general-purpose registers, `r0` to `r31`, all starting at 0
- 1024 words of 32-bit memory (addresses 0 to 1023)
- A 50-entry call stack for return addresses
- Two compare flags: less-than and equal
- 16-bit instructions: bits 0–4 are the opcode, bit 5 marks an immediate, bits 6–10 are the source register or 5-bit immediate, and bits 11–15 are the destination register. Call, syscall, and the branches use bits 5–15 as one 11-bit immediate.

## Instruction set

Operands are written source first, destination last. `src` is either a register or a 5-bit signed immediate (-16 to 15).

| Opcode | Instruction | Effect |
|---|---|---|
| 0 | `halt` | Stop the CPU |
| 1 | `add src rD` | rD = rD + src |
| 2 | `and src rD` | rD = rD AND src |
| 3 | `multiply src rD` | rD = rD × src |
| 4 | `leftShift src rD` | rD = rD << src |
| 5 | `subtract src rD` | rD = rD − src |
| 6 | `or src rD` | rD = rD OR src |
| 7 | `rightShift src rD` | rD = rD >> src (arithmetic) |
| 8 | `syscall n` | `n` = 0–31: print register `n`. `n` = 32: print all 1024 memory words in binary |
| 9 | `call offset` | Push the return address, then jump `offset` instructions |
| 10 | `return` | Pop the return address and continue after the matching `call` |
| 11 | `compare src rD` | Compute rD − src and set the less-than and equal flags |
| 12 | `ble offset` | Branch if less than or equal |
| 13 | `blt offset` | Branch if less than |
| 14 | `bge offset` | Branch if greater than or equal |
| 15 | `bgt offset` | Branch if greater than |
| 16 | `beq offset` | Branch if equal |
| 17 | `bne offset` | Branch if not equal |
| 18 | `load rS rD` | rD = memory[rS] |
| 18 | `load imm rD` | rD = memory[rD + imm] |
| 19 | `store rS rD` | memory[rD] = rS |
| 20 | `copy src rD` | rD = src |

Branch and call offsets are signed 11-bit values, counted in instructions from the instruction after the branch or call. For example, `beq 2` skips the next two instructions when the equal flag is set. Calling with a full stack, returning with an empty stack, or using an address outside 0–1023 prints an error.

## Test programs

The `tests/` folder holds each program's assembly source next to its assembled `.out` file. To run one:

```
./cpu tests/testFactorial.out
```

| Program | What it checks | Expected output |
|---|---|---|
| `test` | `copy` and register `add` | r2 = 15 |
| `testFactorial` | Chained register `multiply` (5!) | r5 = 120 |

