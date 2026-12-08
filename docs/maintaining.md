# Maintaining the repo

For whoever builds and publishes these packages. How the pieces fit together
over an install and an update is [omarchy-integration.md](omarchy-integration.md);
the per-package detail is [packages.md](packages.md).

## Keeping up with KaiT2en


`bin/kait2en-sync` carries KaiT2en's upstream work into the packages: a package
moves to KaiT2en's newest real commit on its paths. Repo-wide sweeps (a commit
touching more than 8 `apps/` or `modules/` folders, `KAIT2EN_SWEEP_DIRS`) don't
become a pin by themselves; they come along with the next real commit. Pins
never move backwards. `KAIT2EN_MIN_AGE_DAYS` (default 0) can hold recent
commits back if ever wanted.

- `kait2en-sync check`: per package, the upstream commits since its pinned
  `_commit`, each marked `eligible` or `sweep`, and the commit it would re-pin
  to; plus changes to
  KaiT2en's Fedora installer (`scripts/fedora`), to review by hand for
  `fix-t2.sh` (new kernel arguments, modules, services). Exit 10 when a package
  has an eligible update.
- `kait2en-sync kernel [channel]`: builds every published DKMS package against
  the newest `linux-omarchy-headers` of this machine's `[omarchy]` channel, or
  of the named one (`stable`, `rc`, `edge`), ahead of Omarchy shipping that
  kernel. Exit 1 when one doesn't build, 2 when the test couldn't run.
