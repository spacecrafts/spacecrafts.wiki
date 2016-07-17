## Resources
###### Food
Biospheres, Farms and Domes produce food. Each population unit requires one unit of food to maintain. 
The overflow is accumulated. Every 10 (or 15 for slower game) food units of overflow the population grows by one unit. Similarly it shrinks by one unit if -10 (or -15) underflow has been accumulated.

The required overflow for growth has to be linear as population ranges from 1 to about 1000 at the maximum. Any non linear requirement would quickly exceed sensible numbers. Also it is naturally the other way around: the more people there are the easier it is to grow as long as there are equally amounts of food for each of them.

###### Knowledge
Used to research technologies and discover rare materials.
With each technology discovered it gets harder to discover the next.
Similar with each rare material discovered it gets harder to discover the next.
Harder means it will require more knowledge (points).

###### Wisdom
Wisdom attracts great leaders. The wisdom a player accumulates symbolises his ability to see beyond the edge of his current understanding. Therefore, when employing a leader the wisdom reduces as the basis has changed to a higher level. Leaders themselves and the interaction with leaders has influence on the wisdom level of a player. Besides the benefits leaders provide wisdom also has positive influence on the players diplomatic reputation. 

## Economic Components

_Require:_ **B**uilding costs (Structure), **C**onsumption (Energy), **P**opulation

_Provide:_ **S**tructure, **F**ood, **R**are Materials, **K**nowledge, **W**isdom, **H**ousing, **E**nergy, **L**inkage

| Name        | B | C | P | S        | F        | R        | K        | W        | H | E | L |
|-------------|---|---|---|:--------:|:--------:|:--------:|:--------:|:--------:|---|---|---|
| Yard        | 5 | 3 | 0 | 2/2 _4/4_|          |          |          |          |   |   | - |
| Yard Worker | 0 | 1 | 1 | 1/0 _2/0_|          |          |          |          |   |   | - |
| Biosphere   | 2 | 2 | 1 |          | 2/1 _2/2_|          |          |          | 2 |   | 3%|
| Farm        | 2 | 1 | 1 |          | 4/0 _4/2_|          |          |          |   |   | 2%|
| Dome        | 5 | 3 | 1 |          | 3/1 _4/2_|          |          |          | 2 |   | 3%|
| Mine        | 3 | 3 | 1 |          |          | 3/0 _5/0_|          |          |   |   | 8%|
| Lab         | 3 | 3 | 1 |          |          |          | 2/0 _4/0_|          |   |   | 3%|
| Academy     | 3 | 2 | 1 |          |          |          |          | 2/0 _4/0_|   |   | 3%|
| Regen-bay*  | 2 | 3 | 0 |          |          |          |          |          | 2 |   | 1%|
| Fuel cell   | ? | - | - |          |          |          |          |          |   | 9 | 1%|
| Fusion Core | ? | - | - |          |          |          |          |          |   | 7 | 3%|
| Extractor   | ? | - | - |          |          |          |          |          |   | 6 | 5%|

(figures: with-worker/without _automated-with-worker/without_)

_*_ = robotic races use these instead of biospheres, farms and domes

###### Staff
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

###### Linkage
When components of the same type are build next to each other they are linked together and provide a more efficient larger whole. The linkage are percent points gained for each component in a whole.
The output of a whole is increased by the total percent points of whole. Fractions are floored.
For example 2 dome components provide 

    food:    4x3 + 4x3%x(4x3) = 12 + (12%*12) = 12 + 1,44 => 12 + 1 = 13
    housing: 2x2 + 2x3%x(2x2) = 4 + (4%*4) = 4 + 0,16 => 4 + 0 = 4

Using linkage all of the maximal 1024 components can be staffed using about 12% of the population for domes/biospheres.
Without utilising linkage this would obviously require exactly 50% of the space and workforce as each provides housing for 2 population units.

###### Energy
As almost all components depend on energy to function reactors (that produce energy) are an essential part of economics even if they do not directly produce an economic output. Reactors of the future, however, are almost fully automated machines that do not require staff.

## Weapons
_Requires_: **T**ech-evel, **B**uilding costs (Structure), **R**are materials, **C**onsumption (Energy), **A**mmunition

_Provides_: **F**ire delay, **D**amage, **M**odifier (Damage), **V**elocity, **W**eapons store

| T | Name              | Type    | B | R | C    | A | F | D     | M (%) | V  | W | L  |
|---|-------------------|---------|--:|--:|-----:|--:|--:|------:|------:|---:|--:|---:| 
| 1 | rocket            | missile | ? | - | -    | 1 | 3 |    10 |       | 15 |   | 3% |
| 4 | Plasma torpedo    | missile | ? | ? |    3 | 1 | 3 |     ? |       | 30 |   | ?% |
|---|-------------------|---------|--:|--:|-----:|--:|--:|------:|------:|---:|--:|---:| 
| 2 | mass-gun          | mass    | ? | - | -    | 1 | 2 |     6 |       | 20 |   | 3% |
| 3 | particle-cannon   | mass    | ? | - | 3    | - | 1 |     ? |       | 50 |   | ?% |
| 4 | Plasma-cannon     | mass    | ? | ? |    3 | 1 | 2 |     ? |       | 40 |   | ?% |
| 3 | Armoury           | add-on  | ? | - | -    |   |   |     ? |  100  |    | 5 |    |
| 4 | X-Armoury         | add-on  | ? | ? | -    |   |   |     ? |  150  |    | 5 |    |
|---|-------------------|---------|--:|--:|-----:|--:|--:|------:|------:|---:|--:|---:| 
| 2 | laser             | beam    | ? | - | 1-8  | - | 1 |   1-8 |       | 80 |   | 4% |
| 4 | Phaser            | beam    | ? | ? | 1-8  | - | 1 |     ? |       | 80 |   | 5% |
| 5 | Tractor-beam      | beam    | ? | - |  10* | - | 4 |     ? |       | 30 |   | ?% |
| 5 | Disruptor         | beam    | ? | ? | 6-12 | - | 1 |     ? |       | 70 |   | ?% |
| 5 | Stasis-Sphere     | beam    | ? | ? |  10* | - | 4 |     ? |       | 30 |   | ?% |
| 3 | Turbo-charger     | add-on  | ? | - | 2    |   |   |     ? | 75+75 |    |   |    |
| 5 | Energy Capacitor  | add-on  | ? | - | -    |   |   |     ? |       |    |   |    |
|---|-------------------|---------|--:|--:|-----:|--:|--:|------:|------:|---:|--:|---:| 
| 5 | Self-destruct M.  | special | ? | - |    - | - | 0 |   500 |       |    |   |    |

* = Damage for encapsulation beams has to reach the structure of the target to put the weapon into effect. The damage is not applied to the target. 

##### Velocity
A higher velocity makes a weapons damage more independent from the targets speed.
Fast targets might get less damage if they partially outpace the weapons velocity.
The concrete formula has to be defined.