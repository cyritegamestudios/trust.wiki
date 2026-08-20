## Overview
In addition to [common Trust behavior](https://github.com/cyritegamestudios/trust/wiki/Scholar#roles), a **Scholar** Trust also:
* Uses [Sublimation](https://www.bg-wiki.com/ffxi/Sublimation)
* Activates **Sublimation** again when MP is 30% or lower
* Uses [Light Arts](https://www.bg-wiki.com/ffxi/Light_Arts) when `AutoArtsMode` is set to `LightArts`
* Uses [Dark Arts](https://www.bg-wiki.com/ffxi/Dark_Arts) when `AutoArtsMode` is set to `DarkArts`
* Uses [Myrkr](https://www.bg-wiki.com/ffxi/Myrkr) when MP < 40% (tip: use an add-on that allows you to weapon skill without being engaged)

When in [Light Arts](https://www.bg-wiki.com/ffxi/Light_Arts):
* Uses `Cure III` and `Cure IV`
* Uses [Accession](https://www.bg-wiki.com/ffxi/Accession) before cures if multiple party members are missing HP
* Uses -na spells and [`Erase`](https://www.bg-wiki.com/ffxi/Erase)
* Maintains the highest tier of `Reraise`
* Uses [Accession](https://www.bg-wiki.com/ffxi/Accession) **Protect** and **Shell** on itself
* Uses [Accession](https://www.bg-wiki.com/ffxi/Accession), [Perpetuance](https://www.bg-wiki.com/ffxi/Perpetuance) and the highest tier of **Regen** on itself
* Buffs itself with [Aurorastorm II](https://www.bg-wiki.com/ffxi/Aurorastorm_II)
* Buffs non-Alter-Ego Black Mages, Red Mages, and Geomancers with **Thunderstorm II**

When in [Dark Arts](https://www.bg-wiki.com/ffxi/Dark_Arts):
* Buffs itself with [Klimaform](https://www.bg-wiki.com/ffxi/Klimaform)

## Setup
Before using the **Scholar** Trust:
1. Change the `StrategemCooldown` field in `addons/Trust/data/SCH_PlayerName.lua` to reflect your stratagem cooldown based on gear, job points, etc.

## Settings
To override the default settings, use the [menu](https://github.com/cyritegamestudios/trust/wiki/Menu).

### Default Modes

The following active modes are loaded by default. Retired keys that may remain in generated settings files are not listed.

| Mode | Default |
|---|---|
| [`AutoUnloadOnDeathMode`](https://github.com/cyritegamestudios/trust/wiki/AutoUnloadOnDeathMode) | `Auto` |
| [`AutoDispelMode`](https://github.com/cyritegamestudios/trust/wiki/AutoDispelMode) | `Auto` |
| [`AutoSilenceMode`](https://github.com/cyritegamestudios/trust/wiki/AutoSilenceMode) | `Off` |
| [`AutoFaceMobMode`](https://github.com/cyritegamestudios/trust/wiki/AutoFaceMobMode) | `Auto` |
| [`AutoDebuffMode`](https://github.com/cyritegamestudios/trust/wiki/AutoDebuffMode) | `Auto` |
| [`SubTrustSettingsMode`](https://github.com/cyritegamestudios/trust/wiki/SubTrustSettingsMode) | `Default` |
| [`AutoTargetMode`](https://github.com/cyritegamestudios/trust/wiki/AutoTargetMode) | `Off` |
| [`MainTrustSettingsMode`](https://github.com/cyritegamestudios/trust/wiki/MainTrustSettingsMode) | `Default` |
| [`AutoMagicBurstMode`](https://github.com/cyritegamestudios/trust/wiki/AutoMagicBurstMode) | `Off` |
| [`AutoBuffMode`](https://github.com/cyritegamestudios/trust/wiki/AutoBuffMode) | `Auto` |
| [`AutoArtsMode`](https://github.com/cyritegamestudios/trust/wiki/AutoArtsMode) | `LightArts` |
| [`AutoDetectAuraMode`](https://github.com/cyritegamestudios/trust/wiki/AutoDetectAuraMode) | `Auto` |
| [`AutoPullMode`](https://github.com/cyritegamestudios/trust/wiki/AutoPullMode) | `Off` |
| [`AutoEngageMode`](https://github.com/cyritegamestudios/trust/wiki/AutoEngageMode) | `Off` |
| [`SkillchainDelayMode`](https://github.com/cyritegamestudios/trust/wiki/SkillchainDelayMode) | `Off` |
| [`AutoFollowMode`](https://github.com/cyritegamestudios/trust/wiki/AutoFollowMode) | `Always` |
| [`AutoSkillchainMode`](https://github.com/cyritegamestudios/trust/wiki/AutoSkillchainMode) | `Auto` |
| [`AutoConvertMode`](https://github.com/cyritegamestudios/trust/wiki/AutoConvertMode) | `Off` |
| [`AutoAftermathMode`](https://github.com/cyritegamestudios/trust/wiki/AutoAftermathMode) | `Off` |
| [`CombatMode`](https://github.com/cyritegamestudios/trust/wiki/CombatMode) | `Off` |
| [`AutoFoodMode`](https://github.com/cyritegamestudios/trust/wiki/AutoFoodMode) | `Off` |
| [`AutoBarSpellMode`](https://github.com/cyritegamestudios/trust/wiki/AutoBarspellMode) | `Off` |
| [`AutoTrustsMode`](https://github.com/cyritegamestudios/trust/wiki/AutoTrustsMode) | `Off` |
| [`AutoHealMode`](https://github.com/cyritegamestudios/trust/wiki/AutoHealMode) | `Auto` |
| [`AutoEnmityReductionMode`](https://github.com/cyritegamestudios/trust/wiki/AutoEnmityReductionMode) | `Auto` |
| [`IpcMode`](https://github.com/cyritegamestudios/trust/wiki/IpcMode) | `All` |
| [`MagicBurstTargetMode`](https://github.com/cyritegamestudios/trust/wiki/MagicBurstTargetMode) | `Single` |

### Default Skillchains

* **Steps:** Auto × 6
* **Skills:** Dagger, Club, Staff, Elemental magic

## Commands
| Command                                       | Description                                               
|-------------------------------------------------|-------------------------------------------------------|
| `trust sch sc skillchain_property`* | Creates a skillchain of the specified property |
| `trust sch accession spell_name` | Casts a spell using `Accession` first |

**valid skillchain properties are liquefaction, scission, reverberation, detontation, induration, impaction, transfixion, compression, fragmentation, fusion, gravitation, distortion*

## Roles
* [**Buffer**](https://github.com/cyritegamestudios/trust/wiki/Buffer)
* [**Debuffer**](https://github.com/cyritegamestudios/trust/wiki/Debuffer)
* [**Healer**](https://github.com/cyritegamestudios/trust/wiki/Healer)
* [**Puller**](https://github.com/cyritegamestudios/trust/wiki/Puller)
* [**StatusRemover**](https://github.com/cyritegamestudios/trust/wiki/StatusRemover)
* [**Dispeler**](https://github.com/cyritegamestudios/trust/wiki/Dispeler)
* [**MagicBurster**](https://github.com/cyritegamestudios/trust/wiki/MagicBurster)
* [**Nuker**](https://github.com/cyritegamestudios/trust/wiki/Nuker)
* [**Reacter**](https://github.com/cyritegamestudios/trust/wiki/React)
* [**Gambiter**](https://github.com/cyritegamestudios/trust/wiki/Gambiter)
* [**Attacker**](https://github.com/cyritegamestudios/trust/wiki/Attacker)
* [**CombatMode**](https://github.com/cyritegamestudios/trust/wiki/CombatMode)
* [**Follower**](https://github.com/cyritegamestudios/trust/wiki/Follower)
* [**Pather**](https://github.com/cyritegamestudios/trust/wiki/Pather)
* [**Skillchainer**](https://github.com/cyritegamestudios/trust/wiki/Skillchainer)
* [**Spammer**](https://github.com/cyritegamestudios/trust/wiki/Spammer)
* [**Cleaver**](https://github.com/cyritegamestudios/trust/wiki/Cleaver)
* [**Truster**](https://github.com/cyritegamestudios/trust/wiki/Truster)
* [**Aftermather**](https://github.com/cyritegamestudios/trust/wiki/Aftermather)
