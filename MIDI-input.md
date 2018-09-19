MIDI is an ancient protocol used to communicate musical events between electronic instruments. The MIDI input nodes respond to all midi sources by default. If you want to be specific see MIDI source selection below.

### Knob Input

This node responds to MIDI control change messages (CC).
* Knob Number specifies the CC you are interested in.
* Is Relative should be checked if relative change (value delta) messages are expected, e.g. from an endless encoder.
* Respons Curve is for mapping input values to output values - linear by default.
* Interpolator is for smoothly reaching a new output value over time.

The On and Off outlets send events whenever the tracked CC crosses from < 0.5 to >= 0.5 and vice versa.

### Note Input

This node responds to MIDI Note-on and Note-off events.

The Value outlet of the Note Input is useful for controlling e.g. scaling of objects. Wire it to the Uniform Scale inlet on a Transform out node.

### Sequencer Input

### Videolab Input

This node responds to messages exclusive to videolab. Currently, only the OP-Z app is sending these events to installed videopaks (see [Exporting for OP-Z](https://github.com/teenageengineering/videolab/wiki/Exporting-for-OP%E2%80%90Z)). If you want to verify that your patch responds correctly to these events you can use the debug controls in the VideolabInput inspector.

### MIDI source selection