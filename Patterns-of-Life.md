POL is the idea to generate 2D images (textures) by growing cells from a starting cell similar to game of life.
This means there is only one function that propagates cells across the image.
The cells, however, have quite a few parameters to them that control pixel color, propagation direction, age and the birth and death of child cells. This allows to define one input cell vector that will cover the image with a certain pattern as it evolves using the propagation function. 
This function uses already colored pixels as a "soft" stop case. Soft means cells also define how they die off when coming in contact with other cells. This allows to blur or create edges.

As the basic algorithm is recursive the order of extension is important for the resulting image. 
Therefore a cell defines lists of expansions, each describing how to expand in a certain direction.
This list is followed in order.


### Geometrical Shapes
A circle is formed by expanding up, down, left, right with equal lifespan. 
A cube is formed by expanding in to all 8 neighbors with equal lifespan.
A right arrow by expanding right, up and down with equal lifespan.
And so forth.

### Properties

Cell:
* code (a letter)
* evolve (letter; refers to cell used when dying at the end of lifespan)
* mix (letter; refers to cell used when mixing with other non-empty cells)
* splits (for each of the 8 directions the code of the split to use)
* moves (a sequence of 5 rotations, positive is clock wise)

Split:
* code (ID letter or number)
* age (min-max; randomly picked in-between)
* color (rgba base as computed when spreading to cell from cell before it)
* color stretch (color changes when spreading; +/- 0-128 for rgba)
* color variance (range of random changes to color; +/- 0-128 for rgba randomly picked in range 0-value)
* color merge (code, how color is combined when drawing on non-empty cells, like overlay, burn, hue, etc.)

Cells always die at the borders of the image.
When cells cross as themselves the spread just continues as if no crossing occured.
A cell is empty when its value is zero.
To draw black usw alpha > 0.
To draw transparent usw alpha 0 with any of rgb > 0.
This allows to travel the image without paining by drawing 0. This can be used to spread to random starting points of larger patterns on the background.

### Examples
A cell named _A_ without rebirth, crossing or rotation
```
['A'-- -1-11-1- 00000]
```
drawing a _cricle_ with radius 3 in red.
```
[1 3 3 #FFFF0000 #00000000 #00000000 1]
```
`-` is used to indicate _no value_ - in practice 0 is used

### Rotation
In practice the rotation is just a offset to the spreads vector so that the first spread might no longer be used for north west direction. So a rotation of zero has no effect and is a NOOP. A cell that lives longer than 5 cycles restarts its rotations from first one.