🖥️ 8-bit CPU Simulator
Computer Architecture Course Project

An interactive, web-based 8-bit CPU Simulator designed to demonstrate the fundamental working principles of a processor, including instruction execution, register operations, memory management, and the Fetch–Decode–Execute cycle.

The simulator allows users to write custom assembly programs, execute instructions step by step, and visualize changes in CPU registers, memory, and status flags in real time.

📌 Project Overview

The 8-bit CPU Simulator is an educational project developed for the Computer Architecture course.

Its primary objective is to provide a practical understanding of how a simple CPU processes machine instructions.

Instead of working with physical hardware, the simulator uses JavaScript to implement a virtual 8-bit processor that supports basic arithmetic, logical, memory, and control-flow operations.

Users can observe the internal execution process through an interactive graphical interface.

🎯 Project Objectives

The main objectives of this project are:

Understand the basic architecture and operation of an 8-bit CPU.
Demonstrate the Fetch–Decode–Execute instruction cycle.
Simulate CPU registers and status flags.
Implement basic arithmetic and logical instructions.
Demonstrate memory addressing and data manipulation.
Understand conditional and unconditional branching.
Develop a simple assembler to convert assembly instructions into machine code.
Visualize CPU operations through an interactive web interface.
✨ Key Features
1. 8-bit CPU Architecture

The simulator implements a simplified 8-bit processor with the following components:

Component	Description
Register A	8-bit accumulator used for arithmetic and logical operations
Register B	8-bit register used to store a second operand
Program Counter (PC)	8-bit register containing the address of the next instruction
Zero Flag (Z)	Indicates whether the result of a supported operation is zero
Carry Flag (C)	Indicates carry during addition or borrow during subtraction
Instruction Register (IR)	Stores the currently fetched instruction opcode
Memory	256 bytes of addressable memory
2. Fetch–Decode–Execute Cycle

The simulator demonstrates three fundamental stages of instruction processing.

Fetch

Retrieves the instruction opcode from memory.
Retrieves an operand byte when required.
Updates the Program Counter.

Decode

Identifies the instruction using its opcode.
Determines the operation to be performed.

Execute

Performs the specified operation.
Updates registers, memory, or status flags as required.
Changes the Program Counter for jump instructions.

The currently active stage is highlighted visually.

3. Two Execution Modes

The simulator supports two execution modes.

Mode A: Full Instruction Execution

Each step executes one complete instruction.
Fetch, Decode, and Execute are performed together.
The three stages are highlighted sequentially.

Mode B: Stage-by-Stage Execution

Each step executes only one stage.
Users can observe Fetch, Decode, and Execute separately.
Useful for understanding the internal instruction cycle.
4. Assembly Language Programming

The simulator includes a built-in assembly editor.

Users can:

Write custom assembly programs.
Use labels for branching.
Define initial memory values using DATA.
Convert assembly instructions into machine code.
View the generated machine code listing.
Receive assembly error messages.

The assembler uses a two-pass approach to identify labels and generate machine instructions.

5. Memory Visualization

The simulator contains 256 bytes of memory, displayed in a 16 × 16 grid.

Memory addresses range from 00 to FF in hexadecimal.

Visual indicators highlight:

Blue: Current Program Counter address.
Yellow: Memory locations modified during the current step.
White: Other memory locations.
6. Register and Flag Monitoring

The simulator displays the current values of:

Accumulator A
Register B
Program Counter
Zero Flag
Carry Flag

Register values are updated automatically during execution.

The 8-bit registers are displayed in both hexadecimal and binary formats.

Modified registers are highlighted to make changes easier to identify.

7. Execution Controls

The simulator provides:

Step: Execute the next instruction or stage.
Run: Execute the program automatically.
Pause: Temporarily stop automatic execution.
Reset: Restart the loaded program.
Speed Control: Adjust the execution interval.

The execution interval can be adjusted from 100 ms to 1000 ms per tick.

8. Execution Log

A dedicated execution log displays:

Fetched instructions.
Decoded operations.
Register updates.
Memory modifications.
Jump decisions.
CPU halt status.

This helps users understand the sequence of operations performed by the CPU.

🧠 Supported Instruction Set

The simulator supports 13 instructions.

Opcode (Hex)	Instruction	Description	Bytes
01	LDA addr	Load memory value into register A	2
02	LDB addr	Load memory value into register B	2
03	ADD	Add register B to register A	1
04	SUB	Subtract register B from register A	1
05	STA addr	Store register A into memory	2
06	JMP addr	Unconditional jump	2
07	JZ addr	Jump if Zero Flag is set	2
08	JNZ addr	Jump if Zero Flag is clear	2
09	INC	Increment register A	1
0A	DEC	Decrement register A	1
0B	AND	Bitwise AND between A and B	1
0C	OR	Bitwise OR between A and B	1
FF	HALT	Stop CPU execution	1

All arithmetic results are limited to 8 bits.

