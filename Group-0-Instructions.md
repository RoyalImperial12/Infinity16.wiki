## Introduction
**Group 0** is a non-conforming Group, instructions in this group have no predetermined 2nd Operand, instead varying between instructions, leading to the few 16-bit instructions in the ISA, which are **EI**, **DI** and **NOP**.

<details>
<summary> NOP </summary>
<b>OpCode:</b> 0x0 <br>
<b>N</b>o <b>Op</b>eration, a very standard operation, Behaves the same as every other ISA.
</details>
<details>
<summary> EI </summary>
<b>OpCode:</b> 0x1 <br>
<b>E</b>nable <b>I</b>nterrupt, sets the Interrupt flag, allowing Interrupts to be triggered.
</details>
<details>
<summary> DI </summary>
<b>OpCode:</b> 0x2 <br>
<b>D</b>isable <b>I</b>nterrupt, clears the Interrupt flag, stopping Interrupts from being triggered.
</details>
<details>
<summary> INT </summary>
<b>OpCode:</b> 0x3 <br>
<b>INT</b>errupt, triggers an interrupt of 8-bit value specified.
</details>