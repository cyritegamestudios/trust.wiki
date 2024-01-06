## Overview
A **Shooter** can automatically use ranged attacks similar to the built-in [AutoRA](https://docs.windower.net/addons/autora/) Windower add-on.

## Modes
See [`AutoShootMode`](https://github.com/cyritegamestudios/trust/wiki/AutoShootMode)

## How it works
A **Shooter** automatically uses ranged attacks until it reaches **>= 1000** TP when `AutoShootMode` is set to `Auto`. If TP drops below 1000, whether by using a weapon skill or being reduced or reset, a **Shooter** will automatically resume its ranged attacks. Use it in conjunction with [Skillchainer](https://github.com/cyritegamestudios/trust/wiki/Skillchainer) and [CombatMode](https://github.com/cyritegamestudios/trust/wiki/CombatMode) set to `Ranged` to get TP and weapon skill from afar.

### GearSwap
Because of the limitations of GearSwap, it is recommended that you either lock-on or engage the target. While a **Shooter** can automatically use ranged attacks without targeting the enemy, this will cause GearSwap not to swap into your pre-shot equipment.

## Settings
N/A

## Jobs
* ~~BLM~~
* ~~BLU~~
* ~~BRD~~
* ~~BST~~
* COR
* ~~DNC~~
* ~~DRG~~
* ~~DRK~~
* ~~GEO~~
* ~~MNK~~
* ~~NIN~~
* ~~PLD~~
* ~~PUP~~
* ~~RDM~~
* RNG
* ~~RUN~~
* ~~SAM~~
* ~~SCH~~
* ~~SMN~~
* ~~THF~~
* ~~WAR~~
* ~~[WHM](https://github.com/cyritegamestudios/trust/wiki/WHM)~~

## Explore the code
* https://github.com/cyritegamestudios/trust/blob/main/addons/libs/cylibs/trust/roles/shooter.lua
