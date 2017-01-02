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

- [[Haruka]] : 15th January 2016
- [[Akebono]] : 17th February 2016  [[AkebonoMeeting]]
- [[Tomo-chan]] : 17th March 2016  [[TomochanMeeting]]
- [[Usagi-chan]] : 6th April 2016

# Miscelaneous

[[SonarTransistor]]: How to set up a n-channel transistor to shut down the sonar power supply

To install the saboten and arashi board into your arduino IDE, simply unzip the following file in your appropriate hardware/ folder: https://github.com/freaklabs/freaklabs-boards/blob/master/boards/freaklabs-v1.0.0%20-%20manual%20install.zip
