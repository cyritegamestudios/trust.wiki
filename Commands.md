## Overview
Add-on commands let you perform actions like starting and stopping Trust. A full list of commands can be found in the **Commands** menu.

![image](https://github.com/user-attachments/assets/1b7e9be3-f21c-46da-8d96-cf40def15fe6)

## Autocomplete
To quickly browse possibly commands, start typing `// trust` to show the autocomplete widget with matching commands. For example, if you type `// trust mb` you will see all magic burst related commands. To focus on the autocomplete widget, press **Control + Up**. Use the **Up** and **Down** arrow keys to scroll and press **Enter** to copy the command into the chat input.

![image](https://github.com/user-attachments/assets/96bc7887-2e3f-481f-9f7f-53a97403e0b6)


## General
The following are essential commands that allow you to start and stop Trust and more. For a list of useful multi-boxing commands, see [Multi-Boxing](https://github.com/cyritegamestudios/trust/wiki/Multi-Boxing).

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
| `// trust sendall windower_command` | Executes the specified command on all IPC enabled players, e.g. `// trust sendall trust start` (see [IpcMode](https://github.com/cyritegamestudios/trust/wiki/IpcMode)).  |
| `// trust send player_name windower_command` | Executes the command on a specified IPC enabled player, e.g. `// trust send Nibbler trust start` (see [IpcMode](https://github.com/cyritegamestudios/trust/wiki/IpcMode)).  |
| `// trust menu` | Opens the [Menu](https://github.com/cyritegamestudios/trust/wiki/Menu) (can also use the [hotkey](https://github.com/cyritegamestudios/trust/wiki/Menu#configuration), numpad+ by default).|
 
See [Commands](https://github.com/cyritegamestudios/trust/wiki/Commands#roles), [Shortcuts](https://github.com/cyritegamestudios/trust/wiki/Shortcuts) for more.


## Modes
See [Modes](https://github.com/cyritegamestudios/trust/wiki/Modes).  

### Menus
![image](https://github.com/user-attachments/assets/dd62282d-3424-4a34-9842-d33bd2049cb5)

### Windower Commands  

| Command                           | Action                                                                            |
|-----------------------------------|-----------------------------------------------------------------------------------|
| `// trust cycle mode_name`          | Cycles through possible values for a Mode, e.g. `// trust cycle AutoManeuverMode` |
| `// trust set mode_name mode_value` | Sets a Mode to a specific value, e.g. `// trust set AutoManeuverMode Auto`.       |
| `// trust status`                   | Outputs a list of current Modes and their values.                                 |

## Roles
### Menus
N/A

### Windower Commands
See [Roles](https://github.com/cyritegamestudios/trust/wiki/Roles).
                                                                                         
## Remote Commands
You can execute commands remotely on a player using Trust. This allows you to do things like add yourself to the player's party, even if they are AFK.

### Whitelist
For safety reasons, you must be in a player's remote command whitelist in order to execute remote commands on their player. Additionally, there is a strict list of commands that are able to be executed.

### Menu  
N/A

### Windower Commands 
To send a remote command, send the player a tell with one of the following commands.

| Command                            | Action                                                      |
|------------------------------------|-------------------------------------------------------------|
| Any [Trust command](#overview) | E.g. `trust start`, `trust stop`.                           |
| pcmd add player_name              | Adds a player to the party, e.g. `pcmd add Jerry`.         |
| pcmd remove player_name           | Removes a player from the party, e.g. `pcmd remove Jerry`. |
| warp                              | Warps (requires Gearswap warp ring/cudgel shortcut).        |
| refa, refa all                   | Dismisses a player's trusts.                                |

You can combine these commands to control another player's actions using Trust. For example, if you wanted to join a party, you would do:

* `/t Ashylarry trust stop`
* `/t Ashylarry refa all`
* `/t Ashylarry pcmd add Jerry` (requires autojoin)
* `/t Ashylarry trust start`

