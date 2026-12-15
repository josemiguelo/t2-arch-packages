# KaiT2en on Omarchy: how the fork works and how to maintain it

State as of 2026-12-15 (first written 2026-11-12), on `t2-macbook-omarchy` (MacBookPro16,1),
Omarchy 4.6.1 stable, `linux-omarchy` 7.3.6-17. The owner-facing overview is the
[README](../README.md).

**In short:** the fork only matters while Omarchy is being installed. On the running system,
upstream Omarchy is in charge again, and what keeps the T2 setup intact is your package repo,
`t2-dkms-guard`, and the few T2 setup scripts in your dotfiles. Updates are safe as long as those three
keep doing their jobs. There are two real risks: each new kernel minor (7.3 came with Omarchy
4.6.0), and future upstream migrations that assume a T2 Mac runs `linux-t2`.

## 1. The four pieces

| Piece | What it does | When it acts |
|---|---|---|
| **t2-arch-packages** (`josemiguelo/t2-arch-packages`, a signed pacman repo) | KaiT2en's drivers and tools as Arch packages, and everything T2 that isn't configuration: the DKMS modules, the services and apps, the T2 panel on Omarchy's bar (`t2-omarchy-plugins` and a tab per package), the kernel arguments (`t2-kernel-args`), `t2-dkms-guard`, the keyring. Two meta-packages hold it together: `t2-mac` (every T2 Mac) and `t2-mac-hybrid` (hybrid graphics); a new package reaches installed Macs as a new dependency of them. [packages.md](packages.md) lists them all | Every time pacman installs or updates them, from the GitHub release `repo` |
| **omarchy fork**, branch `t2-kait2en-stable` (`josemiguelo/omarchy`) | Replaces upstream's T2 support (`linux-t2` plus `t2fanrd`) with stock `linux-omarchy` plus your packages: `install/hardware/apple/fix-t2.sh`, `install/hardware/pacman.sh`, the package list | **Only during installation** |
| **omarchy-iso fork**, branch `t2-kait2en` (`josemiguelo/omarchy-iso`) | Builds the ISO that runs that installer: picks `linux-omarchy` on T2 Macs, trusts your repo key, adds the repo to the ISO's pacman configs, populates hardware keyrings once the target's keyring is ready | Only when building the ISO and installing |
| **dotfiles** (`~/Repos/gh/josemiguelo/dotfiles`, `loadouts/t2/`) | The `t2-*` scripts: the owner's preferences and per-person setup only (the charge limit, the key swaps, Hybrid once, the stable channel, the Wi-Fi firmware fallback, Touch ID's finger and PAM); no software since 2026-11-16, no service switched on since 2026-11-17 | Whenever you run `loadout` (status, sync, run) |

The omarchy fork has one branch, `t2-kait2en-stable` (its default on GitHub): the T2 commits on
the commit Omarchy's stable package is built from (the `_commit` in omarchy-pkgs'
`pkgbuilds/omarchy/PKGBUILD`). **The Mac's ISO is built from it, with `--stable`.** This is a
personal project and nothing goes upstream, so there's no branch on upstream's `quattro` (one
existed until 2026-11-12). The omarchy-iso fork's T2 branch is `t2-kait2en`: the ISO builder,
whose `--stable` produces stable ISOs.

## 2. What happens during an install

1. **The ISO** boots `linux-t2`, because the live system needs it for the keyboard. Your repo's
   key is already trusted in the image. The installer picks `linux-omarchy` for the installed
   system.
