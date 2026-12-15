# Working on t2-arch-packages

The PKGBUILDs of the T2 Macs on Omarchy project, its signed pacman repo
(release tag `repo`), `bin/kait2en-sync` and `bin/omarchy-patch-check`, and
the user docs for other T2 owners. This file holds what's true of this repo.

**The project lives in omarchy-t2-hq**, its home repo: the system and the
repos (this one, the Omarchy and ISO forks, the machine side in `.dotfiles`,
the upstreams), where a request goes, the project's rules (software in
packages, `t2-mac`'s dependencies, nothing upstream, KaiT2en's trademark,
builds at idle priority, privileged and publishing commands run by the
owner, findings first), how the repos depend on each other, building and
testing the ISO, the status, the roadmap, and the facts about Omarchy and
the fork, and the general rules (git, public repos, explicit over
implicit, writing style):
`~/Repos/gh/josemiguelo/omarchy-t2-hq/all_worktrees/main/AGENTS.md` and its
`docs/`. Sessions start there (`start-t2-change`). Read it before the first
edit here.

## The packages

Packages (docs/packages.md has the test results): `apple-t2-bridge-dkms` (was `t2bce-stack-dkms`), `t2smc-dkms`, `t2sbs-dkms`,
`t2smp-dkms`, `t2-thunderbolt-dkms`, `t2-precision-trackpad-dkms`, `t2-trackpad-actuator-dkms`, `t2-force-click`, `t2-wireless-dkms`,
`t2-fan-control`, `t2-smc-control`, `apple-t2-audio-ucm` (was `t2bce-audio-ucm`), `t2-dsp` (with `bankstown-lv2`, not KaiT2en's),
`t2-dkms-guard`, `t2-touchid`, `t2-arch-packages-keyring`. Arch's own
`linux-apfs-rw-dkms` (`[extra]`) gives the firmware fetcher APFS. Signing key
`077D 8295 CCF8 34D3 F5EC  25F7 0506 B72C 34EB 162F` (passphrase in the same 1Password item).

## Procedures

- **The docs are split by reader** (2026-11-16): `README.md` is for other T2 owners (what this is,
  what works on the Mac, the T2 panel, how to install, known limits, credits), in plain language;
  `docs/packages.md` has every package's source and test results; `docs/omarchy-integration.md`
  how the forks and this repo fit over an install and an update; `docs/maintaining.md` keeping up
  with KaiT2en, building and publishing, and old measurements. A new feature updates the README's
  "What works" (and the panel list, for a tab) and its row in `docs/packages.md`. The two forks'
  READMEs have a short T2 section on top pointing here.
- **One T2 panel on Omarchy's bar, a tab per feature; tabs and menu entries ship with their
  packages** (the owner, 2026-11-16). `t2-omarchy-plugins` ships the panel (`t2.panel`, in
  `/usr/share/t2-omarchy/plugins/t2.panel/`: the bar icon, a dot while a tab's indicator unit
  runs, the tab row, `t2hub` listing the tabs) and `t2-omarchy-setup`, which links it into
  `~/.config/omarchy/plugins` (Omarchy loads third-party plugins and menu extensions only from
  there; the scan follows links), puts it before Bluetooth, keeps each package's menu file as a
  marked block in `~/.config/omarchy/extensions/omarchy-menu.jsonc`, and removes links to plugins
  no package ships any more. Each package ships a tab under `/usr/share/t2-omarchy/tabs/<id>/`
  (`Tab.qml`, `tab.json`: title, icon, order, indicator unit; a helper beside it) and its menu
  entries under `/usr/share/t2-omarchy/menu/<name>.jsonc`, and depends on `t2-omarchy-plugins`.
  Tabs: `fans` (t2-fan-control: the curve or the SMC, the target, both fans, temperatures, the
  power draw, the SMC clock when it's off), `graphics`
  (t2-boot-gpu: Hybrid or Discrete from the next boot through pkexec, what runs now, whether the
  Radeon is awake; the owner's dotfiles only pick Hybrid once, the tab owns the choice), `trackpad`
  (t2-force-click: click pressure, force click, its pressure and action), `light` (t2-truetone), `airshare` (t2-airshare, with its Share-menu entries;
  indicator t2-airshare.service; sending picks a device nearby in the tab: `t2airshare list --json` and
  `t2drop list --json` side by side, then `t2airshare send --addr --json` / `t2drop send --id --json`,
  both cli-json.patch; the GTK app is built out, `--no-default-features`), `sidecar` (t2-sidecar; indicator t2-sidecar.service). A tab is
  an Item taking bar, foreground, urgent, dim, fontFamily, with optional moveCursor,
  moveSideways (true when used; else ←/→ switch tabs), activateCursor, textKey and a
  closeRequested signal. The fork's first login runs the setup; an installed Mac runs it once
  after an update adds the panel. KaiT2en's GNOME apps become tabs and their GTK launchers go (the
  binaries stay where they are the daemons: t2-fancontrol-gtk, t2-smc-control, t2-force-click).
  No Battery tab since 2026-12-14 (the owner): Omarchy's battery panel is the only one, and its
  toggle (UPower's) the only thing that sets the charge limit on the owner's Mac;
  `t2-charge-limit.service` still writes one at boot for whoever has `/etc/t2-charge-limit.conf`,
  which undoes that toggle's "off" at every boot.
  No owner's name in plugin ids or code: it all goes to the fork. The dotfiles keep only where
  the panel sits.
  Review fixes (2026-11-16, a review of the day's work): tabs poll only while the panel is open
  (it sets `opened`), close requests reach the panel, a tab can lock switching (AirShare while
  sending) and give its text field every key (`editing`), number keys stop at the last tab; the
  fan daemon reads a request within 3 s; t2-kernel-args finds running builds by command line
  (`pgrep -x` sees 15 characters); the two watchers wait for their device at boot;
  t2-omarchy-setup won't rewrite a menu file with an unclosed block, and a failed bar placement
  fails (first run retries). A Samsung Galaxy on Quick Share "Everyone" still advertises only an
  encrypted identity (17-byte endpoint info, hidden bit): no name to read, shown as "Android
  phone".
- **Software goes in packages, never in the dotfiles' scripts** (the owner, 2026-11-16): sleep
  hooks, udev rules, units, watchers, uwsm env snippets ship with a package (`/usr/lib/...`,
  `/usr/share/uwsm/env-hyprland.d/`); the dotfiles only set preferences and options (e.g.
  the charge limit's number, the key swaps) and per-person setup (Touch ID's finger). A service
  a feature needs is enabled by the fork's `fix-t2.sh`, never by the dotfiles (2026-11-17: the
  encoders `t2-ave` and `t2-boot-gpu.service` were only enabled by the dotfiles, so Sidecar was
  dead on a fresh install; a fake-T2 VM install found it); something per user goes in
  `t2-omarchy-setup` (the panel, menu entries, Omarchy hooks such as the repo's). Moved that day: `t2-gmux-backlight` (new; the sleep hook, the udev rule, a
  root watcher that resends the level when the panel's DPMS goes Off -> On and records it, a
  login unit that restores it; replaced a wrapper around `omarchy-brightness-display` and a
  Hyprland start hook), `t2-kbd-backlight-sync` (in t2-kbd-backlight: tells UPower about LED
  changes it didn't announce, so `BrightnessChanged` reaches the fade and the Touch Bar; replaced
  a wrapper around `omarchy-brightness-keyboard`), the render-GPU snippet (t2-boot-gpu 0.2), the
  T2 link's `NM_UNMANAGED` on every udev event (t2-touchid), `t2-charge-limit.service`
  (t2-smc-control). Packages can't wrap Omarchy commands (`/usr/local/bin` is the only dir ahead
  of `/usr/bin`, and packages don't install there): watch the effect instead.
- **Every package a T2 Mac should have is a dependency of `t2-mac`** (or `t2-mac-hybrid`, for
  the dual-GPU models' hybrid graphics), 2026-11-16: the fork's `fix-t2.sh` installs only those
  two, and the owner's dotfiles list no T2 packages (loadouts carry configuration and setup only).
  A new package: add it to `t2-mac/PKGBUILD` and bump its `pkgver`; publish the package first,
  then the meta-packages, and the next `pacman -Syu` installs it everywhere. A retired one: drop it
  there and give its successor `conflicts`/`replaces`. Settings, enabled services and firewall
  rules go in `fix-t2.sh` (fresh installs) and, where an existing Mac needs them too, the
  dotfiles' `t2-*` scripts. `fix-t2.sh` only runs at install: installed Macs follow upstream
  Omarchy's stable channel, where the fork's migrations never run.
- **KaiT2en updates come in as they land** (the owner, 2026-11-16): a package may move to KaiT2en's newest real commit on its paths. Read the
  commit and its issues first, as always, and test on this Mac before publishing.
- **KaiT2en tooling**: `bin/kait2en-sync check` (per-package upstream commits, plus
  `scripts/fedora` changes to port to `fix-t2.sh` by hand), `apply` (re-pin, build, sign, test
  DKMS against the newest headers, publish after asking), `kernel` (all DKMS packages vs the
  newest `linux-omarchy-headers`), `notify` (the timer's). `check` marks each upstream commit
  `eligible` or `sweep` (and `waiting` only when `KAIT2EN_MIN_AGE_DAYS`, default 0, holds commits
  back), `apply` pins each package to its own newest eligible commit, never backwards, and `notify`
  only speaks for eligible updates.
  Sweeps are a heuristic (more than 8 `apps/`/`modules/` folders): `6ddacd9`, a new feature, counts
  as one, so read sweep lines. `apply` hasn't had a real run yet. Until 2026-11-12 `check` saw no
  package at all (a failing `grep` on the keyring's PKGBUILD ended the list under `pipefail`), so
  every "no upstream changes" before then meant nothing.
- **linux-omarchy's own patches** (`bin/omarchy-patch-check`, `omarchy-patches.json`; since
  2026-11-16): linux-omarchy is kernel.org plus ~210 patches of its own, some on drivers our DKMS
  packages rebuild. Each such package vendors the ones it needs as `omarchy-NNNN-*.patch` (only the
  part under its paths), applied before KaiT2en's, and the JSON lists per package its paths, the
  carried ones and the ignored ones with the reason (reviewed at omarchy-pkgs `2b949611`, 2026-11-24). The
  checker compares that with omarchy-pkgs' `pkgbuilds/linux-omarchy/PKGBUILD` and flags a new or
  changed patch on those paths, a new or changed patch touching `include/`, a patch edited in place
  since the review, a kernel config change, a pkgver change; `kait2en-sync
  notify` (the daily timer) runs it with `--fetch` and notifies. After acting on it, update the
  JSON. Carried now: Thunderbolt 0601/0602/0605/0606/0608 (required: they change
  `include/linux/thunderbolt.h`), amdgpu 0460/0461/0476 (DSC, YCbCr 4:2:0-only), brcmfmac 0681; brcmfmac 0680 is KaiT2en's 0015; none of the i915 ones apply
  here. Carry a patch only when it fixes something this Mac has, not because its code is reachable:
  on 2026-11-24 0462 (a VR headset's DSC tuning) and 0486-0488 (a VRR gate the FreeSync module
  already applies) were nearly carried. KaiT2en's own modules (t2smc, t2sbs, t2hid, ...) need none.
- **Release by hand** (README, "Build and release"): sign with the key; `repo-add --sign`;
  release assets can't be symlinks (copy `.db`/`.files` and their `.sig` as real files); GitHub's
  CDN serves the old database for about a minute after `--clobber`. The local work dir is
  `~/.cache/t2-arch-packages`; `/tmp` (Claude's scratchpad) is wiped by every reboot.

## Facts that cost time to learn

- **t2-dkms-guard before 0.2-3 would have blocked every kernel update** (found 2026-11-19 by
  `kait2en-sync kernel rc`): it built each `/usr/src/*` folder with `make -C <headers> M=<folder>`,
  but t2-amdgpu, t2-i915 and t2-thunderbolt (added 2026-11-16, after the guard) build a subfolder
  through their own `MAKE[0]`, so all three "failed" against any headers, the running kernel's
  included. 0.2-3 runs a `MAKE[0]` that names `${kernel_source_dir}`, in DKMS's layout. Checked:
  all 14 modules build for 7.2.15-1 (stable, rc) and 7.2.15-2 (edge). The kernel-tested stamp
  from 2026-11-16 predates those packages. After changing how a DKMS package builds, run
  `kait2en-sync kernel` to check the guard still builds it.

- **A guard only checks what was installed when the transaction started** (2026-12-08, the 7.3
  move): pacman runs the hooks that exist then, and 0.2 checked `/usr/src` only, so it refused
  the 7.3 kernel even with the 7.3 packages in the same transaction. 0.3 takes a DKMS package's
  sources from the cache when the transaction upgrades it (`NeedsTargets` on `*-dkms` too), but
  only once installed: the guard goes in first, then the kernel and the packages together. Never
  publish a minor's DKMS packages to a Mac holding its kernel back: they don't build for the old
  one, so its modules would go.
- **7.3 rewrote i915's link training recovery** (a state machine in
  `intel_dp_link_training.c`, where `intel_dp_link_check()` moved too; `seq_train_failures` is
  gone): our 0004 (the wake retrain) is ported to it by hand, and the fuzz-applied 7.2 hunk
  lands in the wrong function. A hunk that applies with fuzz is never taken as is.

- **mkinitcpio's `kms` hook leaves the DKMS `amdgpu` and `i915` out of the initramfs** (2026-12-08):
  it adds only modules under `/drivers/gpu/drm/`, and DKMS installs them in `updates/dkms`, so
  `amdgpu`'s softdep never brought `t2gmux` there either. `i915` is there only when a drop-in
  names it in `MODULES` (Omarchy 4.6's MacBookPro16,1 GPU order). A modprobe rule that tests
  for a module with `modinfo` sees only what's in the image it runs in: `t2gmux-dkms` puts
  `t2gmux` there itself since pkgrel 4. Test an image as a user with `MKINITCPIO_CONF=<copy of
  mkinitcpio.conf>` (its `.d` beside it is read; `-c` reads no drop-ins), `-g <file>`, then
  `lsinitcpio -x` and the image's `config` (its `MODULES`, in load order).

- **WirePlumber destroys a `node.dont-fallback` stream whose target isn't there yet, unless it
  has `node.linger`** (2026-12-08, WirePlumber 0.5.19, `linking/find-defined-target.lua`). KaiT2en's
  speaker graphs aim their output at the card's speaker node with `dont-fallback`, and PipeWire
  builds them before WirePlumber makes that node: at login the speaker graph vanished and the
  speakers played raw (`wpctl status` shows only the mic filter); a restart of PipeWire wins the
  race and hides it. `t2-dsp`'s `build()` adds `node.linger` since pkgrel 2. Test a graph without
  a reboot: `pw-cli -m load-module libpipewire-module-filter-chain "<args>"` with renamed nodes
  and a `target.object` that doesn't exist; it lives as long as that `pw-cli`.

- **Bonded Bluetooth LE devices only reconnect while no LE discovery runs** (2026-11-19): the
  kernel's reconnect scan (passive, accept list, 30 ms of every 60) gives way to discovery, and
  t2-drop kept discovery running (30 ms of every 300, restarted every ~10 s) to spot AirDrop
  senders, so the MX Master 3 took ~26 s to reconnect, or never; with discovery off, 8 ms (btmon).
  The advert-type quirk (KaiT2en's 0012, the owner's t2linux/linux-t2-patches#57) was already
  working: 0 "unknown advertising packet type" since 2026-11-11. Fixed by t2-drop's
  `advmon.patch` (a passive advertisement monitor, which needs `bluetoothd -E`). Omarchy's
  Bluetooth panel also discovers while it's open. `t2airshare` D-Bus-activates t2-drop: to keep it
  stopped for a test, `systemctl mask --runtime`.

- **KaiT2en's `6ddacd9` (2026-11-11, "apple_t2_bridge: initial implementation") replaces the
  whole t2bce stack**: every `modules/t2bce_*` (keyboard `t2bce_vhci`, audio `t2bce_audio`, …) and
  `modules/t2bce_audio-alsa-ucm-conf` are gone, replaced by `modules/apple-t2-bridge`
  (`snd_apple_t2`) and `modules/apple-t2-alsa-ucm-conf`. Re-pinning `t2bce-stack-dkms` or
  `t2bce-audio-ucm` at or past it would ship no keyboard driver: their `prepare()` stops the
  build there. Ported by hand on 2026-11-19: `apple-t2-bridge-dkms` and `apple-t2-audio-ucm`
  replace them (the old ones stay in the repo as the way back), `t2-ave` and `t2-dsp` moved
  to `6ddacd9` with them, `fix-t2.sh` names the new modules, and the bridge package's install
  script renames `t2bce_vhci` in an installed Mac's `apple-t2.conf` and `modules-load.d/t2.conf`
  (installed Macs never run the fork's migrations).
  `kait2en-sync` took it for a repo-wide sweep (12 folders) until a commit that deletes or
  renames files in a package's paths stopped counting as one.

- `t2_precision_trackpad` must load before the T2's USB host (`apple_t2_vhci_hcd`, `t2bce_vhci` before; first in initramfs MODULES), or
  hid-apple takes the trackpad's mouse interface. It only claims that interface, so hid-apple
  keeps the keyboard (and the owner's `hid_apple` swaps).
- Stock `btbcm` drops these Macs' LE advertisements ("unknown advertising packet type"):
  `t2-wireless-dkms` (was `t2-bluetooth-dkms`) rebuilds btbcm/hci_uart/hci_bcm4377 and brcmfmac
  from kernel.org sources with KaiT2en's patches 0001-0027 (7.3.6 since 2026-12-08, as are
  t2-amdgpu, t2-i915 and t2-thunderbolt); `BUILD_EXCLUSIVE_KERNEL` keeps each to its minor, so
  at the next one the sources move by hand (`docs/maintaining.md`): until then `t2-dkms-guard`
  holds that kernel back ("would be left out"; `T2_DKMS_GUARD_ALLOW_SKIP=1` lets it through without them).
  linux-omarchy is kernel.org (no stable-review patch) **plus patches of its own in some
  of the drivers we rebuild** (found 2026-11-16, omarchy-pkgs `pkgbuilds/linux-omarchy`): on
  7.3.6, its Bluetooth ones touch only btusb/btintel*, 0680 brcmfmac (KaiT2en's 0015), 17 amdgpu
  (0460/0461 carried), 12 i915 (none carried), 0605 Thunderbolt (carried); on 7.2, 0601-0608
  changed `include/linux/thunderbolt.h`, so a plain 7.2.15 thunderbolt didn't build. DKMS 3.4 skips a module whose srcversion matches
  the in-tree one ("already installed (unversioned module)"): the patches leave `brcmutil` and
  `brcmfmac-wcc/-cyw/-bca` the same code (checked by disassembly), so the stock ones stay, and
  `dkms status` reports "Differences between built and installed modules". Harmless.
- **`hid-apple` binds every interface of the T2 trackpad/keyboard device** (it matches by ID),
  the Taptic Engine's included, and the HID core rehands only interfaces bound to hid-generic:
  `t2_trackpad_actuator` loaded later gets nothing (KaiT2en's own `t2hid` keeps hid-apple off
  them). `t2_precision_trackpad` gets its interface by loading first in the initramfs; the
  actuator's package ships a udev rule instead: on `ACTION=="add|bind"` with `DRIVER=="apple"`
  for the T2 trackpad IDs, a helper moves the interface whose report descriptor starts
  `06 00 ff 09 0d` (usage page 0xff00, usage 0x0d) and gives it back to hid-apple if binding
  fails. `add` is the one that catches it at boot: hid-apple binds these in the initramfs, whose
  udev only carries mkinitcpio's four rule files, and the real root's coldplug replays them as
  `add` events (driver already bound); after a resume the T2 bus enumerates them again and the
  `bind` does. A rule on `bind` alone passes a manual rebind test and fails at every boot.
- printk/journal timestamps are unreliable across S3 on this Mac; time resume with
  `echo 1 > /sys/power/pm_print_times` (per-device usecs).
- `t2-fan-control` saves its config at every start; upstream's 45 °C system target pins a dGPU
  model's fans at 100%. The T2 SMC keeps manual fan mode across reboots (hand back: `0` to each
  `fanN_target`).
- On linux-omarchy, t2smc is rtc1 (the ACPI TAD moved to rtc2). t2smc writes the system time to
  the EC clock itself in its suspend and shutdown callbacks (as macOS does before every power
  transition; the kernel's NTP writeback stops at rtc0), so the dotfiles' `t2-boot-clock`
  shutdown unit was retired on 2026-11-12.
