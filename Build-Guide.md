The latest Sapflow probe makes use of an extremely small printed circuit board as well as SMT (surface mount technology) components to achieve a dramatically smaller probe size without significantly more effort on the part of the maker.

## Build Guide

1. **Attach female JST connector to probe.**

   The probe board you will receive from your PCB fabrication company will look something like this and have two different sides, the side used is important.

**Top Side**
![Top of Board](https://github.com/OPEnSLab-OSU/SapFlowMeter/blob/assets/Assets/Board%20Top.jpg)

**Bottom Side**
![Bottom of Board](https://github.com/OPEnSLab-OSU/SapFlowMeter/blob/assets/Assets/Board%20Bottom.jpg)

The top of the board is where you will mount the JST connectors, with the shorter side facing the text to maintain its visibility as shown below.

**Parts side by side**
![Board along side JST connector](https://github.com/OPEnSLab-OSU/SapFlowMeter/blob/assets/Assets/Board%20%2B%20JST.jpg) 

**Proper placement:**
![JST Placement on board](https://github.com/OPEnSLab-OSU/SapFlowMeter/blob/assets/Assets/JST%20Top.jpg)

**Make sure your solder job is solid.**
![Proper soldering of JST leads](https://github.com/OPEnSLab-OSU/SapFlowMeter/blob/assets/Assets/JST%20Bottom%202.jpg)

2. SMT Component soldering

* For HRM configuration, you will want to prepare two probes with RTDs and one probe with the heater resistors
* For TDM configuration, you will want to prepare two probes with RTDs and one of those probes with heater resistors

**Hint:** *Clamping the probe by the installed JST header make it much easier to solder*

**Heater Resistors will be soldered on bottom and clamped like so:**
![Clamping position for Heater Resistor soldering](https://github.com/OPEnSLab-OSU/SapFlowMeter/blob/assets/Assets/Clamped%20Top.jpg)

**RTD will go on bottom and board clamped like so:**
![Clamping position for RTD soldering](https://github.com/OPEnSLab-OSU/SapFlowMeter/blob/assets/Assets/Clamped%20Bottom.jpg)

To solder either SMT component, pre-heat the board with either a soldering iron or heat gun, then quickly wipe the pads with solder, this will ensure a thin layer and make the placement of the STM component much easier.

**You shouldn't need much more solder than this:**
![A little goes a long way!](https://github.com/OPEnSLab-OSU/SapFlowMeter/blob/assets/Assets/Clamped%20Soldered.jpg)

Prepare your SMT parts by peeling back the tape and retrieve the part. These are very small and tweezers will be needed to place them in position.

![SMT components are very small! Great for minimal tree damage.](https://github.com/OPEnSLab-OSU/SapFlowMeter/blob/assets/Assets/SMT%20size.jpg)

**Make sure your part is right side up, you can tell by the size of the pads, which are much bigger on bottom.**
![Upside down on the left, right side up on the Right.](https://github.com/OPEnSLab-OSU/SapFlowMeter/blob/assets/Assets/SMT%20Orientation.jpg)

Once again grabbing either your soldering iron or heat gun, preheat the board and solder, then quickly place the component in position and hold for a second till the solder has cooled. You'll know it worked if the part stays in place. I know it can be temping to add more solder, but resist that temptation. The thin layer should hold it more than firmly in place and adding solder will only increase the size of the probe or even displace the part.

**Make sure to do this on a clean surface, if you accidentally drop these small parts, they can be hard to find again.**
![Can you find the missing part?](https://github.com/OPEnSLab-OSU/SapFlowMeter/blob/assets/Assets/SMT%20Lost.jpg)
Can you find the missing part in this picture? Using a white work surface will create contrast and make it much easier to locate. 

3. Water proofing

Take your soldered probe and the bottle of conformal coating, then place the probe into the neck of the jar, as deep as you can hold it. Slowly, and making sure not to spill, tilt the bottle until it the coating washes over all exposed copper. Now remove the probe, make sure any large drips accumulating at the tip return to the bottle, then place the probe, tree side up, in a well ventilated area to dry, the JST connector makes a nice base and it should stand on its own. Repeat until three coats have been applied to the tip of the probe, then make sure to coat the soldered leads of the JST connector we attached earlier.