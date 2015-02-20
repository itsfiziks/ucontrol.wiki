After honing in the LCD initialization functions and attempting to send the character 'c' to the LCD, we were seeing some strange behavior. The LCD would flash between a character that looked Chinese and a series of blocky shapes. 

To try to diagnose the problem, we attempted to find the Chinese character in the data sheet to identify what hex code it corresponds to, in order to help us determined what data was not being sent to the LCD improperly, but it was not in the data sheet so this did not help. We also adjusted the execution times of various commands being sent to the LCD but they all seemed to be correct.

We tested all the connections again to confirm that all of the data bits being sent to the LCD were being received successfully. After commenting sections of code out and debugging we were able to confirm that the data being sent to and received by the LCD had to be incorrect. 

To write to the LCD we use:
 
`    writeFourBits(word, commandType, delayAfter, UPPER);
    writeFourBits(word, commandType, delayAfter, LOWER);`

Finally, we determined the problem:

`#define UPPER 1`

`#define LOWER 0`

was supposed to be:

`#define UPPER 0`

`#define LOWER 1`