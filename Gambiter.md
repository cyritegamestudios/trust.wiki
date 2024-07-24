## Overview
The **Gambiter** role allows you to customize your Trust's behavior even further. Inspired by Final Fantasy XII's [Gambit](https://finalfantasy.fandom.com/wiki/Gambits) system, **Gambiter** let's you perform actions in response to certain conditions.

## Modes
See [`AutoGambitMode`](https://github.com/cyritegamestudios/trust/wiki/AutoGambitMode)

## How it works
Gambits are a targeted "if A, then X" conditional statement/expression; each Gambit on the list is evaluated and the first gambit that has a met, actionable condition will be executed. There are 4 parts to a Gambit, 1) the Action Target, 2) the Action that should be performed by/on the target, 3) the Conditions Target and 4) the Condition(s) to check against the target.

### Action Target
There are 3 types of targets--**Self**, **Ally** and **Enemy**. The list of Actions will change depending upon which Action Target is selected. For example, Paralyze can only be performed on an **Enemy** target while **Cure IV** can be performed on a **Self** or **Ally** target.

### Action
An action is a spell, job ability, pet command, etc. It will be performed on the first target that meets the Gambit's Conditions.

### Conditions Target
Conditions will be checked against the Conditions Target. For instance, if the Gambit has a condition for HP % >= 50% and the Conditions Target is set to **Ally**, the ally's HP will be checked against the condition. Conversely, if the Conditions Target is set to **Self** then the player's HP will be checked instead.

### Conditions
Conditions can check against the state of the game, for example the TP of an ally or the remaining HP of an enemy. See [Conditions](https://github.com/cyritegamestudios/trust/wiki/Conditions) for more information.


## Settings
N/A

## Jobs
* [BLM](https://github.com/cyritegamestudios/trust/wiki/Black-Mage)
* [BLU](https://github.com/cyritegamestudios/trust/wiki/Blue-Mage)
* [BRD](https://github.com/cyritegamestudios/trust/wiki/Bard)
* [BST](https://github.com/cyritegamestudios/trust/wiki/Beastmaster)
* [COR](https://github.com/cyritegamestudios/trust/wiki/Corsair)
* [DNC](https://github.com/cyritegamestudios/trust/wiki/Dancer)
* [DRK](https://github.com/cyritegamestudios/trust/wiki/Dark-Knight)
* [GEO](https://github.com/cyritegamestudios/trust/wiki/Geomancer)
* [MNK](https://github.com/cyritegamestudios/trust/wiki/Monk)
* [NIN](https://github.com/cyritegamestudios/trust/wiki/Ninja)
* [PLD](https://github.com/cyritegamestudios/trust/wiki/Paladin)
* [PUP](https://github.com/cyritegamestudios/trust/wiki/Puppetmaster)
* [RDM](https://github.com/cyritegamestudios/trust/wiki/Red-Mage)
* [RNG](https://github.com/cyritegamestudios/trust/wiki/Ranger)
* [RUN](https://github.com/cyritegamestudios/trust/wiki/Rune-Fencer)
* [SAM](https://github.com/cyritegamestudios/trust/wiki/Samurai)
* [SCH](https://github.com/cyritegamestudios/trust/wiki/Scholar)
* [SMN](https://github.com/cyritegamestudios/trust/wiki/Summoner)
* [THF](https://github.com/cyritegamestudios/trust/wiki/Thief)
* [WAR](https://github.com/cyritegamestudios/trust/wiki/Warrior)
* [WHM](https://github.com/cyritegamestudios/trust/wiki/White-Mage)

## Explore the code
* https://github.com/cyritegamestudios/trust/blob/main/addons/Trust/cylibs/trust/roles/aftermather.lua
