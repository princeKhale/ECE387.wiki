# ESC 

## What are ESC's?
An ESC (Electronic Speed Controller) is a circuit that manages BLDC (Brushless D.C.) motors. These controllers can either be purely analog or have digital components. 


Here we have a picture of a basic digital BLDC ESC. The motor is a sensorless BLDC, more on this later. Despite being called a DC motor a BLDC actually runs on three phase AC power. These three phases are on two at a time with one phase what is called floating, where the state of the phase is neither at VCC nor Ground. To achieve this a 6 MOSFET circuit must be used with three high side FETs, and three low side FETs. High and low side just indicates what side of the circuit the FETs are controlling, VCC for high side and Ground for low side. As you can see from the diagram below when we have neither the high side or the low side of a phase on then that phase would be considered floating. If we turn on the high side of one phase and the low side of another current can flow from the high side phase through the motor to the low side phase. This induces a magnetic field in the motor's coils and causes the motor to turn. As the motor turns the optimal phases to be on changes and thus we have to switch which FET is high side and which is low side. How do we know when we should change the phases? Well in what is call a sensorless BLDC motor we use what is called the BEMF (Back Electromotive Force). When the motor spins this creates a changing magnetic field which induces a current in the floating coil, it's the same process that drives the motor just backwards. 



![Esc Diagram](https://github.com/princeKhale/ECE387/blob/master/References/ESC's/arduino-sensorless-brushless-dc-motor-control-diy-esc-1024x708.png)
*Source: https://simple-circuit.com/arduino-sensorless-bldc-motor-controller-esc/*


From this current, which creates an opposing voltage drop, a microcontroller, here an Arduino, could measure and figure out which phase should happen next. This voltage drop is usually very weak and often a comparator amplifier is used to strengthen the signal. Here the Arduino has a built in comparator and thus does not need external hardware. This allows the motor to run smoothly but there are issues with this method. One issue is when the motor is not spinning there is no induced current on the floating phase and therefore the microcontroller has no idea which phase should come next. To overcome this the ESC just guesses which phases should be on and sends a low amount of power to the motor. Even if the guess was wrong the mircocontroller still will be able to tell where in the phase pattern the motor is. 


Often times drone motors are relatively high voltage (for a microcontroller) and high current devices. This is why MOSFETs are used to drive them. However the switching speed and the overall effectiveness of the FETs is determined by how fast and how strong their gate voltage can be driven. A microcontroller is usually insufficient when it comes to driving these FETs therefore a gate driver IC is used in-between the microcontroller and the FETs. The microcontroller sends out a PWM signal to the gate driver which then amplifies and sends the amplified signal to the MOSFETs. The microcontroller is protected from the high voltage and high current side of the circuit as these gate drivers often have protection circuitry. 