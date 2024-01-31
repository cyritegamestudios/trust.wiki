## Overview
A **Cleaver** will automatically determine and use AOE weapon skills repeatedly. Mutually exclusive with [Skillchainer](https://github.com/cyritegamestudios/trust/wiki/Skillchainer) and [Spammer](https://github.com/cyritegamestudios/trust/wiki/Spammer).

## Modes
See [`AutoSkillchainMode`](https://github.com/cyritegamestudios/trust/wiki/AutoSkillchainMode)

## How it works
When [`AutoSkillchainMode`](https://github.com/cyritegamestudios/trust/wiki/AutoSkillchainMode) is set to `Cleave`, a **Cleaver** will automatically use AOE weapon skills available on the current equipped weapon repeatedly. If no AOE weapon skills are available (e.g. Great Katana), no weapon skills will be used. Note that the following are the only AOE weapon skills currently available in the game: `Aeolian Edge`, `Cyclone`, `Earth Crusher`, `Spinning Scythe`, `Spinning Attack`, `Shockwave`, `Circle Blade`, `Fell Cleave`, `Sonic Thrust`.
 
## Settings
N/A

## Commands
| Command                           | Action                                                             |
|-----------------------------------|--------------------------------------------------------------------|
| `// trust sc cleave`                   | Automatically spam AOE weapon skills. Toggles [`AutoSkillchainMode`](https://github.com/cyritegamestudios/trust/wiki/AutoSkillchainMode) between `Cleave` and `Off`.    |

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
* https://github.com/cyritegamestudios/trust/blob/main/cylibs/trust/roles/cleaver.lua
