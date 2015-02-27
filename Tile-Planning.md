# How many tiles?
Each square has four edges, so thats four different terrains you can have per tile at one time.
Total tiles = ![t^4, where t= number of types](http://i.imgur.com/r93MuIO.gif)

![](http://i.imgur.com/S4tqCdv.png)

Lots of tiles can be duplicated with rotation and mirroring however I haven't yet figured out a formula to know which ones.

    Types | Total Tiles | Unique tiles
    1     |           1 |            1
    2     |          16 |            6
    3     |          81 |
    4     |         256 |

Once we start smoothing out the corners of the tiles, working with vertical height things can get more ambiguous.

The following three tiles have the same signature

![](http://i.imgur.com/4qxHyPv.png)

## Cutting down on work with logic
Types that don’t border each other type are much cheaper:
Considering rotations (we don’t really need unique tiles for each rotation as we work in 3d) this comes out to 1 pure tile per terrain + 5 tiles per inter-terrain transition (side, outer diagonal, inner diagonal, inner corner, outer corner)

The number of transitions of every terrain to every other terrain should be equal to a number of edges in a complete graph, so ![(x * (x-1)) / 2](http://i.imgur.com/6tt43jB.gif)

This means that minimum number N of tiles for X terrain types is ![x + 4 * (x * (x-1)) / 2](http://i.imgur.com/A2HzwxP.gif), so 

    2 terrain types: 7 tiles
    3 terrain types: 18 tiles
    4 terrain types: 34 tiles
    9 terrain types as “present on 2p hamlets”, counting forest and such as tiles: 189 tiles
    [etc...](http://www.wolframalpha.com/input/?i=x%2B+5%28x+*+%28x-1%29%29+%2F+2%3B+x+%3D+9)

So 4 primary types + 4 secondary types (each of whom can border any single primary type but not each other) would be only 290 tiles.

I think in SCBW Asphalt can only border Dirt and Structure (but not both), while Structure can only border Asphalt. Turns out tiled actually [supports](https://github.com/bjorn/tiled/wiki/Using-the-Terrain-Tool)this with zero additional effort.

(also thin borders are also workable)

Some terrain types (structure?) could live on a separate tile layer altogether and/or form composites with others. Example would be a tile type that modifies only one attribute, for example diffuse but not heightmap.
