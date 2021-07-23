# Zero Page
**Location**: _0x000 .. 0x00FF_\
Note: cannot be relocated\

***
# Stack
**Location**: _0x0100 .. 0x01FF_\
Note: cannot be relocated\

***
# Video Memory
**Location**: _0xA000 .. 0xB000_\
Note: can be relocated with `-vm hexaddr`; can also be disabled with `-vm no`\

***
# Non-Maskable Interrupt Handler
**Location**: _0xFFFA .. 0xFFFB_\
Note: cannot be relocated\

***
# Power Reset Location
**Location**: _0xFFFC .. 0xFFFD_\
Note: can be relocated with `-prl hexaddr`\

***
# BRK/Interrupt Request Handler
**Location**: _0xFFFE .. 0xFFFF_\
Note: cannot be relocated\
