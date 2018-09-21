Welcome to the Blender to GM:Studio Exporter Wiki!

This wiki will try to give an overview on how to export from Blender to GM:Studio using the plugin.

# Feature mapping
Many Blender features can likely be mapped quite cleanly to GM:Studio features.
Here's a list of the most common features that can be mapped: 
* Scene => Room
* 'MESH' object => Model object
* Camera => camera
* Render Layer => layer
* Speaker => audio emitter
* Rigid Body => Box2D 'body' as a fixture (or list of fixtures), only for top-down stuff
* 2D Curve => path

# Blender Workflow
This section will describe an efficient workflow in Blender that allows you to easily export to GM:Studio.
A link to a template will be added here later on.

The basics are the following: 
> The top-down Blender view should correspond to the top-down view of GM:Studio's Room Editor

Translucent models are rendered on a different render layer in Blender so it can be imported on another layer in GM that can be drawn on top of the rest.
The mapping of Blender object to GM:S instance is 1-on-1. This makes things a lot easier.

# "API"
These are very early ideas for something that 'might turn into' a somewhat decent API someday.
## Cameras
`get_camera()`
## Scenes
`get_scene()`
## Models
> `get_model(model_name)`

> `get_morph(model_name)`

> `get_groups(model_name)`

> `get_texture_slots(model_name)`