- `kait2en-sync notify`: for a timer: `check`, `omarchy-patch-check`, and
  `kernel` for this machine's channel and for `KAIT2EN_EARLY_CHANNELS`
  (default `rc`) whenever one has headers it hasn't tested yet; desktop
  notifications for eligible updates and for modules that don't build. The rc
  channel carries Omarchy's release candidates, 1-2 weeks ahead of stable
  during a release cycle (stable's packages between cycles), so a new kernel
  that breaks a module shows up before the update t2-dkms-guard would hold
  back. The Mac itself stays on stable (2026-11-19). Tested header packages
  are listed in `~/.cache/t2-arch-packages/kernel-tested`.
- `kait2en-sync apply`: for each package with an eligible update, pins its
  newest eligible commit (each package its own), builds and signs it, builds its DKMS modules against the newest
  headers, then, after asking, publishes to the release (replacing the old
  versions) and commits and pushes the PKGBUILDs.

**Going back from `apple-t2-bridge-dkms` to `t2bce-stack-dkms`** (both stay in
the repo's release): `sudo pacman -U` the old `t2bce-stack-dkms` and
`t2bce-audio-ucm`, and `t2-ave` 0.1.0.r11.27fd5c9-1 and `t2-dsp` 0.r14.402a353-1
(the release dropped those two as superseded: from `/var/cache/pacman/pkg`, or
rebuilt from their PKGBUILDs before the port commit), then put `t2bce_vhci` back in place of
`apple_t2_bridge apple_t2_vhci_hcd` in `/etc/mkinitcpio.conf.d/apple-t2.conf` and
of `apple_t2_vhci_hcd` in `/etc/modules-load.d/t2.conf`, run `sudo
limine-mkinitcpio`, check with `lsinitcpio` that `t2bce_vhci` is in the image,
and reboot. The new package renames them on install; nothing renames them back.

`t2-wireless-dkms`, `t2-amdgpu-dkms`, `t2-i915-dkms` and `t2-thunderbolt-dkms`
rebuild in-tree drivers from kernel.org sources (`_kver`), limited to that
minor: when `linux-omarchy` moves to a new one, `kernel` reports them left out
and `t2-dkms-guard` holds that kernel back until their sources move to it by
hand (`T2_DKMS_GUARD_ALLOW_SKIP=1` lets it through without them). The move
(7.2.15 to 7.3.6 on 2026-12-08): the kernel.org tarball of the version
linux-omarchy is built from (no stable-review patch: check `_rcpatch`);
`omarchy-patch-check` for linux-omarchy's own patches on those paths; each
package's patches tried on the new tree with no fuzz (KaiT2en's newer versions
of the same patch where the pinned one doesn't fit, rebased copies vendored
where none does); a build against the new `linux-omarchy-headers`; then the
guard over all of them (`kait2en-sync kernel`, or the guard with
`T2_DKMS_GUARD_SRC` and the headers package). Publish them with a
`t2-dkms-guard` that checks a transaction's new DKMS versions (0.3), installed
before the update that brings the kernel: pacman runs the hooks that exist
when a transaction starts, so an older guard refuses it.

## Build and release

The maintainer's own releases go through a local `publish.sh` (outside the
repo): it signs the packages, updates the release's database, uploads exactly
those files and deletes the versions they replace (`--remove <pkgname>` drops
a package). Before anything changes it refuses a package whose file name is
already in the release with different contents (`publish.sh --check` runs
only that check): pacman caches packages by file name, so a changed package
under the same name fails its checksum wherever the old one is cached. **A
changed package always gets a new `pkgrel`** (on 2026-11-17 a re-uploaded
`apple-bcm-firmware-fetcher-1-2` broke an ISO build's package cache).

By hand, the same:

Sources are pinned to a KaiT2en commit (`_commit` in each PKGBUILD) and fetched
from GitHub; `KAIT2EN_GIT=file:///path/to/clone` builds from a local checkout.

```bash
KEY=077D8295CCF834D3F5EC25F70506B72C34EB162F
for p in */; do (cd "$p" && PKGDEST=$PWD/../out makepkg -f --sign --key $KEY); done
cd out && repo-add --sign --key $KEY --verify t2-arch-packages.db.tar.zst *.pkg.tar.zst
# GitHub release assets cannot be symlinks
for l in t2-arch-packages.{db,files}{,.sig}; do cp --remove-destination "$(readlink -f $l)" $l; done
gh release upload repo --clobber *.pkg.tar.zst *.sig t2-arch-packages.{db,files}* t2-arch-packages.asc
```

## History: resume speed (2026-11-08)


Kernel/journal timestamps are unreliable across S3 on this Mac; per-device
times come from `echo 1 > /sys/power/pm_print_times` (`returned 0 after N usecs`).

| Change | Result |
|---|---|
| `pm_async=1` (drop `pm_async=off`) | works; devices resume in parallel |
| `t2thunderbolt` | loads (4 PM ordering links), no wake-time change |
| `t2smp` | removes the slow early-resume CPU bring-up ("Enabling non-boot CPUs"); wake ~16 s |
| remaining | Titan Ridge TB upstream bridges ~10.8 s each (`pci_pm_resume_noirq`), TB NHIs ~5 s, chipset root port ~1.4 s, amdgpu ~1.1 s, t2smc ~1.1 s |
| `pci=noaer pcie_ports=compat` (+ `t2smp`, `pm_async=1`) | **wake ~1 s** (from ~16 s). Trade-off: no native PCIe hotplug on the TB ports |

Still seen after resume: `xHC error in resume ... Reinit` on the Titan Ridge xHCIs
(harmless), and once a brcmfmac firmware timeout + reload (Wi-Fi reconnected by
itself; 0 in 5 earlier resumes). If it recurs: KaiT2en's wireless patches or its
brcmfmac unload/reload around suspend (`kait2en-suspend.service`).

## History: the dual-kernel test setup (2026-11-08)


`linux-omarchy` + these packages next to `linux-t2` on one install works:
DKMS guarded by `BUILD_EXCLUSIVE_KERNEL=".*-omarchy$"`, `applesmc`/`sbs` skipped
only where `t2smc`/`t2sbs` exist, `t2fanrd` limited to `*-t2` kernels by a
drop-in, `t2smc?`/`t2sbs?` optional in mkinitcpio. Avoid
`KERNEL_CMDLINE["linux-omarchy"]` in Limine: it replaces the default cmdline.
