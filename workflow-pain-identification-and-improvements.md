for each task there is a need to move data from one format to another.

the goal of this project is to create tilable voidground geometry cliff elements to use in making spring maps.

so the relevant workflows are:

tiles:
* heightmap <- blender.mesh['roam'].vertex.z
* typemap <- blender.mesh['roam'].vertex.colours.luminance
* metalmap <- blender.mesh['roam'].vertex.colours.luminance
* unit.dae <- blender.mesh['geom']
* unit.def <- blender.export
* textures <- blender.renders

once all the tiles have been made, then it should be a simple operation to create maps.

tiled->spring map