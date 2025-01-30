What is a sequencer?
---
The sequencer is a module that organizes and plays musical or rhythmic patterns. It lets you program which sounds or notes are played, in what order, and at what rhythm. It’s essential in electronic music for creating loops and repetitive patterns.

Here's a demo of how it works:
***inserta vídeo de sequencer funcionando***

Each step explains what functionalities there are and how they work.

Step 1 - Counting with chips
---
This chip is capable of counting from 1 to 10. We will use it to light up the LEDs sequentially. However, it is not doing anything, because we need a clock that tells the chip the speed at which it will count. We'll take care of that in step 2.

<img src="https://i.imgur.com/TStDM9W.png" alt="Step1" width="500">

Step 2 - The clock generator
---
With the help of an op-amp, we created the clock generator we were missing. We have also used a potentiometer to regulate the speed. However, when the counter reaches 5, the LEDs stay off for a while, because the chip is counting to 10. We'll make the counter only count to 5 in step 3. Also, LEDs illuminate with low intensity. We'll fix this later.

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
In this step, the voltage range of the gate output should be a normal. The sequencer is finally complete!

<img src="https://i.imgur.com/L5iXqi6.png" alt="Step9" width="500">

Final scheme
---
Here is the final schematic which includes the power connector, jack connectors, etc...:

![Sequencer scheme](https://i.imgur.com/2kgmrIX.jpeg)