2. **The fork's `pacman.sh`** adds `[t2-arch-packages]` to `/etc/pacman.conf`.
3. **The fork's `fix-t2.sh`**, when it detects PCI ID `106b:1801/1802`, sets up:
   - **Packages:** the keyring first (with `--noscriptlet` during an ISO install, because the
     installer is still building the target's keyring), then `linux-apfs-rw-dkms` on its own
     (DKMS builds at the end of a transaction, and the firmware fetcher needs it), then `t2-mac`,
     and `t2-mac-hybrid` on the dual-GPU models. DKMS compiles the modules for the installed
     kernel.
   - **Boot setup:**
     - `/etc/mkinitcpio.conf.d/apple-t2.conf`: the initramfs modules.
       `t2_precision_trackpad` goes first so it claims the trackpad before `hid-apple` does, and
       `apple_t2_bridge apple_t2_vhci_hcd` are there so the keyboard works at the disk unlock prompt
       (`t2bce_vhci` before 2026-11-19; `apple-t2-bridge-dkms`'s install script renames it on
       installed Macs, which never run the fork's migrations).
     - `t2-kernel-args --write`: `/etc/limine-entry-tool.d/t2-mac.conf`, the kernel arguments
       (`pci=noaer pcie_ports=compat` for the ~1 s wake, forced PCIe ASPM, ...). The package keeps
       the file that way afterwards, against anything that rewrites it.
     - `/etc/modules-load.d/t2.conf`: `apple_t2_vhci_hcd`, `hci_bcm4377`.
   - **Services and rules:** the Wi-Fi firmware on the first boot, the fan daemon (80 °C system
     target), gauging, Force Touch, Touch ID, the Touch Bar, the keyboard backlight fade, True
     Tone, the video encoders (Sidecar), the boot GPU keeper (dual-GPU models), the ACPI fix's
     first-boot build, and the firewall rules for AirShare, AirDrop and Sidecar's Moonlight (saved
     with ufw switched off for the moment: the installer's firewall is the live system's).
4. **The ISO's keyring step** trusts your repo key once the target's keyring is ready. Doing it
   earlier is what broke an install before.
5. **The first login** (`install/user/first-run/t2-omarchy.sh`) puts the T2 panel on the bar
   (`t2-omarchy-setup`: Omarchy loads third-party plugins and hooks only from the user's config),
   with its menu entries and the hook that keeps the repo in `pacman.conf`.
6. **The dotfiles bootstrap** (`bootstrap.sh t2-macbook-omarchy`) runs the owner's T2 setup:
   the key swaps, the Wi-Fi firmware fallback, the 90 % charge limit, Hybrid once, the stable
   channel, Touch ID's finger and PAM.

## 3. After the install, the fork is gone from the system

The first `omarchy update` replaces the fork's `omarchy 4.5.0-2` with upstream's stable package.
Upstream's `fix-t2.sh` is on disk from then on, but install scripts never run again. What
survives is everything the fork's `fix-t2.sh` left behind: packages, files in `/etc`, enabled
services and the repo entry.

So from then on **upstream Omarchy changes the system without knowing about your setup.** It
assumes a T2 Mac runs `linux-t2`. Its own migration `1789325478` says *"T2 Macs must keep their
specialized kernel"* and decides that by checking for `linux-t2`.

## 4. What happens at an update

The last big one, 4.5 to 4.6.0 on 2026-12-08, brought all four kinds below: ordinary package
updates, a new kernel minor (7.2.15 to 7.3.6, held back until the four DKMS packages moved), and
a migration that would have hurt a T2 Mac (the MacBookPro16,1 GPU order, in D).

### A. An ordinary `omarchy update`, no kernel change: safe

- **Package updates:** upstream packages update normally. Yours only change when you publish new
  builds to the release.
- **Migrations:** the 218 existing ones are marked done (the installer records them all); only
  migrations added in new releases run.
- **Orphan cleanup:** `omarchy-update-orphan-pkgs -y` removes every `pacman -Qtdq` package
  without asking. It won't touch the T2 stack: all 16 T2 packages are explicitly installed.
- **`pacman.conf` rewrites:** if an update, a channel switch or `omarchy refresh pacman` rewrites
  it, `~/.config/omarchy/hooks/pre-refresh-pacman.d/t2-arch-packages` (`t2-omarchy-plugins`'
  hook, linked by `t2-omarchy-setup`) adds `[t2-arch-packages]` back.

### B. A kernel update within a minor (7.3.7 and so on): guarded

- **`t2-dkms-guard` runs before pacman changes anything.** It's a pacman hook on
  `linux-omarchy-headers` (`/usr/share/libalpm/hooks/60-t2-dkms-guard.hook`). It extracts the new
  headers from the download cache and compiles every module whose `dkms.conf` is marked
  `# t2-arch-packages`.
- **If any module fails, the whole update is aborted** and you stay on the working kernel.
  Without `apple_t2_vhci_hcd` there would be no keyboard to type the disk password.
- **If all build, the update goes ahead** and DKMS installs the modules for the new kernel.
- To override: `sudo env T2_DKMS_GUARD_SKIP=1 pacman -Syu`. Not yet tested through a real kernel
  upgrade.

### C. A new kernel minor (7.3, then 7.4): held back until the packages move

- `t2-wireless-dkms`, `t2-amdgpu-dkms`, `t2-i915-dkms` and `t2-thunderbolt-dkms` only build for
  one minor (`BUILD_EXCLUSIVE_KERNEL="^7\.3\.[0-9]+-[0-9]+-omarchy$"` since 2026-12-08).
  Booting another without them would mean the stock `btbcm`/`hci_uart`/`hci_bcm4377`, which drop this
  Mac's Bluetooth LE advertisements (**the Keychron K15 Max and the MX Master 3 would stop
  connecting**), the stock `brcmfmac` (Wi-Fi without the resume fixes), and the stock amdgpu,
  i915 and thunderbolt (no dGPU power-off, no panel fixes, no Thunderbolt RTD3).
- The packages move with the kernel, in one transaction: their new sources don't build for the
  old minor, so installing them while the kernel is held (`IgnorePkg`) leaves the running kernel
  without them. `t2-dkms-guard` 0.3 checks the new versions in that transaction; 0.2 checks only
  what's installed, so it refuses it: install the guard first (`sudo pacman -Sy t2-dkms-guard`).
- Since `t2-dkms-guard` 0.2 (2026-11-12) the guard **aborts that upgrade** ("would be left out"),
  as it does for a module that fails to build, and the daily timer's kernel test warns ahead of
  it. Move the package to 7.3 sources, or hold the kernel (`IgnorePkg = linux-omarchy
  linux-omarchy-headers`), or let it through without the module:
  `sudo env T2_DKMS_GUARD_ALLOW_SKIP=1 pacman ...`. (0.1 let the upgrade through silently.)

### D. A future upstream migration that assumes "T2 means `linux-t2`": the other risk

Upstream has already shipped changes like this:

- **One rewrote the kernel arguments.** `1785944594` replaced `pcie_ports=compat` with
  `pm_async=off` in `t2-mac.conf`. Since 2026-11-16 the `t2-kernel-args` package puts the file
  back within a second and rebuilds the boot image, by itself (a path unit on the file, and a
  boot service).
- **One rewrote the module list.** `1785273276` changed `apple-t2.conf`.
- **One loaded the kernel's `apple_gmux` early.** 4.6's `1795986613`, on the MacBookPro16,1
  only, puts `apple_gmux` and `i915` in the initramfs with `apple_gmux.force_igd=1`, against a
  hang when amdgpu drives the panel. On T2 Macs `t2gmux` replaces `apple_gmux`, and its modprobe
  rule keeps `apple_gmux` off only where `t2gmux` is in the same image: it wasn't, so
  `apple_gmux` would have taken the gmux (no dGPU power-off, the panel on Intel whatever
  `t2-boot-gpu` picked). Since `t2gmux-dkms` 0.9.r35-4 (2026-12-08) the package puts `t2gmux`
  in the initramfs itself; tested on the Mac with the migration's three files in.
- **A new one could install `linux-t2`.** It conflicts with the DKMS bridge stack (both drive the same
  device), and Omarchy's boot order puts `linux-t2` first
  (`BOOT_ORDER="linux-t2, linux-omarchy, …"` in `/etc/limine-entry-tool.d/omarchy-defaults.conf`),
  so it would become the default boot entry.

There's no pre-update hook (only `post-update`). `omarchy-update` runs `omarchy-migrate` straight
after the new `omarchy` package is installed, so migrations can't be reviewed inside the update
itself. They can be spotted early: stable releases trail upstream's `quattro`, and the fork has
`quattro` as `upstream`.

## 5. How to maintain it

### After every `omarchy update`

It's automatic since 2026-11-12: the dotfiles' `t2-post-update-check` keeps a post-update hook
(`~/.config/omarchy/hooks/post-update.d/t2-loadout-check`) that runs `loadout status` for the T2
items (the repo, its key and hook, the stable channel, the keyboard settings, the Wi-Fi
firmware, the charge limit, the daemons) and sends a critical notification naming any the update
undid. `loadout run <name>` repairs one. The packages themselves no longer need it: `t2-mac` keeps
them installed, and the orphan cleanup can't remove what it depends on.

### Before updating, now and then

Look for upcoming upstream migrations that touch T2 Macs:

```bash
git -C ~/Repos/gh/josemiguelo/omarchy fetch upstream
git -C ~/Repos/gh/josemiguelo/omarchy log --oneline -G '106b:180|linux-t2|t2-mac|MacBookPro|hardware/apple' upstream/quattro -- migrations
```

If a new one shows up, read it before the stable release that includes it reaches you. Match the
models too: 4.6's GPU-order migration names only `MacBookPro16,1`, so `106b:180` alone misses it.

### Kernels

- Watch for the daily `kait2en-sync.timer` notification (`bin/kait2en-sync notify`). It compiles
  the published DKMS packages against new `[omarchy]` headers as soon as they appear, ahead of you
  updating. `bin/kait2en-sync kernel` does the same by hand.
- When a new minor's headers appear, move the four `_kver` packages to its sources first
  ([maintaining.md](maintaining.md), "the move"). Until they're ready, hold the kernel back with
  `IgnorePkg = linux-omarchy linux-omarchy-headers` in `/etc/pacman.conf`, and lift the hold
  for the update that brings them.

### KaiT2en upstream

KaiT2en's changes come in as they land: a package may move to KaiT2en's newest real commit on
its paths. Read the commit (and its issues) before porting, and test on the Mac before
publishing. The candidates are in the roadmap, [omarchy-t2-hq](https://github.com/josemiguelo/omarchy-t2-hq)'s `docs/roadmap.md`.

- `bin/kait2en-sync check`: what changed since each package's pinned commit, each commit marked
  `eligible` or `sweep`. `apply` re-pins each package to its own newest eligible commit (never
  backwards), builds, signs, tests DKMS against the newest headers, and publishes after asking.
  The daily `notify` only speaks for eligible updates. (`KAIT2EN_MIN_AGE_DAYS`, default 0, can hold
  recent commits back as `waiting`.) Read the `sweep` lines: the
  heuristic (a commit touching more than 8 `apps/`/`modules/` folders) can take a new feature for a
  sweep.
- Changes to KaiT2en's Fedora installer (`scripts/fedora`) don't reach you automatically: new
  kernel arguments, modules or services may belong in the fork's `fix-t2.sh`, by hand. On
  2026-11-12 there were 4 new ones (iMac Pro kernel arguments, GPU runtime power management).
  None affects the MacBookPro16,1 now, but the GPU work is the same area as the
  `amdgpu … sdma0` warning and the dGPU roadmap item.

### Publishing a package by hand

From [maintaining.md](maintaining.md) ("Build and release"), for one package added to the existing
database:

1. Build: `makepkg -d -f` in the package folder (`-d` because Rust comes from rustup or mise,
   not pacman).
2. Download the release's `t2-arch-packages.*` into an empty folder, add the package, sign it
   (`gpg -u <key> --detach-sign`), then
   `repo-add --sign --key <key> --verify t2-arch-packages.db.tar.zst <pkg>`.
3. Replace the `.db`/`.files` symlinks with real files (release assets can't be symlinks).
4. Upload the package, its `.sig` and the `.db`/`.files` files, **without** the `.old` backups
   that `repo-add` leaves.
5. GitHub's CDN serves the old database for about a minute. Then `omarchy update` (a plain
   `omarchy pkg add` doesn't refresh package lists) and install.

### Before the next ISO build

- At each Omarchy release, rebase `t2-kait2en-stable` onto the commit the new stable package is
  built from. All of upstream's changes since the last release arrive then, at once: watching
  `upstream/quattro`'s migrations (above) gives the warning in advance.
- Rebase the omarchy-iso fork's `t2-kait2en` onto upstream's ISO release for it (`v1.2.0` for
  4.6.1). Both forks were rebased on 2026-12-15, and the ISO built from them installed
  and booted in a VM with a fake T2 chip that day, not yet on a Mac.
- **4.6's installer boots new installs with systemd-boot, but keeps Intel Macs on Limine** (as
  `omarchy-boot-switch` does), so `t2-kernel-args`' Limine drop-in covers a fresh install too.
  Since `v1.2.0` the image carries systemd-boot and the installer swaps Limine in on a Mac,
  before `fix-t2.sh` runs.
  Should upstream change that, `t2-kernel-args` fails loudly instead of writing a file
  systemd-boot never reads (since pkgrel 3).
- Build with `--stable`, from the omarchy-pkgs commit that released the stable version the fork
  sits on (the README's steps). Before booting the stick, check it lists `omarchy-settings`,
  not `omarchy-settings-dev`.

### Never

- **Erase or reformat the macOS volume.** It's the only legal source of the Wi-Fi firmware; the
  fallback is the old `apple-bcm-firmware` package kept in 1Password.
- **Let the firmware fetcher become a dependency** (`pacman -D --asdeps`). The orphan cleanup
  would remove it.
- **Install `linux-t2` next to the DKMS stack.**

### Long term

This is a personal project: nothing goes upstream to omacom or KaiT2en (KaiT2en's README rejects
AI-written contributions anyway).

## 6. Possible follow-ups (not set up)

