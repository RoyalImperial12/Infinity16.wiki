iISA is a Store-Load-type RISC-like, meaning that data needs to be loaded and stored to or from Registers and Arithmetic/Logic operations only act upon Registers.

It has dedicated Stack Registers, with the Stack being Descending meaning that the Stack Memory Address is calculated as: ```BP - SP```.

Memory sizes are configured in the same way as x86, with Byte being 8-bits, Word being 16-bits, Double Word (DWord) being 32-bits and Quad Word (QWord) being 64-bits.

# General-Use Registers
iISA has 12 General-Use Registers, labelled R1 through R12; all 16-bits in width.

# Pointer Registers
iISA has 3 Pointer Registers, two are 24-bits wide, to match the address bus, and except one is 16-bit.
### IP (Instruction Pointer)
Points to the next instruction. This register is **24-bits wide** as this points to a physical memory address.
### BP (Base Pointer)
Points to the base of the Stack. This register is **24-bits wide** as this points to a physical memory address.
### SP (Stack Pointer)
Points to the top of the Stack via offset. This register is **16-bits wide**.

# Flag Register
The Flag Register is *16-bits wide** but only consists of 4 flags as of iISAv1, them being **C**arry, **Z**ero, **S**ign, **O**verflow and **I**nterrupt, with this flags being utilised in instructions in a similar style to ARM via the use of a condition field.
