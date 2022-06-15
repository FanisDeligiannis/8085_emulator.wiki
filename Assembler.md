# Instruction set 

[Basic instruction set of 8085](https://www.tutorialspoint.com/microprocessor/microprocessor_8085_instruction_sets.htm)

  

# Features

- All *Numbers* and *Addresses* can be defined as:

	-  *DEC number*

	-  *HEX number* followed by H

	-  *Binary number* followed by B
  

-  **ORG**  *Address* --- Following code / data will start at *Address*

  

-  *NAME*  **EQU**  *VALUE* --- Define a *NAME* that gets replaced by *VALUE* in code.

  

-  **DB** / **DW**

	-  **DB**  *8 bit number*

	-  **DB** '*character*'

	-  **DB** "*string*"

	-  **DW**  *16 bit number*

  

- Predefined EQU:
	- RST0 EQU 0000H
	- RST1 EQU 0008H
	- RST2 EQU 0010H
	- RST3 EQU 0018H
	- RST4 EQU 0020H
	- RST5 EQU 0028H
	- RST6 EQU 0030H
	- RST7 EQU 0038H
	- RST45 EQU 0024H
	- RST55 EQU 002CH
	- RST65 EQU 0034H
	- RST75 EQU 003CH
	- CODE EQU 0800H

- Comments with ***;***

- [Interrupts](https://github.com/FunIsDangerous/8085_emulator/wiki/Interrupts)

- [MACROs](https://github.com/FunIsDangerous/8085_emulator/wiki/MACROs)


# Specific Features

- Following the standard of the original 8085 assembly, LXI can also be defined as: `LXI rp,LABEL`. 

This is especially useful for defining tables/data that are not at a fixed location (for example when using ORG)

Example:

```asm
LXI D,HELLO
CALL STDC

LOOP:
    CALL DCD
    JMP LOOP

HELLO:
    DB "HELLO"
```