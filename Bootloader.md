# Bootloader

During assemble time, the following program is assembled before your source code. 

It contains:
- [Defines](#Defines)
- [Default Entry Point](#default-entry-point)
    - [Program entry point](#program-entry-point)
    - [Interrupts](#interrupts)

---

# Defines

```asm
RST0 EQU 0000H
RST1 EQU 0008H
RST2 EQU 0010H
RST3 EQU 0018H
RST4 EQU 0020H
RST5 EQU 0028H
RST6 EQU 0030H
RST7 EQU 0038H

RST45 EQU 0024H
RST55 EQU 002CH
RST65 EQU 0034H
RST75 EQU 003CH

CODE EQU 0800H
```

All the RST defines are according to [8085 Interrupts](https://www.tutorialspoint.com/microprocessor/microprocessor_8085_addressing_modes_and_interrupts.htm) and [8085 RST instruction](https://www.tutorialspoint.com/restart-instructions-rstn-in-8085-microprocessor). More in [Interrupts](#interrupts)

CODE is defined as the start of code, at memory 0800H


# Default Entry Point

## Program entry point

The entry point of our 8085 program is at memory 0000H.

On our bootloader, we define 0000H as:

```asm
ORG RST0
    JMP CODE
```

This means that when executing a program, the first line that is executed is `JMP 0800H`. 

Your program should start at 0800H (CODE).

## Interrupts

The default code for interrupts is as follows:

```asm 
ORG RST1
	RET
ORG RST2
	RET
ORG RST3
	RET
ORG RST4
	RET
ORG RST5
	RET
ORG RST6
	RET
ORG RST7
	RET
ORG RST45
	RET
ORG RST55
	RET
ORG RST65
	RET
ORG RST75
	RET
```

That means even if you unmask and enable an interrupt, if you don't overwrite the code, it'll still work but with no effect.

In order to overwrite them, you can simply:

```asm
ORG RSTx
    JMP YOUR_ROUTINE
```

This should be at the top of your program. Don't forget to `ORG CODE` afterwords.


# Final

Bootloader ends with:

```asm
ORG CODE
```

That means including it in your code is optional.

It is only required if you use ORG for any other reason (such as interrupts).