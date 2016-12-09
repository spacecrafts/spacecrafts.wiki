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
(of an directed expansion)

* direction
* age (min-max; randomly picked in-between)
* rebirth (as another expansion, when dying at the end of lifespan)
* crossing (as another expansion, when colliding with already populated cells)
* crossing behaviour (should this cross into another explantion or just continue? => self as crossing = continue)
* color
* color evolution (color changes when expanding)
* color crossing (how color is combined when drawing on non-empty cells)

Expansions always die at the borders of the image.