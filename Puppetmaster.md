## Overview
In addition to [common Trust behavior](https://github.com/cyritegamestudios/trust/wiki/Puppetmaster#roles), a **Puppetmaster** Trust also: 
* Uses maneuvers if `AutoManeuverMode` is set to `Auto`
* Uses [Repair](https://www.bg-wiki.com/ffxi/Repair) if the Automaton's HP < 20% and `AutoRepairMode` is set to `Auto`
* Uses [Cooldown](https://www.bg-wiki.com/ffxi/Cooldown) when overloaded
* Uses [Deploy](https://www.bg-wiki.com/ffxi/Deploy) on the party's current target if `AutoAssaultMode` is set to `Auto`
* Uses [Activate](https://www.bg-wiki.com/ffxi/Activate) when the Automaton is knocked out and `AutoPetMode` is set to `Auto`
* Uses [Dark Maneuver](https://www.bg-wiki.com/ffxi/Dark_Maneuver) if [Disruptor](https://www.bg-wiki.com/ffxi/Disruptor) or [Regulator](https://www.bg-wiki.com/ffxi/Regulator) are equipped to dispel the party's target

If the [Automaton's](https://www.bg-wiki.com/ffxi/Automaton) pet mode is **Magic**, **Nuker** or **Healer**:
* Uses [Dark Maneuver](https://www.bg-wiki.com/ffxi/Dark_Maneuver) if [Mana Converter](https://www.bg-wiki.com/ffxi/Mana_Converter) is equipped, MP < 40% and at least 90 seconds have elapsed since the last activation
* Uses [Deactivate](https://www.bg-wiki.com/ffxi/Deactivate) then [Activate](https://www.bg-wiki.com/ffxi/Activate) if the Automaton's HP > 80% and MP < 25% (["D.A.D. technique"](https://www.bg-wiki.com/ffxi/String_Theory))

## Setup
Before using the **Puppetmaster** Trust:
1. (Optional) Edit the maneuvers for each Automaton **Head**/**Frame** combination for `DefaultManeuvers`
2. (Optional) Edit the maneuvers for each Automaton **Head**/**Frame** combination for `OverdriveManeuvers`

## Settings
To override the default settings, use the [menu](https://github.com/cyritegamestudios/trust/wiki/Menu) under **Settings → Automaton**.

### Default Modes

The following active modes are loaded by default. Retired keys that may remain in generated settings files are not listed.

| Mode | Default |
|---|---|
| [`AutoPetMode`](https://github.com/cyritegamestudios/trust/wiki/AutoPetMode) | `Auto` |
| [`AutoTargetMode`](https://github.com/cyritegamestudios/trust/wiki/AutoTargetMode) | `Off` |
| [`SkillchainAssistantMode`](https://github.com/cyritegamestudios/trust/wiki/SkillchainAssistantMode) | `Auto` |
| [`MainTrustSettingsMode`](https://github.com/cyritegamestudios/trust/wiki/MainTrustSettingsMode) | `Default` |
| [`WeaponSkillSettingsMode`](https://github.com/cyritegamestudios/trust/wiki/WeaponSkillSettingsMode) | `Default` |
| [`AutoTrustsMode`](https://github.com/cyritegamestudios/trust/wiki/AutoTrustsMode) | `Off` |
| [`AutoManeuverMode`](https://github.com/cyritegamestudios/trust/wiki/AutoManeuverMode) | `Auto` |
| [`AutoEnableMode`](https://github.com/cyritegamestudios/trust/wiki/AutoEnableMode) | `Auto` |
| [`AutoFoodMode`](https://github.com/cyritegamestudios/trust/wiki/AutoFoodMode) | `Auto` |
| [`AutoFollowMode`](https://github.com/cyritegamestudios/trust/wiki/AutoFollowMode) | `Always` |
| [`AutoFaceMobMode`](https://github.com/cyritegamestudios/trust/wiki/AutoFaceMobMode) | `Auto` |
| [`SubTrustSettingsMode`](https://github.com/cyritegamestudios/trust/wiki/SubTrustSettingsMode) | `Default` |
| [`AutoDisableMode`](https://github.com/cyritegamestudios/trust/wiki/AutoDisableMode) | `Auto` |
| [`AutoEngageMode`](https://github.com/cyritegamestudios/trust/wiki/AutoEngageMode) | `Always` |
| [`AutoPullMode`](https://github.com/cyritegamestudios/trust/wiki/AutoPullMode) | `Off` |
| [`AutoGambitMode`](https://github.com/cyritegamestudios/trust/wiki/AutoGambitMode) | `Auto` |
| [`CombatMode`](https://github.com/cyritegamestudios/trust/wiki/CombatMode) | `Off` |
| [`SkillchainPropertyMode`](https://github.com/cyritegamestudios/trust/wiki/SkillchainPropertyMode) | `Off` |
| [`AutoRepairMode`](https://github.com/cyritegamestudios/trust/wiki/AutoRepairMode) | `Auto` |
| [`AutoUnloadOnDeathMode`](https://github.com/cyritegamestudios/trust/wiki/AutoUnloadOnDeathMode) | `Auto` |
| [`AutoBuffMode`](https://github.com/cyritegamestudios/trust/wiki/AutoBuffMode) | `Auto` |
| [`AutoSkillchainMode`](https://github.com/cyritegamestudios/trust/wiki/AutoSkillchainMode) | `Auto` |
| [`AutoAssaultMode`](https://github.com/cyritegamestudios/trust/wiki/AutoAssaultMode) | `Auto` |
| [`IpcMode`](https://github.com/cyritegamestudios/trust/wiki/IpcMode) | `All` |
| [`SkillchainDelayMode`](https://github.com/cyritegamestudios/trust/wiki/SkillchainDelayMode) | `Off` |
| [`FlankMode`](https://github.com/cyritegamestudios/trust/wiki/FlankMode) | `Off` |
| [`AutoEnmityReductionMode`](https://github.com/cyritegamestudios/trust/wiki/AutoEnmityReductionMode) | `Auto` |
| [`PartyChatMode`](https://github.com/cyritegamestudios/trust/wiki/PartyChatMode) | `Private` |
| [`AutoAftermathMode`](https://github.com/cyritegamestudios/trust/wiki/AutoAftermathMode) | `Auto` |
| [`ManeuverMode`](https://github.com/cyritegamestudios/trust/wiki/ManeuverMode) | `HybridRanged` |
| [`AutoDispelMode`](https://github.com/cyritegamestudios/trust/wiki/AutoDispelMode) | `Auto` |

### Default Skillchains

* **Steps:** Auto × 6
* **Skills:** Hand-to-Hand, Dagger, Club

## Commands
N/A

## Roles
* [**Buffer**](https://github.com/cyritegamestudios/trust/wiki/Buffer)
* [**Puller**](https://github.com/cyritegamestudios/trust/wiki/Puller)
* [**Dispeler**](https://github.com/cyritegamestudios/trust/wiki/Dispeler)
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
