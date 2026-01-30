# stm32f407xx_custom_bootloader
This project aims to explore the way a program is loaded and linked on a STM32F407VG0-DISC1 board. It contains a hand written linker-script, reset handler that initializes the .bss and .text and calls the user application main function.

For simplicity, the user application in this program is just a LED scheduler project that I did in the past. The main goal was to explore how linker scripts, vector table placement, and the reset handler work to initialize the program
before main() is called.

# Implementation
This project is written in entirely in C. The linker script places the appropriate sections in Flash memory and RAM and the reset handler handles the initialization.

# Background
I wanted to do this project to learn more about linker scripts and how the different sections in a program are placed into the MCU memory. As well as learn more about what happens before main() is called in an MCU application.

# Known Issues


# ***TODO***
