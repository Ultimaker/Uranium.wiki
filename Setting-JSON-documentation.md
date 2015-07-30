Uranium uses json files for the settings. This document goes into further detail how they can be used.

Inheritance;
Settings can have children, which inherit values from each other. If all children are visible, their parents are invisible. If a setting is visible it will not inherit the value from its parent.




**Machine**

Name | Type |  Optional | Description
--- | --- | --- | ---
visible | Bool | True | Should the machine be shown in machine selection. Default is True
machine_settings | Object | True | Contains settings that are machine specific and cna not be changed by the user.
categories | Object | True | Object that contains categories
id | String | | Id of the machine
name | String | | Name of the machine
icon | String | | Icon to be used for the machine
platform | String | true | Platform 3d model to be used.
platform_texture | String | true | Texture to be used by platform.
inherits | String | true | path to JSON file that this machine inherits.

**Category**

These JSON objects have the following properties

Name | Type |  Optional | Description
--- | --- | --- | ---
label | String | false | Human readable name for the category. 
visible | Bool | true | Is the category enabled by default.
icon | String | true | The icon name to be used. The software wil automatically try to open /resources/themes/[applicationname]/icons/[icon].svg
settings | Object | false | Object with settings. 


**Setting**

A single setting.

Name | Type |  Optional | Description
--- | --- | --- | ---
label | String | false | Human readable name for the setting.
description | String | true | Description of the setting.  
visible | Bool | true | Is the setting enabled by default.
children | Object | true | Object containing settings. 
unit | String | true | Unit to be displayed for this setting.
type | enum | false | Type of the setting. Must be 'enum', 'float', 'boolean' or 'int'
default |  | false | The default value of the setting.
inherit_function | python script | true | Script that is executed by eval to calculate the value of this setting.
min_value | float / int | true | If the entered value is lower than this value give an error.
min_value_warning | float / int| true | If the entered value is lower than this value give a warning.
max_value | float / int | true | If the entered value is higher than this value give an error.
max_value_warning | float / int | true | If the entered value is higher than this value give a warning.
active_if | Object | True | JSON object with "setting" and "value" field which ensures that this object is only active when the specified setting has the specified value. Intended to be used with setting enums.

