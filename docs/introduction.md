# Registers

In RV32 there are <br>
**31 general purpose registers**<br>
- each of the general purpose register is named as : x1, x2, x3 , ..., x31 <br>
> it is named general purpose because CPU itself does not prescribe any paticular function to these registers
**special purpose registers**<br>
- x0 
> will always represent the value zero
- pc
> keeps track of the program that is going to be exeuted (next instruction)
- each register is 32 bits

# Harts

Harts is another name for **core** <br>
hart is also known as a **hardware Thread**<br>
having multiple harts is known as a **multithread**<br>

> [!IMPORTANT]
> we will focus on one hart

## RV Base modules

we will be first looking at RV32I<br>
- *32* - means 32 bit registers & 32 bit program counters 
- *I* - means epquiped to handle minimum integer instructions : *These base modules provide the minimal functional set of integer operations needed to execute a useful application.*

## Extension Modules

we will use the extension module of **M (integer math)**<br>
which will result in **RV32IM**<br>

## R32I refence card

![Image](../media/R32I_refernce_card.png)

> [!NOTICE]
> we do not have subi because.. we can just do addi with the immediate value beign a negative number this is why we keep the integers as signed






