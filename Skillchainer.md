## Overview
A **Skillchainer** will automatically initiate or participate in skillchains with party members.

## Modes
See [`AutoSkillchainMode`](https://github.com/cyritegamestudios/trust/wiki/AutoSkillchainMode), [`SkillchainPropertyMode`](https://github.com/cyritegamestudios/trust/wiki/SkillchainPropertyMode), [`SkillchainDelayMode`](https://github.com/cyritegamestudios/trust/wiki/SkillchainDelayMode), [`SkillchainAssistantMode`](https://github.com/cyritegamestudios/trust/wiki/SkillchainAssistantMode), [`AutoAftermathMode`](https://github.com/cyritegamestudios/trust/wiki/AutoAftermathMode)

## How it works
By default, a **Skillchainer** will prioritize making 3-step Light and Darkness skillchains, automatically choosing the appropriate **Weapon Skill**, **Blood Pact** or **Spell** to use at each step. You can customize which skillchain a **Skillchainer** makes in the menu under **Settings → Weaponskills → Modes → Skillchain → Properties**  or by modifying [`SkillchainPropertyMode`](https://github.com/cyritegamestudios/trust/wiki/SkillchainPropertyMode) directly. If you are unfamiliar with [Skillchains](https://www.bg-wiki.com/ffxi/Category:Skillchain) or weapon skill properties, it is strongly recommended that you [read up on it](https://www.bg-wiki.com/ffxi/Category:Skillchain) first.

### Skillchaining
When `AutoSkillchainMode` is set to `Auto`, a **Skillchainer** will attempt to create and participate in skillchains with party members. For each step of the skillchain, you can instruct your Trust to:
  * Automatically determine which weapon skill to use (**recommended**)
  * Use a specific weapon skill
  * Skip a step to let a party member perform a weapon skill

**Tip: it is rarely necessary to specify all steps of the skillchain. Try overriding as few steps as possible to get the desired skillchain. For example, to force a 4-step Radiance on Warrior you only need to set the first weapon skill to Full Break or Steel Cyclone and it will do the rest.**

### Spamming
When `AutoSkillchainMode` is set to `Spam`, a **Skillchainer** will instead spam a single weapon skill. By default, it will choose a weapon skill on its own, however you can spam a specific weapon skill using `// trust sc spam WeaponSkillName`, e.g. `// trust sc spam Savage Blade`. Use this in situations where party members are not making skillchains (e.g. spamming Savage Blade).

### Cleaving
When `AutoSkillchainMode` is set to `Cleave`, a **Skillchainer** will instead automatically spam whichever AOE weapon skill it has access to on the current equipped weapon. Use this in situations where you want to cleave mobs with weapon skills like [Fell Cleave](https://www.bg-wiki.com/ffxi/Fell_Cleave) in Omen.
 
## Settings
You can edit weapon skill settings using the UI under **Settings → Weaponskills**.
 
![image](https://github.com/cyritegamestudios/trust/assets/123847593/9f494607-fb22-49b8-aaa1-eea5ad5b07ea)

### Creating Skillchains
While the default settings are sufficient for most cases, you can build custom skillchains using the UI under **Settings → Weaponskills → Skillchains**. 

![image](https://github.com/cyritegamestudios/trust/assets/123847593/9061b4a8-d159-4fc9-8d24-d27bc9535178)

### Blacklisting
You can blacklist specific weapon skills using the UI under **Settings → Weaponskills → Abilities → Combat Skill → Blacklist**. The **Skillchainer** will avoid using these weapon skills when automatically making skillchains. AOE weapon skills do not need to be blacklisted--they will never be used unless `AutoSkillchainMode` is set to `Cleave`.

![image](https://github.com/cyritegamestudios/trust/assets/123847593/a8c77a5a-a09c-44f6-a1b3-432d34c233ca)


## Commands
| Command                           | Action                                                             |
|-----------------------------------|--------------------------------------------------------------------|
| `// trust sc auto`                    | Automatically make skillchains. Equivalent of `// trust set AutoSkillchainMode Auto`.                                                     |
| `// trust sc cleave`                     | Automatically cleave. Equivalent of `// trust set AutoSkillchainMode Cleave`.            |
| `// trust sc spam [weaponskill_name] (optional)`                   | Automatically spam a single weapon skill. Optionally specify the weapon skill to spam, otherwise it will automatically be determined. Equivalent of `// trust set AutoSkillchainMode Spam`.    |
| `// trust sc am` | Automatically keep Aftermath up. Equivalent of `// trust set AutoAftermathMode Auto`.  |
| `// trust sc set step_num weaponskill_name` | Updates the skillchain settings to use a specific weapon skill at the given step. |
| `// trust sc next weapon_skill_name` | Tells you which weapon skills can be used after the given weapon skill to make a skillchain, e.g. `// trust sc next Torcleaver` |
| `// trust sc build property_name num_steps` | Builds a skillchain with `num_steps` of the specified property, e.g. `// trust sc build LightLv4 4`  |
| `// trust sc clear` | Resets all steps of the skillchain to be automatically determined.  |
| `// trust sc reload` | Reloads skillchain settings from file, discarding all unsaved changes. |
| `// trust sc save` | Saves all changes to skillchain settings to file. |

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
* https://github.com/cyritegamestudios/trust/blob/main/addons/libs/cylibs/trust/roles/skillchainer.lua
