# Overview
Windower add-on commands let you perform actions like starting and stopping Trust. Some of these commands can also be performed using the UI. **For a list of all commands, use `// trust commands`.**

## General
### Menus
![ui_1](https://github.com/cyritegamestudios/trust/assets/123847593/3adc79d0-cb10-40bd-9d33-5b97edd1abd4)

### Windower Commands

| Command                           | Action                                                             |
|-----------------------------------|--------------------------------------------------------------------|
| `// trust start`                    | Enables Trust.                                                     |
| `// trust stop`                     | Disables Trust. The Trust will stop performing actions.            |
| `// trust reload`                   | Reloads the addon and resets all loaded settings to the default.   |
| `// trust assist party_member_name` | Assists the specified party member, e.g. `// trust assist Nibbler`. |
| `// trust follow party_member_name` | Follows the specified party member, e.g. `// trust follow Nibbler`. |
| `// trust follow distance` | Follows at the specified distance in yalms, e.g. `// trust follow 6`. |
| `// trust sendall windower_command` | Executes the specified command on all IPC enabled players, e.g. `// trust sendall trust start` (see [IpcMode](https://github.com/cyritegamestudios/trust/wiki/IpcMode)).  |
| `// trust send player_name windower_command` | Executes the command on a specified IPC enabled player, e.g. `// trust send Nibbler trust start` (see [IpcMode](https://github.com/cyritegamestudios/trust/wiki/IpcMode)).  |
| `// trust menu` | Opens the addon [Menu](https://github.com/cyritegamestudios/trust/wiki/Menu) (can also use the [hotkey](https://github.com/cyritegamestudios/trust/wiki/Menu#configuration), numpad+ by default).|
 
See [Commands](https://github.com/cyritegamestudios/trust/wiki/Commands#roles), [Shortcuts](https://github.com/cyritegamestudios/trust/wiki/Shortcuts) for more.


## Modes
See [Modes](https://github.com/cyritegamestudios/trust/wiki/Modes).  

### Menus
![menu_2 2](https://github.com/cyritegamestudios/trust/assets/123847593/bb9b9b0b-bf7d-4557-9e1b-df7c891b2d5f)

### Windower Commands  

| Command                           | Action                                                                            |
|-----------------------------------|-----------------------------------------------------------------------------------|
| `// trust cycle mode_name`          | Cycles through possible values for a Mode, e.g. `// trust cycle AutoManeuverMode` |
| `// trust set mode_name mode_value` | Sets a Mode to a specific value, e.g. `// trust set AutoManeuverMode Auto`.       |
| `// trust save mode_name`        | Saves a configuration of Modes values for the current job. If `mode_name` is specified, creates a new configuration. Otherwise, overrides the current trust mode set (value of `TrustMode`). |
| `// trust cycle TrustMode`       | Cycles through all trust modes created with `// trust save mode_name` |
| `// trust status`                   | Outputs a list of current Modes and their values.                                 |
| `// trust set MainTrustSettingsMode mode_value` | Sets which job settings set should be used for the main job.       |
| `// trust set SubTrustSettingsMode mode_value` | Sets which job settings set should be used for the sub job.       |

## Roles
### Menus
N/A

### Windower Commands
* [Follower](https://github.com/cyritegamestudios/trust/wiki/Follower#commands)
* [Shortcuts](https://github.com/cyritegamestudios/trust/wiki/Shortcuts)

## Settings
### Menus
See [Modes](https://github.com/cyritegamestudios/trust/wiki/Commands/#menus-1).

### Windower Commands 
See [Settings](https://github.com/cyritegamestudios/trust/wiki/Settings).                                                                                           

## Debugging
### Menu
![menu_2 5](https://github.com/cyritegamestudios/trust/assets/123847593/b0f49958-1515-4681-8168-cfc0ffd905a2)

### Windower Commands  

| Commands | Action                                                                   |
|------------------|--------------------------------------------------------------------------|
| `// trust debug`   | Will display a list of actions in the queue as well as basic debug info. |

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
| /pcmd add player_name              | Adds a player to the party, e.g. `/pcmd add Jerry`.         |
| /pcmd remove player_name           | Removes a player from the party, e.g. `/pcmd remove Jerry`. |
| /warp                              | Warps (requires Gearswap warp ring/cudgel shortcut).        |
| /refa, /refa all                   | Dismisses a player's trusts.                                |

You can combine these commands to control another player's actions using Trust. For example, if you wanted to join a party, you would do:

* `/t Ashylarry trust stop`
* `/t Ashylarry /refa all`
* `/t Ashylarry /pcmd add Jerry` (requires autojoin)
* `/t Ashylarry trust start`

