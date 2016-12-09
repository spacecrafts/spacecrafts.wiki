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
An expansion has 10 properties, each using a `int`. So it has a fix length of 10 `int`s.

* name (a letter)
* rebirth (letter; of the expansion used when dying at the end of lifespan)
* crossing (letter; of the expansion used when colliding with non-empty cells)
* direction (8 surrounding cells are coded as 1-9 as on a keypad)
* age (min-max; randomly picked in-between)
* color (rgba base as computed when expanding to cell from cell before it)
* color stretch (color changes when expanding; +/- 0-128 for rgba)
* color variance (range of random changes to color; +/- 0-128 for rgba randomly picked in range 0-value)
* color merge (code, how color is combined when drawing on non-empty cells, like overlay, burn, hue, etc.)

Expansions always die at the borders of the image.
When expansions cross into themselves the expansion is just continued until it dies.
A cell is empty when its value is zero.
To draw black usw alpha > 0.
To draw transparent usw alpha 0 with any of rgb > 0.
This allows to travel the image without paining by drawing 0. This can be used to spread to random starting points of larger patterns on the background.