The **PlanetC** features can be configured in the `config.ini` file.  Note that the **PlanetC** version of Stellarium store this file in [the "User folder"](The-%22User-folder%22), rather than in the usual Stellarium location.

All entries are defined within a section (identified with square brackets), and characterized by key/value pairs.


- Planet locations and landscapes:

**Planetc** allows to change the observer planet and landscape with the button in the left part of the interface.  These planets and locations are configured in the `config.ini` file according to the following example:

[planetc_locations]
i100  = Garching|garching|Earth|1
i120  = Idehan Ubari|idehan|Earth|1
i130  = Jungfraujock|jungfraujoch|Earth|1

The key has no particular meaning and any string (without blanks) is a valid key, its purpose is just to provide a user defined sort order to the buttons in the interface.  Note that these keys may be overwritten by **PlanetC** with strings in the form `i<integer>`, but the sort order will be preserved.

The values are specified by four fields separated by a "|" character.  The meaning of the fields are:

* the button label;
* the internal name of the landscape, i.e. the directory name where the landscape is stored in the usual Stellarium tree;
* the observer planet;
* whether the atmosphere should be enabled when switching to this planet/landscape.



- "Quick selection" buttons:

The list of "quick selection" buttons available in the `Select` -> `Object` tab (in the right part of the **PlanetC** interface) is customizable  according to the following examples:

[planetc_quickselect_object_010_Solar]
i010  = Sun     | Sun
i020  = Mercury | Mercury
i030  = Venus   | Venus

[planetc_quickselect_object_020_Stars]
i005  = Albireo   |HIP 95947
i010  = Aldebaran |Aldebaran
i020  = Altair    |Altair

[planetc_quickselect_object_030_Misc]
i040  = Lagoon|m 8
i050  = Wild duck|m 11
i060  = Trifid|m 20

The section name is in the form `planetc_quickselect_object_<integer>_<Label>` where the number is meant to provide a user defined sort order, and the label is used as main label for the "quick selection" section in the **PlanetC** interface.  Note that the label may contain blanks but must not contain non-printable characters, not even tabs or newline.

The key has no particular meaning and any string (without blanks) is a valid key, its purpose is just to provide a user defined sort order to the buttons in the interface.  Note that these keys may be overwritten by **PlanetC** with strings in the form `i<integer>`, but the sort order will be preserved.

The values are specified by two fields separated by a "|" character.  The meaning of the fields are:

* the button label;
* the search string to be passed to Stellarium to identify the object.  Note that in some case the catalog number must be given instead of the proper object name (as in the case of "Albireo" shown above).



- "Quick selection" constellation buttons:

The list of "quick selection" constellation buttons available in the `Select` -> `Constellation` tab (in the right part of the **PlanetC** interface) is customizable  according to the following examples:

[planetc_quickselect_constellation_010_Zodiacal]
i110  = Cancer | Cnc
i150  = Capricornus | Cap
i30   = Aquarius | Aqr


The section name is in the form `planetc_quickselect_constellation_<integer>_<Label>` where the number is meant to provide a user defined sort order, and the label is used as main label for the "quick selection" constellation section in the **PlanetC** interface.  Note that the label may contain blanks but must not contain non-printable characters, not even tabs or newline.

The key has no particular meaning and any string (without blanks) is a valid key, its purpose is just to provide a user defined sort order to the buttons in the interface.  Note that these keys may be overwritten by **PlanetC** with strings in the form `i<integer>`, but the sort order will be preserved.

The values are specified by two fields separated by a "|" character.  The meaning of the fields are:

* the button label;
* the search string to be passed to Stellarium to identify the constellation.




- Constellation art colors:

The **PlanetC** version of Stellarium allows to specify a color for the art drawing of each constellation, or for constellation groups.

The constellation groups and colors are defined according to the following example:

[constellation_group]
And   = Autumn
Ant   = Spring
Aps   = South
Aql   = Summer
Aqr   = Autumn,Zodiacal
Ara   = Summer
Ari   = Autumn,Zodiacal


[constellation_group_color]
Autumn           = 0.6,0.6,0.0
Autumn,Zodiacal  = 1.0,1.0,1.0
North            = 1.0,0.8,1.0
South            = 1.0,0.8,1.0
Spring           = 0.4,1.0,0.0
Spring,Zodiacal  = 1.0,1.0,1.0


The constellation groups are defined in the `constellation_group` section.  The key is the standard constellation name abbreviation.  The value is the name of the group.  Note that in the example above `Autumn` and `Autumn,Zodiacal` are two different groups.  Each string (without blanks) is a valid constellation group name.

The group colors are defined in the `constellation_group_color` section.  The key is the group name (corresponding to the values in the `constellation_group` section) and the value is the color specification in the usual Stellarium style (red, green and blue intensity as numbers between 0 and 1).

To specify different colors for each constellation art you should define a group for each constellation.
