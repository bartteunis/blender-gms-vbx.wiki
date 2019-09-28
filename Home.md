Welcome to the Blender to GM:Studio Exporter Wiki!

This wiki will try to give an overview on how to export from Blender to GM:Studio using the plugin.

For considerations on mapping specific object types, see [[Mapping considerations]].

# Feature mapping
Many Blender features can likely be mapped quite cleanly to GM:Studio features.
Here's a list of the most common features that can be mapped: 
* Scene => Room
* 'MESH' object => Model object
* Camera => camera
* Render Layer => layer (both translucent and solid materials)
* Speaker => audio emitter
* Rigid Body => Box2D 'body' as a fixture (or list of fixtures), only for top-down stuff
* 2D Curve => path

# Blender to GameMaker:Studio Workflow
This section will describe an efficient workflow in Blender that allows you to easily export to GM:Studio.
A link to a template will be added here later on.

The basic idea is the following: 
> The top-down Blender view should correspond to the top-down view of GM:Studio's Room Editor

Translucent models are rendered on a different render layer in Blender so it can be imported on another layer in GM that can be drawn on top of the rest.
The mapping of Blender object to GM:S instance is 1-on-1. This makes things a lot easier.

# "API"
These are very early ideas for something that 'might turn into' a somewhat decent API someday.

## General
> `blmod_model_open(filename)`

Opens a Blender model from the given filename and returns an index to be used in all further calls to the functions of this API. (i.e. the handle to the root map returned by `json_decode`)

> `blmod_model_close(model_index)`

Closes the given Blender model, freeing the data structures that are being used.

> `blmod_get(type,name)`

Get an object of a given type with the given name 
Type is one of the following enum values: 
* blmod_blender_type.object
* blmod_blender_type.camera
* blmod_blender_type.empty
* blmod_blender_type.speaker
* blmod_blender_type.armature

## Drawing
> `blmod_layer_map("RenderLayer","GMSLayer")`

Maps the given render layer in the Blender file to the given room layer.

## Node navigation
> `blmod_node_selected_objects(model_index)`

Returns a reference to the `bpy.context.selected_objects` node (a ds_map) in the JSON data of the given model_index.

> `blmod_node_scene(model_index)`

Returns a reference to the `bpy.context.scene`node (a ds_map) in the JSON data of the given model_index.

## Physics
> `blmod_get_body(object,[vertex_group_name])`

Returns a physics 'body' for the given object. This is a ds_list containing a single fixture or multiple chain fixtures when the object's rigid body shape is set to 'Mesh'. The vertex_group_name parameter is optional and is only used with 'Mesh' body shapes.
> `blmod_bind_body(body)`

Binds the fixtures of the given body to the calling instance.

> `blmod_delete_body(body)`

Deletes the given body, freeing the memory it uses (fixtures and ds_list)

## Cameras
> `blmod_get_camera()`

Get a camera from the given Blender model file. Returns a new GMS camera.

## Scenes
> `blmod_get_scene()`

> `blmod_scene_apply_room()`

Applies the scene from the model to the current room. Both models with solid and transparant faces will be drawn on the appropriate layers. The active scene camera is assigned to view[0].

## Speakers
> `blmod_get_speaker()`

Get a speaker from the given Blender model. Returns an audio emitter.

## Emptys
> `blmod_get_empty()`

## Armatures
> `blmod_get_armature()`

## Models
> `blmod_get_model(model_name)`

> `blmod_get_morph(model_name)`

> `blmod_get_groups(model_name)`

> `blmod_get_texture_slots(model_name)`

> `blmod_get_transform_matrix(object_name)`

## Groups
> `blmod_group_as_model(group_name)`

Get a group defined in the Blender model and create a vertex buffer for it.
Returns the created vertex buffer.

> `blmod_group_objects(group_name)`

Get a list with the objects in the given group.