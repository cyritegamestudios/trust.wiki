## Overview
The **Puller** role is responsible for pulling mobs for the party to battle.

## Modes
See [`AutoPullMode`](https://github.com/cyritegamestudios/trust/wiki/AutoPullMode)

## How it works
A **Puller** will pull specific mobs for the party to fight. In order to pull a mob, it must be added to the whitelist in `addons/Trust/data/settings.xml` and must be unclaimed and in range. To add a new mob, append it to the list of mobs in `battle.targets`. The **main job** of the **Puller** determines which action will be used to pull. For example, a Rune Fencer will use Flash, a Warrior will use Provoke and a Corsair will used ranged attack. If that job has no means of pulling, the **sub job** will be used. If neither the **main job** nor **sub job** has a valid action to pull, the **Puller** will engage and approach the target. For job abilities, the target must be < 17 yalms away and for all other actions it must be < 18 yalms away. As of this time, these **cannot** be configured.

### Fighting a single target
When `AutoPullMode` is set to `Auto`, the **Puller** will pull a new target provided there are no mobs claimed by the party or targeting party members. When using `Auto`, ensure that only **one** Trust has `AutoPullMode` set to `Auto`.

### Fighting multiple targets simultaneously
For advanced users, you can enable the **Puller** role on multiple party members, allowing your party to fight multiple targets simultaneously. This can be useful when pairing off a party of 6 into groups of 3 to maximize Capacity or Exemplar Points earned. When `AutoPullMode` is set to `Multi`, each **Puller** will pull its own target regardless of whether the rest of the party is already fighting a monster. The maximum number of targets the party will fight simultaneously is equal to the number of **Pullers** with `AutoPullMode` set to `Multi`. When using `Muti`, ensure that **all other pullers** have `AutoPullMode` set to `Multi` as well.

### Auto targeting
When `AutoPullMode` is set to `Target`, the **Puller** will automatically engage the mob that it is currently targeting. Note that it will **not** proactively target a mob itself.

### Alter Egos

If [`AutoTrustsMode`](https://github.com/cyritegamestudios/trust/wiki/AutoTrustsMode) is set to `Auto`, a **Puller** will **not** pull until all Alter Egos have been summoned. See the [Truster](https://github.com/cyritegamestudios/trust/wiki/Truster) role for more details.

## Settings
Example settings from `addons/Trust/data/settings.xml`:

```
<battle>
  <targets>Locus Colibri, Apex Crawler, Locus Crab</targets>
</battle>
```

## Jobs
* BLM
* BLU
* BRD
* ~~BST~~
* COR
* ~~DNC~~
* ~~DRG~~
* DRK
* ~~GEO~~
* ~~MNK~~
* ~~NIN~~
* PLD
* ~~PUP~~
* RDM
* RNG
* RUN
* ~~SAM~~
* SCH
* ~~SMN~~
* ~~THF~~
* WAR
* [WHM](https://github.com/cyritegamestudios/trust/wiki/WHM)

## Explore the code
* https://github.com/cyritegamestudios/trust/blob/main/addons/libs/cylibs/trust/roles/puller.lua
