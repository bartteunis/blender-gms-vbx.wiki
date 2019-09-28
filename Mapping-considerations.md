# Mapping considerations

## Cameras
Cameras can almost be mapped 1-on-1.

[matrix_build_projection_perspective_fov](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/matrices/matrix_build_projection_perspective_fov.html)

[matrix_build_projection_ortho](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/matrices/matrix_build_projection_ortho.html)

What about aspect ratio?
This can either be taken from the scene's resolution or from the current room's resolution. => probably best to provide both (or provide as a custom argument)