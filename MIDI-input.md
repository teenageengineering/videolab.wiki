MIDI is an ancient protocol used to communicate musical events between electronic instruments. The MIDI input nodes respond to all midi sources by default. If you want to be specific see MIDI source selection below.

### Knob events

The Knob Input node responds to MIDI control change messages (CC). 
* Knob Number specifies the CC you are interested in.
* Is Relative should be checked if relative change (value delta) messages are expected, e.g. from an endless encoder.
* Respons Curve is for mapping input values to output values - linear by default.
* Interpolator is for smoothly reaching a new output value over time.

### Note events

The Value outlet of the Note Input is useful for controlling e.g. scaling of objects. Wire it to the Uniform Scale inlet on a Transform out node.

### Sequencer events

### Videolab exclusive events

These events are part of the videolab MIDI specification. If you want to verify that your patch responds correctly to these events you can use the debug controls in the VideolabInput inspector.

### MIDI source selection