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