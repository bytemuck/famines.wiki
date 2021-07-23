# ADC - Add with Carry
|Addressing Mode|Code|Bytes|Cycles|
|:---|:---:|:---:|:---:|
|[Immediate](Addressing-Mode#Immediate)|0x69|2|2|
|[Zero Page](Addressing-Mode#Zero-Page)|0x65|2|3|
|[Zero Page,X](Addressing-Mode#Zero-PageX)|0x75|2|4|
|[Absolute](Addressing-Mode#Absolute)|0x6D|3|4|
|[Absolute,X](Addressing-Mode#AbsoluteX)|0x7D|3|4 (+1 if page crossed)|
|[Absolute,Y](Addressing-Mode#AbsoluteY)|0x79|3|4 (+1 if page crossed)|
|[(Indirect,X)](Addressing-Mode#Indexed-Indirect)|0x61|2|6|
|[(Indirect),Y](Addressing-Mode#Indirect-Indexed)|0x71|2|5 (+1 if page crossed)|