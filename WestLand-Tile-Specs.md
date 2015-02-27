# WestLands Tile Specs
## Spring Specifics
### Technical limitations of spring map format.
only four splat detail maps, which means practically four major ground types. 

Various mixes of these ground types can work, for instance grass + rock = rocky grass is technically only two types but could have three type types.

All tiles must be the same size currently 32x32, were going to be using 128x128 tiles and hopefully get spring to support larger tile sizes, if not we will just recompress into 32x32 based tiles.

### Tile Specification
* Diffuse: 128x128
* Height, Type, Metal: 33x33( will be rendered externally in blender)
* Grass: 32x32

**Shader Textures**
* Distribution, Normal, Specular, Parralax, Emission, Reflection: 32x32
* SplatDetail: 1024x1024
