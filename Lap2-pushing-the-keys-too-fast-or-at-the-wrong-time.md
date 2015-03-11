Problem: We had a problem where if we pushed the keys too fast or at the wrong time it would cause garbage values to print to the screen and the program would no longer recognize key presses properly. What was happening was that the scankeypad() function disables the ISR and then re-enables it when it is done, so if you release the key during that time  it won't register and the finite state machine will get caught in the wrong state. 

Solution: To fix it, we just added this to the press debounce state:

`if(key == -1){

                    nextState = keyRelease;

                    break;

                }`

basically, it means that if the scan keypad returns a -1, then we just assume the key was released while it was scanning, so instead of registering the keypress just skip it and go to the release debounce state so that the finite state machine doesn't get confused.