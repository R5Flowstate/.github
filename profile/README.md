# R5Flowstate

Season 21 Apex, on community servers. Unofficial. You need Apex in your EA library.

[Play](https://r5flowstate.org/getting-started/) · [Launcher](https://github.com/R5Flowstate/launcher/releases/latest) · [Discord](https://r5flowstate.org/discord) · [Credits](https://r5flowstate.org/credits/)

The launcher installs the game, updates it, lists servers, and starts local sessions. Game files go in a folder you pick. They never live inside the launcher.

## Tools

Extract, convert, pack. Same pipeline that ships the maps.

```
rsx  -->  rmdlconv / R5-AnimConv / bspconv  -->  RePak  -->  game
          SERE  -->  ui_fs
```

| Repo | What | License |
|---|---|---|
| [launcher](https://github.com/R5Flowstate/launcher) | Install, update, server browser, local play | MIT |
| [rsx](https://github.com/R5Flowstate/rsx) | Extract and view rpaks, models, banks | AGPL-3.0 |
| [rmdlconv](https://github.com/R5Flowstate/rmdlconv) | Models to S21 client and S3 dedi | GPL-3.0 |
| [R5-AnimConv](https://github.com/R5Flowstate/R5-AnimConv) | Rigs and sequences, same two targets | GPL-3.0 |
| [bspconv](https://github.com/R5Flowstate/bspconv) | Maps to S21 client v51 and S3 dedi v47 | AGPL-3.0 |
| [RePak](https://github.com/R5Flowstate/RePak) | Build S21 and dedi rpaks | MIT |
| [SERE](https://github.com/R5Flowstate/SERE) | RUI node editor | AGPL-3.0 |
| [ui_fs](https://github.com/R5Flowstate/ui_fs) | Custom RUI pak and module | AGPL-3.0 |

Each repo keeps its upstream license. Issues and pull requests go to the repo they concern.

Not affiliated with Electronic Arts or Respawn Entertainment.
