## Overview
In addition to [common Trust behavior](https://github.com/cyritegamestudios/trust/wiki/Scholar#roles), a **Scholar** Trust also:
* Uses [Sublimation](https://www.bg-wiki.com/ffxi/Sublimation)
* Activates **Sublimation** again when MP < 20%
* Uses [Light Arts](https://www.bg-wiki.com/ffxi/Light_Arts) when `AutoArtsMode` is set to `LightArts`
* Uses [Dark Arts](https://www.bg-wiki.com/ffxi/Dark_Arts) when `AutoArtsMode` is set to `DarkArts`
* Uses [Myrkr](https://www.bg-wiki.com/ffxi/Myrkr) when MP < 40% (tip: use an add-on that allows you to weapon skill without being engaged)

When in [Light Arts](https://www.bg-wiki.com/ffxi/Light_Arts):
* Uses `Cure II`, `Cure III` and `Cure IV`
* Uses [Accession](https://www.bg-wiki.com/ffxi/Accession) before cures if multiple party members are missing HP
* Uses -na spells and [`Erase`](https://www.bg-wiki.com/ffxi/Erase)
* Maintains the highest tier of `Reraise`
* Uses [Accession](https://www.bg-wiki.com/ffxi/Accession) **Protect** and **Shell** on itself
* Uses [Accession](https://www.bg-wiki.com/ffxi/Accession), [Perpetuance](https://www.bg-wiki.com/ffxi/Perpetuance) and the highest tier of **Regen** on itself
* Uses [Accession](https://www.bg-wiki.com/ffxi/Accession), [Perpetuance](https://www.bg-wiki.com/ffxi/Perpetuance) and **Phalanx** on itself
* Buffs itself with [Aurorastorm II](https://www.bg-wiki.com/ffxi/Aurorastorm_II)
* Raises fallen party members (see [**Raiser**](https://github.com/cyritegamestudios/trust/wiki/Raiser))

When in [Dark Arts](https://www.bg-wiki.com/ffxi/Dark_Arts):
* Buffs itself with [Klimaform](https://www.bg-wiki.com/ffxi/Klimaform)

## Setup
Before using the **Scholar** Trust:
1. Change the `StrategemCooldown` field in `addons/Trust/data/SCH_PlayerName.lua` to reflect your stratagem cooldown based on gear, job points, etc.

## Settings
https://github.com/cyritegamestudios/trust/blob/main/addons/Trust/data/SCH.lua

To override the default settings, edit the settings file created at `addons/Trust/data/SCH_PlayerName.lua`.

## Commands
| Command                                       | Description                                               
|-------------------------------------------------|-------------------------------------------------------|
| `trust sch sc skillchain_property`* | Creates a skillchain of the specified property |
| `trust sch accession spell_name` | Casts a spell using `Accession` first |

**valid skillchain properties are liquefaction, scission, reverberation, detontation, induration, impaction, transfixion, compression, fragmentation, fusion, gravitation, distortion*

## Roles
* [**Attacker**](https://github.com/cyritegamestudios/trust/wiki/Attacker)
* [**Buffer**](https://github.com/cyritegamestudios/trust/wiki/Buffer)
* [**CombatMode**](https://github.com/cyritegamestudios/trust/wiki/CombatMode)
* [**Debuffer**](https://github.com/cyritegamestudios/trust/wiki/Debuffer)
* [**Dispeler**](https://github.com/cyritegamestudios/trust/wiki/Dispeler)
* [**Eater**](https://github.com/cyritegamestudios/trust/wiki/Eater)
* [**Evader**](https://github.com/cyritegamestudios/trust/wiki/Evader)
* [**Follower**](https://github.com/cyritegamestudios/trust/wiki/Follower)
* [**Healer**](https://github.com/cyritegamestudios/trust/wiki/Healer)
* [**Nuker**](https://github.com/cyritegamestudios/trust/wiki/Nuker)
* [**Puller**](https://github.com/cyritegamestudios/trust/wiki/Puller)
* [**Raiser**](https://github.com/cyritegamestudios/trust/wiki/Raiser)
* [**Skillchainer**](https://github.com/cyritegamestudios/trust/wiki/Skillchainer)
* [**StatusRemover**](https://github.com/cyritegamestudios/trust/wiki/StatusRemover)
* [**Targeter**](https://github.com/cyritegamestudios/trust/wiki/Targeter)
* [**Truster**](https://github.com/cyritegamestudios/trust/wiki/Truster)