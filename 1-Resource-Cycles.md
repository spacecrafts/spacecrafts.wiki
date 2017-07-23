## Resources
###### Food
Biospheres, Farms and Domes produce food. Each population unit requires one unit of food to maintain. 
The overflow is accumulated per structure as `STRUCTURE.STOCK`. In this regard colonies are just structures.
Every 10 (or say 15 for a slower game) food units of overflow the population grows by one unit. Similarly it shrinks by one unit if -10 (or -15) underflow has been accumulated. This rate is given through `GAME.SPEED`.

The required overflow for growth has to be linear as population ranges from 1 to about 1000 at the maximum. Any non linear requirement would quickly exceed sensible numbers. Also it is naturally the other way around: the more people there are the easier it is to grow as long as there are equally amounts of food for each of them.

###### Rare Materials
Each planet has  one of the following levels for rare materials:

1. poor (1%)
2. sparse (2%)
3. scattered (3%)
4. common (4%)
5. rich (5%)

The percentage states how many of a planets component slots at maximum can hide a depot of rare materials.For example a rich planet with 100 component slots can have 100*5% = 5 depots at maximum.
This way rich large planets allow for about 30 depots.
Planets may however have already discovered rare materials that would exceed a maximum of zero like a small poor planet would have. The chance to discover more depots than the maximum is zero.

The basic chance to discover more depots decreases the more depots already have been discovered.
If a planet can have 5 depots at maximum and 3 have been discovered already the basic chance is 5 - 3 = 2%. 
Discovery is only possible when at least one lab is searching for rare materials.
Each lab staffed to search increases the actual chance per turn relative to the basis. 

    increase-per-lab-and-turn = basic-chance / 10

So every 10 staffed labs the actual-chance is additionally increases by the basic-chance per turn.
This does favour large planets as it is easier to have more labs. However, those also have to be build and maintained.

After a discovery the actual chance is reset to the new basic chance (that changes as there is one less possible depot). 

###### Energy*
Almost all structure components depend on energy to work. This resource is not accumulated over turns but supplied and used during each round (in battle) or required to have a spaceship travel. Reactors of the future, however, are almost fully automated machines that do not require staff.


## Scores
###### Wisdom
Wisdom attracts great leaders. The wisdom a player accumulates (`PLAYER.WISDOM`) symbolises his ability to see beyond the edge of his current understanding. Therefore, when employing a leader the wisdom reduces as the basis has changed to a higher level. Leaders themselves and the interaction with leaders has influence on the wisdom level of a player. Besides the benefits leaders provide wisdom also has positive influence on the players diplomatic reputation. 

###### Knowledge
Used to research technologies and discover rare materials.
With each technology discovered it gets harder to discover the next.
Similar with each rare material discovered it gets harder to discover the next.
Harder means it will require more knowledge (points).

Yet knowledge is a concept, it cannot be stockpiled. Instead research directly reduces the points still required to complete the technology under research (`PLAYER.BREAKTHROUGH`). 
When research isn't completed (but changed to another technology) the progress is lost. Other models get to complicated with the way the tech-wheel works.

###### Reputation
A players reputations results from its actions. Technologies, leaders and such do raise the reputation, inconsistent actions lower it.  


###### Culture
Culture is a per planet figure that captures the "mental shape" of its population.
This reflects the sophistication in art, food, music, traditions and so on.
So a studio represents an artists atelier as well as a good restaurant, a bar or night club and so forth. 

While bad events or poor conditions (the lack of culture) decrease culture level, studios can be build and "staffed" to improve it. Better culture then increases the efficiency of the other professions as people live happier more satisfied lives what makes them more cooperating and productive. 

Some races have no culture concept and will always use a factor of 1. While this removes the struggle it also removes the possible benefit.
Culture is also useful as a "buffer" - idle workers can be made artist to boost culture, than will a nice buffer to for the targeted cultural level one can move all of them to other tasks with no immediate drawback.

Leaders can demand a minimum cultural level. As a consequence some will never work for races without the culture concept.

Culture factor could be between 0.5 and 1.5 in 0.1 steps. Or in percentages 50%-150% in 10% steps.
To make positioning more important work places next to a studio get a factor one level (10%) higher than the overall cultural level. The size of the buffer is relative to the population size and level.

    culture-level-capacity = population * abs(culture-level)

(where culture-level is 0 for 100%, 1 for +/- 10%, 2 for +/- 20% and so forth)

Thereby with growing population it requires more cultural components or other benefits (like leaders) not slow down increase in culture. With automation some professions have negative influence on culture that has to be balanced out.

When colonies are created the culture has a 10% boost (for cultural races).
When colonies are captured the culture is negated (if positive) or set to -50% (if negative already).
The more culture the higher the "resistance" of the population.  

## Professions

6+1 professions:
- C craftsman (construction)
- F farmer (food)
- M miner (mining)
- R researcher (research)
- E explorer (searching)
- S scholar (academy)
- A artist (studio)

These are arranged in an polygon with 6 corners.

       S
      / \
    R/   \A
    |  C  |
    F\   /M
      \ /
       E

Construction is in the centre and acts as a pool for unassigned population units.
For A,R,S,F,M the amount of population unit possibly can work in the profession is given by the amount of already build mines, farms or biospheres, labs and academies. 
Construction work, however, only requires a single construction yard.
More yards can be build to increase the basic construction points provided by each yard as long as there is at least one worker for the yard. Therefore it is not as important to build yards as it is for the other building types but it becomes more important in the mid and late game to increase production speed. 
The sum of the different resource points can be multiplied by a factor resulting from benefits e.g. provided by leader. 

While planets hold concrete rare materials such as metals, crystals, earths and base elements all add to the same stock of _rare materials_. These are required to build/use certain technologies.

## Processes
###### Staffing
Each component can be staffed with one worker. Their output usually increases when they are stuffed.
Yards work a bit differently. The yard itself provides a fix amount. Every yard worker adds to it. 
But many workers can work at one yard. This is not the case for the other components.
Building many yards, however, is useful to increase the fix output.

###### Housing
For each population unit one housing unit is required. 
One unit of population is used to work in a certain profession.

###### Farming
Farms can only be build on planets suitable for the race.
Technology might make farming possible on some more planets.

###### Automation
For each resource there is a technology that allows to automate the work to some degree.
Once discovered all components (newly build as well as existing) count as automated and provide the higher output figures.

Automation decreases the culture. 

###### Linkage
When components of the same type are build next to each other they are linked together and provide a more efficient larger whole. The linkage are percent points gained for each component in a whole.
The output of a whole is increased by the total percent points of whole. Fractions are floored.
For example 2 dome components provide 

    food:    4x3 + 4x3%x(4x3) = 12 + (12%*12) = 12 + 1,44 => 12 + 1 = 13
    housing: 2x2 + 2x3%x(2x2) = 4 + (6%*4) = 4 + 0,24 => 4 + 0 = 4

Using linkage all of the maximal 1024 components can be staffed using about 12% of the population for domes/biospheres.
Without utilising linkage this would obviously require exactly 50% of the space and workforce as each provides housing for 2 population units.



