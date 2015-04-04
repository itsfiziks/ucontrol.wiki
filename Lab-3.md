# Lab 3
Please include the Lab 3 wiki here.












# group 201

### ADC issues p1
There were not too many issues in part 1. One issue was the ADC not working properly after being switched from sampling single values to using all 16 buffers to get an average reading. The issue was that the ADC register AD1CON2bits.SMPI was still set to 0 and need to be changed to = 0b1111 to interrupt at the end of filling 16 buffers. Another main issue with the ADC was that a recursive print function that was written was not properly printing floating point numbers. The fix was finding the built-in C function sprintf to convert floats to char arrays to print which worked very nicely.

### LCD freezing issue p2
Bigger issues arose in part 2. The one major issue that took place besides deciding how to make the lab work the way described in the lab procedure was an issue of changing states. Whenever a change in state was made by button-press, the ADC value would freeze, the LCD would display a constant number no matter what setting the potentiometer was turned to, and the motors would run at the speed they were at regardless of the potentiometer. Another problem cause by the same issue was that the LCD would print random characters on reset and would only sometimes work. A great suggestion was made that maybe the delay functions were colliding -- the same delay functions used by the LCD functions utilized timer1 while button de-bouncing was also using that same delay function. It seemed like timer1 was being called at times from different places -- this was especially an issue because the LCD needed to print so frequently based on ADC buffer readings. Initializing timer4 to be used as a delaying timer to separate timer uses fixed this issue and everything was resolved from there with no further issues.




#Group 213
###Part 1:
A main problem we ran into was setting up the PWM. The wheels were not rotating, so we had use the DMM to test the voltage values for that current pin and concluded with 0 V. The issue was solved by testing different pins by trial and error. For example, some of the non-working pins were: 4,5,9,10,11,21. The final working pins were 7, 17.

Another problem we had was controlling the LCD contrast. The LCD contrast was controlled by the potentiometer and when the potentiometer voltage reached about 1.2 Volts the display was not visible. We solved the problem by connecting the LCD pin 3 to PIC24F pin 8(ground). The LCD was now visible on any voltage value. 

###Part2:
Pin17(PWM)controls the left wheel speed and does not work correctly when pickit 3 is connected to J6. No voltage was detected on pin 17 when pickit 3 is connected. When programming the device, make sure you programmed it on stand-alone mode and remove the pickit3. Here are the procedures that we used to program it in stand-alone mode:

*(LAB 0) Procedures:
1.	Place SW2 on the 16-Bit 28-Pin Starter Development Board is in the “PROGRAM” position. 
2.	Click on to program your device 
3.	Once programming is complete, SW2 must be switched back to the “USB/Debug” position for UART communication via the USB bridge. Otherwise, nothing will appear in your terminal. 
4.	At this point, you can remove the PICkit3 connected to J6 of the board. 
5.	If your program is still working this means you have successfully program your device in the stand-alone operation. 
6.	Push the “RESET” switch if you want your board to start working.
