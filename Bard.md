## Overview
In addition to [common Trust behavior](https://github.com/cyritegamestudios/trust/wiki/Bard#roles), a **Bard** Trust also:
* Dispels enemy buffs with [Magic Finale](https://www.bg-wiki.com/ffxi/Magic_Finale)
* Uses [Carnage Elegy](https://www.bg-wiki.com/ffxi/Carnage_Elegy)
* Sings [Honor March](https://www.bg-wiki.com/ffxi/Honor_March), [Valor Minuet III](https://www.bg-wiki.com/ffxi/Valor_Minuet_III), [Valor Minuet IV](https://www.bg-wiki.com/ffxi/Valor_Minuet_IV), [Valor Minuet V](https://www.bg-wiki.com/ffxi/Valor_Minuet_V) and [Blade Madrigal](https://www.bg-wiki.com/ffxi/Blade_Madrigal)
* Sings dummy songs
* Uses [Marcato](https://www.bg-wiki.com/ffxi/Marcato) before [Honor March](https://www.bg-wiki.com/ffxi/Honor_March)
* Uses [Nightingale](https://www.bg-wiki.com/ffxi/Nightingale) and [Troubadour](https://www.bg-wiki.com/ffxi/Troubadour) (Nitro) before singing songs
* Uses [Clarion Call](https://www.bg-wiki.com/ffxi/Clarion_Call) before Nitro when [`AutoClarionCallMode`](https://github.com/cyritegamestudios/trust/wiki/AutoClarionCallMode) is set to `Auto`
* Uses [Horde Lullaby](https://www.bg-wiki.com/ffxi/Horde_Lullaby) or [Horde Lullaby II](https://www.bg-wiki.com/ffxi/Horde_Lullaby_II) to put enemies to sleep when [`AutoSleepMode`](https://github.com/cyritegamestudios/trust/wiki/AutoSleepMode) is set to `Auto`
* Re-sings songs that get dispelled using [Pianissimo](https://www.bg-wiki.com/ffxi/Pianissimo) if **Resing Missing Songs** is on

## Setup
1. Read through the [wiki](https://github.com/cyritegamestudios/trust/wiki/Singer) and [this forum post](https://www.ffxiah.com/forum/topic/56762/confused-on-setting-up-songs/) about Bard.
4. Update your dummy song (if needed) using the menu under **Settings → Songs → Edit**. **You must choose a song you know.**
5. Update your songs (if needed) using the menu under **Settings → Songs → Edit**. **You must choose songs you know.**
6. Update your GearSwap to equip your "extra song" instrument or weapon **and** low duration gear when singing your dummy song.
- e.g. `sets.midcast["Scop's Operetta"] = {range='Daurdabla',ammo=empty,head="Nyame Helm",body="Nyame Mail",hands="Nyame Gauntlets",legs="Nyame Flanchard",feet="Nyame Sollerets"}`. **If you do not sing your dummy song in low duration gear, singing will not work properly.** 

## Settings
To override the default settings, use the [menu](https://github.com/cyritegamestudios/trust/wiki/Menu) under **Settings → Songs**.


### Default Modes

The following active modes are loaded by default. Retired keys that may remain in generated settings files are not listed.

| Mode | Default |
|---|---|
| [`MagicBurstTargetMode`](https://github.com/cyritegamestudios/trust/wiki/MagicBurstTargetMode) | `Single` |
| [`AutoFoodMode`](https://github.com/cyritegamestudios/trust/wiki/AutoFoodMode) | `Auto` |
| [`AutoAftermathMode`](https://github.com/cyritegamestudios/trust/wiki/AutoAftermathMode) | `Off` |
| [`MainTrustSettingsMode`](https://github.com/cyritegamestudios/trust/wiki/MainTrustSettingsMode) | `Default` |
| [`AutoFollowMode`](https://github.com/cyritegamestudios/trust/wiki/AutoFollowMode) | `Always` |
| [`AutoGambitMode`](https://github.com/cyritegamestudios/trust/wiki/AutoGambitMode) | `Auto` |
| [`AutoTrustsMode`](https://github.com/cyritegamestudios/trust/wiki/AutoTrustsMode) | `Auto` |
| [`AutoBarSpellMode`](https://github.com/cyritegamestudios/trust/wiki/AutoBarspellMode) | `Off` |
| [`WeaponSkillSettingsMode`](https://github.com/cyritegamestudios/trust/wiki/WeaponSkillSettingsMode) | `Default` |
| [`AutoSongMode`](https://github.com/cyritegamestudios/trust/wiki/AutoSongMode) | `Auto` |
| [`AutoUnloadOnDeathMode`](https://github.com/cyritegamestudios/trust/wiki/AutoUnloadOnDeathMode) | `Auto` |
| [`AutoSilenceMode`](https://github.com/cyritegamestudios/trust/wiki/AutoSilenceMode) | `Off` |
| [`AutoHealMode`](https://github.com/cyritegamestudios/trust/wiki/AutoHealMode) | `Emergency` |
| [`AutoDetectAuraMode`](https://github.com/cyritegamestudios/trust/wiki/AutoDetectAuraMode) | `Off` |
| [`SkillchainAssistantMode`](https://github.com/cyritegamestudios/trust/wiki/SkillchainAssistantMode) | `Auto` |
| [`AutoDispelMode`](https://github.com/cyritegamestudios/trust/wiki/AutoDispelMode) | `Auto` |
| [`AutoSkillchainMode`](https://github.com/cyritegamestudios/trust/wiki/AutoSkillchainMode) | `Auto` |
| [`SubTrustSettingsMode`](https://github.com/cyritegamestudios/trust/wiki/SubTrustSettingsMode) | `Default` |
| [`AutoMagicBurstMode`](https://github.com/cyritegamestudios/trust/wiki/AutoMagicBurstMode) | `Off` |
| [`AutoEngageMode`](https://github.com/cyritegamestudios/trust/wiki/AutoEngageMode) | `Off` |
| [`AutoEnableMode`](https://github.com/cyritegamestudios/trust/wiki/AutoEnableMode) | `Off` |
| [`AutoDisableMode`](https://github.com/cyritegamestudios/trust/wiki/AutoDisableMode) | `Auto` |
| [`IpcMode`](https://github.com/cyritegamestudios/trust/wiki/IpcMode) | `All` |
| [`AutoPianissimoMode`](https://github.com/cyritegamestudios/trust/wiki/AutoPianissimoMode) | `Off` |
| [`PartyChatMode`](https://github.com/cyritegamestudios/trust/wiki/PartyChatMode) | `Private` |
| [`SkillchainDelayMode`](https://github.com/cyritegamestudios/trust/wiki/SkillchainDelayMode) | `Off` |
| [`SkillchainPropertyMode`](https://github.com/cyritegamestudios/trust/wiki/SkillchainPropertyMode) | `Off` |
| [`CombatMode`](https://github.com/cyritegamestudios/trust/wiki/CombatMode) | `Off` |
| [`AutoFaceMobMode`](https://github.com/cyritegamestudios/trust/wiki/AutoFaceMobMode) | `Off` |
| [`AutoRestoreManaMode`](https://github.com/cyritegamestudios/trust/wiki/AutoRestoreManaMode) | `Auto` |
| [`AutoPullMode`](https://github.com/cyritegamestudios/trust/wiki/AutoPullMode) | `Off` |
| [`AutoNitroMode`](https://github.com/cyritegamestudios/trust/wiki/AutoNitroMode) | `Auto` |
| [`FlankMode`](https://github.com/cyritegamestudios/trust/wiki/FlankMode) | `Off` |
| [`AutoStatusRemovalMode`](https://github.com/cyritegamestudios/trust/wiki/AutoStatusRemovalMode) | `Auto` |
| [`AutoEnmityReductionMode`](https://github.com/cyritegamestudios/trust/wiki/AutoEnmityReductionMode) | `Off` |
| [`AutoDebuffMode`](https://github.com/cyritegamestudios/trust/wiki/AutoDebuffMode) | `Auto` |
| [`AutoClarionCallMode`](https://github.com/cyritegamestudios/trust/wiki/AutoClarionCallMode) | `Auto` |
| [`AutoNukeMode`](https://github.com/cyritegamestudios/trust/wiki/AutoNukeMode) | `Off` |
| [`AutoSleepMode`](https://github.com/cyritegamestudios/trust/wiki/AutoSleepMode) | `Off` |
| [`AutoBuffMode`](https://github.com/cyritegamestudios/trust/wiki/AutoBuffMode) | `Off` |

### Default Skillchains

* **Steps:** Auto × 6
* **Skills:** Dagger, Sword, Club, Staff

## Commands
N/A

## Roles
* [**Debuffer**](https://github.com/cyritegamestudios/trust/wiki/Debuffer)
* [**Singer**](https://github.com/cyritegamestudios/trust/wiki/Singer)
* [**Dispeler**](https://github.com/cyritegamestudios/trust/wiki/Dispeler)
* [**Puller**](https://github.com/cyritegamestudios/trust/wiki/Puller)
* [**Sleeper**](https://github.com/cyritegamestudios/trust/wiki/Sleeper)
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
