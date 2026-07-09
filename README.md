## 2x 7 segment PMOD


Provides 2 seven segment digits on a single PMOD port (by 
sacrificing the DP--period--in exchange for being able to 
select the driven display).

CC-BY-SA
(C) 2026 Pat Deegan [psychogenic.com](https://psychogenic.com)

Super simple design, just drives two displays switching 
between them with `SEL`.

![schematic](images/schematic.png)



This is loosely based on the icebreaker 7 segment PMOD,
CC-BY-SA
(C) 2018-2022 Piotr Esden-Tempski
(C) 2018-2022 1BitSquared

though the only things preserved are the pinout and 
width of the PCB.  Now re-using components of other 
TT projects, including replacing the CA displays by
common cathode.

Released as CC-BY-SA in the same spirit :) 