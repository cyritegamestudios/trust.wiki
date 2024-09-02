## Overview
A **Magic Burster** can automatically magic burst after skillchains.

## Modes
See [`AutoMagicBurstMode`](https://github.com/cyritegamestudios/trust/wiki/AutoMagicBurstMode), [`MagicBurstTargetMode`](https://github.com/cyritegamestudios/trust/wiki/MagicBurstTargetMode)

## How it works
A **MagicBurster** automatically magic bursts after skillchains using offensive magical spells. When `AutoMagicBurstMode` is set to `Auto` and the **Magic Burster** has sufficient mana points remaining, it will cast the highest tier spell that is not on cooldown corresponding to the skillchain's element. You can magic burst only with a specific element by setting `AutoMagicBurstMode` to `Ice`, `Fire`, `Wind`, etc. It supports [Black Magic](https://www.bg-wiki.com/ffxi/Category:Black_Magic), [Divine Magic](https://www.bg-wiki.com/ffxi/Category:Divine_Magic) and [Enfeebling Magic](https://www.bg-wiki.com/ffxi/Category:Enfeebling_Magic). For [Summoning Magic](https://www.bg-wiki.com/ffxi/Category:Summoning_Magic), see [Summoner](https://github.com/cyritegamestudios/trust/wiki/Summoner).

⭐ It is recommended to use [`AutoMagicBurstMode`](https://github.com/cyritegamestudios/trust/wiki/AutoMagicBurstMode) in conjunction with [Occult Acumen](https://www.bg-wiki.com/ffxi/Occult_Acumen) and [Myrkr](https://www.bg-wiki.com/ffxi/Myrkr) to ensure the **Nuker** does not run out of mana.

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
