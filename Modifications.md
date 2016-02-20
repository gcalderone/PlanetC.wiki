The Stellarium modified code deployed with **PlanetC** is very similar to the original one.  We tried to kept the modifications to the original Stellarium code as small as possible, in order to closely follow each Stellarium release.  Actually about 30 lines of code in the original Stellarium code have benn changed to about 200 lines of code in our version.  Given the small amount of modifications we are able to deploy a new **PlanetC** version within a few hours after each Stellarium release.

From the point of view of the normal user the most relevant differences are:

- the configration file (`config.ini`) is located in the ["User folder"](The-%22User-folder%22);
- the object tracking keyboard shortcut is now "Ctrl+Space" (it is simply "Space" in the original Stellarium version);
- the objects selected through the *Search* window are not automatically tracked (you must press "Ctrl+Space");
- the constellation art may be shown in different color, according to the [settings](config.ini-tweaks) in the `config.ini` file;
- the *equatorial mount* tracks the apparent position of the object (by taking into account the atmosphere refraction).  The original Stellarium behaviour can be restored by disabling this feature in the [**PlanetC** configuration window](The-PlanetC-configuration-window).

Therefore, a typical user may switch to our modified Stellarium version without even notice the difference.
