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

**group 201**

**lab2part1:**

To isolate each row to determine which key was pressed for the scanKeypad function, ODCs were turned on for the row to be isolated while the other rows were turned off. We thought this would allow us to pinpoint which key was pressed, but after debugging, it turned out that other rows were not turned off and turning on and off ODCs was not the right thing to do. We switched them to turning on and off LATs for, 0 for the specific row to be looked at and that gave what we wanted. Although it shouldn't matter if LATs are turned on or off after keypad scan because states were changed by change notification interrupt and not if the keys were responsive or not, it seemed as though if LATs were turned off, nothing worked, but if LATs were on at the end, everything worked fine. Another issue was that no delays were placed between toggling LATs for specific rows for keypad scan. Without delays, only certain keys worked but with delays, everything worked fine.

**lab2part2:**

The only issue found was in a check store method used to check if a password entered in enter mode was in the 4 password storage bank already. The check store method looped the storage bank to check if the password was in it to know to return good or bad for the password entered. The check store method took a pointer to the password entered and a pointer to the 1D array of 1D chars for 4 passwords stored. For some reason the method was not traversing and comparing correctly and enter mode would skip evaluation when entering the check store method, and then skip the check entirely and upon entering the same password a second time, "bad" would return. This issue was fixed by moving the content of the check store method into the state machine and avoiding having to pass pointers. Checking then worked and gave expected and desired behavior of the process.

