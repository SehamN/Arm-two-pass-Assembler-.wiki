First, let us define what is assembler? Assembler is a program or software
that converts or translate file written in assembly language to
the corresponding file is written in machine language by converting basic instruction
set, directives, label, operations, and commands that are written in assembly
and then covert them for what matches in machine language zero’s and one’s
in order to be understood by the computer.
There is a similarity between compiler and assembler in executable output
machine code.
The difference between them that the compiler is more complicated since
its convert source or input code (file) written in different high language into
executable machine code (file), However assembler convert the only file or
code is written in a low-level language like assembly to executable machine
code for the specific type of processor, so assembler is more simple than
compiler. [1]
However assembly code still using to maintain customize functions and to
execute this code in a specific way.
Machine code or language has encoded a set of instruction in a series of zero’s
and one’s .this series called binary code.
This binary encoded is what the processors in computer built to execute.
For example, to copies value from register 9 to register 4 we write it in
assembly language like:

**MOV R4, R9 ;**


The programmer doesn’t directly write it in the binary language since it is hard to
read and understand a long binary series.
So the programmer would use an assembler to translate this assembly
instruction to corresponding binary series to be executable by computers.
This is a machine language corresponding instruction: it’s a binary series

_1110 0001 1010 0000 0011 0000 0000 1001_

Machine language not only one, for every line in processors there’s a
different machine languages in order to provide powerfully and fast ISA.

****ARM processor and ISA****

Instruction set architecture (ISA): is the design of machine language
encoding. [2]
The ISA that we used designed by a company called ARM.ARM's ISA is
widely distributed, generally for devices with low power, like mobile phones.
ARM is RISC computer processor design architecture (reduce instruction s
et computing), the most popular and common CPU core in the world, also
ARM assembly language may be the easiest language in widespread use [3].
Arm support seven mode processor that relies on architecture versions:
1) System (for version 4 above).
2) Abort
3) IRQ
4) Supervisor
5) FIQ
6) Undefined
7) USER
The first six modes indicate as privileged modes, which refers to the
IRQ as Interrupt Request and FIQ as the Fast Interrupt Request.
ARM designed 64 bit and 32-bit multi-core RISC processor, RISC perform
 a limited number of instructions, because of that RISC can implement at
a higher speed.[ 1]

 ****Difference between ARM (32- bit) and (64 bit)****

There are many points in difference between these two types one of them
how much number of memory address can arm processor access from
CPU register in another term different in a number of address buses of
CPU[4].
Another difference is the amount of calculation per second that influence the
the speed at which the task is completed, which in turn 64-bit rise processing
power and make the computer faster.
### **Related work**
In [7], The author design 32-bit two-pass assembler in C code using two
part the first one convert assembly code file to binary file, then in the second
part convert from binary file to execution, he using Binary Trie to sorting
opcode so no need to store machine code equal to the blade codes in an
additional space in this way saving a massive amount of data and
advanced search to O(length of largest opcode).
In [8], is an ARM assembler that has a simpler syntax than the one defined
in the ARM architectural manual. This project is still heavily under
construction and most of the instructions are not supported yet however it
will slowly get there. The syntax of the assembly language is still under
heavy revision and may change from version to version. 

In [9], we used Oaksim for testing purposes, we checked our machine code
output file against the output from Oaksim project.

****Two-pass assembler****

Two-pass assembler implement two passes in the source assembly (input)
program.
In pass one: The assembler looking for any symbol in source assembly
input file then grouped all of them with the associated base address in
the symbol table then generated intermediate file which is the same of source
file but without any comments.
In pass two: The assembler read each line at a time and assembled the
instruction using a symbol table that means generates machine code that
instruction and so on until reading the whole line.

** **Explanation of input for this project****

The inputs for pass 1 are source code and operation
code table.
1) Source code program: this code is implemented as an assembly input code
file which represents the main input, the main idea in the project is to
convert this low-level assembly code to machine code. This file save as
filename.asm
Directives: are pseudo instructions that mean that directives do not convert by
the assembler to machine instructions it just supplies direction and information to
the assembler.
In our source code we support some directives which are:

