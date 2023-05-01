# Architecture
iISA is a Store-Load-type RISC, meaning that data needs to be loaded and stored to or from Registers and Arithmetic/Logic operations only act upon Registers.

It has dedicated Stack Registers, with the Stack being Descending meaning that the Stack Memory Address is calculated as: ```BP - SP```.

## General-Use Registers
iISA has 12 General-Use Registers, labelled R1 through R12; all 16-bits in width.

## Pointer Registers
iISA has 3 Pointer Registers, two are 20-bits wide, to match the address bus, and except one is 16-bit.
### IP (Instruction Pointer)
Points to the next instruction.
### BP (Base Pointer)
Points to the base of the Stack.
### SP (Stack Pointer)
Points to the top of the Stack via offset.