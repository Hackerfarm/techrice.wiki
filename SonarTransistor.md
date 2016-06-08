# How to set up a n-channel transistor to shut down the sonar power supply

Alternative title: What happens when a programmer discovers that actual circuits are not actually driven by bunch of 1 and 0


## Problem

For now we use the HC-SR04 sonar board to prototype our nodes. (Later we will use a waterproof thing but for now this is sufficient.) This board is easy to use but has no sleep mode: it constantly draws 5 to 6 mA from Vcc. It is not acceptable in our low-power setting.

## Solution

Disconnect the power supply using a transistor. Control this transistor via a GPIO to wake up and put into sleep the sonar. For that we use a FDC6305N n-channel MOSFET.

### Problem when you don't know the difference between a n-channel and p-channel

The obvious way to prevent power leak is to disconnect the Vcc of the sonar, as disconnecting the ground may not prevent leaking through the GPIOs.

Our board has 3.3V logic and a power system that keeps a battery loaded typically in the 4-5V range. The sonar requires at least 4V to give coherent measurements. What this means is that our GPIO's high state will be at 3.3V while the Vcc we want to disconnect is at 4V.

The problem is that if you connect 4V to a n-channel transistor, and activate its gate with 3.3V, it won't be able to sustain any current through the gate once it starts conducting and it immediately opens again. It is impossible to keep the transistor open when driven by a 3.3V signal.

### Solution

So we have to disconnect the ground to shut down the sonar. The leakage through the GPIO actually happens because of a GPIO configured as an output and set to low-level, connecting to the ground of the logic board. Turning this GPIO temporarily into an input prevents the leakage.

So here is the final set up:

       Vcc
       -+-
        |
     [sonar]
        |
        T --- GPIO
        |
       _|_
       GND
      

 
