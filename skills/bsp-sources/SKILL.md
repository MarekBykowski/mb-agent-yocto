---
name: bsp-sources
description: Show where U-Boot, TF-A and the kernel come from now - recipe, fork branch, commit built, local clone, unpushed commits, the BSP layer's patches
when_to_use: The user asks which version or commit is built, where a component's source is set, which branch to push to, whether a change is in the build, or what the BSP layer adds - e.g. "which u-boot is built", "where is the bbappend", "is my commit in the build", "which branch do I push to".
category: Image & Machine Configuration
argument-hint: "[u-boot | tf-a | kernel; default: all three]"
allowed-tools: [Bash, Read, Grep, Glob]
---

# BSP sources

Arguments: $ARGUMENTS

The user develops on branches in their forks; USER_LAYER points the recipes at them. Show, for each component, the whole path from the recipe to the built commit, as it is now.

Read-only: do not run bitbake, fetch, push or edit. (`git fetch` changes refs: only if the user
asks.)

## 1. Know the setup

Use the rules already in context: `.claude/rules/yocto/yocto.md` and the machine layer's rules
(e.g. `.claude/rules/fvp/fvp.md`), section "Project facts": PROJECT, BUILD, USER_LAYER, BSP_LAYER
and COMPONENTS (recipe files, lines, forks, branches, local clones), and the diagrams there. Use
them as the map; check every value below against the files, they may have changed.

## 2. Collect, per component

All paths under PROJECT.

| Field | How |
|---|---|
| recipe or append | the file in USER_LAYER; `grep -n "SRC_URI\|SRCREV\|SRCBRANCH\|KBRANCH"` for the lines |
| selected version | `build/conf/local.conf` (`PREFERRED_VERSION_*`) |
| fork and branch built | from the `SRC_URI` line (`branch=`, `SRCBRANCH`, `KBRANCH`) |
| commit last built | the source dir `S` (`bitbake-getvar --value -r RECIPE S`, e.g. `build/tmp/work/*/RECIPE/*/sources/RECIPE-VERSION`; the kernel: `build/tmp/work-shared/MACHINE/kernel-source`): `git -C S log -1 --format='%h %s (%cr)'` |
| newest on GitHub | `git -C CLONE log -1 github/BRANCH` (as of the last fetch; say when: `stat -c %y CLONE/.git/FETCH_HEAD`) |
| local clone | from COMPONENTS (may be none): branch, `git status -s` |
| not pushed | `git -C CLONE log --oneline github/BRANCH..HEAD` (if the local branch is a different one, say so) |
| BSP_LAYER on top | `grep "Applying patch" build/tmp/work/*/RECIPE/*/temp/log.do_patch`; `.cfg` fragments in `SRC_URI` |

RECIPE: the recipes in COMPONENTS (e.g. `u-boot`, `trusted-firmware-a`, `linux-yocto`).

## 3. Answer

One block per component, like (an FVP example):

```
U-Boot
  recipe   layers/meta-arm-marek/recipes-bsp/u-boot/u-boot_2026.07-rc2.bb:11
  builds   github MarekBykowski/u-boot  branch-v2026.07-rc2  AUTOREV
  built    5732bd0 "..." (3 days ago)
  github   5732bd0 (fetched 2 days ago)
  local    ~/fvp/repos/u-boot  branch fvp-base  clean, 2 commits not on branch-v2026.07-rc2
  on top   meta-arm: 0001-vexpress64-fvp-base-kconfig-fixes-for-master.patch, virtio-boot.cfg
```

Then **Mismatches**: anything that means a change is not in the build (local branch differs from
the built one, unpushed commits, built commit older than GitHub), and the command that fixes it,
for the user to run.

To put a clone on the branch that is built, give `git checkout -b`, one command per line; never
`git switch`:

```sh
cd CLONE
git fetch github
git checkout -b BRANCH github/BRANCH
```

If the local branch already exists: `git checkout BRANCH`.
