## Overview
The **CombatMode** role is responsible for determining a Trust's combat distance in battle. It does *not* control whether or not the Trust engages the target (see [`AutoEngageMode`](https://github.com/cyritegamestudios/trust/wiki/AutoEngageMode)).

## Modes
See [`CombatMode`](https://github.com/cyritegamestudios/trust/wiki/AutoCombatMode), [`AutoFaceMobMode`](https://github.com/cyritegamestudios/trust/wiki/AutoFaceMobMode) and [`FlankMode`](https://github.com/cyritegamestudios/trust/wiki/FlankMode).

## How it works
A **CombatMode** role specifies how the Trust positions itself relative to the party's target in battle.

### Auto
When `CombatMode` is set to `Auto`, the Trust will maintain the distance specified under **Settings → Combat → Config** from its current target. Note that when running towards the mob, the distance will automatically be adjusted for the mob's model size (e.g. even if you set a melee distance of 3 yalms, the actual distance may be 3.5 yalms). Use `CombatMode` in conjunction with the [**Attacker**](https://github.com/cyritegamestudios/trust/wiki/Attacker) role.

### Mirror
When `CombatMode` is set to `Mirror`, the Trust will mirror the position of the party member it's assisting. In order for this to work, the party member must be engaged to the mob, otherwise [`AutoFollowMode`](https://github.com/cyritegamestudios/trust/wiki/AutoFollowMode) will be used instead.

### Facing the mob
If `AutoFaceMobMode` is set to `Auto`, the Trust will automatically face the party's target while in battle. Use this when `CombatMode` is set to `Melee` or `Ranged`.

## Settings
Use the menu under **Settings → Combat**.

<img width="536" height="315" alt="image" src="https://github.com/user-attachments/assets/287e575a-87fe-4f04-b015-b8ca4b6dad22" />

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
