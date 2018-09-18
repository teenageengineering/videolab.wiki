### Installation

1. [Install Unity](https://store.unity.com/?_ga=2.257924685.737622187.1510141210-127545671.1505811529). Personal edition is fine for desktop usage.

2. Start a new Unity project.

3. Import [videolab](https://github.com/teenageengineering/videolab/releases/tag/v0.1) package. 

If you want the very latest version, clone the repo and drag drop everything from /Assets into your project.
**Note**: you need the .meta files too, make sure they are copied.

### Wiring your first patch

videolab relies on a node-based system called [Klak](https://github.com/keijiro/Klak) for scripting. You can script via code too if you want, but there are some limitations (see [Exporting your work for OP-Z](https://github.com/teenageengineering/videolab/wiki/Exporting-your-work-for-OP-Z)).

1. Add an empty Game Object to your scene.

2. Add the Patch component and click Open Patcher in the inspector. This opens the Patcher window, dock it somewhere the suits your Editor setup.

3. Right click inside the Patcher window, browse the Create menu for all the nodes that make up Klak. Nodes are patched together by dragging wires from inlets to outlets in the Patcher window. You need to enter Play mode to see your patch run.

4. Connect some MIDI-enabled device to your computer and make sure it shows up in the MidiJack window (Window menu > MIDI Jack). Experiment with the MIDI input and output Klak nodes.

### Klak node multi-editing
While multi-editing is not supported by the Patcher GUI there is a workaround - all nodes are also listed under the Patch object in the Hierarchy panel, selecting them there allows you to edit as many as you want.

### Samples
Klak features a number of sample scenes covering 
* [basics](https://github.com/keijiro/Klak/tree/master/Assets/Samples)
* [MIDI](https://github.com/keijiro/MidiKlak/tree/master/Assets/Samples)

### Original repos
* [Klak](https://github.com/keijiro/Klak)
* [MidiKlak](https://github.com/keijiro/MidiKlak) 
* [MidiJack](https://github.com/teenageengineering/MidiJack)