You can use the Unity animation systems to control parameters on your MIDI enabled devices. Let's build an LFO. Connect a MIDI enabled sound generator like the OP-Z, so you can here the effects of the LFO.

### Patch
Create a Klak patch like this:

[![Float value](images/float-value.png)](https://raw.githubusercontent.com/wiki/teenageengineering/videolab/images/float-value.png)

### Animator
Open the Unity Animation window, and dock it somewhere that fits your Editor setup. Select the Float Value object in the Hierarchy (selection in the Patcher will not work). Click Create in the Animation window and follow the instructions to create the needed assets.

[![Float value](images/create-animation.png)](https://raw.githubusercontent.com/wiki/teenageengineering/videolab/images/create-animation.png)

In the Animation window click Add Property and find the Float Value property. Now experiment with the animation window features to create some interesting value changes over time - the Curves view is particularly fun.

Press play to hear your animation curves modulate your synth over MIDI. You can even scrub the animation play position in the Animation window to manually control the playback of you animation curves.

### Animation events
You can also use the Animation window to issue Note and Sequencer events.

### Float Animation Node
Sometimes you want a more light-weight automation setup. Use the Float Animation Klak node to set up simple curve-based automation.

