MACROs can be used as [Assembly-time](#assembly-time) MACROs, or [Run-time](#run-time).

# Features

- A MACRO can CALL or JMP to any *LABEL* outside of it's body.
- A *LABEL* declared inside a MACRO's body, ***cannot*** be used outside of it.
- If a *LABEL* exists outside the MACRO, it ***cannot*** be re-declared inside of it
- A MACRO can use any defines (*EQU*) that have been declared outside of it's body.
- A define (*EQU*) declared inside a MACRO's body, ***cannot*** be used outside of it.
- If a define (*EQU*) exists outside the MACRO, it ***can*** be re-declared inside of it. But once outside the MACRO's body, the original value of the define will be reinstated.
- An argument could be anything:
    - Register
    - Double Register
    - Number / Character / String
    - Instruction
    - Label
    - Anything else you can imagine.
- Inside the MACRO, you can have anything:
    - ORG / DB / DW
    - All instructions, including PUSH/POP
- Things you can't have inside MACROs:
    - Interrupt routines


# Syntax

The syntax of a MACRO is defined as:

```asm
(MACRO_NAME) MACRO (ARGUMENTS)
    ; MACRO's body. This is where the code goes.
ENDM
```

and the syntax of calling a MACRO is:

```asm
MACRO_NAME (ARGUMENTS)
```

An example of this syntax in practice:

```asm
ADD_3 MACRO Q ; A MACRO called ADD_3 that takes an argument Q
    INR Q ; As the name suggests, it increments Q three times.
    INR Q ; Q could be any register
    INR Q
ENDM

MVI B,00H

ADD_3 B
```

# Run Time

This is more widely used and most useful. The code inside the MACRO is *inserted* wherever that MACRO is used.

This should (ideally) not contain ORG / DB / DW.

It's best explained through examples.

## Examples

### Swapping two Double Registers

This MACRO takes the content of any 2 double registers, and swaps them.

```asm
SWAP_DR MACRO DR, DQ ; A MACRO that swaps two double registers
                     ; It takes in a double register DR 
                     ; and a second double register DQ
    PUSH DR
    PUSH DQ
	
    POP DR ; We POP in the opposite order than we push to swap them
    POP DQ
ENDM

LXI B,0000H
LXI D,FFFFH

SWAP_DR B, D
SWAP_DR B, H
```

### Add a number to ANY register (except A)

This **does not** affect any flags.

The result is saved in the Register that's being added to.

The reason it doesn't work for Register A is because we PUSH/POP PSW, so the result would be overwritten

There is no reason to use it on Register A, as you can just use ADI.

```asm

ADDN MACRO R,n     
    PUSH PSW
    
    MOV A,R ; Get our register R into the accumulator
    ADI n ; Add n to it
    
    MOV R,A ; Save it back on our register R
    
    POP PSW ; Get back original A and flags
ENDM

MVI H,00H
ADDN H,05H ; H = 05H
ADDN H,01H ; H = 06H
```

### Jump if zero

This **does** affect register A and flags.

This example demonstrates that a MACRO has access to LABELS outside of it.

```asm
JMPIFZERO MACRO R,label
    MOV A,R ; We move R into A
    CPI 00H ; We compare it with 0
    JZ label ; if it IS 0, we JMP to "label".
ENDM

MVI D,01H
MVI E,00H

JMPIFZERO D,ZERO ; D = 1 so it will NOT jmp!
JMPIFZERO E,ZERO ; E = 0 so it WILL jmp!


ZERO:
    ; CODE
```


### *EQU* Demonstration

```asm
NUMBER EQU 01H ; NUMBER = 01H

M1 MACRO 
    MVI A,NUMBER 
ENDM

M1 ; A = 01H

M2 MACRO
    NUMBER EQU FFH ; NUMBER inside the MACRO = FFH, but STILL: NUMBER outside the MACRO = 01H
    MVI A,NUMBER
ENDM

M2 ; A = FFH
MVI B, NUMBER ; B=01H. 
; The EQU inside the MACRO does not affect the one outside of it.
```

### Run an instruction on ALL registers

This is a demonstration of how an argument could even be an instruction.

Not a very useful example, but there are some use cases it could be useful.

```asm
DO MACRO INSTR
    INSTR A
    INSTR B
    INSTR C
    INSTR D
    INSTR E
    INSTR H
    INSTR L
ENDM

DO INR
DO INR
DO DCR
```

### Errors

#### Labels

```asm
DELAY MACRO ; This MACRO delays for FFH ms.
    MVI A,FFH
    START:
        DCR A
        CALL DELA
        JNZ START
ENDM

DELAY
JMP START ; ERROR: LABEL "START" NOT FOUND!
```

#### EQU

```asm
TEST MACRO R ; This MACRO loads the number 10 to any register
             ; Using an EQU.
    NUMBER EQU 10H
    MVI R, NUMBER
ENDM

TEST A

MVI B,NUMBER ; ERROR: Expected a number, got: NUMBER
```

# Assembly Time

Assembly-time MACROs only affect your program during assembly. 

What makes it "Assembly Time"? This MACRO, will not add any code to your program.

There are some use cases for this, but not too many *yet*

Should only be used at the top of the program, as they usually require "ORG". Do not mix the 2 types of MACROs.

Examples:

```asm
WRITE MACRO addr,val
    ORG addr
    DB val
ENDM

WRITE 0900H,"HELLO"
WRITE 0910H, "GOODBYE"

ORG CODE

; Main program

```
