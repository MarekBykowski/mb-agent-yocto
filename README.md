# mb-agent-yocto

The Yocto layer for [mb-agent](https://github.com/MarekBykowski/mb-agent): what every Yocto BSP
project has in common, whatever the machine (FVP, R-Car, ...). A machine layer
(e.g. [mb-agent-fvp](https://github.com/MarekBykowski/mb-agent-fvp)) depends on it and gives the
machine's facts.

```
base           explain, teach, learn, recap, what-next, review-commit, ...
 └─ yocto      diagnose, bsp-sources, teach bitbake, review rules for U-Boot, TF-A, Yocto layers
     ├─ fvp    Project facts, boot chain, start, boot-log, machine-options, teach u-boot
     └─ ...    another machine: its own facts and skills
```

## Install

This layer needs [mb-agent](https://github.com/MarekBykowski/mb-agent) (the base layer); see its
README. Clone it, then add it to the project before the machine layer:

```sh
git clone https://github.com/MarekBykowski/mb-agent-yocto.git ~/fvp/repos/mb-agent-yocto
cd ~/fvp/yocto-new
mb-agent.sh add-layer ~/fvp/repos/mb-agent-yocto
```

## Update

```sh
git -C ~/fvp/repos/mb-agent-yocto pull
cd ~/fvp/yocto-new
mb-agent.sh update
```

## A machine layer

Its `LAYER.conf` has `DEPENDS=yocto`, and its `rules/NAME.md` has a section "Project facts" with
PROJECT, BUILD, MACHINE, IMAGE, DEPLOY, USER_LAYER, BSP_LAYER, COMPONENTS and NOTES (see
`rules/yocto.md`). The skills here use those names instead of fixed paths.

## Files

```
LAYER.conf                 # NAME=yocto PRIORITY=5 DEPENDS=base
rules/yocto.md             # loaded in every session: Project facts, forks not patches,
                           # the daily cycle, finding what is in effect
data/review/yocto.md       # rules for /review-commit: U-Boot, TF-A, Yocto layers, the user's layer
data/teach/bitbake.md      # learning path for /teach bitbake, built on the user's notes (NOTES)
.learning/teach/*.md       # your progress, written by /teach; ignored by git, never pushed
skills/diagnose/           # /diagnose: why a bitbake build failed
skills/bsp-sources/        # /bsp-sources: recipe, fork branch, built commit, unpushed commits
```
