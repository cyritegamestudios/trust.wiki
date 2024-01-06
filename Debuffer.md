## Overview
The **Debuffer** role can keep track of and apply debuffs to enemy mobs.

## Modes
See [`AutoDebuffMode`](https://github.com/cyritegamestudios/trust/wiki/AutoDebuffMode) and [`AutoSilenceMode`](https://github.com/cyritegamestudios/trust/wiki/AutoSilenceMode)

## How it works
A **Debuffer** applies the debuffs specified in the [job settings](https://github.com/cyritegamestudios/trust#job-settings) to the party's current target when `AutoDebuffMode` is set to `Auto`, and will automatically re-apply them when they wear off. You can customize the list of debuffs by overriding the [job settings](https://github.com/cyritegamestudios/trust/blob/main/README.md#job-settings). Note that because the server gives the client no information about the target's current debuffs, a **Debuffer** must be in range of the target and actually see the chat log when the debuff wears off. A **Debuffer** cannot keep track of debuffs like [Blue Magic](https://www.bg-wiki.com/ffxi/Category:Blue_Magic) that do not explicitly display messages in the chat log when they are applied. Chat filters and [BattleMod](https://docs.windower.net/addons/battlemod/) may impede a **Debuffer's** ability to detect buffs. 

### Silencing
When `AutoSilenceMode` is set to `Auto`, a **Debuffer** will automatically attempt to cast [Silence](https://www.bg-wiki.com/ffxi/Silence) on the target **after** it finishes casting a spell. If resisted, it will not try again until the next spell is cast.

## Settings
Example settings from [`addons/Trust/data/RDM.lua`](https://github.com/cyritegamestudios/trust/blob/main/addons/Trust/data/RDM.lua#L35):

```
Debuff.new('Distract')
```

### Debuffs
A list of debuffs to apply. A Debuff will automatically determine the highest tier spell that can be cast to apply the debuff, e.g. `Debuff('Distract')` will cast [Distract](https://www.bg-wiki.com/ffxi/Distract) if the **Debuffer** has Red Mage set as the **sub job** but [Distract III](https://www.bg-wiki.com/ffxi/Distract_III) if the **Debuffer** has Red Mage set as the **main job**. A new debuff can be created with the syntax `Debuff.new(spell_name, job_abilities)`.


| Parameter                                       | Values | Description | Example                                              
|-------------------------------------------------|--------|-------------------------------------------------------|--------|
| spell_name    | Any spell name in `res/spells.lua` | Name of the lowest tier of the spell that applies the debuff | `Distract` or `Dia` |
| job_abilities | `L{JobAbilityName1, JobAbilityName2,..., JobAbilityNameN}` or `L{}` (see [Job Abilities](https://www.bg-wiki.com/ffxi/Category:Job_Ability)) | List of job ability names to be used before casting this spell | `L{'Focalization'}` or `L{}` (none) |                                  


## Jobs
* BLM
* ~~BLU~~
* BRD
* ~~BST~~
* ~~COR~~
* ~~DNC~~
* ~~DRG~~
* ~~DRK~~
* ~~GEO~~
* ~~MNK~~
* ~~NIN~~
* ~~PLD~~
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
* https://github.com/cyritegamestudios/trust/blob/main/addons/libs/cylibs/trust/roles/debuffer.lua
* https://github.com/cyritegamestudios/trust/blob/main/addons/libs/cylibs/battle/spells/debuff.lua
