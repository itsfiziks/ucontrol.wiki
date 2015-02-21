# Lab 1

PART 1 BY MIGUEL GARCIA AND TEAM 209.

For part one, it was asked to design a circuit containing two LEDs and an external switch so that for every time the switch is pressed there would be an alternation between which LED is illuminated. 

After the Hardware Designer completed the detailed schematics pertaining to the connections, the Quality Assurance member tested the components that were required for the design implementation. 

It was discovered by the Quality Assurance member that the lower right side ground of the board was not not working. This was noticed by measuring the potential difference across the power pin of 5V (JP5) and ground. It was then decided to use pin 7 as ground for the circuit. 

After every hardware test was complete and every component was working properly, the code was implemented on the board. The implementation did not proceed as expected, for none of the LEDs would turn on. After almost two hours of troubleshooting, the problem was found and resolved. It was this section in the program that was preventing the right implementation. 


```c
int main(void)
{
    CurrState = run;
   void initLEDs();
   void initSW2();
   while(1){
   ….
   }
}
```

It turned out the the way this function was called was incorrectly formatted. One can see that the void inside of the main did not allow the main function to execute accordingly.   

Another problem that was faced during this part of the lab, was the fact that there was too much noise when it came to the switch pressing. As a result a capacitor was added to the design to aide the switch and make it more stable. The capacitor in parallel with the switch served to filter high frequencies resulting from the pressing of  the switch. 

****************************************************************************************************************
PART 2 BY MIGUEL GARCIA AND TEAM 209.

In the second part of the lab, there was an initial concern with the instructions. It was asked to “list the relevant control registers for controlling the LEDs in Part 2 of Lab1”. However the lab procedure for Part 2 asked to interface an LCD screen to display any character string specified. Therefore it was concluded that what the Pre-lab had a typo and it actually was referring to the LCD and not the LED. 


While working of the software for this part of the lab there were some challenges faced. There was trouble using 256 as the prescaler value to calculate appropriate value for PR2 using the formula (F_CY*TIME_DELAY)/PRESCALAR - 1 with one micro delay, in the  delayUs function. Through hand calculations it was soon discovered that when calculating the period register with the values of 256 as the prescaler and microsecond delay the PR value turned out to be negative. To fix this problem, a prescaler of 1 with a microsecond delay, obtaining the the value of 14. The number of delay*14 was then  stored in PR2 as shown below:

```c
void delayUs(unsigned int delay)
{
    TMR2 = 0; //According to the datasheet this should be reset automatically, but it does not sometimes.
    PR2 = delay*ONE_MICROSECOND; //Period register value calculated from lecture
    T2CONbits.TCKPS = 0; //prescalar 1
```

****************************************************************************************************************
PART 3 BY MIGUEL GARCIA AND TEAM 209

In this last section of the lab several software complications were faced while trying to display  the state all 16 characters to be used. To fix this problem, the time display was also added so that the state would only take the top 8 characters of the LCD, and the numbers take the rest of the characters. 

At first six 4 numbers were passed to the function: minutes, seconds, tenths and hundredths. This made the LCD start displaying character instead of numbers after 9 because the ASCII value of 10 is not the number 10. To fix this, two more volatile variables were created and used in the timer ISR to count minute tens and second tens. After this change the getTimeString() function now takes six arguments for displaying the second line of the LCD.
After the switch was pressed to change states from “Running” to “Stopped”, The LCD did not display the correct word on the first line only sometimes. This was fixed by refreshing the first line 10 times and then only updating the second line for the time. The reason for this might have been some timing issues that made the writing “Running” and “Stopped” function to stop executing.

Another issue was that Timer 1 was being used to cause a delay of 5 milliseconds. But Timer 1 is also used for counting the time that will be displayed on the LCD. The problem was that by calling the delay function the PR value was being changed, and then the timer was being turned off. So it looked like the program stopped running because it stopped updating the time. After that the delay function was just not called because the capacitor in hardware is debouncing the circuit, so no need to delay to debounce.
The CNInterrupt was executing code on the “RELEASED” state of the switches, and since there are two switches, when one is being pressed the other one is in its release state. This caused code execution that was not intended, such as changing states with the “RB5” switch. This was fixed by executing the code corresponding to each switch on the button press instead of release.


*********************************************************************************************************

**Lab 1 5V source:**

It is not really a big issue but when doing the pre-lab we were not too sure from where the source for the 5V would be coming from. It is located in the jumper switch labeled JP2, there are 3 pins and the 5V source comes out from the left-most pin. For our ground we used pin 8 on the development board.

**Part 1 problem:**

When testing our code for the LED circuit, one of the LEDs turned on but when the switch was pressed nothing happened. The problem was that the input cable for the switch was connected at the wrong pin. The switch should be connected to pin 6 on the development board.

**Lab 1 Part 2 Software issue:**

When initializing the LCD if the LCD only displays solid bars on top or displays some solid bars and the cursor is blinking when it should not, or if there is any problem when initializing the LCD you should check all your hexadecimal numbers used as well as any bitwise operators, make sure you are using the correct one. One problem our group had was that we used an 'or' operator where we should have used an 'and'. The problem in our code was that there used to be '|'s where the '&'s with asterisks around are at. This caused our LCD to initialize incorrectly.

```c
 void writeFourBits(unsigned char word, unsigned int commandType, unsigned int delayAfter, unsigned int lower)
{
    if(lower){
        LCD_DATA=(0x0FFF & LCD_DATA) | ((word **&** 0x0F)<<12);
    }
   else{
        LCD_DATA=(0x0FFF & LCD_DATA) | ((word **&** 0xF0)<<8);
   }
```


**Part 2 LCD Display:**

If your LCD display displays "c", then "**ello!**", and then "hello!" and you believe your code is correct, try to add some code right before you type the first hello.

`moveCursorLCD(0, 0);                                                                                printStringLCD("Hello!");`


**Part 3 Error:**
 When connecting the circuit for part 3 our group ran into a problem. Nothing worked as it should have. The problem was that the cable that was supposed to be connected to the 5V source was not connected at the right place. If nothing works and it did before, be sure to double check the connections in your circuit.


**Part1 Error:**
When we were initially connecting the switch to the board, the switch was not doing anything. Then we realized that we had short circuited the switch so that voltage was constantly running through the switch at all times.
Also we didn't enable the pull-up resistor in our software causing the pin to be a floating pin.

**Part2 Error:**
An issue that we encountered was we were not able to get the LCD to initialize. We didn't initialize the enable changes as well as the command type changes. Once we corrected this, we still had a few issues that took us awhile to fix. Our delays were not working, which was causing the LCD not to work. Make sure that you have your delays working!!

**Part3 Error:** 
When we were trying to build our project we encountered a very odd error. We were receiving an "unexpected token" error for the typedef and CONFIG statements at the beginning of our main.c file. After trying to debug the issue, we eventually made a copy of the project and manually rebuilt the project. This time the project was built line by line(and tested line by line) which eventually lead to the whole project running and working correctly in the end.