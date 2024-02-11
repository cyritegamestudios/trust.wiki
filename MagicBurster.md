## Overview
A **Magic Burster** can automatically magic burst after skillchains.

## Modes
See [`AutoMagicBurstMode`](https://github.com/cyritegamestudios/trust/wiki/AutoMagicBurstMode), [`MagicBurstTargetMode`](https://github.com/cyritegamestudios/trust/wiki/MagicBurstTargetMode)

## How it works
A **MagicBurster** automatically attempts to magic burst after skillchains using offensive magical spells.

### Magic bursting
When `AutoMagicBurstMode` is set to `Auto`, a **MagicBurster** will automatically [Magic Burst](https://www.bg-wiki.com/ffxi/Magic_Burst) after a skillchain using the highest tier spell that is not on cooldown corresponding to the skillchain's element. You can magic burst only with a specific element by setting `AutoMagicBurstMode` to `Ice`, `Fire`, `Wind`, etc. It supports [Black Magic](https://www.bg-wiki.com/ffxi/Category:Black_Magic) and [Divine Magic](https://www.bg-wiki.com/ffxi/Category:Divine_Magic) on certain jobs. For [Summoning Magic](https://www.bg-wiki.com/ffxi/Category:Summoning_Magic), see [Summoner](https://github.com/cyritegamestudios/trust/wiki/Summoner). Currently, magic bursting enfeebling magic is not supported.

### Mana conservation
A **MagicBurster** will attempt to conserve its mana pool and only nuke when its mana exceeds a minimum value that varies by job. Currently, this threshold cannot be configured. It is recommended to use `AutoMagicBurstMode` in conjunction with [Occult Acumen](https://www.bg-wiki.com/ffxi/Occult_Acumen) and [Myrkr](https://www.bg-wiki.com/ffxi/Myrkr) to ensure the **MagicBurster** does not run out of mana.

## Settings
Example settings from [addons/Trust/data/BLM.lua](https://github.com/cyritegamestudios/trust/blob/main/data/BLM.lua#L38):

```
NukeSettings = {
    Delay = 2,
    MinManaPointsPercent = 20,
    MinNumMobsToCleave = 2,
    Spells = L{
        Spell.new('Comet'),
        Spell.new('Thunder VI'),
        Spell.new('Blizzard VI'),
        Spell.new('Fire VI'),
    },
    Blacklist = L{
        'Water',
        'Ice',
    },
}
 
```

| Parameter                                       | Values | Description | Example                                              
|-------------------------------------------------|--------|-------------------------------------------------------|--------|
| Delay    | 2, 3, 4, etc. | Cooldown between magic bursts in seconds | 4 |
| MinManaPointsPercent | 1 - 99 | Minimum mana points percentage a Trust must have to magic burst | 20 |
| Spells | L{ spell1, spell2, ... } | List of spells to use when magic bursting in order of priority   | L{ Spell.new('Thunder VI') |
| Blacklist | L{ element1, element2, ... } chosen from `Lightning`, `Earth`, `Wind`, `Ice`, `Fire`, `Water`, `Light`, `Darkness`  | A list of elements to avoid when magic bursting. Spell with these elements will not be used   | `L{ 'Ice', 'Fire' }` or `L{}` |

## Jobs
* BLM
* ~~BLU~~
* ~~BRD~~
* ~~BST~~
* ~~COR~~
* ~~DNC~~
* ~~DRG~~
* ~~DRK~~
* GEO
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
* [WHM](https://github.com/cyritegamestudios/trust/wiki/White-Mage)

## Explore the code
* https://github.com/cyritegamestudios/trust/blob/main/addons/libs/cylibs/trust/roles/magic_burster.lua
