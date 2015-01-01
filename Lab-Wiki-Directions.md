# Wiki-creator Directions

1. As a Wiki-creator, you will be effectively creating an engineering notebook. Your team-mates will be (hopefully) working diligently on the Lab. Your task is to make the Lab for the class and the classes to come easier by documenting any issues that you may run into and how your team fixed them. Any fixes that include software, include them as a block of code:

```c
#include 'lab1.h'  
void fixingFunction(){  
      PORTBbits.RB5 = 0;  
}
```

2. For **each part** of the lab, make at least one contribution to this Wiki. You may list issues that your group overcame, list clarifications with the procedures, note any shortcuts or tricks that your team may have found along the way. This wiki will be made by several other contributors, so **keep your contribution for yourself also and include it in the final report.**

# Example:

## Issues with Software
In attempting to create a finite-state machine in our code, we had trouble in changing our state in the interrupts service routines. Although, we used "typedef enum" to declare our states outside of the main block so that their scope would be global, our code simply would not work. There was no error either. We learned that if you want to change states globally, you must declare them like this:

```c
typdef enum stateTypeEnum{state1, state2, state3} stateType;  
volatile stateType curState;   
volatile stateType prevState;
```

## Issues with Hardware
We found that the batteries provided by the stock room are not very reliable. Thus, we bought this [these batteries](http://www.bestbuy.com/site/dynex-lithium-ion-battery-for-most-micro-usb-enabled-devices-amethyst/7435132.p?id=1219270930847&skuId=7435132&ref=06&loc=01&ci_src=14110944&ci_sku=7435132&extensionType=pla_multichannel:g&s_kwcid=PTC!pla!!!80820838039!g!!55971784335&kpid=7435132&k_clickid=12ff06b8-c2e7-f068-0a75-00000022478e&kpid=7435132&lsft=ref:212,loc:1&ksid=12ff06b8-c2e7-f068-0a75-00000022478e&ksprof_id=10&ksaffcode=7697&ksdevice=c). This battery works well with the PIC24F microcontroller as long as you create a USB-to-DC poewr adapter as well. You can get one of these from the stock room if necessary.

## Procedure Clarifications
In Part 2 of the Lab 1, it was not clear... This is what it is really asking... This is an example of what that looks like..

## LCD API
