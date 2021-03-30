### OP-Z

The OP-Z companion app for iOS will provide convenient access to videolab content.

Read more about the [OP-Z](https://www.teenageengineering.com/products/op-z).

### Compatibilty
Different versions of the OP-Z app require videopaks built with different versions of Unity. We recommend always using the latest OP-Z app and the latest videolab release.

- OP-Z app 1.2.x require videopaks built with Unity 2018.4.x (2018.2.x paks seem to work OK, ymmv). The recommended version is 2018.4.29. 
Also note that currently you need to set Graphics API to OpenGLES2 for iOS & Android, and OpenGLCore for MacOS in your project before building videopaks (this was not necessary with Unity 2018.2).
- OP-Z app 1.1.x require videopaks built with Unity 18.2.x

Multiple versions of Unity can co-exist on your system - on mac you need to rename any existing "Unity" application folders before installing an additional version, or use Unity Hub. Find all Unity versions [here](https://unity3d.com/get-unity/download/archive). Make sure you check the build support boxes for iOS, Android (and Mac if you're on Windows).

Content exported for OP-Z can rely only on scripts included in videolab. If you want to add functionality to videolab feel free to fork the repo (see [Contributing to videolab](https://github.com/teenageengineering/videolab/wiki/Contributing-to-videolab)).

### Exporting videopaks
A videopak is a folder containing the necessary assets to load your scene on all platforms supported by OP-Z - iOS and Mac currently.

First you need to set an asset bundle name to the scene you want to export. You can do this on multiple scenes in the same project if you want. DO NOT set the asset bundle name on any other assets.

[![Asset Bundle Name](images/asset-bundle-name.png)](https://raw.githubusercontent.com/wiki/teenageengineering/videolab/images/asset-bundle-name.png)

Then click Build Videopaks in the Assets menu to bring up the build window.

Select the asset bundle you wish to build. Set a name, author and icon (optional), this determines how your Videopak will be listed in the app. Then press build and select the output file name in the dialog that comes up.

### Importing videopaks in OP-Z app

since v1.1.3: The new zpak format makes it a lot easier to import videopaks. The file format is associated with the app on iOS and Android, meaning that you can just click it to open it with the OP-Z app and it will get automatically installed. On Mac, there's an Import button next to where you select you videopaks. Use this to install the zpak files. 

Below follows the old way of importing, which still works.

### Importing videopaks in OP-Z app for iOS

Open iTunes on your computer. Connect your iOS device and click the minuscule button next to the Music dropdown in the top left. This stuff is in Finder on MacOS Catalina.

Now click File Sharing and select OP-Z in the list of apps. Drag the videopaks folder onto your computer and edit the contents there before dropping it back into the root of OP-Z Documents in iTunes.

### Importing videopaks in OP-Z app for Mac
Place your videopaks in 
> ~/Library/Application\ Support/com.teenageengineering.te012.osx/videopaks

### Importing videopaks in OP-Z app for Android
Place your videopaks in 
> /storage/emulated/0/Android/data/com.teenageengineering.te012/files

or wherever the device vendor places [app files](https://developer.android.com/reference/android/content/Context#getExternalFilesDir(java.lang.String)).

### Loading your videopak in OP-Z app
Visit Motion from the main menu (tap screen icon in bottom right corner to access the menu). When you are in Motion, tap the name of the current videopak to open a browser.