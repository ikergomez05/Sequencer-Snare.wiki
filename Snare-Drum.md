What is a snare drum?
---
A Snare Drum in a synthesizer is a synthesized version of the acoustic snare drum, commonly used in electronic music, drum machines, and synthesizers. Instead of relying on physical drumheads and snares, it is generated through electronic sound synthesis techniques.

<img src="https://www.ericasynths.lv/media/snaredrumwebshop.jpeg" alt="Snare Drum" width="300">

You can watch a demonstration of how it works [here](https://youtube.com/clip/UgkxeB1bHYK2x9nUpuXjoh1V8cSyd376LkRD?feature=shared).

Each step explains what functionalities there are and how they work.

What material do I need?
---
**Resistors:**
- 1M (2 units)
- 910k
- 470k
- 120k
- 100k (7 units)
- 47k (3 units)
- 39k
- 33k (2 units)
- 27k
- 22k (5 units)
- 10k (2 units)
- 1k (7 units)
- 470
- 330
- 10 (2 units)

**Capacitors:**
- 47uF (2 units)
- 1uF
- 470nF (2 units)
- 100nF (8 units)
- 33nF (3 units)
- 10nF (2 units)
- 2.2nF (2 units)
- 1nF (2 units)

**Diodes:**
- 1N4148 signal (6 units)
- 1N5819 schottky (2 units)

**Transistors:**
- BC558 PNP (2 units)
- BC548 NPN (5 units)

**Potentiometers:**
- 250k B254
- 100k A104
- 100k B104
- 5k B502
- 1k B102

**Jack sockets:**
- Switched mono black (5 units)

**Chips:**
- TL072 dual op amp (3 units)

Software installation
---
To design the schematics and PCBs, you will need to purchase and install the "[Proteus 8 Professional](https://www.labcenter.com/)" software.

<img src="https://edasim.com/wp-content/uploads/2020/06/edasim-integrating-ideas-logo-proteus.png" alt="Proteus" width="500">

Preparing devices
---
After creating a new project, add all the devices you'll need to make the full schematic. You can do this by pressing P in the left sidebar.

<img src="https://i.imgur.com/ZWksKPV.png" alt="AddDevice" width="200">

You'll need these devices in the snare drum:
- 1N4148
- BC548
- BC558
- CAP
- CAP-ELEC
- CONN-SIL3
- CONN-SIL10
- PIN
- POT-HG
- RES
- TL072

Step 1 - Drum oscillator
---
This is the pitched component of the snare sound. The module allows for manual and CV-controlled tuning, enabling users to adjust the pitch to their preference. The Tune control adjusts the frequency of the drum oscillator, while the Decay control sets the length of the sound's tail. The Snappy control blends the noise and tone elements, affecting the sharpness of the snare hit. Additionally, the Noise Tone control modifies the character of the noise component, further shaping the overall timbre of the snare.
<img src="https://i.imgur.com/037d3jK.png" alt="Step 1 - Drum oscillator" width="500">

Step 2 - Attack stage
---
<img src="https://i.imgur.com/y2Z6xxt.png" alt="Step 2 - Attack stage" width="500">

Step 3 - Noise generator
---
<img src="https://i.imgur.com/vtEFXA5.png" alt="Step 3 - Noise generator" width="500">

Step 4 - Swing type VCA
---
<img src="https://i.imgur.com/xtfdpVq.png" alt="Step 4 - Swing type VCA" width="500">

Step 5 - Noise envelope
---
<img src="https://i.imgur.com/hrtWajS.png" alt="Step 5 - Noise envelope" width="500">

Step 6 - High pass filter
---
<img src="https://i.imgur.com/IvBnazz.png" alt="Step 6 - High pass filter" width="500">

Step 7 - Mixing
---
<img src="https://i.imgur.com/tXzJVis.png" alt="Step 7 - Mixing" width="500">

Step 8 - Pitch CV
---
<img src="https://i.imgur.com/CxYx3BT.png" alt="Step 8 - Pitch CV" width="500">

Step 9 - Snappy CV
---
<img src="https://i.imgur.com/xhoVHq5.png" alt="Step 9 - Snappy CV" width="500">

Final scheme
---

Here is the final schematic which includes the power connector, jack connectors, etc...:

![Snare Drum scheme](https://i.imgur.com/RDL6hMU.jpeg)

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

<img src="https://i.imgur.com/v47ve7X.png" alt="SnarePCB" width="500">