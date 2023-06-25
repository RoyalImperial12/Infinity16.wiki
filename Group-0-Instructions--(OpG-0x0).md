
***
## Introduction
**Group 0**, or **SYS**, is a non-conforming Group, instructions in this group have no predetermined 2nd Operand, instead varying between instructions, with instruction width also varying between instructions.
## Instructions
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
<details>
<summary> IN </summary>
<b>OpCode:</b> 0x4 <br>
<b>IN</b>, fetches data from Input Port specified and places it in register specified in second operand. <br>
<b> Second Operand: </b> <br>
<table>
<tr><td><b>DST</b></td><td><b>HL</b></td><td><b>PORT</b></td></tr>
</table>
</details>
<details>
<summary> OUT </summary>
<b>OpCode:</b> 0x5 <br>
<b>OUT</b>, fetches data from register specified and sends it to Output Port. <br>
<b> Second Operand: </b> <br>
<table>
<tr><td><b>SRC</b></td><td><b>HL</b></td><td><b>PORT</b></td></tr>
</table>
</details>
<details>
<summary> JMP </summary>
<b>OpCode:</b> 0x6 <br>
<b>J</b>u<b>MP</b>, jumps straight to address given or an offset address if Immediate is given.
</details>
<details>
<summary> CLL </summary>
<b>OpCode:</b> 0x7 <br>
<b>C</b>a<b>LL</b>, pushes current value of IP to Stack and jumps straight to address given or an offset address if Immediate is given.
</details>
<details>
<summary> RET </summary>
<b>OpCode:</b> 0x8 <br>
<b>RET</b>urn, pops IP from Stack and jumps back to that address.
</details>
<details>
<summary> HLT </summary>
<b>OpCode:</b> 0x9 <br>
<b>H</b>a<b>LT</b>, stops CPU execution. Currently there is no resume function in the Emulator, but this is intended to be done via an Interrupt.
</details>
<details>
<summary> RST </summary>
<b>OpCode:</b> 0xA <br>
<b>R</b>e<b>S</b>e<b>T</b>, sets IP back to 0x0.
</details>