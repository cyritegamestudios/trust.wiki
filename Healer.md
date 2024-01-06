## Overview
The **Healer** role is responsible for curing party members.

## Modes
See [`AutoHealMode`](https://github.com/cyritegamestudios/trust/wiki/AutoHealMode)

## How it works
### Curing
A **Healer** will keep your party alive with both single target and AOE cures, triggered when party members drop below a certain threshold of HP. If a Trust is the primary healer (`AutoHealMode` set to `Auto`), it will focus on curing and initiate cure spells at higher thresholds (< 78% HP by default), whereas if a Trust is a backup healer (`AutoHealMode` set to `Emergency`) it will only cure if a player has reached critical levels of HP (< 40% by default). Specifying a Trust as a backup healer can be useful to make sure it is able to perform other roles effectively (e.g. debuffing or magic bursting). 

The tier of the Cure spell is determined based on the amount of HP that is missing. For example, if a player has [600 HP missing](https://github.com/cyritegamestudios/trust/blob/ee4b2b45238f2dba355f8f32c4ae56b220b0baa6/addons/Trust/data/WHM.lua#L25) the WHM Trust will cast Cure III, whereas if it has [1500 HP missing](https://github.com/cyritegamestudios/trust/blob/ee4b2b45238f2dba355f8f32c4ae56b220b0baa6/addons/Trust/data/WHM.lua#L24) it will cast Cure IV. You can customize these thresholds by overriding the [job settings](https://github.com/cyritegamestudios/trust/blob/main/README.md#job-settings) file and changing the thresholds for each Cure.

The priority of a Cure spell is automatically determined by the player's remaining HP. For example, if a player has [< 20% HP remaining](https://github.com/cyritegamestudios/trust/blob/ee4b2b45238f2dba355f8f32c4ae56b220b0baa6/addons/libs/cylibs/util/cure_util.lua#L110), the priority will be set to the highest so that it takes precedence over other actions. Conversely, if a player is only missing a [small fraction](https://github.com/cyritegamestudios/trust/blob/ee4b2b45238f2dba355f8f32c4ae56b220b0baa6/addons/libs/cylibs/util/cure_util.lua#L120) of their HP, the priority will be lower to yield to more urgent actions (e.g. removing Doom).

## Settings

```
CureSettings = {
  Thresholds = {
    ['Default'] = 78,
    ['Emergency'] = 40,
    ['Cure IV'] = 1500,
    ['Cure III'] = 600,
    ['Cure II'] = 0,
    ['Curaga III'] = 900, (only available to WHM)
    ['Curaga II'] = 600, (only available to WHM)
    ['Curaga'] = 0 (only available to WHM)
  },
  Delay = 2,
  StatusRemovals = {
    Blacklist = L{
    }
  }
}
```

### Cures
| Setting                           | Description                                                             |
|-----------------------------------|--------------------------------------------------------------------|
| `Default`                    | When `AutoHealMode` is set to `Auto`, the **Healer** will cure when a party member falls below this HP %.                                                      |
| `Emergency`                     | When `AutoHealMode` is set to `Emergency`, the **Healer** will cure when a party member falls below this HP %.            |
| `Cure II`                  | Cure II will be chosen if a party member is missing between 0 and 600 HP.   |
| `Cure N` | Cure N will be chosen if a party member is missing at least this much HP. |
| `Delay` | The cooldown (in seconds) before the **Healer** will cast another cure spell.  |

## Jobs
* [WHM](https://github.com/cyritegamestudios/trust/wiki/White-Mage)
* [SCH](https://github.com/cyritegamestudios/trust/wiki/Scholar)
* [RDM](https://github.com/cyritegamestudios/trust/wiki/Red-Mage)
* [PLD](https://github.com/cyritegamestudios/trust/wiki/Paladin)
* [DNC](https://github.com/cyritegamestudios/trust/wiki/Dancer)

## Explore the code
* https://github.com/cyritegamestudios/trust/blob/main/addons/Trust/cylibs/trust/roles/healer.lua
