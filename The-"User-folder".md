The "User folder" is a folder on the host system containing the main configuration file (`config.ini`), the scripts, the movies and the images to be shown in the main Stellarium view.  The location of the "User folder" is system dependent, typical locations are:

- `C:\Users\UserName\AppData\Roaming\Stellarium\planetc` on windows;
- `~/.stellarium/planetc` on GNU/Linux;

Note that our modified version of Stellarium stores its configuration file (`config.ini`) within the **PlanetC** user folder, instead of the usual Stellarium location, in order to avoid to overwrite previously saved configurations.

The scripts should be stored in the `scripts` subdirectory of the **PlanetC** user folder, the movides in the `video` subdirectory and the images in the `images` one.  These folders are automatically created the first time you start the **PlanetC** interface.  All such directories can have nested subdirectories to allow a better organizazion of the files.

A [scripts](Scripts) can be started by selecting the `User dir.` -> `Script` tab (shown below) in the right part of the **PlanetC** interface, select the desired script in the list view and clicking on the `Play` button.  Some script may settle in a "pause" state (using the `core.pauseScript()` statement, see the [scripts](Scripts) wiki for further informations), and be restarted using the `Continue` button.  The `stop` button allows to stop the script and return to the previously saved Stellarium state.

![](User-script.png "The user script list")


A video can be started by selecting the `User dir.` -> `Video` tab (shown below) in the right part of the **PlanetC** interface, select the desired video in the list view and clicking on the `Play` button.  The video can be paused by clicking on the `Pause` button (which will appear only while a video is being played) or stopped by clicking on the `Stop` button.  The size and audio volume of the video can be adjusted using the `Size` and `Volume` sliders respectively.

![](User-video.png "The user video list")

The `Single` and `Double` radio buttons allows to choose whether to show a single video or a couple of cloned ones (one rotated by 180 degrees with respect to the other).  The latter facility can be used to show videos with a well-defined up-down direction in planetarium domes, and allow a comfortable view to all the audience, regardless of their seat.  When the `Planetarium` mode is disabled, and the projection occur on a screen, the `Double` video feature is disabled.


An image can be shown by selecting the `User dir.` -> `Image` tab (shown below) in the right part of the **PlanetC** interface, select the desired image in the list view and clicking on the `Show` button.  The image can be hiddeen using the `Hide` button.  The `Next` button allows to show the next image in the list view (sorted in alphabetical order).  The size and opacity of the image can be adjusted using the `Size` and `Opacity` sliders respectively.  

![](User-Images.png "The user image list")

The `Single` and `Double` radio buttons provide the same functionality of those in the `Video` tab (see above).


Note that the video and images are only showed in the main Stellarium window, not in the "live" view at the center of the **PlanetC** interface (see [TODO](TODO)). 
