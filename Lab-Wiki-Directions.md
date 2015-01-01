# Wiki-creator Directions
***

1. As a Wiki-creator, you will be effectively creating an engineering notebook. Your team-mates will be (hopefully) working diligently on the Lab. Your task is to make the Lab for the class and the classes to come easier by documenting any issues that you may run into and how your team fixed them. Any fixes that include software, include them as a block of code:

`#include 'lab1.h'  
void fixingFunction(){  
      PORTBbits.RB5 = 0;  
}`

2. For **each part** of the lab, make at least one contribution to this Wiki. You may list issues that your group overcame, list clarifications with the procedures, note any shortcuts or tricks that your team may have found along the way. This wiki will be made by several other contributors, so **keep your contribution for yourself also and include it in the final report.**

# Example:
***

## Issues with Software
In attempting to create a finite-state machine in our code, we had trouble in changing our state in the interrupts service routines. Although, we used "typedef enum" to declare our states outside of the main block so that their scope would be global, our code simply would not work. There was no error either. We learned that if you want to change states globally, you must declare them like this:

`typdef enum stateTypeEnum{state1, state2, state3} stateType;  
volatile stateType curState;   
volatile stateType prevState;   
...`

## Issues with Hardware

## Procedure Clarifications