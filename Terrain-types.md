## This aims to be the complete list of terrain types
Which will be needed, and what rules they should obey, with reference images if possible.

### Primary types
These can border each other primary type and thus present a combinatorial explosion.

#### Dirt
* Normal flat terrain with nothing special about it. 

#### Hill
* Low, smooth elevation with sufficient steepness to block vehicles, but not bots.
* Should allow manually placeable ramps for vehicle access.

#### Ford/Shore
* Depth 6 water area, allowing land units to move with tolerable speed malus as well as passage of small surface boats.

#### Mountain
* Sharp, high elevation with flat top. Only spiders or jumpers can pass the border.
* Should allow specially placeable ramps for vehicle and bot access.
* Has geometry elements.

### Inner types
These can only border other primary types, and possibly not even all primary types.

#### Grassland
* Flat as dirt, but with some vegetation
* Can border: Dirt

#### Asphalt
* Flat as dirt, with different detailtex and possibly road markings
* Can border: Dirt, Structure, Concrete

#### Concrete
* Artificial analog of Hills
* Low-level concrete elevation with bot-passable slopes
* Can feature manually placed ramp border tiles for vehicle access
* Can border: Asphalt, Dirt

#### Structure
* Artificial analog of Mountains
* High-height artificial elevation with sharp geometric cliffs.
* Can feature manually placed ramp border tiles for bot and vehicle access.
* Can border: Asphalt, (Dirt)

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
