## Overview
A **Dispeler** will automatically dispel beneficial status effects on the party's current target.

## Modes
See [`AutoDispelMode`](https://github.com/cyritegamestudios/trust/wiki/AutoBuffMode)

## How it works
A **Dispeler** will automatically dispel beneficial status effects from the party's current target when `AutoDispelMode` is set to `Auto` using available spells and job abilities. The spell or job ability used is determined automatically and cannot be customized. Note that because the server gives the client no information about the target's current buffs, a **Dispeler** must be in range of the target and actually see the spell or monster ability used that applies the buff. Chat filters and [BattleMod](https://docs.windower.net/addons/battlemod/) may impede a **Dispeler's** ability to detect buffs. 

### Spells
A **Dispeler** supports [Black Magic](https://www.bg-wiki.com/ffxi/Category:Black_Magic) (e.g. Dispel), [Songs](https://www.bg-wiki.com/ffxi/Category:Song) (e.g. Magic Finale), [Dark Magic](https://www.bg-wiki.com/ffxi/Category:Dark_Magic) (e.g. Absorb-Attri) and [Blue Magic](https://www.bg-wiki.com/ffxi/Category:Blue_Magic) (e.g. Geist Wall, Blank Gaze). For Blue Magic, the spell must be equipped at the time the Trust add-on is loaded. Note that many Blue Magic spells are conal or AOE, so caution should be taken to not inadvertently aggro other targets. Currently, [Summoning Magic](https://www.bg-wiki.com/ffxi/Category:Summoning_Magic) is not supported. Note that while [Daybreak](https://www.bg-wiki.com/ffxi/Daybreak) can grant Dispelga, it will not be used due to its high MP cost. 

### Maneuvers
A **Dispeler** can leverage attachments like [Disruptor](https://www.bg-wiki.com/ffxi/Disruptor) and [Regulator](https://www.bg-wiki.com/ffxi/Regulator) to remove beneficial status effects. If not already active, [Dark Maneuver](https://www.bg-wiki.com/ffxi/Dark_Maneuver) will automatically be used to trigger the attachment. Attachments must be equipped at the time the Trust add-on is loaded.

### Quick Draw
A **Dispeler** can use [Dark Shot](https://www.bg-wiki.com/ffxi/Quick_Draw) if the player's **main job** is set to Corsair and has sufficient bullets and [Elemental Cards](https://www.bg-wiki.com/ffxi/Category:Cards) in their inventory.

## Settings
N/A

## Jobs
* ~~BLM~~
* BLU
* BRD
* ~~BST~~
* COR
* ~~DNC~~
* ~~DRG~~
* DRK
* ~~GEO~~
* ~~MNK~~
* ~~NIN~~
* ~~PLD~~
* PUP
* RDM
* ~~RNG~~
* ~~RUN~~
* ~~SAM~~
* SCH
* ~~SMN~~
* THF
* ~~WAR~~
* ~~[WHM](https://github.com/cyritegamestudios/trust/wiki/WHM)~~

## Explore the code
* https://github.com/cyritegamestudios/trust/blob/main/addons/libs/cylibs/trust/roles/dispeler.lua
* https://github.com/cyritegamestudios/trust/blob/main/addons/libs/cylibs/battle/monster.lua
* https://github.com/cyritegamestudios/trust/blob/main/addons/libs/cylibs/res/monster_abilities.lua
* https://github.com/cyritegamestudios/trust/blob/main/addons/libs/cylibs/util/action_message_util.lua#L61
