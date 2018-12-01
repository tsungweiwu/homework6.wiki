This system manual will serve as a documentation of our architecture and the data structures that we used for each part of this project. 

##  Assembler
This program takes a text file containing Pullet16 source code and outputs a text file containing ascii binary representing the assembled machine code.

### Read
It begins by populating a CodeLine object for each line in the source file. If the line starts with an asterisk, the CodeLine object is set as a comments only line. Otherwise, the new CodeLine object will be fed with all attributes of the line: the label (if one exists), mnemonic, addressing mode, symbolic operand (if one exists), hex operand (if one exists), the comment (if one exists), and finally the line number. The line number is incremented during the loop and will be used for logging purposes and has no effect on the assembled code. Finally, the CodeLine object is also assigned a memory address (represented by the "pc_" variable) but this is a dummy value. This is because determining the memory address is beyond the scope of this part of the code and cannot be determined until the PassOne stage.

### Pass One
The primary purpose of this part of the code is to create the symbol table, which is needed so that the symbolic operands can be resolved to a memory address in PassTwo.

What error checking is done?

### Pass Two 
What error checking is done?
ASCII to binary file 


## Interpreter
### Binary file to ASCII conversion
(HW 5)
### Uses map to decode ASCII by opcode, addressing flag, and 12 bit addressing
(HW 3)
### Interprets the ASCII (executable) using an accumulator to generate an output
(HW 4)
