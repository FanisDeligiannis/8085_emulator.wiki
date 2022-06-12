# LEDs

In order to use LEDs, you must output a number to address 30H.

LEDs work with complemented logic.
- Each 0 is an OPEN LED.
- Each 1 is a CLOSED LED.

Example:

```asm
MVI A,01010101B
OUT 30H
```

# Switches

The switches input is in address 20H

Example:

This program takes input from the switches, and outputs it to LEDs. Because LEDs work in a complemented logic, when a switch is UP, the corresponding LED is CLOSED.

```asm
LOOP:
    IN 20H
    OUT 30H

    JMP LOOP
```


# 7 Segment Display

## Loading values

### STDM

Using `STDM`, you can load 6 *numbers* to the display. The numbers should be in range 00H-0FH.

The data you want to load can be located anywhere in memory. Before calling STDM, load the address to double register DE.

Example:

Loads the numbers "123456" to the display.

```asm
ORG 0900H
    DB 1
    DB 2
    DB 3
    DB 4
    DB 5
    DB 6

ORG CODE

LXI D,0900H
CALL STDM
```

### STDC

Using `STDC`, you can load 6 *characters* to the display. The characters should be ASCII characters.

The data you want to load can be located anywhere in memory. Before calling STDC, load the address to double register DE.

Example:

Loads the "HELLO" to the display.

```asm
ORG 0900H
    DB "HELLO"

ORG CODE

LXI D,0900H
CALL STDC
```

## Showing values

In order to show the loaded values, you must use the subroutine `DCD`.

`DCD` only shows the loaded values for a frame of time. So, it needs to be called constantly.

All pre-defined subroutines that hang, call DCD while doing so.

Example:

Loads "HELLO" to the display and shows it forever.

```asm
ORG 0900H
    DB "HELLO"

ORG CODE

LXI D,0900H
CALL STDC

SHOW:
    CALL DCD
    JMP SHOW
```


# Keyboard

## KIND

Using KIND, you can read the pressed button. KIND waits until a button is pressed, then returns the value of the pressed button in the Accumulator.

Example:

This program reads a pressed button and shows it in the first position of the 7 segment display.

```asm
START:
    CALL KIND
    
    STA 0900H
    
    LXI D,0900H
    CALL STDM
 
    JMP START
```

## Directly from the keyboard.

In order to read from the keyboard directly, you must first specify which line you want to read, by outputting it to 28H.
Then, the pressed button will be in input address 18H.

In order to read Line 0, you do

```asm
MVI A,11111110B
OUT 28H
IN 18H
```

Now, the result will be in the accumulator.

- No button pressed:  A = 1111 1111B
- 0th button pressed: A = 1111 1110B
- 1st button pressed: A = 1111 1101B
- 2nd button pressed: A = 1111 1011B
- 3rd button pressed: A = 1111 0111B

Same goes for the next lines.

Example:

This program only reads line 0 and shows it in LEDs.

```asm
LOOP:
    MVI A,11111110B ; Line 0
    OUT 28H ; Scan line 
    IN 18H ; Get buttons
    
    CPI FFH ; Is any button pressed?
    
    JZ LOOP ; If no button is pressed, check again.
    
    OUT 30H ; If any button is pressed, show that result in LEDs

    JMP LOOP
```

## Interrupts

When a key is pressed, the keyboard sends the CPU a RST5.5 interrupt signal. Then, you can use one of the above methods to read from the keyboard

Example:

This program reads a number from the keyboard using interrupts, and shows it in the LEDs

```asm
ORG RST55
    JMP RST55_ROUTINE

ORG CODE

EI

MOV A,00001110B
SIM

MOV A,00B

LOOP:
    JMP LOOP

RST55_ROUTINE:
    CALL KIND
    OUT 30H
    
    RET
```