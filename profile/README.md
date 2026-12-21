# R5Flowstate

Season 30 and Season 21 Apex, on community servers. Unofficial. You need Apex in your EA library.

[Play](https://r5flowstate.org/getting-started/) - [Launcher](https://github.com/R5Flowstate/launcher/releases/latest) - [Discord](https://r5flowstate.org/discord) - [Credits](https://r5flowstate.org/credits/)

The launcher installs the game, updates it, lists servers, and starts local sessions. The default build is Season 30; Season 21 stays selectable in Settings.

## The game (Season 21 source)

| Repo | What | License |
|---|---|---|
| [s21-r5sdk](https://github.com/R5Flowstate/s21-r5sdk) | SDK. Builds `client.dll` and `server.dll` | Source SDK |
| [s21-platform](https://github.com/R5Flowstate/s21-platform) | Scripts, menus, datatables, cfg, localization | AGPL-3.0 |
| [s21-paks](https://github.com/R5Flowstate/s21-paks) | Repak manifests and build lists for client and dedi paks | MIT |

`s21-r5sdk` keeps the Valve Source SDK terms. See its NOTICE. The MIT grant in `s21-paks` covers the recipes and the assets written for this project. Converted game files in that repo stay with Electronic Arts and Respawn.

## Tools

Extract, convert, pack. Same pipeline that ships the maps.

```
rsx  -->  rmdlconv / R5-AnimConv / bspconv  -->  RePak  -->  game
r5ed -->  maps
SERE -->  ui_fs
melee-modding -->  heirloom mod
```

| Repo | What | License |
|---|---|---|
| [launcher](https://github.com/R5Flowstate/launcher) | Install, update, server browser, local play | MIT |
| [rsx](https://github.com/R5Flowstate/rsx) | Extract and view rpaks, models, banks (S21-S31) | AGPL-3.0 |
| [rmdlconv](https://github.com/R5Flowstate/rmdlconv) | Models to S21 and S30 clients, S3 dedi | GPL-3.0 |
| [R5-AnimConv](https://github.com/R5Flowstate/R5-AnimConv) | Rigs and sequences to S21 and S30 clients, S3 dedi | GPL-3.0 |
| [bspconv](https://github.com/R5Flowstate/bspconv) | Maps to S21 client v51 and S3 dedi v47; S30 v52 input | AGPL-3.0 |
| [r5ed](https://github.com/R5Flowstate/r5ed) | Map editor and rBSP compiler (S21 and S30 maps) | AGPL-3.0 |
| [RePak](https://github.com/R5Flowstate/RePak) | Build S21, S30 and dedi rpaks | MIT |
| [melee-modding](https://github.com/R5Flowstate/melee-modding) | Blender mesh to an installable heirloom mod | MIT |
| [SERE](https://github.com/R5Flowstate/SERE) | RUI node editor (S21 and S30 export) | AGPL-3.0 |
| [ui_fs](https://github.com/R5Flowstate/ui_fs) | Custom RUI pak and module | AGPL-3.0 |

Each repo keeps its upstream license. Issues and pull requests go to the repo they concern.

Not affiliated with Electronic Arts or Respawn Entertainment.
