# Chapter 2. Introduction to Embedded Software Development

### What are inside typical ARM microcontroller?

* many difference things in a microcontroller. 
* The processor only takes less than 10% of the silicon area. The rest of the silicon area is other components such as:
  * Program memory (e.g. flash, eeprom)
  * SRAM
  * Peripherals
  * Internal bus infrastructure
  * Clock generation and distribution
  * Voltage regulator and power control circuits
  * Other analog components (ADC, DAC, ...)
  * I/O pads

* Some components can be invisible to software developer, due to it can be a support circuit for manufacturing tests.

### What you need to start

* Development suites
  * Compiler
  * IDE Debugger 

* Development board
* Debug adaptor
 * Debug adaptors: USB-JTAG adaptor, JATG/SW emulator, JATG In-Circuit Emulator (ICE), ....
 * The onboard USB debug adaptor. 

* Software device driver & example code & document & other resources
> Provided by microcontroller vendors
> Or the offical ARM website http://infocenter.arm.com

* Other equipments
  * LCD display modules
  * Wireless modules
  * ...

### Software flow

There are many ways to construct program flow for an application.
Below are some basic concepts:

* Polling
  * Called a "super loop"
  * This is very easy to setup and work well for simple applications
  * Lots of energy is wasted during the polling

* Interrupt driven
  * Can assign a priority for each task. So, the important tasks can be serviced immediately.
  * Better responsiveness.
  * The application can be sleep when no service is required.

* Multi-tasking systems
  * The application get more complex
  * multiple process can be executed concurrently

### Input, Output, and peripheral accesses

In modern microcontrollers, 

* Allow tuning the clock distribution, such as enable/disable clock of periperal
* Multiplexed I/O pins, mean that each I/O pins can be multiple purposes/functions.
* Enable/Disable interrupt and can configure the interrupt priority level.

### Cortex Microcontroller Software Interface Standard (CMSIS)

The aims of CMSIS include:

* Enhanced software compatibility - by having a consistent software infrastructure
* Enhanced software reusability
* Easy to learn
* Openess
* It is compliant with MISRA-C rules -> reducing bugs

# Chapter 3.Technical Overview

* Three-stage pipeline
  * instruction fetch,
  * decode,
  * and execution
* 32-bit address -> 4G address space
* Instruction set
  * Thumb (16-bit thumb instruction and the newer 32-bit thumb instruction)
  * Thumb-2 : allow mixture of 16-bit and 32-bit instructions.
* Bus interfaces on the cortex-m3/m4 processor
  * I-CODE: Primarily for program memory (Address from 0x0 to 0x1FFFFFFF)
  * D-CODE: Primarily for program memory (Address from 0x0 to 0x1FFFFFFF)
  * System: Primarily for RAM and peripherals (Address from 0x20000000 to 0xFFFFFFFF)
  * PPB: External Private Peripheral Bus (Address from 0xE0040000 to 0xE00FFFFF)
  * DAP: Debug Access Port
* Low power
* Memory Protection Unit (MPU)
  * Divide the memory space into a number of region and define the access permission for each of them.
  * Can set up MPU to protect data used by OS kernel.
* OS Support
  * built-in system tick timer called SysTick
  * stacked pointers
    * Main Stack Pointer (MSP): OS kernel and interrupt use it.
    * Process Stack Pointer (PSP): Application use it.
  * privileged / non-privileged operation modes

# Chapter 4. Architecture

### Programmer’s model

* Operation states and modes
    * The processor have 2 operation states and 2 modes.
    * Operation states:
        * Debug state: When the processor is halted
        * Thumb state: If the processor is running program code
    * Operation modes
        * Handler mode: When executing an exception handler, such as ISR
        * Thread mode: When executing normal application code
            * privileged thread mode
            * unprivileged thread mode
    * The separation of privileged and unprivileged thread mode is to provide a mechanism to safe-guard memory accesses.
        * e.g: OS kernel vs application task
    * 

### Registers

> Similarly to almost all other processors, registers inside the processor core to perform data processing and control.

* 16 general purpose register (32-bit)
    * R0 - R12
        * R0 - R7: low register
        * R8 - R12: high register
    * R13, SP (stack pointer): The selection of stack pointer is determined by special control register (CONTROL)
        * Main stack pointer (MSP): used in Handler Mode
        * Process stack pointer (PSP): used in Thread Mode
    * R14, LR (link register)
        * holding the return address when calling a function or subroutine
    * R15, PC (program counter)
* Special registers
    * These registers contain the processor status and define the operation states and interrupt/exception masking.
    * Special registers are not memory mapped, and can be accessed using special register access instructions such as MSR and MRS.
        ```MRS <reg>, <special_reg>; Read special register into register
        MSR <special_reg>, <reg>; write to special register```

    * Program status registers: All APSR, EPSR, and IPSR combined to xPSR
        * Application PSR (APSR)
        * Execution PSR (EPSR)
        * Interrupt PSR (IPSR)
    * *PRIMASK, FAULTMASK, and BASEPRI registers* are used for exception or interrupt masking.
        * PRIMASK: 
            * enable/disable all exceptions apart from NMI and HardFault exception. 
            * Used for enable/disable all interrupts for a time critical process.
        * FAULTMASK: 
            * blocks all exceptions apart from NMI exception. 
            * Used to suppress the trigger of further faults during fault handling.
        * BASEPRI: 
            * enable/disbale interrupt based on the priority level of interrupt. Interrupts that have the same or lower priority level still allow exceptions.

        ```
        x = __get_BASEPRI();   // Read BASEPRI register
        x = __get_PRIMARK();   // Read PRIMASK register
        x = __get_FAULTMASK(); // Read FAULTMASK register
        __set_BASEPRI(x);      // Set new value for BASEPRI
        __set_PRIMASK(x);      // Set new value for PRIMASK
        __set_FAULTMASK(x);    // Set new value for FAULTMASK
        __disable_irq();       // Set PRIMASK, disable IRQ
        __enable_irq();        // Clear PRIMASK, enable IRQ
        ```

        ```
        MRS r0, BASEPRI ; Read BASEPRI register into R0
        MRS r0, PRIMASK ; Read PRIMASK register into R0
        MRS r0, FAULTMASK ; Read FAULTMASK register into R0
        MSR BASEPRI, r0 ; Write R0 into BASEPRI register
        MSR PRIMASK, r0 ; Write R0 into PRIMASK register
        MSR FAULTMASK, r0 ; Write R0 into FAULTMASK register
        ```
    
    * CONTROL register
        * nPRIV (bit 0)
            * 0: privileged level in thread mode
            * 1: unprivileged level in thread mode
        * SPSEL (bit 1)
            * 0: Thread mode uses MSP
            * 1: Thread mode uses PSP
        * FPCA (bit 2)
            * 0: FPU has not been used in the current context.
        
        ```
        x = __get_CONTROL(); // Read the current value of CONTROL
        __set_CONTROL(x); // Set the CONTROL value to x
        ```

### Memory

### Interrupts and exceptions