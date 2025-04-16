## Overview
**Trust** supports automation for all [22 jobs](https://github.com/cyritegamestudios/trust/wiki/Trusts), allowing you to easily multi-box 6 (or even more) characters with a single add-on. Get help or request a feature in the [Cyrite Game Studios Discord](https://discord.gg/CfPxDy759J).

## Getting Started
❗**Please read this entire wiki page before you use Trust!**
### One-time Setup
1. Follow the instructions in [Getting Started](https://github.com/cyritegamestudios/trust/wiki/Getting-Started) to download and install the latest [version](https://github.com/cyritegamestudios/trust/releases) of [Trust](https://github.com/cyritegamestudios/trust).
2. Run the following commands on **all of your characters**:
  * `// lua r trust` to load **Trust**
  * (optional) `// trust set AutoEnableMode Off` (if you want **Trust** to start `Off` when loading the add-on)
  * `// trust save` (saves changes to your current [profile](https://github.com/cyritegamestudios/trust/wiki/Profiles))

### When loading **Trust**
1. Run the following commands **only on your main**:
  * **(required)** `// trust assist me` to make all nearby party members assist and follow you**
  * (optional) `// trust follow me` to make all nearby party members follow you
  * (optional) `// trust startall` to enable **Trust** on all characters

**without this command, your alts will not attack, debuff or magic burst.

## Assisting
A **Trust** must first have a target in order to perform actions like engaging, magic bursting or weapon skills. The target is determined in two ways:
  1. If the **Trust** is not assisting anyone, the target is the actual monster that the **Trust** is targeting with the in-game cursor. 
  2. If the **Trust** is assisting a party member (set with `// trust assist player_name`, `// trust assist me` on your main, or by clicking the party member name in the party widget), the target is the monster that the party member is targeting with the in-game cursor. 

**If you do not see the target widget, your Trust will not perform any actions on it!**

![image](https://github.com/user-attachments/assets/bbbb2881-b6e8-4ddf-b442-107117f863d7)

## Settings
To customize your Trust, open the [menu](https://github.com/cyritegamestudios/trust/wiki/Commands#menu) by pressing **Control + Numpad+**.

![image](https://github.com/user-attachments/assets/98b877ac-65bf-46cb-9426-d84f25f7c8f6)


## Commands
Below are commonly used multi-boxing commands. See [Commands](https://github.com/cyritegamestudios/trust/wiki/Commands) for all commands or by opening the [Commands menu](https://github.com/cyritegamestudios/trust/wiki/Commands#menu):

| Command                           | Action                                                             |
|-----------------------------------|--------------------------------------------------------------------|
| `// trust assist party_member_name` | Assists the specified party member, e.g. `// trust assist Nibbler`. |
| `// trust assist me` | Makes all other players assist this player ([IpcMode](https://github.com/cyritegamestudios/trust/wiki/IpcMode) must be set to `All` or `Receive` on the receiver). |
| `// trust follow me` | Makes all other players follow this player ([IpcMode](https://github.com/cyritegamestudios/trust/wiki/IpcMode) must be set to `All` or `Receive` on the receiver). |
| `// trust follow stopall` | Stops following on all other players. |
| `// trust follow party_member_name` | Follows the specified party member, e.g. `// trust follow Nibbler`. |
| `// trust follow clear` | Stop following the party member currently being followed. |
| `// trust follow distance` | Follows at the specified distance in yalms, e.g. `// trust follow distance 1`. |
| `// trust warp all` | Calls `/warp` on all party members (GearSwap required to handle warp). |
| `// trust stopall` | Sets Trust to `Off` on all other **Trusts** with `IpcMode` set to `All` or `Receive`.  |
| `// trust startall` | Sets Trust to `On` on all other **Trusts** with `IpcMode` set to `All` or `Receive`.  |
| `// trust sendall trust toggle` | Toggles Trust on all other **Trusts** with `IpcMode` set to `All` or `Receive`.  |
| `// trust sendall windower_command` | Executes any [Commands](https://github.com/cyritegamestudios/trust/wiki/Commands) on all IPC enabled players, e.g. `// trust sendall trust set AutoEngageMode Auto` (see [IpcMode](https://github.com/cyritegamestudios/trust/wiki/IpcMode)).  |

## Migrating to Trust
If you are a multi-boxer, you are likely already using several add-ons and custom scripts for things like healing, following, singing, rolling, etc. **Trust** consolidates all of this functionality into a single addon-on, allowing you to use fewer add-ons. Below are the add-ons that you **no longer need to use**:

| Add-on                           | Trust replacement                                                             |
|-----------------------------------|--------------------------------------------------------------------|
| EasyFarm | See [Trust](https://github.com/cyritegamestudios/trust/wiki). |
| FastFollow | See [Follower](https://github.com/cyritegamestudios/trust/wiki/Follower). |
| Singer | See [Singer](https://github.com/cyritegamestudios/trust/wiki/Singer). |
| Healbot, Cure Please | See [Healer](https://github.com/cyritegamestudios/trust/wiki/Healer), [StatusRemover](https://github.com/cyritegamestudios/trust/wiki/StatusRemover). |
| Rollbot, Roller | See [Roller](https://github.com/cyritegamestudios/trust/wiki/Roller). |
| AutoRA | See [Shooter](https://github.com/cyritegamestudios/trust/wiki/Shooter). |
| AutoWS, autoSC | See [Skillchainer](https://github.com/cyritegamestudios/trust/wiki/Skillchainer). |
| autoMB | See [Nuker](https://github.com/cyritegamestudios/trust/wiki/Nuker), [MagicBurster](https://github.com/cyritegamestudios/trust/wiki/MagicBurster). |
| attackwithme | See [Attacker](https://github.com/cyritegamestudios/trust/wiki/Attacker). |
| AutoPUP | See [Puppetmaster](https://github.com/cyritegamestudios/trust/wiki/Puppetmaster). |

## Tips
Below are some common multi-box scenarios and how to accomplish them with **Trust**:

### Battle
Use this when you want your party to attack what you are attacking or in areas like Dynamis, Omen or Sheol C where you want to avoid running into a pack of mobs inadvertently.
  * Assist a party member.
  * Engage/disengage when they do.
  * Switch targets when they do.
  * Stand where they are standing in battle.

1. `// trust assist party_member_name true` (or `// trust sendall trust assist party_member_name true` to update for all **Trusts**).
2. (optional) `// trust save` (to save changes to the current [profile](https://github.com/cyritegamestudios/trust/wiki/Profiles).

## What's Next
It's highly recommended you read up on configuring your Trust with [Profiles](https://github.com/cyritegamestudios/trust/wiki/Profiles), [Job Settings](https://github.com/cyritegamestudios/trust/wiki/Job-Settings) and [Modes](https://github.com/cyritegamestudios/trust/wiki/Modes).