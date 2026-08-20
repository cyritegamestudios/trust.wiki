## Overview
In addition to [common Trust behavior](https://github.com/cyritegamestudios/trust/wiki/Summoner#roles), a **Summoner** Trust also:
* Buffs party members with [Hastega II](https://www.bg-wiki.com/ffxi/Hastega_II)
* Buffs party members with [Crystal Blessing](https://www.bg-wiki.com/ffxi/Crystal_Blessing)
* Buffs party members with [Ecliptic Howl](https://www.bg-wiki.com/ffxi/Ecliptic_Howl)
* Buffs party members with [Crimson Howl](https://www.bg-wiki.com/ffxi/Crimson_Howl)
* Uses [Assault](https://www.bg-wiki.com/ffxi/Assault) on the party's target when an [Avatar](https://www.bg-wiki.com/ffxi/Category:Avatar) is summoned and `AutoAssaultMode` is set to `Auto`
* Summons the [Avatar](https://www.bg-wiki.com/ffxi/Category:Avatar) corresponding to the value of `AutoAvatarMode`
* Summons the [Elemental Spirit](https://www.bg-wiki.com/ffxi/Category:Spirit_Pact) corresponding to the element of the current day and uses [Elemental Siphon](https://www.bg-wiki.com/ffxi/Elemental_Siphon) when MP < 20%
* Uses [Myrkr](https://www.bg-wiki.com/ffxi/Myrkr) when MP is below 40% (tip: use an add-on that allows you to weapon skill without being engaged)

## Blood Pact Rage
A **Summoner** can use offensive blood pacts to deal damage to the enemy.

### Physical
Just like weapon skills, blood pacts can be used to make skillchains. By setting `AutoSkillchainMode` to `Auto`, a **Summoner** will automatically choose which blood pacts to use. Alternatively, you can use the skillchain editor to choose specific blood pacts for each step. Note that when using the skillchain editor, you **must** have an avatar out that can actually perform the blood pact.

You can spam blood pacts by setting the default ability under **Settings → Weaponskills → Abilities → Blood Pacts** and setting `AutoSkillchainMode` to `Spam`, or alternatively using the `// trust sc spam blood_pact_name` command (e.g. `// trust sc spam Flaming Crush`).

### Magical
Blood pacts can also be used to magic burst skillchains. When `AutoMagicBurstMode` is set to `Auto`, your avatar will automatically choose a blood pact to magic burst with. **You must have all of the level 75 magical blood pacts, including merit blood pacts, for this to work properly.**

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
| [`AutoHealMode`](https://github.com/cyritegamestudios/trust/wiki/AutoHealMode) | `Emergency` |
| [`AutoTargetMode`](https://github.com/cyritegamestudios/trust/wiki/AutoTargetMode) | `Off` |
| [`MainTrustSettingsMode`](https://github.com/cyritegamestudios/trust/wiki/MainTrustSettingsMode) | `Default` |
| [`AutoMagicBurstMode`](https://github.com/cyritegamestudios/trust/wiki/AutoMagicBurstMode) | `Off` |
| [`AutoAvatarMode`](https://github.com/cyritegamestudios/trust/wiki/AutoAvatarMode) | `Ifrit` |
| [`SubTrustSettingsMode`](https://github.com/cyritegamestudios/trust/wiki/SubTrustSettingsMode) | `Default` |
| [`AutoDetectAuraMode`](https://github.com/cyritegamestudios/trust/wiki/AutoDetectAuraMode) | `Off` |
| [`AutoPullMode`](https://github.com/cyritegamestudios/trust/wiki/AutoPullMode) | `Off` |
| [`AutoEngageMode`](https://github.com/cyritegamestudios/trust/wiki/AutoEngageMode) | `Off` |
| [`SkillchainDelayMode`](https://github.com/cyritegamestudios/trust/wiki/SkillchainDelayMode) | `Off` |
| [`AutoConvertMode`](https://github.com/cyritegamestudios/trust/wiki/AutoConvertMode) | `Off` |
| [`CombatMode`](https://github.com/cyritegamestudios/trust/wiki/CombatMode) | `Off` |
| [`AutoSkillchainMode`](https://github.com/cyritegamestudios/trust/wiki/AutoSkillchainMode) | `Off` |
| [`AutoAssaultMode`](https://github.com/cyritegamestudios/trust/wiki/AutoAssaultMode) | `Off` |
| [`AutoAftermathMode`](https://github.com/cyritegamestudios/trust/wiki/AutoAftermathMode) | `Off` |
| [`AutoBarSpellMode`](https://github.com/cyritegamestudios/trust/wiki/AutoBarspellMode) | `Off` |
| [`AutoFoodMode`](https://github.com/cyritegamestudios/trust/wiki/AutoFoodMode) | `Off` |
| [`AutoFollowMode`](https://github.com/cyritegamestudios/trust/wiki/AutoFollowMode) | `Always` |
| [`AutoBuffMode`](https://github.com/cyritegamestudios/trust/wiki/AutoBuffMode) | `Auto` |
| [`AutoTrustsMode`](https://github.com/cyritegamestudios/trust/wiki/AutoTrustsMode) | `Off` |
| [`AutoEnmityReductionMode`](https://github.com/cyritegamestudios/trust/wiki/AutoEnmityReductionMode) | `Off` |
| [`IpcMode`](https://github.com/cyritegamestudios/trust/wiki/IpcMode) | `All` |

### Default Skillchains

* **Steps:** Auto × 6
* **Skills:** Dagger, Club, Staff, Blood pacts

## Commands
N/A

## Roles
* [**Buffer**](https://github.com/cyritegamestudios/trust/wiki/Buffer)
* [**MagicBurster**](https://github.com/cyritegamestudios/trust/wiki/MagicBurster)
* [**Puller**](https://github.com/cyritegamestudios/trust/wiki/Puller)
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
