Uranium uses json files for the settings. This document goes into further detail how they can be used.

**Machine**

Name | Type |  Optional | Description
--- | --- | --- | ---
visible | Bool | True | Should the machine be shown in machine selection. Default is True
machine_settings | Object | True | Contains settings that are machine specific and cna not be changed by the user.
categories | Object | True | Object that contains categories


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
visible | Bool | true | Is the setting enabled by default.

