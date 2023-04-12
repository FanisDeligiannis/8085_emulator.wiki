# GUI

You can resize, slide around and dock every single window inside the GUI. You can even take them out of the main window, or to a second screen.

# Code Editor

In the code editor you can write your code.

## Options

- **FPS**. FPS only affects the UI. Does not affect simulation. Only affects how many times Register Window, 7 segment display, memory editor etc. are updated.

- **CPU Clock**. The default CPU clock is 3.2mhz. This will affect the timing, so DELA/DELB and any other routines that rely on timing will change their behavior.

- **CPU Accuracy**. The simulator divides the clock cycles in steps. *CPU Accuracy* is how many steps it's divided in. If it's too low, DELA/DELB may be very inaccurate. If it's too high, there are too many "Sleep" system calls, and the simulation may drastically slow down. The "sweet spot" depends on the system, as well as operating system. A value between 100-500 should work really well for all systems.

- In the Code Editor "View" menu, you have the options to change palette, or change the size of the font. There is also an experimental feature, which colors labels when you use them.

## Breakpoints

In order to use breakpoints, simply press the number of the line you want to break at.

![image](https://user-images.githubusercontent.com/17364711/173231797-d296af31-eda0-4015-bb40-1670a3a38ab5.png)


## Update

As of v0.2.0-alpha, Code Editor has been updated to a [forked](https://github.com/santaclose/ImGuiColorTextEdit) version of the repo, and *a lot* of bugs have been fixed. There are some new features, as well.

One new features is, you can have multiple cursors. By pressing CTRL, you can click on multiple places in the codebase.

## Shortcuts

- **Undo**: CTRL+Z or ALT+Backspace
- **Redo**: CTRL+Y or CTRL+SHIFT+Z
- **Delete current line**: CTRL+K
- **Add Indentation at beginning**: CTRL+[
- **Remove Indentation from beginning**: CTRL+]
- **Copy**: CTRL+C
- **Paste**: CTRL+V
- **Cut**: CTRL+X or SHIFT+Delete (cuts selection, or entire line if nothing is selected)
- **Select All**: CTRL+A
- **Find and select next occurance**: CTRL+D
- **Find and select all occurances**: CTRL+SHIFT+D
- **Add another cursor in text**: CTRL+Click with mouse
- **Comment/Uncomment line(s)**: CTRL+/
- **Find in file**: CTRL+F
- **Find and replace**: CTRL+SHIFT+F. By pressing SHIFT+Replace button, you can **Replace All**

# Controls Panel

![image](https://user-images.githubusercontent.com/17364711/173231603-b39468c5-530e-4391-82ec-5450aed2faa8.png)

## Assemble

After writing your code, simply press the "Assemble" button.

Errors will pop-up in the code, and you can see the code being constructed in the [Hex](#hex-editor) window. 

## Run

You can press "Run" in a few cases:

- If the code is assempled and not running
- If the code is paused by the user
- If you are stepping though the code
- If the code is halted by an HLT instruction *OR* a breakpoint.

## Step

You can use "Step" in a few cases:

- If the code is assempled and not running
- If the code is paused by the user
- If the code is halted by an HLT instruction *OR* a breakpoint.

While stepping through the code, the current line of execution will be highlighted in the [Code Editor](#code-editor)

The OPCODE being executed and its bytes will also be highlighted in [Hex](#hex-editor) window

*Note: If you call a pre-defined subroutine, such as KIND, DELA, DELB etc., while stepping through the code, it will execute the entirety of it*

## INTR

The INTR button will send an INTR signal to the program being run. 

It can be done while running normally, being halted, paused or stepping.

In order for your program to capture it, you need to have enabled interrupts (`EI`), and also have defined a label `INTR_ROUTINE` in your program.

## Stop

Stop simply stops the execution of the current program.

After stopping, you can still see the last state of the CPU (LEDs, registers, [memory](#hex-editor) etc)

## Pause

Pressing this button will simply pause the CPU, no matter where it is currently executing code.

The next line of code to be executed, can be seen in the [Code Editor](#code-editor) just like when stepping.

In order to Unpause, you can press [Run](#run) to continue running normally, or [Step](#step) to continue by stepping through the code.


# Register Panel

![image](https://user-images.githubusercontent.com/17364711/210367973-547b8134-fc57-45bc-afb3-0738907e7631.png)

The register panel is updated in real time.

You can see all the registers and flags.

You can also see the same window in DEC, both singed and unsigned.

# Registers Binary Panel

![image](https://user-images.githubusercontent.com/17364711/210368083-985fc955-bbf8-400c-a3b3-b30dc1a580a2.png)

Under Windows/Registers(Binary), you can open this window to view Registers in binary mode. Bear in mind, this is a very wide window. 

Special thanks to FreeCap23 for that contribution.

# Peripherals

All peripherals are very straight-forward, and have Info regarding how they work.

# Hex Editor

In the hex editor, you can see the entire memory of your program. Both code and data.

![image](https://user-images.githubusercontent.com/17364711/173232373-dd0db858-3025-4bfe-9381-0722ce1411cd.png)

It is updated in real time.

By pressing an address, you can edit its value using your keyboard. Be careful doing that, especially when editing OPCODES.

You can see an ASCII representation of the values.

In the options, you can change
- How many columns of data there will be. By default it's 16, but you can make it smaller/bigger
- A data-preview for representing a certain memory range into any type (for example Unsigned Int).
- More