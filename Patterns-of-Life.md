### Patterns

A pattern is a list of one or more generations.
For technical reasons this is not handled as 2-dimensional array but as a 1-dimensional one.
Since each generation has a fixed length of 12 values the pattern array has a length that is a multiple of 12.


### Generations

A generation is a 12 `int` vector:

* 1 rgba base color
* 1 likelihood of successors (percent)
* 1 min age
* 1 max age
* 8 spread: max age neighbours

The actual dying age of a generation is determined on birth between min and max age using pseudo random value.
When born a generation is of age zero.
A generation spreads in all directions where the max neighbour age is less than its actual age.
When spreading one cell the generation ages by 1.
When a generation dies the next generation might spawn a successor generation. 
New generation start with age 0 again.
This is always of the next type of generation in the predefined list.
The list wraps at the end.

Endless patterns use generation that always spawn successors.
