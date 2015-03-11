Problem: We looped through the ISR continuously upon initial execution of the program. 
This was caused by the scan keypad function, where the rows were being turned on and 
off, tricking CN interrupts which caused us to continuously return to the ISR.

Solution: We fixed this problem by disabling the interrupts for the board before going 
into the scan keypad function and then re-enabling the interrupts after exiting the
scan keypad function after that everything seems to work right.

`#define CNENABLE IEC1bits.CNIE`

`#define ENABLE 1`

`#define DISABLE 0`

`//basically this is what we did`
`//Disable interrupts for the whole board while scanning`


 `CNENABLE = DISABLE;               `
`//in this part we used the scan function to scan the rows`
`//and after that we re enable the CN interrupts for the whole board.`

`CNENABLE = ENABLE;               `
