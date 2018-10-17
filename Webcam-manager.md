### Setting up
Create an empty game object in your scene and add the Webcam Manager component to it. The inspector will give you a list of input devices to use.

### Show camera stream on 3D objects
1. Create a new Material asset (Assets>Create>Material) and name e.g. "Webcam Material". 
2. Assign it to the Material property of your Webcam Manager. Now the webcam will render it's frames into the texture of that material.
3. Drag and drop the Material onto any object you want textured with the video stream. Experiment with different shaders on the material for different effects.

### Show camera stream on the UI canvas
1. Create a Raw Image object (GameObject>UI>Raw Image) and name it e.g. "Webcam Image", a Canvas will be created for you if necessary.
2. Add a Aspect Ratio Fitter component to your Webcam Image object, set Aspect Mode to e.g. Envelope Parent.
3. Assign your Webcam Image object to the Raw Image and Aspect Ratio Fitter properties of you Webcam Manager.

### Controlling the webcam manger
Experiment with the properties exposed in the component inspectors. Most of them can be animated using the Unity animation system, or scripted with [Klak](https://github.com/teenageengineering/videolab/wiki/generic-properties).