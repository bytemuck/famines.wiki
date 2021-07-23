# emu6502 Memory (default)
* _**0x0000 .. 0x00FF**_ | Free (Zero Page)
* _**0x0100 .. 0x01FF**_ | Used (Stack)
* _**0xA000 .. 0xB000**_ | Free* (Video Memory)
* _**0xFFFA .. 0xFFFB**_ | Free (Non-Maskable Interrupt Handler)
* _**0xFFFC .. 0xFFFD**_ | Free* (Power Reset Location)
* _**0xFFFE .. 0xFFFF**_ | Free (BRK/Interrupt Request Handler)
***
**Note**: Location marked with * can be changed when launching the program with `--vm hex_addr` and `--pr hex_addr`