# Review rules: U-Boot, TF-A, Yocto layers

Read by `/review-commit` and `/upstream-proposals`. The clones are in COMPONENTS ("Project facts"
in the machine layer's rules); the machine layer's `data/review/` adds its BSP layer's rules.

## U-Boot

- Subject: `area: what it does`, e.g. `vexpress64: Enable VIRTIO_MMIO and RTC_PL031 in the base
  model` (see `git log --format=%s -- board/VENDOR/BOARD`).
- Body: why; `Signed-off-by:` required.
- Checker: `./scripts/checkpatch.pl -g HEAD` (or `--git A..B`); U-Boot's `.checkpatch.conf` applies.
- Rules: `doc/develop/codingstyle.rst`, `doc/develop/sending_patches.rst`.
- Sending: mailing list `u-boot@lists.denx.de`, `git send-email` or `tools/patman/patman`;
  maintainers: `./scripts/get_maintainer.pl PATCH` (and the board's `MAINTAINERS` file).

## TF-A

- Subject: Conventional Commits, `type(scope): what`, e.g. `feat(fvp): add cpu power control`,
  `fix(cpus): ...`; types `feat`, `fix`, `refactor`, `docs`, `chore`, ...
- Trailers: `Signed-off-by:` and `Change-Id:` (Gerrit commit-msg hook).
- Checker: `make checkpatch CHECKPATCH=PATH/linux/scripts/checkpatch.pl` (needs a Linux
  `checkpatch.pl`; `make checkcodebase` for the whole tree).
- Rules: `docs/process/commit-style.rst`, `coding-style.rst`, `coding-guidelines.rst`,
  `contributing.rst`.
- Sending: Gerrit, review.trustedfirmware.org (not email).

## Yocto layers (under PROJECT/layers/)

- Every `.patch` file has `Upstream-Status:` (`Pending`, `Submitted [where]`, `Backport [link]`,
  `Inappropriate [reason]`, `Denied`) and `Signed-off-by:`.
- Checkers: `layers/openembedded-core/scripts/contrib/patchreview.py LAYERDIR` (Upstream-Status of
  every patch); `layers/openembedded-core/scripts/patchtest` (a patch against the rules).
- Subject and mailing list: the layer's own `README.md`; a release branch goes in the subject,
  e.g. `[PATCH whinlatter]`.

## The user's own layer and forks

- USER_LAYER and the fork branches are personal: their commits do not need upstream style.
  Review them for correctness, the `SRC_URI`/branch they point to, and leftovers.
- No code patches in USER_LAYER: a change to U-Boot, TF-A or the kernel belongs in the fork.
  A new `.patch` in the layer is a finding.
