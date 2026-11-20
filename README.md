# Expansion Cards for Minimal 64x4 Computer
This repository contains various expansion cards for the [Minimal 64x4 Home Computer](https://github.com/slu4coder/Minimal-64x4-Home-Computer/) design by Carsten Herting, known as [slu4 on YouTube](https://www.youtube.com/channel/UCXYQcMpUBT3aaQKfmAVJNow).


## Back Plane
The [back plane provided in this repository](./expansion-backplane/) allows for more than one expansion card to be connected to the Minimal 64x4. It also provides a more convenient barrel jack power connector with a on/off switch to power the Minimal 64x4.


## Cards

* [**Speech Synthesizer**](./speech-synthesizer/) - This board provides support for interfacing with a TMS5220C speech synthesizer. 
* [**Multiplier Card**](./multiplier/) - This board provides a hardware implimentation of 8-bit integer multiplications, significantly improving the speed of multiplications over software-implementations.
* [**Timer**](./timer/) - Counts the cycles of the Minimal 64x4's system clock to enable precision timing of events.
* [**Joystick Adapter**](./joystick-adapter/) - Reads an Atari 2600 style joystick. Designed as an expansion card and as a breadboard prototype built behind the [breadboard adapter](./expansion-backplane/hardware/breadboard-connector/).


