## Overview
A **Truster** can automatically summon [Alter Egos](https://www.bg-wiki.com/ffxi/Category:Trust) to fill spots in the party.

## Modes
See [`AutoTrustsMode`](https://github.com/cyritegamestudios/trust/wiki/AutoTrustsMode)

## How it works
A **Truster** automatically summons Alter Egos specified in `battle.trusts` of `addons/Trust/data/settings.xml`. It will summon Alter Egos in order until the party has 6 members. Note that if you are in an alliance, in a zone where Alter Egos are not allowed, or have not learned the appropriate Trust magic it may impede a **Truster's** ability to function properly.

## Settings
Example settings from `addons/Trust/data/settings.xml`:

```
L{'Monberaux','Sylvie (UC)','Koru-Moru','Qultada','Brygid'}
```

## Jobs
* BLM
* BLU
* BRD
* BST
* COR
* DNC
* DRG
* DRK
* GEO
* MNK
* NIN
* PLD
* PUP
* RDM
* RNG
* RUN
* SAM
* SCH
* SMN
* THF
* WAR
* [WHM](https://github.com/cyritegamestudios/trust/wiki/WHM)

## Explore the code
* https://github.com/cyritegamestudios/trust/blob/main/addons/libs/cylibs/trust/roles/truster.lua
