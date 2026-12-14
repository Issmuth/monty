# Monty

An interpreter for Monty bytecode, a small stack-based scripting language, written in C for the ALX Software Engineering programme.

## Opcodes

| Opcode | What it does |
| --- | --- |
| `push <n>` | Pushes a number onto the stack |
| `pall`, `pint` | Prints the whole stack, or the top value |
| `pop`, `swap` | Removes the top value, or swaps the top two |
| `add`, `sub`, `mul`, `div`, `mod` | Arithmetic on the top two values |
| `pchar`, `pstr` | Prints the top value, or the stack, as characters |
| `rotl`, `rotr` | Rotates the stack |
| `nop` | Does nothing |

Lines that start with `#` are comments.

## Build and run

```bash
gcc -Wall -Werror -Wextra -pedantic *.c -o monty
./monty bytecodes.m
```
