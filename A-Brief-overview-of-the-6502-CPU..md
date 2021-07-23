The 6502 has 6 registers: `Program Counter`, `Stack Pointer`, `A`, `X`, `Y`, `Processor Status`.\

# Program Counter
It's a 16-bit register used to keep track of where we are in the program, it points to the next instruction to be executed.\
The processor automatically modify its value as instructions are executed.\
We can change it manually by executing a jump (`JMP`) or a relative branch (`BCC`, `BCS`, `BEQ`, `BMI`, `BNE`, `BPL`, `BVC` and `BVS`).\
We can also use a subroutine call (`JSR`) to another memory address, or by returning from a subroutine or interrupt.

# Stack Pointer
It's a 8-bit register that holds the next low 8-bits of the next free location on the stack.\
Pushing bytes to the stack decrements its value, and pulling bytes from the stack increments its value.\
The CPU will panic if the stack pointer overflows.

# Accumulator
It's a 8-bit register used for every arithmetic and logical operations (except `DEX`, `DEY`, `INX`, `INY`).\
It's content can be pushed to; or pulled from the `stack` or stored and retrieved from the `memory`.

# Index Register X
It's a 8-bit index register, it's most common use is for counters or holding memory offsets.\
Like the `Accumulator`, it can be saved and loaded from the memory and can be pushed to; and pulled from the stack.\

# Index Register Y
It's a 8-bit index register, very similar to the X register. 

# Processor Status
Instruction store there value within those last 7 bits.
|Flag|Bit|Function|
|:---|:---:|:---|
|Carry Flag|0|Set if the result of the last operation overflowed; it can also be set manually with 'Set Carry Flag' `SEC` and 'Clear Carry Flag' `CLC`.|\
|Zero Flag|1|Set if the result of the last operation was zero.|
|Interrupt Disable|2|Can be set manually with a 'Set Interrupt Disable' `SEI` and 'Clear Interrupt Disable' `CLI` instructions.<br>While it's set, the CPU won't respond to any interrupts.|
|Decimal Mode|3|Can be set manually with a 'Set Decimal Flag' `SED` and 'Clear Decimal Flag' `CLD` instructions.<br>While it's set, the program while obey to the 'Binary Coded Decimal' arithmetic rules during addition and subtraction.|
|Break Command|4|The break command bit is set when `BRK` instruction has been executed and an interrupt has been generated to process it.|
|Overflow Flag|6|Set when the last instruction overflowed. For example: **64** + **64** = **-128**|
|Negative Flag|7|Set when the result of the last operation has the 7th bit on.|