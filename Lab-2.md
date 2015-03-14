# Lab 2
Please include the lab 2 Wiki here.

## Keypad errors

**Problem:** Every time a key is pressed, the microcontroller picks up the key press, but it also picks up the key release. This prints a number to the LCD when pressed, but the release also prints something as well. 

**Solution/Explanation:** Sometimes the microcontroller will register a keypress as soon as the program is loaded. This likely has something to do with the way it was initialized. In this case, it starts of waiting for a button release rather than a press. To get rid of this, use the fact the scanLCD function returns a -1 to make sure that the microcontroller does not begin waiting for a release when no key has been pressed. A solution would look like:

```c
c = keypadScan();
if(c == -1){
     state = waitForPress;
}
else{
     state = waitForRelease;
}
```

---
**group 201**

lab2part1:

To isolate each row to determine which key was pressed for the scanKeypad function, ODCs were turned on for the row to be isolated while the other rows were turned off. We thought this would allow us to pinpoint which key was pressed, but after debugging, it turned out that other rows were not turned off and turning on and off ODCs was not the right thing to do. We switched them to turning on and off LATs for, 0 for the specific row to be looked at and that gave what we wanted. Although it shouldn't matter if LATs are turned on or off after keypad scan because states were changed by change notification interrupt and not if the keys were responsive or not, it seemed as though if LATs were turned off, nothing worked, but if LATs were on at the end, everything worked fine. Another issue was that no delays were placed between toggling LATs for specific rows for keypad scan. Without delays, only certain keys worked but with delays, everything worked fine.

lab2part2:

The only issue found was in a check store method used to check if a password entered in enter mode was in the 4 password storage bank already. The check store method looped the storage bank to check if the password was in it to know to return good or bad for the password entered. The check store method took a pointer to the password entered and a pointer to the 1D array of 1D chars for 4 passwords stored. For some reason the method was not traversing and comparing correctly and enter mode would skip evaluation when entering the check store method, and then skip the check entirely and upon entering the same password a second time, "bad" would return. This issue was fixed by moving the content of the check store method into the state machine and avoiding having to pass pointers. Checking then worked and gave expected and desired behavior of the process.

---

Group 203 Keypad bugs

In the process of creating the necessary code for this particular lab, a rather peculiar bug was discovered. For some background, all the pins needed to run the Keypad element were declared in the following way. 
 
    #define ROW1_TRI TRISAbits.TRISA0
    #define ROW2_TRI TRISAbits.TRISA1
    #define ROW3_TRI TRISBbits.TRISB2
    #define ROW4_TRI TRISBbits.TRISB3

    #define COL3_TRI TRISBbits.TRISB5
    #define COL1_TRI TRISBbits.TRISB11
    #define COL2_TRI TRISBbits.TRISB10

    #define ROW1 LATAbits.LATA0
    #define ROW2 LATAbits.LATA1
    #define ROW3 LATBbits.LATB2
    #define ROW4 LATBbits.LATB3

    #define COL3 PORTBbits.RB5
    #define COL1 PORTBbits.RB11
    #define COL2 PORTBbits.RB10

Here, basic defines were used to create variables to be used in the Keypad initialization function to apply the proper values needed for the keypad. Also, the requisite ODCAbits (open drain collection) bits were also named to allow for better code flow later. 

The issue made itself apparent during the initialization function for the keypad seen below.

    //Setting the outputs
    ROW1_TRI = 0;
    ROW2_TRI = 0;
    ROW3_TRI = 0;
    ROW4_TRI = 0;

    //Setting the inputs
    COL3_TRI = 1;
    COL1_TRI = 1;
    COL2_TRI = 1;

    //Turning on ODC
    ROW1_ODC = 1;
    ROW2_ODC = 1;
    ROW3_ODC = 1;
    ROW4_ODC = 1;
    
    //Writting zero to the outputs
    ROW1 = 0;
    ROW2 = 0;
    ROW3 = 1;
    ROW4 = 1;

Not shown is that the pull up resistors associated with the columns, our inputs, were also also appropriately turned on. As can be seen above, debugging previous errors showed that, for our lab at least, ROW1 and ROW2 had to initially be the inverse of ROW3 and ROW4 for a press to be detected from either of the rows. Physical, hardware, debugging pointed us to the issue by showing that any press within ROW1 or ROW2 did not pull the voltage down as was expected. After initializing the keypad in the way seen above, the issues of missing presses still continued. A solution was found by the following code. 

    ROW1 = 0;
    ROW2 = 0;
    ROW3 = 0;
    ROW4 = 0;

After any key press and read, the ROW variables then ALL had to be reset back to a 0 value. The reason for this issue is suspected in the code over hardware but a specific solution was not found as to why the bizarre behavior persisted.