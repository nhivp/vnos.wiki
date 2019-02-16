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

# Chapter 4. Architecture
