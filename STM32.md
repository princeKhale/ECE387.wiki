# What is it?
The Stm32F767zi is an ARM development platform that is based on an ARM Cortex-M7 processor core. The Stm32 gives developers the power of 32-bit applications on a microcontroller. 
[[/References/Images/Stm32f767Zi.PNG|ALT TEXT]]

# Why this Board?
I chose this board because it has everything I need and a ton more. I plan on ultimately using this development board as the flight controller for my drone. As a flight controller the Stm32 will have to manage all incoming data from sensor, monitor power levels, regulate motor speed, communicate with a ground station, and try to keep the drone in an upright flying pattern. This is a lot of stuff to do and an 8-bit 16 MHz microcontroller such as the ATmega328p simply wouldn't cut it. This board has a 216 MHz clock rate, is 32-bits, and has a whopping 512 Kbytes of SRAM. 

# How to Develop for this Board
At first I was using the openSTM32 toolchain through the eclipse IDE; however this would prove to be a problem (more on that later). Now I am using a system called Mbed which is a lightweight embedded OS for ARM microcontrollers. Mbed has several libraries that are easily importable and usable in a developer's C and C++ applications. This simply adds a layer of abstraction to how I was developing before.  

