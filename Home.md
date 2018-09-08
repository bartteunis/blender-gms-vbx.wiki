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
* Rigid Body => Box2D fixture (or list of fixtures), only for top-down stuff
* 2D Curve => path

# Blender Workflow
This section will describe an efficient workflow in Blender that allows you to easily export to GM:Studio.
A link to a template will be added here later on.

The basics are the following: 
> The top-down Blender view should correspond to the top-down view of GM:Studio's Room Editor

# "API"
These are very early ideas for something that 'might turn into' a somewhat decent API someday.
## Cameras
`get_camera()`
## Scenes
`get_scene()`
## Models
> `get_model(model_name)`
> `get_morph(model_name)`