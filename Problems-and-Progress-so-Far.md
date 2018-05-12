# Midterm

## Progress and What's to come
As of now using Mbed I have the Stm32 microcontroller communicating quite comfortably with the Mpu 9255 chip. I am reading in calibrated gyroscope data and now my focus is on getting the accelerometer calibrated to use. After I have the accelerometer and gyroscope data calibrated I will focus on learning and using quaternions to get viable pitch, roll, and yaw outputs. Then I plan on getting the magnetometer working and I look forward to trying to account for magnetic interference. 

## Problems
As stated in the Stm32 page I had some issues with the toolchain I had originally went with. The SW4STM32 toolchain is a free open source development environment based around the eclipse IDE. I really enjoyed developing in this environment and I may come back after I familiarize myself with the low level apis a bit more. The main issue with this environment is that there is no built in serial communication between the console and the Stm32 board. I found that when I wanted to just read values a lot of my code was being compiler optimized out as it severed no reasonable purpose (to the compiler). This made debugging very hard except when I manually stepped through the program and observed the registers (this is a cool feature but many of the variables still get optimized out so it's hard to see what your functions are returning). Switching to Mbed allows me to call the serial functions to one, debug my code more easily, and two not have the compiler optimize out my code. Mbed still uses the same apis as before but relies heavily on the HAL versions which are more abstracted away from the hardware than the low level ones. 
More problems come from my current calibration and reading methods. The calibration makes the sensor readings a whole lot better however there is still room for improvement. The sensor reading themselves are still in their raw form and the math I tried to develop from my reference materials isn't quite working out. I will therefore try to learn how to do the math properly for pitch, roll, and yaw, which are much better measurements to feed into a flight controller system.


# Final
This is an update on the progress and the multitudes of issues I've had with this project. I unfortunately did not get a fully functioning drone, I also could not get the magnetometer working. 

#### Size Issues
As can be seen on my home page [here](Home), my microcontroller board takes up a lot of space. This forced me to put my battery on the inside of the drone frame which caused many routing issues. The power distribution board is suppose to be in the center of the frame so cables have a relatively same run length. But as can be seen below the battery is preventing that and thus some power lines are way longer than they need to be. This adds extra weight and makes for a more messy look. 
![Side View](https://github.com/princeKhale/ECE387/blob/master/References/Coptor%20Images/Side_View.jpg)


#### Magnetometer Issues
This was a simple issue of improper shielding, as the accelerator/gyroscope/magnetometer combo was quite exposed. The motors I used are quite powerful and draw a lot of current therefore they generate great amounts of electromagnetic interference. This makes using the magnetometer very difficult though eventually one could compensate for the disturbances. 

#### More on Mbed
Mbed OS is a very intuitive platform to use and develop for. It helps add a layer of abstraction to most of the system and offers many great features and libraries. This all comes at a cost however as this layer of abstraction can hinder any attempts at debugging lower level issues. That's where the real issues of my endeavor lie. In order to control the ESC's precise PWM signals must be generated at a certain pulse width and frequencey to adhere to protocols. The ESC's I use come with firmware flashed on the microcontroller of the ESC and therefore only listen to certain protocols. These protocols are open source material and can therefore be mimicked but using the pwmOut library of Mbed has proven to have inconsistent results at best. If I were to continue this project I feel that the use of the LL drivers that deal with the PWM registers directly. 

#### Moving Forward and Looking back
Looking back I have learned a lot this semester in Embedded Systems, I've also re-honed some of my previous skills. I feel that I've gotten much better at soldering and that my C/C++ understanding as been improved. If I wanted to help the project progress I must learn how to use something other than Mbed. Mbed is a great place to start but is too abstracted for a true embedded system. This would mean I have to learn how to manage all on board devices in a way a simple RTOS does in order to really know what the system is doing. All in all I had fun with this project and look forward to continuing it in the summer maybe or senior design with the hopes of reaching my final goals.   