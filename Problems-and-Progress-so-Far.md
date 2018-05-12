# Midterm

## Progress and What's to come
As of now using Mbed I have the Stm32 microcontroller communicating quite comfortably with the Mpu 9255 chip. I am reading in calibrated gyroscope data and now my focus is on getting the accelerometer calibrated to use. After I have the accelerometer and gyroscope data calibrated I will focus on learning and using quaternions to get viable pitch, roll, and yaw outputs. Then I plan on getting the magnetometer working and I look forward to trying to account for magnetic interference. 

## Problems
As stated in the Stm32 page I had some issues with the toolchain I had originally went with. The SW4STM32 toolchain is a free open source development environment based around the eclipse IDE. I really enjoyed developing in this environment and I may come back after I familiarize myself with the low level apis a bit more. The main issue with this environment is that there is no built in serial communication between the console and the Stm32 board. I found that when I wanted to just read values a lot of my code was being compiler optimized out as it severed no reasonable purpose (to the compiler). This made debugging very hard except when I manually stepped through the program and observed the registers (this is a cool feature but many of the variables still get optimized out so it's hard to see what your functions are returning). Switching to Mbed allows me to call the serial functions to one, debug my code more easily, and two not have the compiler optimize out my code. Mbed still uses the same apis as before but relies heavily on the HAL versions which are more abstracted away from the hardware than the low level ones. 
More problems come from my current calibration and reading methods. The calibration makes the sensor readings a whole lot better however there is still room for improvement. The sensor reading themselves are still in their raw form and the math I tried to develop from my reference materials isn't quite working out. I will therefore try to learn how to do the math properly for pitch, roll, and yaw, which are much better measurements to feed into a flight controller system.


# ======== UPDATE ========
This is an update on the progress and the multitudes of issues I've had with this project. I unfortunately did not get a fully functioning drone, I also could not get the magnetometer working. 


#### Magnetometer Issues
This was a simple issue of improper shielding, as the accelerator/gyroscope/magnetometer combo was quite exposed. The motors I used are quite powerful and draw a lot of current therefore they generate great amounts of electromagnetic interference. This makes using the magnetometer very difficult though eventually one could compensate for the disturbances. 