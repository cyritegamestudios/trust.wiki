## Overview
In addition to [common Trust behavior](https://github.com/cyritegamestudios/trust/wiki/Puppetmaster#roles), a **Puppetmaster** Trust also: 
* Uses maneuvers if `AutoManeuverMode` is set to `Auto`
* Uses [Repair](https://www.bg-wiki.com/ffxi/Repair) if the Automaton's HP < 20% and `AutoRepairMode` is set to `Auto`
* Uses [Cooldown](https://www.bg-wiki.com/ffxi/Cooldown) when overloaded
* Uses [Deploy](https://www.bg-wiki.com/ffxi/Deploy) on the party's current target if `AutoAssaultMode` is set to `Auto`
* Uses [Activate](https://www.bg-wiki.com/ffxi/Activate) when the Automaton is knocked out and `AutoPetMode` is set to `Auto`
* Uses [Dark Maneuver](https://www.bg-wiki.com/ffxi/Dark_Maneuver) if [Disruptor](https://www.bg-wiki.com/ffxi/Disruptor) or [Regulator](https://www.bg-wiki.com/ffxi/Regulator) are equipped to dispel the party's target

If the [Automaton's](https://www.bg-wiki.com/ffxi/Automaton) pet mode is **Magic**, **Nuker** or **Healer**:
* Uses [Dark Maneuver](https://www.bg-wiki.com/ffxi/Dark_Maneuver) if [Mana Converter](https://www.bg-wiki.com/ffxi/Mana_Converter) is equipped, MP < 40% and at least 90 seconds have elapsed since the last activation
* Uses [Deactivate](https://www.bg-wiki.com/ffxi/Deactivate) then [Activate](https://www.bg-wiki.com/ffxi/Activate) if the Automaton's HP > 80% and MP < 25% (["D.A.D. technique"](https://www.bg-wiki.com/ffxi/String_Theory))

## Setup
Before using the **Puppetmaster** Trust:
1. (Optional) Edit the maneuvers for each Automaton **Head**/**Frame** combination for `DefaultManeuvers`
2. (Optional) Edit the maneuvers for each Automaton **Head**/**Frame** combination for `OverdriveManeuvers`

## Settings
To override the default settings, use the [menu](https://github.com/cyritegamestudios/trust/wiki/Menu) under **Settings → Automaton**.

## Commands
N/A

## Roles
* [**Attacker**](https://github.com/cyritegamestudios/trust/wiki/Attacker)
* [**CombatMode**](https://github.com/cyritegamestudios/trust/wiki/CombatMode)
* [**Dispeler**](https://github.com/cyritegamestudios/trust/wiki/Dispeler)
* [**Eater**](https://github.com/cyritegamestudios/trust/wiki/Eater)
* [**Evader**](https://github.com/cyritegamestudios/trust/wiki/Evader)
* [**Follower**](https://github.com/cyritegamestudios/trust/wiki/Follower)
* [**Skillchainer**](https://github.com/cyritegamestudios/trust/wiki/Skillchainer)
* [**Targeter**](https://github.com/cyritegamestudios/trust/wiki/Targeter)
* [**Truster**](https://github.com/cyritegamestudios/trust/wiki/Truster)