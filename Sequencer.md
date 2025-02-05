What is a sequencer?
---
The sequencer is a module that organizes and plays musical or rhythmic patterns. It lets you program which sounds or notes are played, in what order, and at what rhythm. It’s essential in electronic music for creating loops and repetitive patterns.

<img src="https://www.ericasynths.lv/media/Edu_DIY_SEQ.jpg" alt="Sequencer" width="300">

You can watch a demonstration of how it works [here](https://youtube.com/clip/Ugkxcvpmldr7Lsn0G9XOsbCPbDCigLFHt10a?feature=shared).

Each step explains what functionalities there are and how they work.

What material do I need?
---
**Resistors:**
- 100k (14 units)
- 68k
- 51k
- 47k
- 18k
- 6k8
- 4k7
- 1k (7 units)
- 200
- 10 (2 units)

**Capacitors:**
- 47µF electrolytic (2 units)
- 1µF 1J/film
- 100nF 104/ceramic (5 units)
- 1nF 102/ceramic

**Diodes:**
- SB140 schottky (2 units)
- 1N4148 signal (15 units)

**Transistors:**
- 2N3904 NPN (5 units)
- BC547 NPN²

**Potentiometers:**
- 250k B254
- 100k B104 (5 units)

**Switches:**
- Single pole, double throw (5 units)
- Single pole, triple throw

**LEDs:**
- 3mm red (5 units)

**Jack sockets:**
- Switched mono black (5 units)

**Chips:**
- TL074 quad op amp
- CD4017 decade counter

**Trimmer potentiometers:**
- 5k
- 2k (2 units)

Software installation
---
To design the schematics and PCBs, you will need to purchase and install the "[Proteus 8 Professional](https://www.labcenter.com/)" software.

<img src="https://edasim.com/wp-content/uploads/2020/06/edasim-integrating-ideas-logo-proteus.png" alt="Proteus" width="500">

Preparing devices
---
After creating a new project, add all the devices you'll need to make the full schematic. You can do this by pressing P in the left sidebar.

<img src="https://i.imgur.com/ZWksKPV.png" alt="AddDevice" width="200">

You'll need these devices in the sequencer:
- 1N4148
- 2N3904
- 4017
- BC548
- CAP
- CAP-ELEC
- CONN-SIL3
- CONN-SIL10
- DIODE
- LED-RED
- PIN
- POT-HG
- RES
- SW-ROT-3
- SW-SPDT-MOM
- SWITCH
- TL074

Step 1 - Counting with chips
---
This chip is capable of counting from 1 to 10. We will use it to light up the LEDs sequentially. However, it is not doing anything, because we need a clock that tells the chip the speed at which it will count. We'll take care of that in step 2.

<img src="https://i.imgur.com/TStDM9W.png" alt="Step1" width="500">

Step 2 - The clock generator
---
With the help of an op-amp, we created the clock generator we were missing. We have also used a potentiometer to regulate the speed. However, when the counter reaches 5, the LEDs stay off for a while, because the chip is counting to 10. We'll make the counter only count to 5 in step 3. Also, LEDs illuminate with low intensity. We'll fix this later.

> [!CAUTION]
> Make sure that the TL074 chip is in the correct orientation and powered correctly. Reversing the power connections will cause it to overheat and burn, leaving it unusable!

<img src="https://i.imgur.com/eImcfjN.png" alt="Step2" width="500">

Step 3 - Resetting the loop
---
By connecting a simple cable from the sixth step pin to the reset pin, the chip will only count from 1 to 5.

<img src="https://i.imgur.com/y0llaiw.png" alt="Step3" width="500">

Step 4 - The reset input
---
With this extra circuit, we can tell the counter chip if we want it to count to 3, up to 4 or even 5.

<img src="https://i.imgur.com/zgYvptr.png" alt="Step4" width="500">

Step 5 - The CV output
---
Using 5 potentiometers, we can regulate the voltage that will be in each step. By doing this we will create a melody.

<img src="https://i.imgur.com/8GKn49i.png" alt="Step5" width="500">

Step 6 - CV scaling
---
The voltage range is too large (0-12V), making it difficult to mark notes accurately. We will change it so that the limit is 5V. However, it is difficult to achieve that exact value. We will solve it by putting a small potentiometer and we will regulate it until there are "exactly" 5V.

<img src="https://i.imgur.com/MJAaIfV.png" alt="Step6" width="500">

Step 7 - Status leds
---
Remember that LEDs illuminate with low intensity. With the help of transistors, we will make the LEDs be powered as much as possible without burning them out.

<img src="https://i.imgur.com/HC3ngsw.png" alt="Step7" width="500">

Step 8 - The gate output
---
The new gate output is responsible for generating voltage signals that change from low to high and back to low. This makes it possible to trigger events on synthesizers, such as an envelope generator. However, the maximum voltage is lower than normal and the minimum does not reach exactly 0. We'll take care of this in step 9.

<img src="https://i.imgur.com/22KheXZ.png" alt="Step8" width="500">

Step 9 - The failsafe gate output
---
In this step, the voltage range of the gate output should be normal. The sequencer is finally complete!

<img src="https://i.imgur.com/L5iXqi6.png" alt="Step9" width="500">

Final scheme
---
Here is the final schematic which includes the power connector, jack connectors, etc...:

![Sequencer scheme](https://i.imgur.com/2kgmrIX.jpeg)

Downloading custom library
---
> [!NOTE]
> This library contains everything you need for all modules. If you already have it downloaded and installed, you can skip this step.

The default libraries don't contain all the necessary elements, so we've decided to create one.

- Download the library from our repository [here](https://github.com/ikergomez05/Sequencer-Snare/tree/main/Library).
- Move the files to the software's libraries folder. If you have installed the software in the default location, it will be located here:
  ```shell
  C:\Program Files (x86)\Labcenter Electronics\Proteus 8 Professional\LIBRARY
  ```

Designing PCB
---
Now design the PCB. It can be as you want, although later you will have to respect the positions of the exterior elements when designing the top plate.

<img src="https://i.imgur.com/14bnVVN.png" alt="SequencerPCB" width="500">