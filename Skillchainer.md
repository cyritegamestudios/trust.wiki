## Overview
A **Skillchainer** will automatically initiate or participate in skillchains with party members, similar to the [Skillchains](https://github.com/Ivaar/Skillchains/tree/master) Windower addon-on with the added benefit of automatically using weapon skills.

## Modes
See [`AutoSkillchainMode`](https://github.com/cyritegamestudios/trust/wiki/AutoSkillchainMode), [`SkillchainDelayMode`](https://github.com/cyritegamestudios/trust/wiki/SkillchainDelayMode), [`SkillchainPartnerMode`](https://github.com/cyritegamestudios/trust/wiki/SkillchainPartnerMode) and [`SkillchainPriorityMode`](https://github.com/cyritegamestudios/trust/wiki/SkillchainPriorityMode)

| Mode                   | Values                  | Description                                                                                                                                                                                                        |
|------------------------|-------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| AutoSkillchainMode     | Off, Auto, Cleave, Spam | Automatically performs skillchains. If `Cleave`, will spam AOE weaopn skills. If `Spam`, will spam a single weapon skill instead of making skillchains.                                                            |
| SkillchainPriorityMode | Off, Prefer, Strict     | If `Prefer`, will perform weapon skills specified in `preferws` in the job settings file when possible. If `Strict`, will only perform those weapon skills.                                                        |
| SkillchainPartnerMode | Off, Auto, Open, Close     | If `Auto`, will let party members engaged in combat with the highest tp go first. If `Open`, will only open a skillchain. If `Close`, will only close a skillchain.                                                         |
| AutoAftermathMode | Off, Auto     | If `Auto`, will automatically maintain aftermath                                                         |

## How it works
A **Skillchainer** will automatically create or participate in skillchains using the weapon skills defined in the [job settings](https://github.com/cyritegamestudios/trust#job-settings) when `AutoSkillchainMode` is not set to `Off`. If you are unfamiliar with [Skillchains](https://www.bg-wiki.com/ffxi/Category:Skillchain) or weapon skill properties, it is strongly recommended that you [read up on it](https://www.bg-wiki.com/ffxi/Category:Skillchain) first. You can also use a [skillchain calculator](https://flippantry.com/skillchain/) to better understand which weapon skills skillchain with each other.

### Skillchaining
When `AutoSkillchainMode` is set to `Auto`, a **Skillchainer** will attempt to create and participate in skillchains with party members using the weapon skills defined in the [job settings](https://github.com/cyritegamestudios/trust#job-settings). Other modes like `SkillchainPriorityMode` and `SkillchainPartnerMode` will influence how and when the **Skillchainer** uses its weapon skills. Refer to the **Settings** section below for more details.

### Spamming
When `AutoSkillchainMode` is set to `Spam`, a **Skillchainer** will instead spam the weapon skill defined in `Skillchains.spamws` in the [job settings](https://github.com/cyritegamestudios/trust#job-settings) (e.g. [`addons/Trust/data/BLU.lua`](https://github.com/cyritegamestudios/trust/blob/main/addons/Trust/data/BLU.lua#L15). Use this in situations where party members are not making skillchains (e.g. spamming Savage Blade).

### Cleaving
When `AutoSkillchainMode` is set to `Cleave`, a **Skillchainer** will instead spam the weapon skill defined in `Skillchains.cleavews` in the [job settings](https://github.com/cyritegamestudios/trust#job-settings) (e.g. [`addons/Trust/data/BLU.lua`](https://github.com/cyritegamestudios/trust/blob/main/addons/Trust/data/BLU.lua#L18). Use this in situations where you want to cleave mobs with weapon skills like [Fell Cleave](https://www.bg-wiki.com/ffxi/Fell_Cleave) in Omen.
 
## Settings
Example settings from [`addons/Trust/data/SAM.lua`](https://github.com/cyritegamestudios/trust/blob/main/addons/Trust/data/SAM.lua)

```
Skillchains = {
  spamws = L{
    "Tachi: Fudo"
  },
  starterws = L{
    "Tachi: Ageha"
  },
  defaultws = L{
    "Tachi: Fudo"
  },
  preferws = L{
    "Tachi: Kasha",
    "Tachi: Shoha",
    "Tachi: Fudo"
  },
  cleavews = L{
  },
  amws = "Tachi: Rana", -- (mythic only)
  tpws = L{
    "Tachi: Fudo"
  }
},
```

For all of the above, **please ensure that you have entered valid weapon skill names and that you have learned all of the weapon skills or errors may occur**.

### Default weapon skill
The `defaultws` specifies which weapon skill a **Skillchainer** should open with. If there are multiple weapon skills, it will use the first weapon skill in the list that the player is able to perform. If the player can't perform any of the weapon skills in the list, no weapon skill will be used.

### Spam weapon skill
The `spamws` specifies which weapon skill a **Skillchainer** should use when `AutoSkillchainMode` is set to `Spam`. If there are multiple weapon skills, it will use the first weapon skill in the list that the player is able to perform. If the player can't perform any of the weapon skills in the list, no weapon skill will be used.

### Preferred weapon skills
The `preferws` specifies which weapon skills a **Skillchainer** should attempt to use first when `SkillchainPriorityMode` is set to `Prefer` or `Strict`. When set to `Prefer`, a **Skillchainer** will prioritize using the weapon skills in `preferws` to continue the skillchain, but will use alternative weapon skills as a fallback. When set to `Strict`, **only** the weapon skills defined in `preferws` will be used, and no weapon skill will be used if they can't continue the skillchain. Using clever combinations of `Prefer` and `Strict` can force your party members to make specific skillchains with each other.

### Skillchaining alone
When a **Skillchainer** is the only (or primary) party member using weapon skills, set `AutoSkillchainMode` to `Auto` and `SkillchainParterMode` to `Off`. This will enable the **Skillchainer** to ignore its party members' TP and make skillchains by itself.

### Skillchaining with party members
A **Skillchainer** can also skillchain with party members. When `SkillchainPartnerMode` is set to `Auto`, a **Skillchainer** will let the party member with the highest TP weapon skill first provided that they are engaged in combat. When set to `Open`, a **Skillchainer** will **only** open skillchains using the weapon skill defined in `starters`. When set to `Close`, a **Skillchainer** will **only** close skillchains using the logic in the sections above to determine which one it should use. If you have multiple **Skillchainers**, ensure that you have selected the right value of `SkillchainPartnerMode` for everyone. 

### Aftermath
When **AutoAftermathMode** is set to `Auto`, a **Skillchainer** will attempt to maintain [Aftermath: Lv. 3](https://www.bg-wiki.com/ffxi/Aftermath) using the weaponskill defined in `amws`. It will be ignored if the **Skillchainer** does not know the weapon skill or does not have the appropriate REMA weapon equipped.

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
* https://github.com/cyritegamestudios/trust/blob/main/addons/libs/cylibs/trust/roles/skillchainer.lua
* https://github.com/cyritegamestudios/trust/blob/main/addons/libs/cylibs/battle/skillchains/skillchain_maker.lua
