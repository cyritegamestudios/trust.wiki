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
https://github.com/cyritegamestudios/trust/blob/main/addons/Trust/data/PUP.lua

To override the default settings, edit the settings file created at `addons/Trust/data/PUP_PlayerName.lua`.

Example settings from [addons/Trust/data/PUP.lua](https://github.com/cyritegamestudios/trust/blob/main/addons/Trust/data/PUP.lua) (truncated):

```
DefaultManeuvers = {
    Melee = L{
        {Name='Fire Maneuver', 	  Amount=1},
        {Name='Light Maneuver',	  Amount=1},
        {Name='Thunder Maneuver', Amount=0},
        {Name='Wind Maneuveras',  Amount=0},
        {Name='Water Maneuver',	  Amount=1},
        {Name='Earth Maneuver',	  Amount=0},
    },
    ...
    Nuke = L{
        {Name='Ice Maneuver',	  Amount=3},
        {Name='Dark Maneuver',	  Amount=0},
        {Name='Water Maneuver',	  Amount=0},
        {Name='Earth Maneuver',	  Amount=0},
    },
},
OverdriveManeuvers = {
    Melee = L{
        {Name='Fire Maneuver',	  Amount=1},
        {Name='Light Maneuver',	  Amount=1},
        {Name='Thunder Maneuver', Amount=0},
        {Name='Water Maneuver', Amount=1},
        {Name='Earth Maneuver', Amount=0},
    },
    HybridRanged = L{
        {Name='Fire Maneuver',	  Amount=1},
        {Name='Light Maneuver',	  Amount=1},
        {Name='Thunder Maneuver', Amount=1},
        {Name='Wind Maneuver', Amount=0},
    },
    LightTank = L{
        {Name='Fire Maneuver',	  Amount=1},
        {Name='Light Maneuver',	  Amount=1},
        {Name='Water Maneuver', Amount=1},
    }
}
```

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