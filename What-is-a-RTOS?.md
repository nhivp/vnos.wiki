## General RTOS Concepts

* RTOS is an OS intended to serve **real-time** application, typically _**without buffering delays**_.
* **rapidly switches** between tasks
* **response time**: _fast_ and highly _deterministic (predictable)_ reaction to external events
* Multitasking
* Manage tasks and resources

## What should be considered when choosing an RTOS?

* Responsiveness: depends on scheduling algorithm, interrupt latency, and context switch time.
* Available system resources: 
  * number of task
  * hard time response
  * RAM/ROM capacity
* Open source or professionally licensed
* Quality
  * Coding standards
* Safety Certification
* RTOS Vendor: Trust, quality of product, and quality of support is everything.

## Reference

* https://www.highintegritysystems.com/rtos/what-is-an-rtos/
* http://dev.ti.com/tirex/content/simplelink_academy_cc2640r2sdk_1_12_00_00/modules/rtos_concepts/rtos_concepts.html#additional-resources
* [Renesas - HW-RTOS and RTOS Tutorials](https://www.youtube.com/watch?v=b8I6y8sjhLw&list=PLgUXqPkOStPvUaPu-E6azm77i_Vj9AwX8)