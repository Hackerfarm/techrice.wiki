Date: 17 Jan 2016

## Status

We got one arashi board and one saboten board "deployed" in Yves lab. It could send data from the dht11 temperature sensor. We could not make an installation between hackerfarm and Yves' place (codenamed Noriko Shiro)

A new Arashi board (version 1.1) will be released. It has an incompatible pinout with the previous one, but this will be the official one.

We will apparently name milestones after rice varieties rather than AKB48 members. Akiba wanted to state that this decreases his excitement a lot for the project. Yves' assessment: Make it the last talking point of a meeting. Open a bottle of wine before entering this debate.

## Next deadline: Akebono

Date: 17 Feb 2016

The goal of this deadline is to be as close to a waterproof deployable version as possible. The fields will be flooded by mid-march so if we want to be useful this year, this should be our target for our first deployment.

## Goals:

- **3G board PCB**. Making a 3G version of the arashi will take time so having at least a first version of the PCB for this deadline would be great.
- **Sonar sensor**. We will use the HC-SR04 for now, anticipating a more water-resistant sonar in the future.
- **Outdoor deployment**. It means drilling an enclosure for the sonar, mounting it on a pole, maybe mount a directional antenna as well (and drill the appropriate holes). Soak it with a water hose in a typhoon simulation.
- **Range testing**. Akiba and David did some range tests with directional antennas. It would be nice to check the range of the cheap omnis as well.
- **Sustainable power cycle**. Right now, under the bad conditions of Yves' office and while sending a packet a minute, the batteries do not manage to recharge. Check if they do in better conditions. It would be nice if they did with the solar panel inside the enclosure.
- **Correct web requests**. Halfdan has a more complete REST API than the simplistic test server. We need to make the Arashi code comply with it.
- **Microphone bar**. Akiba has a conference microphone bar that we need to test with our remote partner lost in Tokyo's concrete jungle!

## Later

- An arashi v1.2 with power over ethernet and a smaller form factor to fit into the cheaper enclosures.
- A software that stores data in case of signal loss and sends bigger packets to catch up when the signal is back
- A driver board for the waterproof sonar.