# ESC 

## What are ESC's?
An ESC (Electronic Speed Controller) is a circuit that manages BLDC (Brushless D.C.) motors. These controllers can either be purely analog or have digital components. 


Here we have a picture of a basic digital BLDC ESC. The motor is a sensorless BLDC, more on this later. Despite being called a DC motor a BLDC actually runs on three phase AC power. These three phases are on two at a time with one phase what is called floating, where the state of the phase is neither at VCC nor Ground. To achieve this a 6 MOSFET circuit must be used.  



![Esc Diagram](https://github.com/princeKhale/ECE387/blob/master/References/ESC's/arduino-sensorless-brushless-dc-motor-control-diy-esc-1024x708.png)
*Source: https://simple-circuit.com/arduino-sensorless-bldc-motor-controller-esc/*
