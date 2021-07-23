The 6502 has 6 registers: `Program Counter`, `Stack Pointer`, `A`, `X`, `Y`, `Processor Status`.\

# Program Counter
It's a 16-bit register used to keep track of where we are in the program, it points to the next instruction to be executed.\
The processor automatically modify its value as instructions are executed.\
We can change it manually by executing a `jump (JMP)`, `relative branch (BCC, BCS, BEQ, BMI, BNE, BPL, BVC and BVS)` or `subroutine call (JSR)` to another memory address, or by returning from a subroutine or interrupt.

# Stack Pointer
It's a 8-bit register that holds the next low 8-bits of the next free location on the stack.\
Pushing bytes to the stack decrements its value, and pulling bytes from the stack increments its value.\
The CPU will panic if the stack pointer overflows.
