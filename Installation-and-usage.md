**PlanetC** is designed as an independent Stellarium plugin.  However it requires a few tweaks in the original  code to work properly.  Hence we provide both the Stellarium modified code and the plugin code in a single package.  The plugin code actually lies in the `stellarium-x.y.z/plugins/PlanetC` subdirectory, where `x.y.z` is the Stellarium version we tweaked.

In order to compile **PlanetC** you should follow the usual procedures to compile Stellarium:

- [Compilation on Linux](http://stellarium.org/wiki/index.php/Compilation_on_Linux)
- [Compilation on Windows](http://stellarium.org/wiki/index.php/Windows_Build_Instructions)

**PlanetC** has no additional dependencies: once you are able to compile our modified Stellarium code you are ready to start.

Once you start our modified Stellarium version you should see the **PlanetC** icon ![](icon-PC.png "PC") in the plugin section of the toolbar:

![](icon.png "The **PlanetC** icon (PC) in the plugin section of the Stellarium toolbar")

Click on this icon to open the [**PlanetC** interface](The-PlanetC-window).


**PlanetC** is supposed to be used with two output screens: one for the **PlanetC** window and one for the main Stellarium window.  The secondary screen may either be a screen projector or a planetarium dome projector.

If only one screen is available you may either shrink the size of both the Stellarium and **PlanetC** windows to show them side by side, or maximize the **PlanetC** window and watch the Stellarium simulation in the central "Live" view.

The **PlanetC** user interface has been extensively tested using only the English language.  Translations in Other languages are currently incomplete, but will be fixed in future releases.