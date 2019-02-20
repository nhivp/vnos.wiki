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

