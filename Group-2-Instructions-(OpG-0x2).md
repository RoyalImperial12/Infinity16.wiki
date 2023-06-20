## Introduction
**Group 2**, or **ARH**, is a fixed group, as all instructions have the same 32-bit width. The operations in this group are in regard to Register Arithmetic and Logic Operations.
### Second Operand
|F|HL|DST|SECOND|I2|MAIN|
|-|-|-|-|-|-|
### Instructions
<details>
<summary>ADD</summary>
<b>OpCode: </b>0x0<br>
<b>ADD</b>ition, adds two Register values or Immediates and stores the result in the main register, or in a different register if specified.
</details>
<details>
<summary>SUB</summary>
<b>OpCode: </b>0x1<br>
<b>SUB</b>traction, subtracts two Register values or Immediates and stores the result in the main register, or in a different register if specified.
</details>
<details>
<summary>MUL</summary>
<b>OpCode: </b>0x2<br>
<b>MUL</b>tiplies, multiplies two Register values or Immediates and stores the result in the main register, or in a different register if specified.
</details>
<details>
<summary>DIV</summary>
<b>OpCode: </b>0x3<br>
<b>DIV</b>ision, divides two Register values or Immediates and stores the result in the main register, or in a different register if specified.
</details>
<details>
<summary>AND</summary>
<b>OpCode: </b>0x4<br>
Logical <b>AND</b>, Logical ANDs two Register values or Immediates and stores the result in the main register, or in a different register if specified.
</details>
<details>
<summary>OR</summary>
<b>OpCode: </b>0x5<br>
Logical <b>OR</b>, Logical ORs two Register values or Immediates and stores the result in the main register, or in a different register if specified.
</details>
<details>
<summary>XOR</summary>
<b>OpCode: </b>0x6<br>
Logical <b>XOR</b>, Logical XORs two Register values or Immediates and stores the result in the main register, or in a different register if specified.
</details>
<details>
<summary>NEG</summary>
<b>OpCode: </b>0x7<br>
<b>NEG</b>ate, negates value of Register or Immediate and stores the result in the main register, or in a different register if specified
</details>
<details>
<summary>RSL</summary>
<b>OpCode: </b>0x8<br>
<b>R</b>egister <b>S</b>hift <b>L</b>eft, rotates the specified register left and stores the result in the main register, or in a different register if specified.
</details>
<details>
<summary>RSR</summary>
<b>OpCode: </b>0x9<br>
<b>R</b>egister <b>S</b>hift <b>R</b>ight, rotates the specified register right and stores the result in the main register, or in a different register if specified.
</details>
<details>
<summary>CMP</summary>
<b>OpCode: </b>0xa<br>
<b>C</b>o<b>MP</b>are, compares two Register or Immediate values via subtraction and sets flags appropriately, this does not store the result.
</details>
<details>
<summary>INC</summary>
<b>OpCode: </b>0xb<br>
<b>INC</b>rement, increments the Register specified and stores the result in the main register, or in a different register if specified.
</details>
<details>
<summary>DCR</summary>
<b>OpCode: </b>0xc<br>
<b>D</b>e<b>CR</b>ement, decrements the Register specified and stores the result in the main register, or in a different register if specified.
</details>