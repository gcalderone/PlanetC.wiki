The PlanetC window is shown below:

![](main.png "The **PlanetC** window")

It allows to setup, configure and operate (almost) all Stellarium functionalities, as well as a few more features introduced by **PlanetC**.  It has 5 main "areas", whose purposes are:

- the top toolbar: to save/restore the current **PlanetC** state, toggle the mouse pointer in the "live" image or the mouse and keyboard in the main Stellarium window, toggle fullscreen mode, pause/reset the stopwatch;

- the left column: to manage the Stellarium date/time, the observer location and current landscape;

- the right column: to use the auto zoom/unzoom facility provided by **PlanetC**, to search for an object (either using the Stellarium *Search* window or the [customizable](config.ini-tweaks) "quick selection" buttons for objects and constellations), toggle the mount mode and the tracking mode, show/play the content of the ["User folder"](The-%22User-folder%22);

- the bottom toolbar: to control the planetarium specific features, to toggle Stellarium display options (e.g. the Atmsphere, the star and planet names, etc...), to open the and [**PlanetC**](The-PlanetC-configuration-window) Stellarium configuration windows, take screenshots and quit Stellarium;

- the central "live" view: to show what's going on in the main Stellarium window.


The usage of the **PlanetC** interface is rather self-explicative, hence in the following we will focus only on a few aspects:

- the state `Set` and `Restore` buttons allow to save/restore the global Stellarium state. This feature may be useful to lecturers to suspend the show, show a particular phenomenon (e.g. by changing the display options, settings, planet location, field of view, simulation time etc...) and return back to the last saved state.  The transition will occur by switching the whole Stellarium view to black, and gradually showing back all the elements in the last saved state, to avoid annoying effects in Planetarium domes.  Note that the state set/restore facility is implemented at the script level, hence it can also be used within [scripts](script);

- The `Pointer` button allow to show a pointer (a red circle) on the main Stellarium view when the mouse is over the central "live" view in the **PlanetC** interface.  This feature can also be enabled/disabled using the right mouse button in the "live" view;

- The `Mouse/keys` button allow to enable usage of the mouse and the keyboard in the main Stellarium view, which would otherwise disabled.  Note that when this feature is disabled the mouse pointer will not show up in the main Stellarium view, to avoid disturbing the audience with "unidentified flying objects";

- The `Fullscreen` button allow to automatically setup both the **PlanetC** window and the main Stellarium view to be used with a two-screen configuration, where the former is maximized in the primary screen (typically th operator consolle) and the latter is maximized in the secondary screen (typically a screen projector or a dome projector);

- The `Pause`/`Reset` button allow to pause/reset the stopwatch shown in the upper right part of the **PlanetC** window, to check whether current lecture is on schedule;

- The circular knobs shown on the left and right side of the **PlanetC** interface, used to adjust the simulation time rate and the field of view, can only be operated through the mouse wheel.  The time rate will be positive (i.e. time proceeds forward) when the knob points to the right, while it will be negative (time proceeds backwards) when the knob points to the left.  The time rate can also be adjusted using the buttons near the knob;

- The `Enable` button in the "Planetarium" section (lower left part of the **PlanetC** window) is used to enable/disable the Planetarium mode.  When in Planetarium mode the main Stellarium view is automatically set to the fish-eye projection, with a field of view of 180 degrees, pointing to the zenith.  The `Reset view` button can be used to restore such view if it is accidentally lost.  The `Clock`, `Date`, `Card. points` and `Location` buttons allow to enable display of these informations along the horizon in planetarium domes;

- The `Select` -> `Object` tab (in the right part of the **PlanetC** interface can be used to easily select an object.  The list of available objects is [customizable](config.ini-tweaks).  Similarly the `Select` -> `Constellation` tab (shown below) allows to select constellations, either individual or in groups.  To select a constellation (or a group) you should first enable the display of any combination of line/art/name with the buttons in the upper part of the tab.  The list of available constellations group is also [customizable](config.ini-tweaks). 

![](constell.png "")


- when an object is selected, either with one of the [customizable](config.ini-tweaks) "quick selection" buttons or with the *Search* window, the right column will automatically switch to the "Obj. Info" tab, shown below:

![](info.png "The Object info pane")

This tab shows the object info provided by Stellarium, and indicate whether the object is above the horizon at the current simulation time.  When the object is deselected (using the *Unselect* button) the tab switches back automatically to the `Object` tab.

- The buttons in the lower right section of the **PlanetC** window allow to (respectively): open the [PlanetC configuration window](The-PlanetC-configuration-window), the Stellarium view, configuration and location windows, take a screenshot of the current simulation and quit both Stellarium and **PlanetC**.
