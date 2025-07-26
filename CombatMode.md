## Overview
The **CombatMode** role is responsible for determining a Trust's combat distance in battle.

## Modes
See [`CombatMode`](https://github.com/cyritegamestudios/trust/wiki/AutoCombatMode), [`AutoFaceMobMode`](https://github.com/cyritegamestudios/trust/wiki/AutoFaceMobMode) and [`FlankMode`](https://github.com/cyritegamestudios/trust/wiki/FlankMode).

## How it works
A **CombatMode** role specifies how the Trust positions itself relative to the party's target in battle.

### Melee
When `CombatMode` is set to `Melee`, the Trust will stay within melee distance of the target. Use `CombatMode` in conjunction with the [**Attacker**](https://github.com/cyritegamestudios/trust/wiki/Attacker) role for front line jobs like WAR, DRK or SAM.

### Ranged
When `CombatMode` is set to `Ranged`, the Trust will maintain a larger distance from the target. Use in conjunction with the [**Shooter**](https://github.com/cyritegamestudios/trust/wiki/Shooter) and [**Attacker**](https://github.com/cyritegamestudios/trust/wiki/Attacker) roles for ranged combat, or use it by itself for jobs like WHM or SCH that don't need to engage. 

### Facing the mob
If `AutoFaceMobMode` is set to `Auto`, the Trust will automatically face the party's target while in battle. Use this when `CombatMode` is set to `Melee` or `Ranged`.

## Settings
N/A

## Jobs
* BLM
* BLU
* BRD
* BST
* COR
* DNC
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
* https://github.com/cyritegamestudios/trust/blob/main/addons/libs/cylibs/trust/roles/combat_mode.lua
* https://github.com/cyritegamestudios/trust/blob/main/addons/libs/cylibs/trust/roles/attacker.lua
