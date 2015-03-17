While attempting to build terrain types for use in tiled and blender for creation of maps i found it less helpful to distinguish between ground types such as grass/dirt/rock etc than i did for deep ocean/shallow/swamp/ground/hill/mountain

distinguishing between height rather than terrain colour made for creating maps that made more sense from a minimap point of view, and for creating pathways between types etc.

there will always be the option to add more types per height level but at the moment its too difficult to work with such characteristics. i think this is why starcraft really only has three levels of terrain, low ground and high. most spring maps are made with paint programs too so tey generally only have three height variations too

There will always be cliffs between non smooth matching height, for instance from ocean to mointain will be a cliff edge, which requires a rocky texture

## primary height levels and types
### Ocean
    Default Texture = Rock & Sand
    Default splat =  
    height = -64
### Ford/Shore
    Default Texture = Sand
    Default splat = 
    height = -20
### Ground
    Default Texture = Grass
    Default splat =
    height = 5
### Hills
    Default Texture = Rock & Grass
    Default splat = 
    height = 128
### mountains
    Default Texture = Rock & Dirt
    Default splat = 
    height = 196-256 depending on testing

## Secondary types
are defined by what they mix with to get the height values and variations.
These will be added as needed otherwise they create too much mayhem in the mixing.
### Swamp
    height = -10-20 depending on testing
### Dirt
### Asphalt
### Concrete
### Structure