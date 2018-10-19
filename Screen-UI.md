You can design custom graphical user interfaces for your MIDI gear. Let's make a basic fader control.

### Show a knob value
asd
1. Add an Image to your scene (GameObject > UI > Image), name it "Fader". Edit the size and color to fit your scene.
2. Duplicate the Fader object and name it "Fill". Change the color to something different from the Fader.
3. Add a Rect Mask to the Fader.
4. Move the Fill object so it is just below the Fader.

[![Knob rotation](fader-step-1.png)](https://raw.githubusercontent.com/wiki/teenageengineering/videolab/images/fader-step-1.png)
