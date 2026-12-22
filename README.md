# Advanced Embedded Topics

Labs on how Arm Cortex-M processors work inside, with reusable drivers for two STM32 families.

## Labs

| Lab | What it shows |
|---|---|
| [CPU access levels](<Labs/Access Level>) | Switching to unprivileged mode and what happens on access to a privileged peripheral |
| [Stack pointers](Labs/STACKMEMORY1) | Splitting the stack in two and switching from the main (MSP) to the process stack pointer (PSP) |
| [ITM and SWV](<Labs/ITM/Test SWV>) | Trace output through the debug interface |

These are the mechanisms an RTOS uses to separate tasks from the kernel.

## Drivers

| Target | Modules |
|---|---|
| [STM32F103 (Cortex-M3)](COTS/STM32F103C8-CortexM3) | RCC, GPIO, NVIC |
| [STM32F446RE (Cortex-M4)](COTS/STM32F446RE-CortexM4) | RCC, GPIO, NVIC |

## Author

Ahmed Maher, mechatronics and embedded systems engineer
