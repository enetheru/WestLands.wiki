# This aims to be the complete list of terrain types
Which will **ever** be needed, and what rules they should obey, with reference images if possible.

###Splat meta-types
There are just 4 types of detailtex available, so these should be fairly generic.
They can also possibly be combined within a single tile and even within a single terrain type.
#### Flat noise
* Similar to default diffuse noise detail texture
* Used for dirt and such rugged surfaces

#### Cracked
* Use for rough natural textures with large-scale crack features

#### [Strands](https://www.filterforge.com/filters/4739.jpg)
* Another way to call grassy organic things while pretending this can be reusable

#### Rectangular
* Aka "artificial", to be used on concrete and structure surfaces.

## Primary types
These can border each other primary type and thus present a combinatorial explosion.

#### Dirt
* Normal flat terrain with nothing special about it. 
* Splat type: flat.



#### Hill
* Low, smooth elevation with sufficient steepness to block vehicles, but not bots.
* Should allow manually placeable ramps for vehicle access.
* Splat type: flat, cracked
* Reference images: [pretty boring](http://www.megalithic.co.uk/a558/a312/gallery/England/Wiltshire/Avebury/Silbury_Hill/Silbury_Aerial.jpg) [in most cases](http://www.english-heritage.org.uk/content/properties/silbury-hill/gallery-for-silbury-hill/gallerysilburygallery3.jpg). Even when [on water](http://www.davidsanger.com/images/bay/2-241-37.coyotehills.m.jpg).

#### Ford/Shore
* Depth 6 water area, allowing land units to move with tolerable speed malus as well as passage of small surface boats.
* Splat type: flat

#### Ocean
* deep water

#### Mountain
* Sharp, high elevation with flat top. Only spiders or jumpers can pass the border.
* Should allow specially placeable ramps for vehicle and bot access.
* Has geometry elements.
* Splat types: flat, cracked


## Secondary types
These can only border a distinct (and preferably short) list of other types.

#### Grassland
* Flat as dirt, but with some vegetation
* Can border: Dirt
* Splat type: strands

#### Asphalt
* Flat as dirt, with different detailtex and possibly road markings
* Can border: Dirt, Structure, (Concrete)
* Splat type: rectangular (with cracks and flat for possible variation tiles)

#### Concrete
* Artificial analog of Hills
* Low-level concrete elevation with bot-passable slopes
* Can feature manually placed ramp border tiles for vehicle access
* Can border: Asphalt, Dirt
* Splat type: flat/rectangular

#### Structure
* Artificial analog of Mountains
* High-height artificial elevation with sharp geometric cliffs.
* Can feature manually placed ramp border tiles for bot and vehicle access.
* Can border: Asphalt, (Dirt)
* Splat type: rectangular

#### Shallow
* Depth 20 water. Major slowdown for land units, submarines and heavy ships can pass.
* Can border: Ford, Sea

#### Sea
* Depth 50 or more water. Ground units cannot pass, ships reign free.
* Can border: Shallow

#### Swamp
* Uneven depth 10-30 water with rugged height mesh and vegetation.
* Ships and hovercraft move at normal speed. Amphibs are slowed down by terrain. Land units significantly slowed down.
* Can border: Ford, Shallow
