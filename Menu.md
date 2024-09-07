## Overview
The Trust menu allows you to view information and configure the behavior of your Trust using a UI instead of Windower commands. There are separate menus for your main and sub job, which you can navigate to from the main menu.  
![image](https://github.com/cyritegamestudios/trust/assets/123847593/44707341-95cf-4df0-8e03-a6f36b3e0d70)  

## Configuration
By default, you can open the Trust menu using the **+ button on the numpad**. You can configure this button by modifying the `menu_key` tag in `Trust/data/settings.xml`. If you do not see this tag in your `settings.xml`, delete your `settings.xml` file and reload Trust with `// lua r trust`.

## Status
View information about the party and battle target and configure Trust behavior.
### Party 
* View party member buffs
* Click on a party member to follow and assist them in battle
* Click on an "Empty" slot to summon Alter Egos defined in `Trust/data/settings.xml`.

### Buffs
* View buffs your Trust will apply to themselves and party members
* Self buffs highlighted in yellow are currently active

### Debuffs
* View debuffs your Trust will apply to the party's current battle target
* Debuffs highlighted in yellow are currently active

### Modes
View and configure Trust behaviors with [Modes](https://github.com/cyritegamestudios/trust/wiki/Modes).
* Click on Modes to cycle between values
* Click on `TrustMode` to cycle between Mode sets
* Click on `MainTrustSettingsMode` to cycle between main job settings
* Click on `SubTrustSettingsMode` to cycle between sub job settings

## Settings
Edit job settings (still a work in progress).
### Abilities
* Add job abilities (e.g. Berserk, Warcry)
* Remove job abilities

### Buffs
* Add new buffs
* Remove buffs
* Edit current buffs (e.g. job filters, conditions)

### Debuffs
* Add new debuffs
* Remove debuffs
* Edit current debuffs (e.g. job filters, conditions)

### Weaponskills
* Specify weaponskills to use in conjunction with [Skillchainer](https://github.com/cyritegamestudios/trust/wiki/Skillchainer) role
* Change priority (order) of weaponskills

## Help
Find out more information about how to use Trust and troubleshooting.
### Debug
* View current and pending actions in the Trust's action queue