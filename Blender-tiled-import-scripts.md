the goal is to make an import script that takes a tiled xml document another blend file as linked document and quickly creates maps from the tiles.

@paremeters
* input tmx
* input blend
* linked?

@buttons
* make happen

@action
1.  loop through csv data and pull from input blend to either copy or instance the tiles to create map. all properties should be gotten from the tiled.tmx xml file.
2. Create camera and position it for render