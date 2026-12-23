---
name: diagnose
description: Find why a bitbake build failed and propose the fix
when_to_use: A bitbake build failed or behaves oddly - e.g. "the build failed", "bitbake error", "do_compile failed", "do_patch failed", "why does u-boot not build", "fetch error".
category: Build & Boot Debugging
argument-hint: "[recipe or task, e.g. u-boot, trusted-firmware-a:do_compile; default: the last failure]"
allowed-tools: [Bash, Read, Grep, Glob]
---

# Diagnose a build failure

Arguments: $ARGUMENTS

Find the first real error of a failed bitbake build, its cause, and the fix. The user is learning
Yocto: say which bitbake task failed and what that task does.

Read-only: do not run bitbake, clean, edit or push. The fix is a proposal: the user does it.

## 1. Know the project

Use the rules already in context: `.claude/rules/yocto/yocto.md` ("Forks, not patches") and the
machine layer's rules (e.g. `.claude/rules/fvp/fvp.md`), section "Project facts": BUILD, MACHINE,
USER_LAYER, BSP_LAYER, COMPONENTS (recipes, forks, branches).

## 2. Find the failure

1. The last build: `BUILD/tmp/log/cooker/MACHINE/console-latest.log`.
   Find `ERROR: Task (...) failed` and `Logfile of failure stored in: PATH`.
2. A recipe in the arguments without a fresh log: its work dir
   `BUILD/tmp/work/*/RECIPE/*/temp/` (`log.do_<task>`, newest first: `ls -t`).
3. Read the task log from the start of the error, not only the tail: the first `error:`,
   `ERROR:`, `fatal:` or failing command.

## 3. Cause, by task

| Task | Typical causes here | Where to look |
|---|---|---|
| `do_fetch` | branch in `SRC_URI` does not exist on GitHub, no network, `AUTOREV` cannot resolve | `SRC_URI` line of the recipe (COMPONENTS); `git ls-remote FORK_URL` |
| `do_patch` | a BSP_LAYER patch no longer applies to the fork (the fork already has the change, or changed the same lines) | `temp/log.do_patch`; the patch path in it; `git log` of the fork for those lines |
| `do_configure` | `.cfg` fragment names an option the U-Boot or kernel version does not have; defconfig | `temp/log.do_configure`; `.cfg` files in USER_LAYER and BSP_LAYER |
| `do_compile` | code error in the fork; a newer toolchain's warnings as errors in old code (e.g. an old kernel) | `temp/log.do_compile`: first `error:`; the source file in `S` (`bitbake-getvar --value -r RECIPE S`) |
| `do_deploy`, `do_image*` | missing artifact from another recipe; `.wic` layout | the log; DEPLOY |
| parse error | syntax in a `.bb`/`.bbappend`, wrong `PREFERRED_VERSION` | console log top: `ERROR: ... ParseError` |

For a fork: say which commit bitbake used (`git -C S log -1`) and whether the error
is in the fork's code or in what BSP_LAYER adds.

## 4. Answer

1. **Failed**: recipe, task, and what that task does (one sentence).
2. **Error**: the first real error line, quoted, with the log path.
3. **Cause**: what is wrong and where (`file:line`); known or a guess.
4. **Fix**: in the fork (commit, push to the branch the recipe builds) or in the layer; the
   commands, in a `sh` block, for the user to run; then the rebuild command
   (`bitbake -c cleansstate RECIPE` if the fetch must happen again).
