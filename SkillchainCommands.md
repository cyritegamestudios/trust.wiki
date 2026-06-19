## Overview
Commands for configuring automatic skillchains, aftermath, spam settings, and skillchain building helpers.

## Commands
| Command                           | Action                                                             |
|-----------------------------------|--------------------------------------------------------------------|
| `// trust sc` | Toggle skillchains on and off. |
| `// trust sc off` | Disable skillchains. |
| `// trust sc auto` | Automatically make skillchains. |
| `// trust sc cleave` | Cleave monsters. |
| `// trust sc clear` | Clear the skillchain and set all steps to auto. |
| `// trust sc reload` | Reload skillchain settings from file. |
| `// trust sc save` | Save skillchain settings changes to file. |
| `// trust sc spam [weapon_skill_name]` | Spam the same weapon skill, optionally setting the weapon skill. |
| `// trust sc mintp tp_amount` | Set the minimum TP for spamming. |
| `// trust sc am [mode_value]` | Prioritize maintaining aftermath. |
| `// trust sc set step_num ability_name` | Set a step of a skillchain. |
| `// trust sc next weapon_skill_name` | Find weapon skills that skillchain with the given weapon skill. |
| `// trust sc build property_name [num_steps]` | Build a skillchain with the current equipped weapon. |

## Source
[SkillchainCommands.lua](https://github.com/cyritegamestudios/trust/blob/main/commands/SkillchainCommands.lua)
