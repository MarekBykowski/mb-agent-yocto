# Yocto BSP: the user's way of working

For every Yocto BSP project (FVP, R-Car, ...). What belongs to one machine (paths, forks,
branches, boot chain) is in the machine layer's rules, e.g. `.claude/rules/fvp/fvp.md`.

## Project facts

The machine layer's rules have a section "Project facts" with these names. The skills of this
layer (`/diagnose`, `/bsp-sources`, `/teach bitbake`) use them instead of fixed paths:

| Name | What |
|---|---|
| PROJECT | the Yocto project folder (has `layers/` and `build/`) |
| BUILD | the build folder, `PROJECT/build` |
| MACHINE | `MACHINE` in `BUILD/conf/local.conf` |
| IMAGE | the image the user builds |
| DEPLOY | `BUILD/tmp/deploy/images/MACHINE/` |
| USER_LAYER | the user's own layer, under `PROJECT/layers/` |
| BSP_LAYER | the vendor BSP layer for this machine, under `PROJECT/layers/` |
| COMPONENTS | per component: recipe or append (file:line), fork, branch, local clone |
| NOTES | the user's own notes on Yocto (read-only) |

No such section, or a name missing: read it from `BUILD/conf/local.conf` and
`BUILD/conf/bblayers.conf`, and say it is missing.

## Forks, not patches

The user develops U-Boot, TF-A and the kernel on branches in their own forks on GitHub, not with
patches in Yocto, and it stays so:

- USER_LAYER only points the recipes at the forks (`SRC_URI`, branch, `SRCREV = "${AUTOREV}"`);
  `AUTOREV` is on purpose.
- A code change belongs in the fork. A new `.patch` in USER_LAYER is a finding.
- BSP_LAYER's own patches and `.cfg` fragments still apply on top of the fork (its
  `RECIPE_%.bbappend` matches every version). When the fork already has a patch's change,
  `do_patch` fails.
- A commit reaches the build only when it is pushed to the branch the recipe names: bitbake
  fetches from GitHub, never from the local clone.

```
 edit ─▶ commit ─▶ git push github <branch from SRC_URI> ─▶ bitbake IMAGE ─▶ run / flash
  (local clone)                                               (AUTOREV fetches the new
                                                              commit; bitbake -c cleansstate
                                                              RECIPE if it does not)
```

## Finding what is in effect

```sh
cd PROJECT && source layers/openembedded-core/oe-init-build-env build
bitbake-layers show-layers
bitbake-layers show-appends | grep -A3 -E "u-boot|trusted-firmware-a|linux"
bitbake-getvar -r RECIPE SRC_URI          # every assignment, file and line
bitbake -e RECIPE | grep -E "^(PV|SRC_URI|SRCREV)="
bitbake -e virtual/kernel | grep -E "^(PV|SRC_URI|SRCREV_machine|KBRANCH)="
```

- Work dir: `BUILD/tmp/work/<arch>/RECIPE/<version>/` (`temp/log.do_*`, `temp/run.do_*`, the
  unpacked source, `build/`).
- The last build: `BUILD/tmp/log/cooker/MACHINE/console-latest.log`.
- Fetched git mirrors: `BUILD/downloads/git2/`.
