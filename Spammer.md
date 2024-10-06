## Overview
A **Spammer** will automatically use the same weapon skill repeatedly. Mutually exclusive with [Skillchainer](https://github.com/cyritegamestudios/trust/wiki/Skillchainer) and [Cleaver](https://github.com/cyritegamestudios/trust/wiki/Cleaver).

## Modes
See [`AutoSkillchainMode`](https://github.com/cyritegamestudios/trust/wiki/AutoSkillchainMode)

## How it works
When [`AutoSkillchainMode`](https://github.com/cyritegamestudios/trust/wiki/AutoSkillchainMode) is set to `Spam`, a **Spammer** will automatically use the same weapon skill repeatedly. By default, the highest level weapon skill (the last weapon skill to appear in the in-game weapon skills list) will be used. This can be configured via **Trust** commands or the weapon skills settings editor.
 
## Settings
You can edit the default weapon skill to use when spamming using the UI under **Settings → Weaponskills → Abilities**.

![image](https://github.com/cyritegamestudios/trust/assets/123847593/057076f0-ede7-4f0b-afbe-acd9334c342a)
![image](https://github.com/cyritegamestudios/trust/assets/123847593/95f97184-a056-4397-a822-b2f8a2242dda)

## Commands
| Command                           | Action                                                             |
|-----------------------------------|--------------------------------------------------------------------|
| `// trust sc spam [weaponskill_name] (optional)`                   | Automatically spam a single weapon skill. Optionally specify the weapon skill to spam (e.g. `// trust sc spam Savage Blade`, case sensitive), otherwise it will automatically be determined. If absent, toggles [`AutoSkillchainMode`](https://github.com/cyritegamestudios/trust/wiki/AutoSkillchainMode) between `Spam` and `Off`.    |
| `// trust sc mintp`                   | Set the TP threshold when `AutoSkillchainMode` is set to `Spam`    |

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
* https://github.com/cyritegamestudios/trust/blob/main/cylibs/trust/roles/spammer.lua
