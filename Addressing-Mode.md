# Immediate
Specify an 8-bit (max 256) constant operand within the instruction.\
For example, `LDA #42` loads **42** into the accumulator.

# Zero Page
Specify an 8-bit (max 256) address operand within the instruction.\
For example, `LDA $42` loads the accumulator from address **$0042**.

# Zero Page,X
Specify an 8-bit (max 256) address operand within the instruction, it will be added with the content of the X register and wrapping around if overflowing.\
It will only wrap around the least significant byte (**0x42** + **0xFF** = **0x41**, not **0x0141**)\
For example, `LDA $42,X` loads the accumulator from address **$0042** + **X**.

# Zero Page,Y
Specify an 8-bit (max 256) address operand within the instruction, it will be added with the content of the Y register and wrapping around if overflowing.\
It will only wrap around the least significant byte (**0x42** + **0xFF** = **0x41**, not **0x0141**)\
For example, `LDX $42,Y` loads the Y register from address **$0042** + **Y**.

**Note**: Only *LDX* and *STX* instructions uses this mode.\ 

# Relative
todo

# Absolute
todo

# Absolute,X
todo

# Absolute,Y
todo

# Indirect
todo

# Indexed Indirect
todo

# Indirect Indexed
todo