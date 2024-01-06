## Overview
The **Barspeller** role is responsible for using [Barspells](https://www.bg-wiki.com/ffxi/Category:Barspell).

## Modes
See [`AutoBarspellMode`](https://github.com/cyritegamestudios/trust/wiki/AutoBarspellMode)

## How it works
A **Barspeller** will remember the last [bar-element](https://www.bg-wiki.com/ffxi/Category:Barspell#Bar-element_Spells) and [bar-status](https://www.bg-wiki.com/ffxi/Category:Barspell#Bar-status_Spells) spell that it casts and re-cast it when it wears off if [`AutoBarspellMode`](https://github.com/cyritegamestudios/trust/wiki/AutoBarspellMode) is set to `Manual`. Note that the barspell must be cast manually the first time. If you cast a different barspell, a **Barspeller** will maintain the new one instead.

## Settings
N/A

## Jobs
* [WHM](https://github.com/cyritegamestudios/trust/wiki/White-Mage)
* [RDM](https://github.com/cyritegamestudios/trust/wiki/Red-Mage)

## Explore the code
* https://github.com/cyritegamestudios/trust/blob/main/addons/Trust/cylibs/trust/roles/barspeller.lua
