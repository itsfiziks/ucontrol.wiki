## Lab 3 Part 1

### Grounding Pin for LCD Contrast
Normally the LCD contrast would be connected to the potentiometer, but we needed to use the potentiometer for the controlling of the wheels.  To overcome this problem, we connected the LCD pin for its contrast to ground.  This proved to work well in keeping the screen easily visible; however, the contrast is no longer adjustable, but that functionality isn't needed so long as the characters on the screen are easily visible (which they are).

### Make Sure Everything is Plugged in
In general, just make sure everything is plugged in.  We spent about ten minutes trying to figure out why our development board would not program; finally, we realized the power cable was unplugged.  Overcome this problem by making sure everything is plugged in properly; after doing so, our program worked as expected.

### Joystick Problems
We decided to use a joystick to control the speed of each wheel.  The joystick uses two potentiometers to figure out which way the user is pushing the joystick.  Our problem with the joystick came up when we'd tilt the joystick about 80% in one direction and the wrong wheel would start spinning.  Tilting the joystick in a certain direction (to make this less ambiguous, let's call the direction Right) should move only the right wheel.  So tilting the joystick 50% Right would result in the right wheel having 50% of its max speed and the left wheel having 0% of its max speed.  When tilting past 80% Right though, the left wheel would start to spin when it shouldn't be spinning.  After hours of troubleshooting, it was discovered that the problem lied within how voltage was being measured.  As the potentiometer was letting more voltage through, the ADC started sending values greater than 10 bits wide.  This caused an overflow in where the values are being stored and it overflowed into the left wheel's voltage value, allowing the wheel to spin.  We originally had the joystick connected to a 5V source.  To overcome this problem, we switched the power to a 3.3V source.  This stopped the overflow from occurring and kept the other wheel from spinning when the joystick was tilted too much.

## Lab 3 Part 2

### LCD and Joystick Working Together
When having the Joystick and the LCD both connected to the development board, some weird issues arose.  Anytime the code for our LCD would call a delay function one of the pins being used in the comparator (pins 17 and 18) would go high, a wheel would start spinning, and the LCD displayed garbage characters.  To overcome this problem we did two things: first, the pins for the comparator were switched from 17 and 18 to 21 and 22.  Second, we switched from using timers and delay code we've written for previous labs to using built-in delay functions <code>__delay_ms()</code> and <code>__delay_us()</code>.  These functions do not use timers and are available by including the header file libpic30.h (<code>#include\<libpic30.h\></code>).
