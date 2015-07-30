Uranium uses json files for the settings. This document goes into further detail how they can be used.

The base of a machine is an (unnamed json object) that can have the following properties;
"visible" -> Boolean if the machine should be shown in the machine selection
"machine_settings" -> Object with settings that are machine specific and can not be changed in the user interface. It can be used for things as machine size.
"categories" -> Object with setting categories

Categories
These JSON objects have the following properties:
"label" -> String that contains the human readable name of the category
"visible" -> Boolean if the category should be visible by default
"icon" -> String that contains the icon name to be used. The software wil automatically try to open /resources/themes/[applicationname]/icons/[icon].svg
"settings" -> Object with settings

Setting
"label" -> String that contains the human readable name of the setting