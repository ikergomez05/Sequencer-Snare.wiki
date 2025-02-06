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
The Drum Oscillator in the Erica Synths Snare Drum module is responsible for generating the tonal (pitched) component of the snare sound.

* Defines the Snare’s Core Pitch: Produces a tuned sound that blends with the noise component.
* Controlled by Tune Knob & Pitch CV: Allows manual and external control over pitch adjustments.
* Works with Decay Parameter: Determines how long the oscillator’s sound sustains.
* Essential for Tonal Character: Shapes the overall depth and resonance of the snare.

This oscillator is a key element in achieving both classic and experimental snare drum tones in a modular setup.

<img src="https://i.imgur.com/037d3jK.png" alt="Step 1 - Drum oscillator" width="500">

Step 2 - Attack stage
---
The Attack Stage in the Erica Synths Snare Drum module is responsible for shaping the initial transient of the snare sound. It generates a sharp and punchy onset using a short burst of noise, enhancing the realism and impact of the snare hit.

* Sharp Transient: Ensures a quick and defined attack for a crisp snare sound.
* Noise Burst: Adds texture and mimics the natural behavior of an acoustic snare.
* Snappy & Noise Tone Controls: Adjust the attack’s character and brightness.
* Accent Input: Enhances dynamics, making accented hits more pronounced.

This stage plays a crucial role in defining the snare’s punch and presence in a mix.

<img src="https://i.imgur.com/y2Z6xxt.png" alt="Step 2 - Attack stage" width="500">

Step 3 - Noise generator
---
The Noise Generator in the Erica Synths Snare Drum module is responsible for adding the essential noise component to the snare sound, mimicking the behavior of an acoustic snare drum's rattling wires.

* Core Function: Produces a broadband noise signal that shapes the body and texture of the snare.
* Noise Tone Control: Adjusts the timbre, ranging from dark and deep to bright and crisp.
* Snappy Control Interaction: Blends the noise with the drum oscillator to define the snare’s sharpness and impact.
* Essential for Character: Provides the necessary "grit" and realism, making the snare sound more natural and dynamic.

This element is key to crafting snare sounds that stand out in electronic and modular synth setups.

<img src="https://i.imgur.com/vtEFXA5.png" alt="Step 3 - Noise generator" width="500">

Step 4 - Swing type VCA
---
The Swing Type VCA in the Erica Synths Snare Drum module is responsible for dynamically shaping the amplitude of the snare sound, adding movement and variation to its envelope.

* Voltage-Controlled Amplitude: Controls the loudness of the snare based on input signals.
* Swing Characteristic: Introduces a slight variation in the envelope shape, making the snare feel more organic and dynamic.
* Decay Control Interaction: Works with the Decay parameter to define how the sound fades out.
* Expressive Sound Design: Helps create a more natural and lively snare response, avoiding static, mechanical repetition.

This feature enhances the musicality of the snare drum, making it more expressive and adaptable to different rhythmic contexts.

<img src="https://i.imgur.com/xtfdpVq.png" alt="Step 4 - Swing type VCA" width="500">

Step 5 - Noise envelope
---
The Noise Envelope in the Erica Synths Snare Drum module shapes the dynamics of the noise component, influencing how it evolves over time.

* Controls the Noise Decay: Determines how quickly the noise fades after the initial attack.
* Works with Snappy Control: Adjusts the balance between the noise and oscillator, affecting the snare’s sharpness.
* Adds Depth and Texture: Shapes the tail of the snare, making it sound more natural or electronic.
* Enhances Expressiveness: Allows variation in snare sounds, from short and punchy to long and resonant.

This envelope is essential for defining the snare’s character, making it adaptable for different styles of music.

<img src="https://i.imgur.com/hrtWajS.png" alt="Step 5 - Noise envelope" width="500">

Step 6 - High pass filter
---
The High Pass Filter (HPF) in the Erica Synths Snare Drum module is responsible for shaping the tonal balance of the noise component by removing low frequencies.

* Removes Low-End Rumble: Ensures a cleaner and more focused snare sound.
* Enhances Snare Crispness: Emphasizes higher frequencies for a sharper attack.
* Works with Noise Tone Control: Adjusts the character of the noise from deep to bright.
* Improves Mix Clarity: Prevents excessive low frequencies from muddying the overall sound.

This filter is crucial for achieving a precise and well-defined snare in electronic music production.

<img src="https://i.imgur.com/IvBnazz.png" alt="Step 6 - High pass filter" width="500">

Step 7 - Mixing
---
The Mixing Stage in the Erica Synths Snare Drum module blends the different sound components to create a cohesive snare sound.

* Combines Oscillator and Noise: Merges the tonal (oscillator) and noisy elements for a full-bodied snare.
* Controlled by Snappy Parameter: Adjusts the balance between the sharp attack and the sustained body.
* Ensures a Balanced Output: Provides a well-mixed signal that integrates smoothly into a modular setup.
* Enhances Sound Design Flexibility: Allows for a wide range of snare tones, from clean and tonal to gritty and aggressive.

This stage is essential for shaping the final snare character, making it adaptable for various music styles.

<img src="https://i.imgur.com/tXzJVis.png" alt="Step 7 - Mixing" width="500">

Step 8 - Pitch CV
---
The Pitch CV input in the Erica Synths Snare Drum module allows for external control over the tuning of the drum oscillator.

* Dynamic Pitch Modulation: Enables real-time pitch variations using external CV sources.
* Expands Sound Design Possibilities: Allows for pitch sweeps, melodic snare hits, and creative modulation.
* Works with Tune Control: Fine-tunes the oscillator’s frequency for precise pitch adjustments.
* Enhances Expressiveness: Adds variation and movement to snare sounds, making them more organic and dynamic.

This feature is crucial for integrating the snare into evolving sequences and modular performances.

<img src="https://i.imgur.com/CxYx3BT.png" alt="Step 8 - Pitch CV" width="500">

Step 9 - Snappy CV
---
The Snappy CV input in the Erica Synths Snare Drum module provides external control over the Snappy parameter, which adjusts the balance between the oscillator and noise components.

* Dynamic Snare Sharpness Control: Modulates the amount of noise in the snare attack.
* Enables Expressive Variation: Allows automation for evolving snare textures in a sequence.
* Works with Snappy Knob: Provides both manual and CV-based adjustments for flexibility.
* Enhances Sound Design: Creates anything from tight, controlled snares to aggressive, noisy hits.

This feature is essential for adding dynamic articulation to snare patterns in modular performances.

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