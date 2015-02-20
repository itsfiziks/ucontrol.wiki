# Lab 1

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