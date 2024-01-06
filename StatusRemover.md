## Overview
A **StatusRemover** is responsible for removing status effects from itself and party members.

## Modes
See [`AutoStatusRemovalMode`](https://github.com/cyritegamestudios/trust/wiki/AutoStatusRemovalMode) and [`AutoDetectAuraMode`](https://github.com/cyritegamestudios/trust/wiki/AutoDetectAuraMode)

## How it works
### Status Removal
A **Status Remover** will automatically remove any [debuffs](https://www.bg-wiki.com/ffxi/Category:Status_Effects) that it is capable of removing (e.g. Poison, Sleep, Curse, Doom, STR Down) when `AutoStatusRemovalMode` is not set to `Off`. You can ignore specific status effects by overriding the [job settings](https://github.com/cyritegamestudios/trust/blob/main/README.md#job-settings) file and adding the names of the status effects (e.g. STR Down, Poison, Curse) to the [Blacklist](https://github.com/cyritegamestudios/trust/blob/ee4b2b45238f2dba355f8f32c4ae56b220b0baa6/addons/Trust/data/WHM.lua#L33). This may be useful when a mob applies a specific debuff frequently that you don't want to remove (e.g. STR Down, Evasion Down).

### Aura Detection
Status effects applied by an aura cannot be removed. A **Status Remover** will attempt to determine whether the party's target has an auras and avoid using status removal spells for that particular status effect. It does this by calculating the probability that an aura exists--every time a status removal fails, it increases the probability by 25%. Once it reaches 75%, it adds that status effect to a blacklist for the remainder of the fight. This can be used in Sheol Gaol fights like Bumba to prevent your healer from spamming Erase.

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

### Status Removals
| Setting                           | Description                                                             |
|-----------------------------------|--------------------------------------------------------------------|
| `Blacklist`                    | Short name for status effects that will be ignored by the **StatusRemover** (e.g. STR Down, Poison, Blind, see res/buffs.lua)                                                      |

## Jobs
* [WHM](https://github.com/cyritegamestudios/trust/wiki/White-Mage)
* [SCH](https://github.com/cyritegamestudios/trust/wiki/Scholar)

## Explore the code
* https://github.com/cyritegamestudios/trust/blob/main/addons/libs/cylibs/trust/roles/status_remover.lua
* https://github.com/cyritegamestudios/trust/blob/main/addons/Trust/cylibs/battle/aura_tracker.lua
