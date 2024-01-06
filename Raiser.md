## Overview
A **Raiser** can automatically raise party members who have fallen in battle.

## Modes
See [`AutoRaiseMode`](https://github.com/cyritegamestudios/trust/wiki/AutoRaiseMode)

## How it works
A **Raiser** will raise party members who have been knocked out when `AutoRaiseMode` is set to `Auto`. The highest tier raise spell will automatically be used. Note that if you have [GearSwap](https://docs.windower.net/addons/gearswap/) enabled, a lower tier raise spell may be used if the highest tier spell is on cooldown. If multiple party members have been knocked out, there is a cooldown of 15 seconds before raise will be cast again. In general, the Trust will prioritize other actions over raising. Currently, **Raiser** does not support raises via Avatars or Enchantments.

## Settings
N/A

## Jobs
* ~~BLM~~
* ~~BLU~~
* ~~BRD~~
* ~~BST~~
* ~~COR~~
* ~~DNC~~
* ~~DRG~~
* ~~DRK~~
* ~~GEO~~
* ~~MNK~~
* ~~NIN~~
* PLD
* ~~PUP~~
* RDM
* ~~RNG~~
* ~~RUN~~
* ~~SAM~~
* SCH
* ~~SMN~~
* ~~THF~~
* ~~WAR~~
* [WHM](https://github.com/cyritegamestudios/trust/wiki/WHM)

## Explore the code
* https://github.com/cyritegamestudios/trust/blob/main/addons/libs/cylibs/trust/roles/raiser.lua
