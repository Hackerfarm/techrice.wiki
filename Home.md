Welcome to the techrice wiki!

# Glorious ASCII diagram of the complete system


                                     +---------+
                900 MHz              | Server  |
              o)))  )))o             +---------+
              |        |                  |
        +-------+     +---------+         |
        |Saboten|     |Arashi II|---------+
        +------++     +--------++         |
               |               |          |
          Solar panel        110 V        |
                                          |
             900MHz )))o      o))) 3G ))))|
                       |      |
                      +---------+
                      |3G board |
                      +--------++
                               |
                           solar panel




# Components
**Saboten** boards are customized freakduino boards with an RTC, an SD-card, a solar panel controler, an enclosure and of course a 900 MHz radio link.

**Arashi II** boards are arduino based with added 900 Mhz radio link, an ethernet controller and additional memory.

The **3G boards**, to be named and designed, will fit the same role as the Arashi II but using 3G for internet connectivity and solar power for power supply.

# Milestones

## Haruka
Tentative date : 15th January 2016

### Goals:
- Create two sensor networks. One in Tokyo, one in Ōyama.
- Tokyo network will have 1 arashi board and 2+ saboten boards.
- Ōyama network will have 2 arashi board (one in hackerfarm, one in Noriko shiro) and 1 saboten board placed at hackerfarm.
- These two networks will have internet connectivity and upload temperature data to a server.

### Tasks:
- Acquire the temperature sensors
- Finish the assembly of 3 Arashi II boards
- Write the software of the Arashi II boards
- Installation and set up of the solar panels


## Longer term tasks
 - Write documentation for the saboten boards
 - Write documentation for the Arashi II boards
 - Design 3G boards
 - Assemble 3G boards
 - Write software of the 3G boards
 - Write a documentation for the 3G boards
 
Server
 - Make a prod server in hackerfarm
 
3G board
 - design
 - assembly
 - documentation