_1) .ORG: Start of location counter._
_.org 0x1000_
_2) .space: .space <number_of_bytes> {,<fill_byte>} Define storage by_
_the given number of bytes and filled it by fill byte value or zero._
_For example: The result from execution this instruction (reserve 16 byte_
_=4 word in memory and put zero in that storage if not specified by filling_
_value)_
_3) .word : .word <word1> {,<word2>} Define constant of 32 bit or word_
_For example The result from execution of this instruction (insert 32 bit as_
_data into one location)._
_4) .hword .hword <short1> {,<short2>} Define a 16 bit constant(half_
_word) as 2 hword in one location._
_For example The result from the execution of this instruction (insert two 16_
_bit as data into one location)._
_5) .byte: .byte <byte1> {, <byte2>} Define a byte (4 bit) constant as 4_
_byte in one location._
_For example The result from the execution of this instruction (insert four-byte_
_as data into one location)._
_6) .END: Implies the end of source code_

2) Operation code table: Is the second input in pass 1, this table included all
Instruction set architecture included is with all possible conditions on it, we
support six types of ISA ARM, which are about 810 different instructions.
1) Data processing
2) Multiply
3) Branches
4) Single data transfer
5) Single data swap
6) Software interrupt

****Explanation of output for this project****

 All outputs are symbol table, intermediate file, object file, and listing
file.
1) Symbol table: Is the table included all labels that the assembler find
them in source code and associated locations of them that the pass1
assembler work.in pass2 this table is input where assembler are referenced
from here.
2) Intermediate file: Is the same as source input code file but without any
comments and with a different format, since in this file the format appear as
address of each instruction and beside the address the corresponding
instruction.

3) Object file: This is one of the final output files which the assembler is written in
the machine code corresponding to input source code the format of this file is
location address next to its corresponding machine binary instruction.

4) Listing file: Is another output file written in machine language, the format
of this file is the number of the line followed with location address next with
machine corresponding to that address, and followed by original assembly
instruction.

****User manual in CLI:****

first, type the comment as appear in below  where the correct.txt is
input source assembly file and list.txt is the object output file, between them we
type o in order to indicate to the assembler to translate input file to object
the corresponding file .after we type this in the same comment screen appears
Assembled… 
(as shown in the screenshots folder)
Which mean the translation finished successfully and we can open
listing.txt file which created to show the result.

`$armasn correct.txt o list.txt`

If there’s an error it appeared on the same screen as in screenshots folder images 

****Conclusions****

We overcome the major difficulties that find in one pass assembler, the first
one is how to assemble code in one pass, and future label reference
(forward the reference).
So in two-pass assembler the first pass is to the analysis source input
assembly code and create symbol table, check for all directives founded in
source code, and generate an intermediate file which is input to pass 2, pass
2 responsible for assembled source input code to machine code depends on
ARM ISA, and using prepared symbol table, intermediate file in previous
pass.

****Future works****

As future work, we intend to include all type of ISA which not support in our
a project like Coprocessor data operation, Coprocessor registers transfer and
Coprocessor data transfer, also to make our project more validation by
covering more syntax and other types of errors, and implement search and
sorting algorithm in the operation table to make any procedure on the operation
the table easily and with less time.
Forward to support ARM 64 and 5 stage pipeline to let our project more
efficiency and always workable and usable all the time since support both
version and type of ARM processor 32 bit and 64 bit.
Also, we intend to work on a newer version of and ISA has more instructions
and comments.

**References**

[1] Community.arm.com
[2] iitd-plos.github.io/col718/ref/arm-instructionset.pdf
[3]static.docs.arm.com/100076/0100/arm_instruction_set_reference_guide_100076_0100_00_en.pdf
[4] www.geeksforgeeks.org/difference-32-bit-64-bit-operating-systems
[5] watelectronics.com/arm-processor-architecture-working 10/1/2020
[6]http://www.ee.ncu.edu.tw/~jfli/soc/lecture/ARM9.pdf 8/1/2020
[7] github.com/ayushoriginal/Two-pass-Assembler Ayush Pareek Carnegie Mellon University. linkedin.com/in/ayushpareek 8/1/2020
[8] https://github.com/dm430/ARM-Assembler
[9] https://github.com/Wunkolo/OakSim 11/1/2020