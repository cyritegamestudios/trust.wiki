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

You can spam blood pacts by setting the default ability under **Settings → Weaponskills → Abilities → Blood Pacts** and setting `AutoSkillcainMode` to `Spam`, or alternatively using the `// trust sc spam blood_pact_name` command (e.g. `// trust sc spam Flaming Crush`).

### Magical
Blood pacts can also be used to magic burst skillchains. When `AutoMagicBurstMode` is set to `Auto`, your avatar will automatically choose a blood pact to magic burst with. **You must have all of the level 75 magical blood pacts, including merit blood pacts, for this to work properly.**

## Settings
To override the default settings, use the [menu](https://github.com/cyritegamestudios/trust/wiki/Menu).

## Commands
N/A

## Roles
* [**Attacker**](https://github.com/cyritegamestudios/trust/wiki/Attacker)
* [**CombatMode**](https://github.com/cyritegamestudios/trust/wiki/CombatMode)
* [**Eater**](https://github.com/cyritegamestudios/trust/wiki/Eater)
* [**Evader**](https://github.com/cyritegamestudios/trust/wiki/Evader)
* [**Follower**](https://github.com/cyritegamestudios/trust/wiki/Follower)
* [**MagicBurster**](https://github.com/cyritegamestudios/trust/wiki/MagicBurster)
* [**Nuker**](https://github.com/cyritegamestudios/trust/wiki/Nuker)
* [**Skillchainer**](https://github.com/cyritegamestudios/trust/wiki/Skillchainer)
* [**Targeter**](https://github.com/cyritegamestudios/trust/wiki/Targeter)
* [**Truster**](https://github.com/cyritegamestudios/trust/wiki/Truster)