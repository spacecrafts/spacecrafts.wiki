## Professions and Resources

5+1 professions:
- C worker (construction)
- F farmer (food)
- R researcher (research)
- R* scientist (searching)
- S scholar (academy)
- M miner (mining)

These are arranged in an polygon with 6 corners.

      S
      /\
    R/  \R*
    |    |
    F\  /M
      \/
      C

At the base there is construction. It is the most general and basic work.
The second level is farming and mining.
At the upper level there is researching and searching (for rare materials).
At the top is scholarship. 
For R,S,F,M the amount of population unit possibly can work in the profession is given by the amount of already build mines, farms or biospheres, labs and academies. 
Construction work, however, only requires a single construction yard.
More yards can be build to increase the basic construction points provided by each yard as long as there is at least one worker for the yard. Therefore it is not as important to build yards as it is for the other building types but it becomes more important in the mid and late game to increase production speed. 
The sum of the different resource points can be multiplied by a factor resulting from benefits e.g. provided by leader. 

While planets hold concrete rare materials such as metals, crystals, earths and base elements all add to the same stock of _rare materials_. These are required to build/use certain technologies.


## Rare Marterials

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
