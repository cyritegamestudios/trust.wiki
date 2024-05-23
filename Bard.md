## Overview
In addition to [common Trust behavior](https://github.com/cyritegamestudios/trust/wiki/Bard#roles), a **Bard** Trust also:
* Dispels enemy buffs with [Magic Finale](https://www.bg-wiki.com/ffxi/Magic_Finale)
* Uses [Carnage Elegy](https://www.bg-wiki.com/ffxi/Carnage_Elegy)
* Sings [Honor March](https://www.bg-wiki.com/ffxi/Honor_March), [Valor Minuet III](https://www.bg-wiki.com/ffxi/Valor_Minuet_III), [Valor Minuet IV](https://www.bg-wiki.com/ffxi/Valor_Minuet_IV), [Valor Minuet V](https://www.bg-wiki.com/ffxi/Valor_Minuet_V) and [Blade Madrigal](https://www.bg-wiki.com/ffxi/Blade_Madrigal)
* Sings dummy songs
* Uses [Pianissimo](https://www.bg-wiki.com/ffxi/Pianissimo) to sing [Mage's Ballad III](https://www.bg-wiki.com/ffxi/Mage%27s_Ballad_III) on **Black Mage**, **Geomancer**, **Scholar** and **White Mage**
* Uses [Marcato](https://www.bg-wiki.com/ffxi/Marcato) before [Honor March](https://www.bg-wiki.com/ffxi/Honor_March)
* Uses [Nightingale](https://www.bg-wiki.com/ffxi/Nightingale) and [Troubadour](https://www.bg-wiki.com/ffxi/Troubadour) (Nitro) before singing songs
* Uses [Clarion Call](https://www.bg-wiki.com/ffxi/Clarion_Call) before Nitro when [`AutoClarionCallMode`](https://github.com/cyritegamestudios/trust/wiki/AutoClarionCallMode) is set to `Auto`
* Uses [Horde Lullaby](https://www.bg-wiki.com/ffxi/Horde_Lullaby) or [Horde Lullaby II](https://www.bg-wiki.com/ffxi/Horde_Lullaby_II) to put enemies to sleep when [`AutoSleepMode`](https://github.com/cyritegamestudios/trust/wiki/AutoSleepMode) is set to `Auto`
* Re-sings songs that get dispelled using [Pianissimo](https://www.bg-wiki.com/ffxi/Pianissimo)

## Setup
In order for a **Bard** Trust to work properly, you must have your GearSwap set up to correctly swap instruments when singing songs specified in the [job settings](https://github.com/cyritegamestudios/trust/wiki/Bard#settings) file. In addition, ensure that your dummy songs are being sung in the **lowest song duration gear possible**. This ensures that dummy songs get overwritten first.
### Option 1 (any GearSwap, **Recommended**)
In your GearSwap file, for each dummy song specified in your [job settings](https://github.com/cyritegamestudios/trust/wiki/Bard#settings), equip your extra song instrument. For example, when singing the dummy song Goddess's Hymnus, you would add 
`sets.midcast["Goddess's Hymnus"] = {range='Daurdabla',ammo=empty}` (or substitute Daurdabla for another instrument like [Terpander](https://www.bg-wiki.com/ffxi/Terpander) if you do not have Daurdabla). It's recommended to do this for **all** dummy songs in case they get applied out of order.

### Option 2 (Selendrile's GearSwap)
Fill out `info.ExtraSongInstrument` and `info.ExtraSongs`. For example, `info.ExtraSongInstrument = Daurdabla` and `info.ExtraSongs = 2`.


## Settings
https://github.com/cyritegamestudios/trust/blob/main/data/BRD.lua

Edit the default settings using the UI under **Settings** (recommended) or edit the settings file directly at `addons/Trust/data/BRD_PlayerName.lua`.


## Commands
N/A

## Roles
* [**Attacker**](https://github.com/cyritegamestudios/trust/wiki/Attacker)
* [**Buffer**](https://github.com/cyritegamestudios/trust/wiki/Buffer)
* [**CombatMode**](https://github.com/cyritegamestudios/trust/wiki/CombatMode)
* [**Debuffer**](https://github.com/cyritegamestudios/trust/wiki/Debuffer)
* [**Dispeler**](https://github.com/cyritegamestudios/trust/wiki/Dispeler)
* [**Eater**](https://github.com/cyritegamestudios/trust/wiki/Eater)
* [**Evader**](https://github.com/cyritegamestudios/trust/wiki/Evader)
* [**Follower**](https://github.com/cyritegamestudios/trust/wiki/Follower)
* [**Nuker**](https://github.com/cyritegamestudios/trust/wiki/Nuker)
* [**Puller**](https://github.com/cyritegamestudios/trust/wiki/Puller)
* [**Singer**](https://github.com/cyritegamestudios/trust/wiki/Singer)
* [**Skillchainer**](https://github.com/cyritegamestudios/trust/wiki/Skillchainer)
* [**Sleeper**](https://github.com/cyritegamestudios/trust/wiki/Sleeper)
* [**Targeter**](https://github.com/cyritegamestudios/trust/wiki/Targeter)
* [**Truster**](https://github.com/cyritegamestudios/trust/wiki/Truster)