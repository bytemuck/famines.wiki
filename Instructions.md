# ADC - Add with Carry
|Addressing Mode|Code|Bytes|Cycles|
|:---|:---:|:---:|:---:|
|[Immediate](Addressing%20Mode#Immediate)|0x69|2|2|
|[Zero Page](Addressing%20Mode#Zero%20Page)|0x65|2|3|
|Zero Page,X|0x75|2|4|
|Absolute|0x6D|3|4|
|Absolute,X|0x7D|3|4 (+1 if page crossed)|
|Absolute,Y|0x79|3|4 (+1 if page crossed)|
|(Indirect,X)|0x61|2|6|
|(Indirect),Y|0x71|2|5 (+1 if page crossed)|