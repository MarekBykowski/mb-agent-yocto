# Learning path: BitBake on this project

Read by `/teach bitbake`, `/teach bitbake map` and `/recap bitbake`.

For any Yocto project; every step is done on the project in use, on the user's U-Boot, TF-A and
kernel. The capital names (PROJECT, BUILD, MACHINE, IMAGE, DEPLOY, USER_LAYER, BSP_LAYER,
COMPONENTS, NOTES) come from "Project facts" in the machine layer's rules (e.g.
`.claude/rules/fvp/fvp.md`). The examples in brackets are from FVP (`fvp-base`, meta-arm,
`meta-arm-marek`): on another machine, find the same thing there (its U-Boot recipe, its BSP
layer's `u-boot_%.bbappend`, ...) and say what differs. Commands run after
`cd PROJECT && source layers/openembedded-core/oe-init-build-env build`; the user runs them.

The user's own notes (NOTES, read-only, older projects: meta-cxl, corstone, nanbield). Each step
names the note it builds on. When a note is out of date, say what changed and why, and propose
the corrected line; the user edits the wiki. Known:
- `SRC_URI_append` is the old syntax: since Yocto 3.4 (honister) it is `SRC_URI:append`, and
  whinlatter rejects the old one.
- The notes assume a `poky/` checkout; a project without poky has separate `layers/`.
- Paths and aliases (`/home/bykowmar/...`) are from other machines.

Manuals in the tree: `layers/bitbake/doc/bitbake-user-manual/` (metadata syntax:
`bitbake-user-manual-metadata.rst`, fetching: `bitbake-user-manual-fetching.rst`).

## 1. Layers and recipes

- Goal: which layers make the build, how recipes are found, which `.bbappend` applies.
- Where: `BUILD/conf/bblayers.conf`; `USER_LAYER/conf/layer.conf` (`BBFILE_PRIORITY_...`; FVP:
  `BBFILE_PRIORITY_meta-arm-marek = "6"`).
- Exercise: `bitbake-layers show-layers`; `bitbake-layers show-recipes "*u-boot*"`;
  `bitbake-layers show-appends | grep -A3 -E "u-boot|trusted-firmware-a"`.
- Check: why does the user's U-Boot recipe get BSP_LAYER's `u-boot_%.bbappend` too (FVP: meta-arm's)?
- Notes: `$NOTES/bitbake-howto.md` (show recipes, find recipe files).

## 2. Tasks

- Goal: what a recipe build is made of: fetch, unpack, patch, configure, compile, install, deploy.
- Where: `bitbake u-boot -c listtasks`; `BUILD/tmp/work/*/u-boot/*/temp/` (`log.do_*`, `run.do_*`,
  `log.task_order`).
- Exercise: `bitbake u-boot -c listtasks`; read `temp/log.task_order` of the last build.
- Check: which task puts `u-boot.bin` into DEPLOY?
- Notes: `$NOTES/bitbake-howto.md` (listtasks, fetch and unpack).

## 3. Variables and where they come from

- Goal: the value in effect and the history of how it got there.
- Where: `bitbake -e u-boot`; `bitbake-getvar -r u-boot SRC_URI` (shows every assignment, file and
  line).
- Exercise: `bitbake-getvar -r u-boot SRC_URI` and the same for the TF-A recipe (FVP:
  `bitbake-getvar -r trusted-firmware-a SRC_URI_TRUSTED_FIRMWARE_A`); find the line of USER_LAYER
  in the history.
- Check: how does USER_LAYER change the TF-A source without losing what the recipe has in
  `SRC_URI` (FVP: why `SRC_URI_TRUSTED_FIRMWARE_A` and not `SRC_URI`)?
- Notes: `$NOTES/bitbake-howto.md` (`bitbake -e`, `WORKDIR`).

## 4. Syntax: assignments, append, remove, overrides

- Goal: `=`, `?=`, `??=`, `:=`, `+=`, `.=`, `:append`, `:prepend`, `:remove`, overrides like
  `:MACHINE`, and the order they apply in.
- Where: the kernel recipe in COMPONENTS (FVP: `meta-arm-marek/recipes-kernel/linux/linux-yocto_4.19.bb`,
  `KBRANCH ?=`, `SRC_URI:remove:fvp-base`); BSP_LAYER's U-Boot `.inc` (FVP:
  `meta-arm/meta-arm-bsp/recipes-bsp/u-boot/u-boot-fvp-base.inc`, `SRC_URI:append`);
  `BUILD/conf/local.conf` (`MACHINE ??=`).
- Exercise: `bitbake-getvar -r KERNEL_RECIPE SRC_URI` and find what a `:remove:MACHINE` or
  `:append:MACHINE` changed.
- Check: `:append` vs `+=`: which adds a space, and which is applied last?
- Notes: `$NOTES/bitbake-howto.md` (`bitbake_append`: old `_append` syntax; correct it).

## 5. .bb and .bbappend, FILESEXTRAPATHS

- Goal: how an append changes a recipe from another layer, and how `file://` files are found.
- Where: the appends and recipes of USER_LAYER (COMPONENTS), `FILESEXTRAPATHS:prepend` (FVP:
  `trusted-firmware-a_%.bbappend`; `u-boot_2026.07-rc2.bb` with `FILESEXTRAPATHS:prepend :=
  "${THISDIR}/${PV}:"`, `config-*.cfg` in `2026.07-rc2/`).
- Exercise: `bitbake-getvar -r u-boot FILESPATH`; find where one of the user's `.cfg` files is
  taken from.
- Check: why `:=` and not `=` for `FILESEXTRAPATHS`?

## 6. Fetching from git: SRCREV, AUTOREV, downloads

- Goal: how bitbake fetches the forks, and why a local commit is not built until pushed.
- Where: `SRC_URI` lines of the recipes in COMPONENTS; `BUILD/downloads/git2/` (bare mirrors,
  e.g. `github.com.MarekBykowski.u-boot.git`).
- Exercise: `git -C BUILD/downloads/git2/<the U-Boot mirror> log -1 BRANCH` (BRANCH from
  COMPONENTS); compare with the built commit (`/bsp-sources`).
- Check: what does `AUTOREV` cost on every parse, and what would a fixed `SRCREV` change?

## 7. Work dir, logs, run files

- Goal: where a recipe is built and how to read a failed task.
- Where: `BUILD/tmp/work/*/u-boot/*/` (`sources/`, `build/`, `temp/`, `deploy-u-boot/`);
  `BUILD/tmp/log/cooker/MACHINE/console-latest.log`.
- Exercise: open `temp/run.do_compile` and find the `make` line that builds U-Boot.
- Check: what is the difference between `log.do_compile` and `run.do_compile`?
- Notes: `$NOTES/bitbake-howto.md` (`WORKDIR`).

## 8. sstate and rebuilding

- Goal: when bitbake rebuilds, and the clean commands: `-c clean`, `-c cleansstate`, `-c cleanall`,
  `-C TASK`, `-f`.
- Where: `BUILD/sstate-cache/`; stamps in `BUILD/tmp/stamps/`.
- Exercise: change nothing and run `bitbake u-boot` twice; then `bitbake -C do_configure u-boot`;
  compare what ran (`log.task_order`).
- Check: after a push to the fork, which command makes bitbake fetch the new commit?
- Notes: `$NOTES/bitbake-howto.md` (`bitbake_uboot`: `-c clean`, `-C do_configure`).

## 9. Kconfig in Yocto: menuconfig, diffconfig, fragments

- Goal: change U-Boot or kernel config the Yocto way: a `.cfg` fragment in the layer.
- Where: the `.cfg` files in USER_LAYER (FVP: `config-*.cfg` for U-Boot, `labs-debug.cfg` for the kernel);
  `layers/openembedded-core/meta/classes-recipe/cml1.bbclass` (`do_menuconfig`, `do_diffconfig`).
- Exercise: `bitbake u-boot -c menuconfig`, change one option, `bitbake u-boot -c diffconfig`, read
  the fragment it writes.
- Check: why a fragment and not a full defconfig in the layer?
- Notes: `$NOTES/kernel-.config-in-Yocto.md` (`kernel_configme`, `diffconfig`).

## 10. devshell and devtool

- Goal: work inside a recipe's build environment; `devtool modify` for a quick change.
- Where: `bitbake -c devshell u-boot`; `layers/openembedded-core/scripts/devtool`.
- Exercise: `bitbake -c devshell u-boot`, run `make` there, exit.
- Check: with forks on GitHub, when is `devtool modify` useful and when is the fork better?
- Notes: `$NOTES/bitbake-howto.md` (devshell), `$NOTES/devtool.md`.

## 11. Dependencies and the image

- Goal: what goes into IMAGE and why.
- Where: the IMAGE recipe (FVP: `meta-arm-marek/recipes-core/images/core-image-marek.bb`,
  `require core-image-minimal.bb`, `IMAGE_INSTALL += "mb-labs kernel-modules"`).
- Exercise: `bitbake -g IMAGE`; read `pn-buildlist`; `bitbake-getvar -r IMAGE IMAGE_INSTALL`.
- Check: how does TF-A get into the build when no image installs it (`EXTRA_IMAGEDEPENDS`)?
- Notes: `$NOTES/bitbake-howto.md` (yocto images, `bitbake -g`).

## 12. WIC and deploy

- Goal: how the `.wic` disk image is made and what is in it.
- Where: the machine conf in BSP_LAYER (`IMAGE_FSTYPES`, `WKS_FILE`; FVP: `fvp-base.conf`,
  `WKS_FILE ?= "efi-disk.wks.in"`, `meta-arm/meta-arm/wic/efi-disk.wks.in`); the `.wic` in DEPLOY.
- Exercise: `wic ls DEPLOY/IMAGE-MACHINE.wic` and its boot partition.
- Check: where does the boot partition's content come from (FVP: GRUB's `grub.cfg`)?
  No `.wic` on this machine: what does the image become instead?
- Notes: `$NOTES/WIC.md`.

## 13. SDK and gdb (optional)

- Goal: an SDK for IMAGE, and remote debugging with gdbserver.
- Where: `bitbake IMAGE -c populate_sdk`.
- Exercise: build the SDK, cross-compile one of the lab programs, run it on the target over ssh.
- Check: what is in the SDK that the image does not have?
- Notes: `$NOTES/SDK.md`, `$NOTES/eSDK.md`, `$NOTES/gdb-and-gdbserver-from-Yocto.md`.
