## Overview
Add-on commands let you control the behavior of your Trusts.

### Menu
A full list of commands can be found by opening the **Commands** [menu](https://github.com/cyritegamestudios/trust/wiki/Menu) (Control + Numpad+).

![image](https://github.com/user-attachments/assets/1b7e9be3-f21c-46da-8d96-cf40def15fe6)

![image](https://github.com/user-attachments/assets/8d891802-8821-4f03-b035-97b7afbf0eeb)

### Autocomplete
To quickly browse possibly commands, start typing `// trust` to show matching commands in the autocomplete widget. For example, if you type `// trust mb` you will see all magic burst related commands. To focus on the autocomplete widget, press **Control + Up**. Use the **Up** and **Down** arrow keys to scroll and press **Enter** to copy the command into the chat input.

![image](https://github.com/user-attachments/assets/5f7cb99c-a73b-4b1b-9692-d973e6c352eb)

## General
See [Multi-Boxing](https://github.com/cyritegamestudios/trust/wiki/Multi-Boxing), [Modes](https://github.com/cyritegamestudios/trust/wiki/Modes) and [Roles](https://github.com/cyritegamestudios/trust/wiki/Roles) for more.

### Windower Commands

| Command                           | Action                                                             |
|-----------------------------------|--------------------------------------------------------------------|
| `// trust start`                    | Enables Trust.                                                     |
| `// trust stop`                     | Disables Trust. The Trust will stop performing actions.            |
| `// trust assist party_member_name` | Assists the specified party member, e.g. `// trust assist Nibbler`. |
| `// trust assist me` | Makes all party members assist the player. |
| `// trust follow party_member_name` | Follows the specified party member, e.g. `// trust follow Nibbler`. |
| `// trust follow me` | Makes all party members follow the player. |
| `// trust follow distance` | Follows at the specified distance in yalms, e.g. `// trust follow 6`. |
| `// trust mount all` | Calls a mount on all party members. |
| `// trust mount dismount all` | Dismounts all mounted party members. |
| `// trust sendall windower_command` | Executes the specified command on all IPC enabled players, e.g. `// trust sendall trust start` (see [IpcMode](https://github.com/cyritegamestudios/trust/wiki/IpcMode)).  |
| `// trust send player_name windower_command` | Executes the command on a specified IPC enabled player, e.g. `// trust send Nibbler trust start` (see [IpcMode](https://github.com/cyritegamestudios/trust/wiki/IpcMode)).  |
| `// trust menu` | Opens the [Menu](https://github.com/cyritegamestudios/trust/wiki/Menu) (can also use the [hotkey](https://github.com/cyritegamestudios/trust/wiki/Menu#configuration), numpad+ by default).|
| `// trust cycle mode_name`          | Cycles through possible values for a Mode, e.g. `// trust cycle AutoManeuverMode` |
| `// trust set mode_name mode_value` | Sets a Mode to a specific value, e.g. `// trust set AutoManeuverMode Auto`.       |
| `// trust status`                   | Outputs a list of current Modes and their values.                                 |

                                                                                         
## Remote Commands
Remote commands are special types of commands that allow you to control another player's Trust. This allows you to do things like add yourself to the their party, even if they are AFK.

### Whitelist
Before you are able to run remote commands on another player, they must first add you to their whitelist using the menu under **Config → Remote → Add**.

![image](https://github.com/user-attachments/assets/ed57cf4c-a565-471e-b95e-ba4329dc48c0)

### Windower Commands 
To send a remote command, send the player a tell with one of the following commands.

| Command                            | Action                                                      |
|------------------------------------|-------------------------------------------------------------|
| Any [Trust command](#overview) | E.g. `trust start`, `trust stop`.                           |
| pcmd add, leader, kick, leave      | See [/pcmd](https://ffxiclopedia.fandom.com/wiki/Command/partycmd).         |
| acmd add, leader, leave, kick, breakup           | See [/acmd](https://ffxiclopedia.fandom.com/wiki/Command/alliancecmd). |
| attack, attackoff           | See [/attack](https://ffxiclopedia.fandom.com/wiki/Command/attack), [/attackoff](https://ffxiclopedia.fandom.com/wiki/Command/attackoff). |
| jobability           | Uses a job ability, e.g. `jobability "Berserk" <me>`. |
| magic | Uses a spell, e.g. `magic "Cure IV" <me>`. |
| warp                              | Warps (requires Gearswap warp ring/cudgel shortcut).        |
| refa, refa all                   | Dismisses a player's trusts.                                |

You can combine these commands to control another player's actions using Trust. For example, if you wanted to join a party, you would do:

* `/t Ashylarry trust stop`
* `/t Ashylarry refa all`
* `/t Ashylarry pcmd add Jerry` (requires autojoin)
* `/t Ashylarry trust start`

