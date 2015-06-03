This tutorial will walk you through all the steps to required to write a basic plugin. It assumes that you've already installed Uranium with a working application layer (such as Cura).

# The basics
Uranium has an extensive plugin system that enables third party developers to add new features to applications created with it. Some of the basic functionality (such as loading stl files, logging, etc) of Uranium is already a plugin.

A plugin is a single folder inside the plugin directory of the application, which must contain a __init__.py file, which in turn must contain both a `getMetaData()` and a `register(app)` function. The get metaData must return a JSON dict. The register function is called by the application when it tries to enable the plugin. It is assumed to return a dict with types (strings) paired to objects. 

A plugin can have multiple types and thus multiple objects.

## Meta data
The meta data is formed by a json, which holds multiple json objects. It must always have a 'plugin' object, which needs to have the following fields "name", "author", "version" and "description". 
Example:

    "plugin": 
    {
        "name": "Hello world",
        "author": "John Doe",
        "version": "0.1",
        "description": "This is my first plugin!"
    }

Apart from that, every type returned by register can also have its own object in the meta data. For instance, if the plugin is a view, the meta data can have a "view" object, which can have fields such as "name", "view_panel" and "visible".

    "view": 
    {
        "name": "Hello world view",
        "view_panel": "HelloWorld.qml",
        "visible": False
    }

## Registering
If we continue with our hello world example, which at least needs to have a view. The register function is quite simple, as it only needs to return a single entry.

    def register(app):
        return { "view": HelloWorldView() }