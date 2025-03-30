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
1. Read through the [wiki](https://github.com/cyritegamestudios/trust/wiki/Singer) and [this forum post](https://www.ffxiah.com/forum/topic/56762/confused-on-setting-up-songs/) about Bard.
2. Update the maximum number of songs you can sing (*without* Clarion Call) using the menu under **Settings → Songs → Config**.
3. Update your song duration (*with gear but without Troubadour*) using the menu under **Settings → Songs → Config**.
4. Update your dummy song (if needed) using the menu under **Settings → Songs → Edit**. **You must choose a song you know.**
5. Update your songs (if needed) using the menu under **Settings → Songs → Edit**. **You must choose songs you know.**
6. Update your GearSwap to equip your "extra song" instrument or weapon **and** low duration gear when singing your dummy song.
- e.g. `sets.midcast["Scop's Operetta"] = {range='Daurdabla',ammo=empty,head="Nyame Helm",body="Nyame Mail",hands="Nyame Gauntlets",legs="Nyame Flanchard",feet="Nyame Sollerets"}`. **If you do not sing your dummy song in low duration gear, singing will not work properly.** 

## Settings
To override the default settings, use the [menu](https://github.com/cyritegamestudios/trust/wiki/Menu) under **Settings → Songs**.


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