# Formatting
Instructions in iISA are mostly 32-bits in width, outside of Group 0 whom is variable length between 16 and 32-bits, with the first Operand being of static formatting while the second Operand is subject to change depending on the group selected in the first Operand.
Instruction fields fill up from the Least Significant Bit.
## Operand 1
|W|0|C|I|0|COND|OPCODE|OPG|
|-|-|-|-|-|-|-|-|

### W (Word)
A 1-bit field that denotes whether the operation is a Byte or Word operation, with 0 being Byte and 1 being Word.
### C (Carry)
A 1-bit field that denotes whether the operation involves the Carry bit.
### I (Immediate)
A 1-bit field that denotes whether the main input to the instruction is an Immediate value.
### COND (Condition)
A 4-bit field that determines the condition for execution.
### OPCODE (Operation Code)
A 4-bit field that denotes the instruction within the Operation Group to execute.
### OPG (Operation Group)
A 3-bit field that denotes the instruction group to execute from.

## Groups and Operand 2
<details>
<summary> Group 0 </summary>
This group has no predetermined Operand 2, it is instead handled on an instruction-to-instruction basis with a pseudo-second Operand created from a Word Memory read.
</details>
<details>
<summary> Group 1 </summary>

|HL2|DST|HL|SRC|
|-|-|-|-|

### SRC (Source)
A 4-bit field that determines the source register of the data. (if Immediate is not set and the instruction takes a register input)
### HL (Higher/Lower)
A 1-bit field that selects which Byte is read from if Word is not set.
### DST (Destination)
A 4-bit field that determines the destination register of the data. (if the instruction takes a register destination)
### HL2 (Higher/Lower 2)
A 1-bit field that selects which Byte is written to if Word is not set.
</details>

</details>
<details>
<summary> Group 2 </summary>

|F|HL|DST|SECOND|I2|MAIN|
|-|-|-|-|-|-|

### MAIN
A 4-bit field that determines the main register for data to be sourced from for operation. (if Immediate is not set)
### I2 (Immediate 2)
A 1-bit field that determines if the second data source is Immediate.
### SECOND
A 4-bit field that determines the second register for data to be sourced from for operation. (if Immediate 2 is not set)
### DST
A 4-bit field that determines where the resulting data is written to.
### HL
A 1-bit field that selects Byte to be written to if Word is not set.
### F (Flag)
A 1-bit field that denotes if the operation sets flags.
</details>