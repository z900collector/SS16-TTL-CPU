# Functional Units

## Official Definition

In CPU design, a functional unit (also called an execution unit) is a distinct block of circuitry within the processor that performs specific operations or calculations required by computer programs.
These units act as specialized workers, handling tasks such as arithmetic, logic, data movement, or memory management, allowing the CPU to process instructions efficiently. ⁠

Key functional units typically include:
- Arithmetic Logic Unit (ALU): Performs integer arithmetic (addition, subtraction) and logical operations (AND, OR, NOT).
- Floating-Point Unit (FPU): Handles complex decimal and floating-point calculations for scientific or graphical tasks.
- Control Unit (CU): Directs the flow of data and coordinates the activities of other units by decoding instructions.
- Registers: Provide ultra-fast, temporary storage for data and instructions currently being processed.
- Bus Interface Unit (BIU): Manages communication between the CPU, memory, and input/output devices.

Modern processors often contain multiple identical functional units (e.g., several ALUs) to enable parallel processing, where multiple instructions can be executed simultaneously.

## Functional Units in the SS16 design

Most TTL CPU projects view the CPU as a single controlled entity with a single controller responsible for every device synchronised to the main clock. In reality, multiple operations can be completed on their own, independant of a central control.

In this design, the Instruction fetch is the primary task of the CPU, as each instruction is fetched, it is passed onto the decode logic, this represents two distinct processes, and once the execution phase has begun, there is no need for the fetch logic to wait, it can go and increment the [Program Counter](/Program_Counter) and begin to fetch the next instruction.

## Actual Functional Units 

The following are capable of completing their task semi independant of other processes within the CPU:

- [Program Counter](/Program_Counter) Fetch and Increment
- [Stack Pointer](/Stack_Pointer) PUSH/POP, CALL/RET & Reset.
- [Register](/Registers) INC/DEC and ALU operations.
- Instruction pipelines
- Read and Write of User RAM.
- Memory Management Unit

## Interactions between functional Units

Functional Units should be able to complete execution and return control to IR fetch with some degree of independance, usually within the last few clock cycles of the operation at hand.

During the fetch stage, if an instruction requires the PC value, then knowing this at the pre-decode stage (selecting the IR Latch using the "Type" bits), means the PC value can also be stored at the same time as can the Flag bits.
If an instruction of the same type is fetched while one is in the execution pipeline, then the fetch can be stalled. This does not stop the execution units from independantly operating as they are a separate unit with their own clock cycle ring counter and once the current instruction has been processed the fetch of the next instruction (of the same type) can continue.

*Updated* 2026-12-07
