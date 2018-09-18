A powerful way to design motion is to use the Unity animation systems. Almost any property on components can be animated using Animator clips or the Timeline feature.

In order to play back your animation in time with music, there are two different methods.

### Step method

[![Step animation](images/step-animation.png)](https://raw.githubusercontent.com/wiki/teenageengineering/videolab/images/step-animation.png)

The step method relies only on MIDI clock to drive animation, therefore it works with any clock enabled MIDI sequencer. Also it can handle tempo changes without drift. Since MIDI clock has finite resolution in time, you will notice choppy animations at very low tempo.

### Speed method

Some MIDI sequencers transmits their current tempo as a CC message. There is also a videolab sysex message for sending current tempo, you can track this value with the VideolabInput Klak node.

Tempo is rated at beats per minute, BPM. We recommend that you design your animations to have a reference speed of 1, then divide the tempo by e.g. 60 using a FloatFilter Klak node to get a compatible value.

Once you have a speed rating you can route this to the speed inlet on your AnimatorOut nodes. 

Alternatively you can route speed to the timeScale property on a SystemPropertyOut node. This will modulate all your animations, particle systems and simulations.

### Negative speed

Unity animation clips cant be made to play backwards using the speed property. But there is a workaround.

[![Speed multiplyer](images/speed-multiplyer.png)](https://raw.githubusercontent.com/wiki/teenageengineering/videolab/images/speed-multiplyer.png)

[![Animator float parameter](images/animator-float-parameter.png)](https://raw.githubusercontent.com/wiki/teenageengineering/videolab/images/animator-float-parameter.png)