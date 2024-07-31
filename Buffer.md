## Overview
The **Buffer** role is responsible for casting buffs on itself and its party members.

## Modes
See [`AutoBuffMode`](https://github.com/cyritegamestudios/trust/wiki/AutoBuffMode)

## How it works
A **Buffer** will maintain a list of buffs on both itself and its party members as specified in the [job settings](https://github.com/cyritegamestudios/trust#job-settings) when `AutoBuffMode` is set to `Auto`. There is a cooldown of **8 seconds** between each buff. Buffs will be applied in the following order:
 
### Self Buffs (Job Abilities)
These include buffs that can be applied using a [**Job Ability**](https://www.bg-wiki.com/ffxi/Category:Job_Ability), e.g. `Berserk`, `Aggressor`, `Light Arts` or `Composure`.

### Self Buffs (Spells)
These include buffs that can be applied to the **Buffer** using [**Enhancing Magic**](https://www.bg-wiki.com/ffxi/Category:Enhancing_Magic), [**Blue Magic**](https://www.bg-wiki.com/ffxi/Category:Blue_Magic), [**Black Magic**](https://www.bg-wiki.com/ffxi/Category:Black_Magic) or [**Ninjutsu**](https://www.bg-wiki.com/ffxi/Category:Ninjutsu#Buff_Ninjutsu). For [**Summoning Magic**](https://www.bg-wiki.com/ffxi/Category:Summoning_Magic), see [**SMN**](https://github.com/cyritegamestudios/trust/wiki/Summoner).

### Party Buffs (Spells)
These include buffs that can be applied to party members using [**Enhancing Magic**](https://www.bg-wiki.com/ffxi/Category:Enhancing_Magic), [**Blue Magic**](https://www.bg-wiki.com/ffxi/Category:Blue_Magic), [**Black Magic**](https://www.bg-wiki.com/ffxi/Category:Black_Magic) or [**Ninjutsu**](https://www.bg-wiki.com/ffxi/Category:Ninjutsu#Buff_Ninjutsu). For [**Summoning Magic**](https://www.bg-wiki.com/ffxi/Category:Summoning_Magic), see [**SMN**](https://github.com/cyritegamestudios/trust/wiki/Summoner).

## Settings
Buffs can be added, edited or removed using the menu under **Settings → Buffs**.

## Jobs
* [BLM](https://github.com/cyritegamestudios/trust/wiki/Black-Mage)
* [BLU](https://github.com/cyritegamestudios/trust/wiki/Blue-Mage)
* [BRD](https://github.com/cyritegamestudios/trust/wiki/Bard)
* [BST](https://github.com/cyritegamestudios/trust/wiki/Beastmaster)
* [COR](https://github.com/cyritegamestudios/trust/wiki/Corsair)
* [DNC](https://github.com/cyritegamestudios/trust/wiki/Dancer)
* [DRK](https://github.com/cyritegamestudios/trust/wiki/Dark-Knight)
* [GEO](https://github.com/cyritegamestudios/trust/wiki/Geomancer)
* [MNK](https://github.com/cyritegamestudios/trust/wiki/Monk)
* [NIN](https://github.com/cyritegamestudios/trust/wiki/Ninja)
* [PLD](https://github.com/cyritegamestudios/trust/wiki/Paladin)
* [PUP](https://github.com/cyritegamestudios/trust/wiki/Puppetmaster)
* [RDM](https://github.com/cyritegamestudios/trust/wiki/Red-Mage)
* [RNG](https://github.com/cyritegamestudios/trust/wiki/Ranger)
* [RUN](https://github.com/cyritegamestudios/trust/wiki/Rune-Fencer)
* [SAM](https://github.com/cyritegamestudios/trust/wiki/Samurai)
* [SCH](https://github.com/cyritegamestudios/trust/wiki/Scholar)
* [SMN](https://github.com/cyritegamestudios/trust/wiki/Summoner)
* [THF](https://github.com/cyritegamestudios/trust/wiki/Thief)
* [WAR](https://github.com/cyritegamestudios/trust/wiki/Warrior)
* [WHM](https://github.com/cyritegamestudios/trust/wiki/White-Mage)

## Explore the code
* https://github.com/cyritegamestudios/trust/blob/main/cylibs/trust/roles/buffer.lua
* https://github.com/cyritegamestudios/trust/blob/main/cylibs/battle/spell.lua
* https://github.com/cyritegamestudios/trust/blob/main/cylibs/battle/spells/buff.lua
* https://github.com/cyritegamestudios/trust/blob/main/cylibs/util/job_util.lua