🛠️ Technologies Used
Technology	Purpose
HTML5	Structure of the simulator interface
CSS3	Styling, layout, and visual indicators
JavaScript	CPU simulation, assembler, and execution logic

The project is implemented entirely using HTML, CSS, and vanilla JavaScript, without external libraries or frameworks.

🚀 How to Run
Prerequisites
A modern web browser such as Google Chrome, Microsoft Edge, or Mozilla Firefox.
No additional software installation is required.
Steps

Step 1: Download or clone the project repository.

Step 2: Locate the HTML source file.

Step 3: Open the HTML file in a web browser.

Step 4: The simulator will automatically load the default Countdown example.

Step 5: Select an execution mode and click Step or Run.

The simulator runs locally without requiring an internet connection.

💻 Example Programs

The simulator includes two predefined assembly programs.

Example 1: Addition (5 + 3)
; Add two numbers: 5 + 3
 
DATA 20 5
DATA 21 3
 
LDA 20
LDB 21
ADD
STA 22
HALT

Execution:

Load the value 05 from memory address 20 into register A.
Load the value 03 from memory address 21 into register B.
Execute the ADD instruction.
Store the result in memory address 22.
Halt the CPU.

Expected Result:

Register A = 08
Register B = 03
Memory[22] = 08
Zero Flag = 0
Carry Flag = 0
CPU Status = HALTED
Example 2: Countdown (5 to 0)
; Countdown from 5 to 0
 
DATA 20 5
DATA 21 1
 
LDA 20
LDB 21
 
loop: SUB
JNZ loop
 
STA 22
HALT

Execution:

Load 05 into register A.
Load 01 into register B.
Subtract B from A.
Check the Zero Flag.
Repeat the subtraction while the result is not zero.
Store the final result in memory.
Halt the CPU.

Expected Result:

05 → 04 → 03 → 02 → 01 → 00
 
Register A = 00
Memory[22] = 00
Zero Flag = 1
CPU Status = HALTED

Note: Numeric operands are interpreted as hexadecimal by default. Use # for decimal values, such as #10.

⚙️ How the Simulator Works

The simulator follows a simplified CPU execution model.

Step 1: Program Assembly

The user writes assembly instructions in the editor.

The built-in assembler converts the instructions into machine code.

For example:

LDA 20
LDB 21
ADD
HALT

Generated machine code:

Address    Machine Code
00         01 20
02         02 21
04         03
05         FF
Step 2: Program Loading

The generated machine code is loaded into the simulator's memory.

The CPU registers and flags are initialized.

The Program Counter starts at address 00.

Step 3: Instruction Fetch

The CPU reads the instruction from the memory address specified by the Program Counter.

The Program Counter advances according to the instruction length.

Step 4: Instruction Decode

The simulator identifies the opcode and determines the corresponding operation.

Step 5: Instruction Execution

The CPU executes the instruction and updates the necessary registers, memory locations, or flags.

Step 6: Program Termination

Execution continues until the CPU encounters the HALT instruction or an unknown opcode.

📚 Computer Architecture Concepts Demonstrated

This project provides practical demonstrations of several important Computer Architecture concepts.

CPU Registers: Temporary storage used during instruction execution.
Instruction Set Architecture (ISA): Instructions supported by the simulated processor.
Program Counter: Tracking the next instruction address.
Instruction Cycle: Fetching, decoding, and executing instructions.
Memory Addressing: Accessing data using memory addresses.
Arithmetic Logic Operations: Performing arithmetic and bitwise calculations.
Status Flags: Representing zero results, carry, and borrow.
Control Flow: Implementing loops and conditional branches.
Machine Code: Representing CPU instructions using binary-encoded opcodes.
Assembly Language: Writing low-level programs using mnemonics.
⚠️ Limitations

The simulator is designed for educational purposes and does not represent a complete commercial processor architecture.

Current limitations include:

Only two general-purpose data registers.
A limited instruction set of 13 instructions.
Maximum memory capacity of 256 bytes.
No stack or function-call instructions.
No interrupts or input/output instructions.
No instruction pipelining.
No cache memory.
No hardware-level clock simulation.
No separate instruction and data memory.

The Fetch–Decode–Execute stages are simulated sequentially rather than through actual hardware circuitry.

🔮 Future Improvements

Potential improvements include:

Additional assembly instructions.
Stack pointer and stack operations.
More CPU registers.
Instruction pipeline visualization.
Clock cycle counting.
CPU performance statistics.
Breakpoint support.
Step-back execution.
Improved memory inspection tools.
Binary instruction visualization.
🎓 Academic Purpose

This project was developed as part of the Computer Architecture course to strengthen practical understanding of processor organization and instruction execution.

It connects theoretical concepts with an interactive simulation, allowing students to observe how assembly instructions affect CPU registers, memory, and program control.

👨‍💻 Project Information

Project Name: 8-bit CPU Simulator
Course: Computer Architecture
Project Type: Academic / Educational
Platform: Web Browser
Technologies: HTML, CSS, JavaScript

📄 License

This project is intended for educational and academic use. No specific software license has been declared.
