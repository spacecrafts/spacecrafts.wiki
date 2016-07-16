[reviewed]

## Tech-Wheel
Technologies are organised in a web.
This is a circle with 5 rings (levels) and 8 sections or branches. Think of a spider-web.
A cell (a section within a ring) contains 1 technology on level 1, 2 on 2 and so forth.
So each section covers 15 technologies (1+2+3+4+5=15). All in all there are 120 techs (8*15=120).
The player starts by choosing one of the technologies in the innermost ring. 
The section the players chooses first becomes the players characteristic branch.

The inner ring contain the most fundamental technologies (wide scope), the outer ring contains the most specialised technologies (narrow scope). No technology should however be considered especially advanced or especially basic. 
What technology is superior mostly depends on the strategy of the player and how well it fits into the sum of choices made over time. The whole is not the sum of its parts but the product of their interaction!

When a technology within a particular cell has been researched the research can be continued at all adjacent cells (same section 1 level up/down or same level/ring one section left/right).
Research can also be continued adjacent to all cells with technologies researched earlier. 

In general the cost to research a certain technology does not arise from the particular technology researched but from the base cost of the next technology that increases with the number of technologies already researched. The base cost might be influenced by abilities (race properties) and capabilities (technology based properties). This base cost is multiplied by a factor depending on how the cell it is contained is relative to the cell the previous research had been made.

* **1/2x** for technologies within the same cell the latest research had been made
* **1x** for technologies in cells directly adjacent to the latest researched cell
* **1x** for technologies in cell in the player's characteristic sector
* **2x** for technologies adjacent to any previously researched cell (and not in the player's sector)

This creates a tension. Staying in a cell speeds up research but at the same time the player becomes a specialist in only that particular area what might expose overall weaknesses. Moving on a continuing path through the web also speeds up research compared to jumping around continuing at different ends. The choice of path becomes strategic both with respect to the costs and the tactics. Players can specialise a field or strive for balanced generalist profile. The player's branch of choice gives the player the possibility to jump with the path without paying 2x penalty factor when continuing with technologies in that branch. Thereby the initial choice can be made to support path sequences starting from a particular branch. 

This mechanics reflect two principles:

1. The more related a problem is to the area just completed the easier it is to understand
2. The world gets more complex with the number of technologies. With every technology added it gets harder to add yet another one into a coherent whole.

The 8 branches are (in clockwise order)

* **Mining & Trading** (rare materials detection, mining and storage; trading)
* **Power** (energy, drives, ...blur and cover fields?)
* **Population** (farming, housing, leaders ...; about the capacity)
* **Survival** (shields and other equipment to help survive)
* **Construction** (materials, armour... ; about the size and the strength)
* **Intelligence** (computers, espionage, scanners, communication, ...)
* **Automation** (about the speed or prod-points/worker, robotics, ...)
* **Military** (beams, mass-catapults, rockets)


Their order is of importance as it influences what branches are related to each other and thereby easier to integrate into a strategy.

Technologies that attract leaders or improve research itself are scattered among all branches in a way so that they are not adjacent.

###### Base Costs
The base costs increase with the number of technologies already researched.

    20n + (n/2)^2 + (n/3)^3

This formula is designed particularly for 120 technologies.
It is a moderate exponential growth with a smooth, almost linear start.
The first technology costs 20, the 120th costs 70000.
70000 might appear extreme but is even doable with a single planet. 
One has to remember that large planets have a surface of 600-700 slots. 
A player can supply 300-400 labs on such a planet producing 5 knowledge each per turn.
Through linkage this gets an increase by about a factor of 10. 400x4x10 = 16000/turn.
So a focused planet can make even the last technology within about 5 turns.

If a player focuses on research alone it should be possible to provide enough labs to maintain a rate of 1 technology per turn. It is however never possible to become faster than that. Knowledge "overflow" is kept, everything even exceeding the following step will be lost and the following technology can first be chosen when the current is done what constraints to the maximum of 1 technology per turn.


## Discovery of Rare Material Depots
Research can also be used to discover rare materials.
In contrast to technologies that require a fix amount to be discovered the search for rare materials is based on a chance to discover one. With more research put into discovery the chance increases. 
The basic chance depends on a planets type and size and the amount of rare materials already discovered. 
The chance to discover rare materials on a specific planet is related to the amount of labs on that planet. Labs in orbit equally increase chance of discovery for the planet they orbit.
Labs on travelling spacecrafts always research technology even if player chooses to search for rare materials. 

The chance for discovery is tracked planet-wise. When putting research-points into discovery of rare materials the chance increases on those planets with staffed labs in proportion to the number of labs.
When a rare material is discovered on a planet the chance for that planet is reset to the new base chance (to discover even further rare materials)