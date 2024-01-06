## Overview
Sing songs on party members individually with [Pianissimo](https://www.bg-wiki.com/ffxi/Pianissimo).

## Values
| Value                  | Description                                                                                                                                                                                                        |
|------------------------|-------------------------|
| `Off`     | Do not use Pianissimo | 
| `Merged`     | Merge [`Songs`](https://github.com/cyritegamestudios/trust/blob/main/addons/Trust/data/BRD.lua#L50) and [`PartyBuffs`](https://github.com/cyritegamestudios/trust/blob/main/addons/Trust/data/BRD.lua#L37) and attempt to keep the resulting list of songs on each party member, using Pianissimo when necessary (use this for monsters who dispel to re-apply songs)
| `Override`     | Only attempt to keep songs defined in [`PartyBuffs`](https://github.com/cyritegamestudios/trust/blob/main/addons/Trust/data/BRD.lua#L37) on each party member (use this when singing fewer songs is more important than keeping all songs on the entire party)    |

## Roles
[Singer](https://github.com/cyritegamestudios/trust/wiki/Singer)