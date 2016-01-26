**PlanetC** is designed as a simple plugin for Stellarium. However, it can not be used on the official Stellarium release since it requires a [few tweaks](Modifications) in the original code, therefore the **PlanetC** package contains both the Stellarium modified code and our plugin code.

In order to compile **PlanetC** you should follow the usual procedures to compile Stellarium:

- [Compilation on Linux](http://stellarium.org/wiki/index.php/Compilation_on_Linux)
- [Compilation on Windows](http://stellarium.org/wiki/index.php/Windows_Build_Instructions)

**PlanetC** has no additional dependencies: once you are able to compile our modified Stellarium code you are ready to start.

The first time you start our modified Stellarium version you should enable the **PlanetC** plugin by using the *Configuration* window (F2) -> *Plugin* -> *PlanetC* -> tick the *Enable at startup* checkbox.  Then close Stellarium and restart it, you should see the **PlanetC** icon ![](icon-PC.png "PC") in the plugin section of the toolbar:

![](icon.png "The **PlanetC** icon (PC) in the plugin section of the Stellarium toolbar")

Click on this icon to open the [**PlanetC** interface](The-PlanetC-window).


**PlanetC** is supposed to be used with two output screens: one for the **PlanetC** window and  one for the main Stellarium window.  The secondary screen may either be a screen projector or a dome projector (e.g. in a planetarium dome).

If only one screen is available you may either shrink the size of both the Stellarium and **PlanetC** windows to show them side by side, or maximize the **PlanetC** window and watch the Stellarium simulation in the central "Live" view.  In this case we suggest to increase the refresh rate in the [**PlanetC** configuration window](The-PlanetC-configuration-window).