## Overview
A **Nuker** can automatically free nuke with offensive magical spells.

## Modes
See [`AutoNukeMode`](https://github.com/cyritegamestudios/trust/wiki/AutoNukeMode)

## How it works
A **Nuker** automatically casts offensive magical spells.

### Free nuking
When `AutoNukeMode` is set to `Auto`, a **Nuker** will automatically free nuke using the highest tier spell that is not on cooldown. You can nuke only with a specific element by setting `AutoNukeMode` to `Ice`, `Fire`, `Wind`, etc. It supports [Black Magic](https://www.bg-wiki.com/ffxi/Category:Black_Magic) and [Divine Magic](https://www.bg-wiki.com/ffxi/Category:Divine_Magic) on certain jobs.

### Mana conservation
A **Nuker** will attempt to conserve its mana pool and only nuke when its mana exceeds a minimum value that varies by job. Currently, this threshold cannot be configured. It is recommended to use [`AutoNukeMode`](https://github.com/cyritegamestudios/trust/wiki/AutoNukeMode) in conjunction with [Occult Acumen](https://www.bg-wiki.com/ffxi/Occult_Acumen) and [Myrkr](https://www.bg-wiki.com/ffxi/Myrkr) to ensure the **Nuker** does not run out of mana.

## Settings
You can edit which nukes are used to magic burst and free nuke, which elements to avoid and more using the Trust UI under **Settings → Nukes**. 
 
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
* [WHM](https://github.com/cyritegamestudios/trust/wiki/WHM)

## Explore the code
* https://github.com/cyritegamestudios/trust/blob/main/cylibs/trust/roles/nuker.lua
