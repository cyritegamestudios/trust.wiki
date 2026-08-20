## Overview
In addition to [common Trust behavior](https://github.com/cyritegamestudios/trust/wiki/Red-Mage#roles), a **Red Mage** Trust also:
* Uses `Cure III` and `Cure IV` on itself and party members
* Uses [Composure](https://www.bg-wiki.com/ffxi/Composure)
* Uses [Convert](https://www.bg-wiki.com/ffxi/Convert) if MP < 20% and `AutoConvertMode` is set to `Auto`
* Uses `Distract III` if melee accuracy is 75% or lower and the target does not already have Evasion Down
* Buffs itself with the highest tier of **Refresh**, **Haste**, **Temper**, **Protect** and **Shell**
* Buffs itself with **Enblizzard** and **Phalanx**
* Buffs itself with **Gain-STR** when `AutoMagicBurstMode` is `Off`
* Buffs itself with **Gain-INT** when `AutoMagicBurstMode` is enabled
* Buffs party members with the highest tier of **Refresh** and **Haste**
* Buffs [melee jobs](https://github.com/cyritegamestudios/trust/blob/main/addons/libs/cylibs/util/job_util.lua#L20) with [Phalanx II](https://www.bg-wiki.com/ffxi/Phalanx_II)
* Debuffs enemies with **Dia**
* Uses **Grape Daifuku** when `AutoFoodMode` is `Auto`
* Can free nuke or magic burst with elemental magic when the corresponding mode is enabled; both are `Off` by default
* Builds skillchains using Dagger, Sword, Club or Archery skills

## Settings
To override the default settings, use the [menu](https://github.com/cyritegamestudios/trust/wiki/Menu).

### Default Modes

The following active modes are loaded by default. Retired keys that may remain in generated settings files are not listed.

| Mode | Default |
|---|---|
| [`AutoUnloadOnDeathMode`](https://github.com/cyritegamestudios/trust/wiki/AutoUnloadOnDeathMode) | `Auto` |
| [`AutoDispelMode`](https://github.com/cyritegamestudios/trust/wiki/AutoDispelMode) | `Auto` |
| [`AutoMagicBurstMode`](https://github.com/cyritegamestudios/trust/wiki/AutoMagicBurstMode) | `Off` |
| [`AutoNukeMode`](https://github.com/cyritegamestudios/trust/wiki/AutoNukeMode) | `Off` |
| [`AutoSilenceMode`](https://github.com/cyritegamestudios/trust/wiki/AutoSilenceMode) | `Auto` |
| [`AutoAftermathMode`](https://github.com/cyritegamestudios/trust/wiki/AutoAftermathMode) | `Off` |
| [`AutoDebuffMode`](https://github.com/cyritegamestudios/trust/wiki/AutoDebuffMode) | `Auto` |
| [`AutoSkillchainMode`](https://github.com/cyritegamestudios/trust/wiki/AutoSkillchainMode) | `Auto` |
| [`AutoBuffMode`](https://github.com/cyritegamestudios/trust/wiki/AutoBuffMode) | `Auto` |
| [`SubTrustSettingsMode`](https://github.com/cyritegamestudios/trust/wiki/SubTrustSettingsMode) | `Default` |
| [`AutoDetectAuraMode`](https://github.com/cyritegamestudios/trust/wiki/AutoDetectAuraMode) | `Off` |
| [`AutoPullMode`](https://github.com/cyritegamestudios/trust/wiki/AutoPullMode) | `Off` |
| [`AutoEngageMode`](https://github.com/cyritegamestudios/trust/wiki/AutoEngageMode) | `Off` |
| [`AutoTargetMode`](https://github.com/cyritegamestudios/trust/wiki/AutoTargetMode) | `Off` |
| [`AutoFollowMode`](https://github.com/cyritegamestudios/trust/wiki/AutoFollowMode) | `Always` |
| [`MainTrustSettingsMode`](https://github.com/cyritegamestudios/trust/wiki/MainTrustSettingsMode) | `Default` |
| [`AutoConvertMode`](https://github.com/cyritegamestudios/trust/wiki/AutoConvertMode) | `Off` |
| [`AutoFaceMobMode`](https://github.com/cyritegamestudios/trust/wiki/AutoFaceMobMode) | `Auto` |
| [`SkillchainDelayMode`](https://github.com/cyritegamestudios/trust/wiki/SkillchainDelayMode) | `Off` |
| [`CombatMode`](https://github.com/cyritegamestudios/trust/wiki/CombatMode) | `Off` |
| [`AutoFoodMode`](https://github.com/cyritegamestudios/trust/wiki/AutoFoodMode) | `Off` |
| [`AutoBarSpellMode`](https://github.com/cyritegamestudios/trust/wiki/AutoBarspellMode) | `Off` |
| [`AutoHealMode`](https://github.com/cyritegamestudios/trust/wiki/AutoHealMode) | `Emergency` |
| [`AutoTrustsMode`](https://github.com/cyritegamestudios/trust/wiki/AutoTrustsMode) | `Off` |
| [`AutoEnmityReductionMode`](https://github.com/cyritegamestudios/trust/wiki/AutoEnmityReductionMode) | `Off` |
| [`IpcMode`](https://github.com/cyritegamestudios/trust/wiki/IpcMode) | `All` |
| [`MagicBurstTargetMode`](https://github.com/cyritegamestudios/trust/wiki/MagicBurstTargetMode) | `Single` |

### Default Skillchains

* **Steps:** Auto × 6
* **Skills:** Dagger, Sword, Club, Archery

## Commands
N/A

## Roles
* [**Healer**](https://github.com/cyritegamestudios/trust/wiki/Healer)
* [**Buffer**](https://github.com/cyritegamestudios/trust/wiki/Buffer)
* [**Barspeller**](https://github.com/cyritegamestudios/trust/wiki/Barspeller)
* [**Debuffer**](https://github.com/cyritegamestudios/trust/wiki/Debuffer)
* [**Dispeler**](https://github.com/cyritegamestudios/trust/wiki/Dispeler)
* [**MagicBurster**](https://github.com/cyritegamestudios/trust/wiki/MagicBurster)
* [**Nuker**](https://github.com/cyritegamestudios/trust/wiki/Nuker)
* [**Puller**](https://github.com/cyritegamestudios/trust/wiki/Puller)
* [**StatusRemover**](https://github.com/cyritegamestudios/trust/wiki/StatusRemover)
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
