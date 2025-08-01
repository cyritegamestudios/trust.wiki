## Overview
The **Healer** role is responsible for curing party members.

## Modes
See [`AutoHealMode`](https://github.com/cyritegamestudios/trust/wiki/AutoHealMode)

## How it works
### Curing
A **Healer** will keep your party alive with both single target and AOE cures, triggered when party members drop below a certain threshold of HP. If a Trust is the primary healer (`AutoHealMode` set to `Auto`), it will focus on curing and initiate cure spells at higher thresholds (< 75% HP by default), whereas if a Trust is a backup healer (`AutoHealMode` set to `Emergency`) it will only cure if a player has reached critical levels of HP (< 65% by default). Specifying a Trust as a backup healer can be useful to make sure it is able to perform other roles effectively (e.g. debuffing or magic bursting). 

If you find your Trust performing actions like buffing or debuffing instead of healing, try turning `AutoBuffMode` and `AutoDebuffMode` `Off`.

## Settings
Songs can be edited using the UI under **Settings → Healing**.

## Jobs
* [WHM](https://github.com/cyritegamestudios/trust/wiki/White-Mage)
* [SCH](https://github.com/cyritegamestudios/trust/wiki/Scholar)
* [RDM](https://github.com/cyritegamestudios/trust/wiki/Red-Mage)
* [PLD](https://github.com/cyritegamestudios/trust/wiki/Paladin)
* [DNC](https://github.com/cyritegamestudios/trust/wiki/Dancer)

## Explore the code
* https://github.com/cyritegamestudios/trust/blob/main/addons/Trust/cylibs/trust/roles/healer.lua
