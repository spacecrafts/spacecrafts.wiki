Components are pointed like pixels in an pixel editor.

1. Player chooses brush (clear, biosphere, farm...)
2. Player paints slots with the current brush component
   (painting same component that already is set clears for easier usage)

Painting module area/shape is just another brush. So is painting a whole structure from a blueprint (nothing more than a composition of components pasted or painted)


## Draft
### Control
The size of a bridge controls how large a ship can be build in some way not yet determined.
It also might have some connection to ship computer(s).

### Materials
The choice of module material controls how large a ship can be made (directly or indirectly).
The exact mechanics are not yet determined. 

### Boarding, Sabotage and Demolition
When boarding a ship each squad is placed in a cell. 
It can move X cells per turn in corridors and sabotage or destroy one adjacent components per turn.
Cutting power (sabotage a corridor) takes 3-4 turns.
The defending squads are also placed within the ship. 
If attacker and defender meet each other the squads negate each other (disappear).
Gates are a special type of corridor on module boundaries that can be used to hold tactical positions.
A bank becomes inactive as a whole as soon as 50% of its components have been sabotaged or destroyed. 
This should allow to sabotage almost everything from corridors. However forms can be chosen so  that the border has less cells than the area within. But as soon as all border components have been disabled energy will not get through to the inner components either so that it effectively also deactivates the whole bank.
There can be one or two technologies that give advantage to squad fights. 
But this would require to introduce a more complex logic where each squad has health points.
After all this might be necessary to allow races/tactics specialised on boarding.
A simpler system with health points is to simply subtract the HP of squats in combat. 
As a consequence one always dies after 1 turn. Otherwise combats get to lengthy and are not worth it.