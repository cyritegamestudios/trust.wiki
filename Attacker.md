## Overview
The **Attacker** role is responsible for determining how a Trust engages in battle.

## Modes
See [`AutoEngageMode`](https://github.com/cyritegamestudios/trust/wiki/AutoEngageMode)

## How it works
An **Attacker** is able to engage a target during battle. When `AutoEngageMode` is set to `Always`, the **Attacker** will engage the party's target, **only if the target is claimed by the party**. If an **Attacker** is engaged and the party changes its target, it will automatically switch targets. Use this primarily for melee jobs. When `AutoEngageMode` is set to `Assist`, it will lock onto the target but not draw its weapons. If an **Attacker** is not also the **Puller**, it's recommended to assist the puller using `// trust assist PullerName`, e.g. `// trust assist Avesta`.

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
* https://github.com/cyritegamestudios/trust/blob/main/addons/Trust/cylibs/trust/roles/attacker.lua
