If you've used MICROLAB TSIK before, this page will explain how to convert your knowledge and programs.

# GUI

- You can edit the memory during runtime. You can press a location in memory and use your keyboard.

- Registers update in real time.

- Every window is movable, and customizable. You can even move it to a different screen!

# Peripherals

All addresses of peripherals, become port addresses.

## LEDs

- `STA 3000H` -> `OUT 30H`

## Switches

- `LDA 2000H` -> `IN 20H`

## Keyboard

- `STA 2800H` -> `OUT 28H`

- `LDA 1800H` -> `IN 18H`

- The keyboard also triggers Interrupt 5.5 when a key is pressed. [More info](https://github.com/FunIsDangerous/8085_emulator/wiki/Peripherals#interrupts)

## Display

- While you can use `STDM`, `DCD` in the same way, you can also write directly to the display, using port addresses 50H-55H. *NOTE:* The data you load **must** be an ascii character.

- There's also [`STDC`](https://github.com/FunIsDangerous/8085_emulator/wiki/Peripherals#stdc), [`CLEARDISPLAY`](https://github.com/FunIsDangerous/8085_emulator/wiki/Predefined-Subroutines#cleardisplay)

## Beep

- [`BEEPFD`](https://github.com/FunIsDangerous/8085_emulator/wiki/Predefined-Subroutines#beepfd) allows you to specify frequency, duration.

# Features

- There are [MACROs](https://github.com/FunIsDangerous/8085_emulator/wiki/MACROs).

- [IF directive](https://github.com/FunIsDangerous/8085_emulator/wiki/IF-ELSE-ENDIF-directives)

- Undocumented instructions: `DSUB` (HL = HL - BC). [More Info](https://github.com/FanisDeligiannis/8085_emulator/wiki/Assembler#instruction-set)

# Syntax differences

- Syntax is a lot more forgiving. `MVI B, 10H` is **NOT** an error.

- A number can be base 2,10,16. It's not necessary that it's HEX. [More info](https://github.com/FunIsDangerous/8085_emulator/wiki/Assembler#features)

- `EQU name,value` -> `name EQU value`

- LXI can take in a label. There's an example in "TABLE_USING_LXI.8085"