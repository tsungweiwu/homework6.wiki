CSCE240 Advanced Programming Techniques
27th November 2018
Goal: {

	-	Homework 6
}

-	Read assembly language source code into executable binary adotout file.

1. First step is to read through everything to create a symbol table.
2. Invalid Symbols check, cannot define a symbol more than once, cannot go to a symbol that isn't there.
Undefined symbols, check in Second Pass.
-	Build a symbol table and go back to it in Pass Two.

3. Second Pass you read line by line, then you start filling in the data of that instance for that class. (Address cannot be bigger than 4095)
-	If you see an ORG then the object of the ORG is a hex operand.
Longer than 5 char its illegal.

ERROR Checking:
-	Opcode mnemonics must be legal machine instructions.
-	Must not only keep the 10 instructions but also the DS, ORG, etc..
-	Need something to say that you found an END statement.
-	Look up the mnemonic and flag if it doesn't exist.
-	Blank or Star * for the addressing.
-	Incorrect instruction, Prob mis-typed so the right thing to do is bump the PC and keep going. You can spit out the error at PC location without stopping the program from running every single time.

One minor glitch is a line that is entirely a comment. 
std::getline

Extra Files:
	Choose one person to upload the code.
	Write a documentation of the program. Who did what and etc.
	Self Criticism Documentation, emailed to Buell personally.
	(20%) Write a user manual for non geeks on how this program works. How to run the program and basically what it will do.
	(20%) Write a system manual 4-5 pages (if you're gonna go in and modify, what is the structure of this code.)

Update symbol table {
	See symbol at left column, you assign a value to the map.
	Second time you see the symbol it is multiply defined.
	So you have to do something to store that error, and how are you going to store that error.
	You could change the value to the negative value of the first.
	store a dummy value in there.
	Yes this is a symbol but its defined in more than one place.
}

SetNewPC {
	If you encounter ORG instruction you set new PC	
}
