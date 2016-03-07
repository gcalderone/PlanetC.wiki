**PlanetC** provides the following procedures to be used in scripts:

- `planetc_AutoZoomIn(timeMove, timeZoom)`: run the automatic zoom in facility provided by **PlanetC**.  The two arguments are: the time interval (in seconds) to move the view to the desired location and the time interval (in seconds) to zoom in.  An object must be select *before* running this procedure;

- `planetc_AutoZoomOut(timeMove, timeZoom)`: run the automatic zoom out facility provided by **PlanetC**, and restore the simulation time, view direction and field of view used before zoomin g in.  The argument meaning are the same as the `planetc_AutoZoomIn` procedure;;

- `planetc_get_state()`: this function returns a structure with the current Stellarium state.  Such status can be later restored using the `planetc_set_state` procedure;

- `planetc_set_state(state)`: restore the global Stellarium state.  The state provided as arugment must have been previously retrieved using the `planetc_get_state` procedure.

These procedures are defined in the `plugins/PlanetC/resources/planetc.ssc` file.


An example script (named `example.ssc`) based on these procedures is automatically copied in the  "User folder" the first time **PlanetC** is executed.


*IMPORTANT NOTE*: the `planetc_get_state()` and `planetc_set_state(state)` procedures do not handle the whole Stellarium state, just its most relevant aspects (e.g. the date, observer location, view direction, stars/planetc/grid lines/constellation status, etc...)
