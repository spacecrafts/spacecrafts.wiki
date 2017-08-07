## Resource-Related Components

_Require:_ **B**uilding costs (Structure), (Energy) **U**sage, **S**taff

_Provide:_ **P**roduction, **F**ood, **R**are Materials, **K**nowledge, **W**isdom, **H**ousing, **E**nergy, **L**inkage, **C**ulture

| Name        | B | U | S | P        | F        | R        | K        | W        | H | E | L | C    |
|-------------|---|---|---|:--------:|:--------:|:--------:|:--------:|:--------:|---|---|---|------|
| Frame       | 1 | - | - |          |          |          |          |          |   |   |   |      |
| Yard        | 5 | 3 | 0 | 2/2 _4/4_|          |          |          |          |   |   | - | -1** |
| Yard Worker | 0 | 1 | 1 | 1/0 _2/0_|          |          |          |          |   |   | - | -1** |
| Engineering Deck | 2 | 2 | 1 | 2/0 |          |          |          |          |   |   |   |      |
| Biosphere   | 2 | 2 | 1 |          | 2/1 _2/2_|          |          |          | 2 |   | 3%|      |
| Dome        | 5 | 3 | 1 |          | 3/1 _4/2_|          |          |          | 2 |   | 3%| -1** |
| Farm        | 2 | 1 | 1 |          | 4/0 _4/2_|          |          |          |   |   | 2%| +1   |
| Earthship   | 2 | 1 | 1 | 1        | 1        | 1        | 1        | 1        | 1 | 1 | - | +1   | 
| Cyber-nursery| 3| 2 | 1 |          | 2/0 _4/0_|          |          |          |   |   | 1%|      |
| Regen-bay*  | 2 | 4 | 0 |          |          |          |          |          | 3 |   | 1%|      |
| Warehouse*  | 3 | 4 | 0 |          |          |          |          |          | 4 |   | 1%|      |
| Mine        | 3 | 3 | 1 |          |          | 3/0 _5/0_|          |          |   |   | 8%| -1** |
| Lab         | 3 | 3 | 1 |          |          |          | 2/0 _4/0_|          |   |   | 3%| -1** |
| Academy     | 3 | 2 | 1 |          |          |          |          | 2/0 _4/0_|   |   | 3%| +2   |
| Studio      | 2 | 0 | 1 |          |          |          |          |          |   |   | 5%| +5   |
| Gangway     | 1 | 0 | 0 |          |          |          |          |          |   |***|   |      |
| Fuel cell   | 2 | - | - |          |          |          |          |          |   | 9 | 1%|      |
| Fusion Core | 3 | - | - |          |          |          |          |          |   | 7 | 3%|      |
| Extractor   | 4 | - | - |          |          |          |          |          |   | 6 | 5%|      |

(figures: with-worker/without _automated-with-worker/without_)

_*_ = cyborg (bay) /robotic (warehouse) races use these instead of biospheres, farms and domes

_**_ = decreases culture when automated

_***_ = connects energy generators to energy consumers

## Weapons
_Requires_: **T**ech-evel, **B**uilding costs (Structure), **R**are materials, **C**onsumption (Energy), **A**mmunition (used)

_Provides_: **F**ire delay, **D**amage, **M**odifier (Damage), **V**elocity, **W**eapons store

| T | Name              | Type    | B | R | C    | A | F | D     | M (%) | V | W | L  |
|---|-------------------|---------|--:|--:|-----:|--:|--:|------:|------:|--:|--:|---:| 
| 3 | Rocket            | missile | 2 | - | -    | 2 | 3 |    15 |       | 1 |   | 0% |
| 4 | Plasma torpedo    | missile | 4 | 1 |    3 | 2 | 3 |    30 |       | 3 |   | 0% |
| 1 | Armoury           | add-on  | 1 | - | -    |   |   |       |  100  |   | 8 |    |
| 4 | X-Armoury         | add-on  | 1 | 1 | -    |   |   |       |  150  |   | 8 |    |
| 2 | Mass-cannon       | mass    | 2 | - | -    | 1 | 2 |     6 |       | 2 |   | 3% |
| 3 | Particle-cannon   | mass    | 3 | - |    3 | - | 1 |     8 |       | 5 |   | 1% |
| 4 | Plasma-cannon     | mass    | 4 | 1 |    3 | 1 | 2 |    10 |       | 4 |   | 4% |
| 2 | Laser             | beam    | 2 | - |  1-8 | - | 1 |   1-8 |       | 9 |   | 3% |
| 3 | Phaser            | beam    | 3 | 1 | 1-12 | - | 1 |  1-12 |       | 8 |   | 3% |
| 4 | Disruptor         | beam    | 4 | 2 | 1-16 | - | 1 |  1-16 |       | 7 |   | 2% |
| 5 | Turbo-charger     | add-on  | 1 | - |    2 |   |   |       | 75+75 |   |   |    |
| 5 | Energy Capacitor  | add-on  | 1 | - | -    |   |   |       |       |   |   |    |
| 5 | Tractor-beam      | special | 2 | - | 1-10 | - | 4 | 4-40* |       | 3 |   | 5% |
| 5 | Stasis-Sphere     | special | 2 | 1 | 1-10 | - | 4 | 3-30* |       | 3 |   | 5% |
| 5 | Self-destruct M.  | special | 2 | - |    - | - | 0 |   500 |       |   |   |    |

* = Damage for encapsulation beams has to reach the structure of the target to put the weapon into effect.

###### Fire Delay
Weapons fire in order of their fire delay starting with zero increasing until all weapons have been used.

###### Velocity
A higher velocity makes a weapons damage more independent from the targets speed.
Fast targets might get less damage if they partially outpace the weapons velocity.
The concrete formula has to be defined.