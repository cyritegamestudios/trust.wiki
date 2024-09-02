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
You can edit which nukes are used to magic burst, which elements to avoid and more using the Trust UI under **Settings → Nukes**. 
 
![image](https://github.com/cyritegamestudios/trust/assets/123847593/303587aa-1e52-48f6-ab04-022171609985)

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
