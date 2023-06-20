## Introduction
**Group 1**, or **DAT**, is a fixed group, as instructions all have the same 32-bit width. The operations in this group are in regard to Store/Load, the Stack and Register Move/Swaps.
### Second Operand
|HL2|DST|HL|SRC|
|-|-|-|-|
## Instructions
<details>
<summary>STR</summary>
<b>OpCode:</b> 0x0<br>
<b>ST</b>ore <b>R</b>egister, stores a register value at memory address specified.
</details>
<details>
<summary>LDR</summary>
<b>OpCode:</b> 0x1<br>
<b>L</b>oa<b>D</b> <b>R</b>egister, loads value at memory address and stores it in specified register.
</details>
<details>
<summary>MOV</summary>
<b>OpCode:</b> 0x2<br>
<b>MOV</b>e, moves a value between registers but doesn't destroy the original value.
</details>
<details>
<summary>PUSH</summary>
<b>OpCode:</b> 0x3<br>
<b>PUSH</b>, pushes a value onto the Stack from either Immediate or Register.
</details>
<details>
<summary>POP</summary>
<b>OpCode:</b> 0x4<br>
<b>POP</b>, pops a value from the Stack into a designated Register.
</details>
<details>
<summary>SWP</summary>
<b>OpCode:</b> 0x5<br>
<b>SW</b>a<b>P</b>, swaps value of two specified registers.
</details>