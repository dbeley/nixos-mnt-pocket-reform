# Migrating the Pocket Reform Wi-Fi from `qcacld2` to `ath10k_sdio`

Status: **prepared, not yet switched.** The module has been refactored and the
refactor has been evaluated (and the `mnt-sc` certificate fallback built) — see
[§4](#4-what-was-changed-in-this-repo) and [§10](#10-checks-run-against-the-refactor-2026-11-20).
The switch itself is [§5](#5-switch-procedure). Written 2026-11-20 against
kernel 7.3.4.

Upstream context: MNT's forum thread
[Test and implementation plan for migration from qcacld2 to ath10k_sdio](https://community.mnt.re/t/test-and-implementation-plan-for-migration-from-qcacld2-to-ath10k-sdio/4761).
That thread is about the Debian/reform-tools packaging; this document is the
equivalent for *this* NixOS configuration. Most of what makes the Debian
migration risky does not exist here — see [§3](#3-why-the-debian-plan-does-not-apply).

---

## 1. Background

`qcacld2` is MNT's out-of-tree Qualcomm vendor driver for the QCA9377 SDIO
Wi-Fi module in the i.MX8M Plus Pocket Reform. It is ~767k lines, has to be
ported to every new kernel, takes ~20 minutes to compile on the i.MX8MP (which
is why MNT ships prebuilt modules and an `apt install` inside a dpkg postinst
hook), and cannot do WPA3-SAE.

Since **Linux 7.3** the in-tree `ath10k_sdio` driver works with this chip.
MNT is dropping `qcacld2` and so should we.

Benefits for this configuration:

- no 5.3 MB vendor module rebuilt on every kernel bump (faster generations,
  smaller closure);
- no vendor firmware blobs (`bdwlan30.bin`, `otp30.bin`, `qwlan30.bin`,
  `cfg.dat`, `qcom_cfg.ini`);
- WPA3-SAE works;
- the driver comes with the nixpkgs kernel, i.e. it is cached and signed like
  every other in-tree module.

## 2. Verified state of this machine (2026-11-20)

Collected on `pocket-reform`, kernel `7.3.4 #1-NixOS SMP PREEMPT aarch64`.

| Item | Finding | Evidence |
|---|---|---|
| Kernel | 7.3.4 (nixpkgs `linuxPackages_latest`) | `uname -r` |
| `ath10k` available | `CONFIG_ATH10K=m`, `CONFIG_ATH10K_SDIO=m` | `zgrep ATH10K /proc/config.gz` |
| Firmware present | `ath10k/QCA9377/hw1.0/{firmware-sdio-5.bin,board-2.bin}.zst` | `ls /run/current-system/firmware/ath10k/QCA9377/hw1.0/` |
| Firmware loader | zstd decompression enabled | `CONFIG_FW_LOADER_COMPRESS_ZSTD=y` |
| Module signing | not enforced; in-tree modules signed via nixpkgs `cmd_sign=kmodigest` | `CONFIG_MODULE_SIG_FORCE` unset, `CONFIG_MODULE_SIG_ALL=y` |
| Current driver | `qcacld2` loaded, `ath10k_sdio` blacklisted | `lsmod`, `/etc/static/modprobe.d/nixos.conf` |
| Bluetooth | **unaffected** — separate UART link | `lsmod` → `hci_uart`, `btqca` |
| Boot path | own `boot.scr`, no extlinux | `bootloader.removeExtlinux = true` |
| u-boot kernel-size bug | **not applicable** — kernel `0x40480000`, fdt `0x50000000` (~250 MB gap), and 7.3.4 already boots | `modules/default.nix` bootloader defaults |
| Wi-Fi stack | NetworkManager + iwd backend | `systemctl is-active iwd` |

Re-verify at any time:

```bash
uname -r
zgrep -E 'CONFIG_ATH10K|CONFIG_MODULE_SIG_FORCE|CONFIG_FW_LOADER_COMPRESS' /proc/config.gz
ls /run/current-system/firmware/ath10k/QCA9377/hw1.0/
lsmod | grep -E 'ath10k|qcacld'
grep -R ath10k /etc/static/modprobe.d/
```

## 3. Why the Debian plan does not apply

| Debian / reform-tools problem | Here |
|---|---|
| `/etc/modprobe.d/*.conf` is a conffile that survives package removal → stale `blacklist ath10k_sdio` | `modprobe.d` is generated per generation from `boot.blacklistedKernelModules`; nothing survives |
| `reform-qcacld2-${kver}` prebuilt module + dpkg postinst hook running `apt install` | module is a normal `/nix/store` derivation |
| `apt.conf.d/99reform-qcacld2` to stop autoremove from eating old modules | no autoremove |
| extlinux fallback booting an old kernel in rescue mode + u-boot offset overflow | fixed-address `boot.scr`, `removeExtlinux = true`, already on 7.3.4 |
| "partial upgrade" permutations (tools first, kernel first, …) | one atomic `nixos-rebuild switch` |
| recovery = `modprobe ath10k_sdio` on a console | `nixos-rebuild switch --rollback`, offline |

The only shared risk is the **old-kernel case**: `ath10k_sdio` is broken before
7.3. That is handled in code by `wifi.driver` defaulting off `kernel.version`
and by an assertion, not by a migration dance.

## 4. What was changed in this repo

### `modules/default.nix`

- New option `hardware.mnt-pocket-reform.wifi.driver` (`"ath10k"` | `"qcacld2"`),
  defaulting to `"ath10k"` when the selected kernel is ≥ 7.3 and `"qcacld2"`
  otherwise, so an old `kernelPackages` pin keeps working without manual edits.
- `wifi.enable` now only means "Wi-Fi at all"; the driver choice is separate.
- `vendorWifi` (`wifi.enable && wifi.driver == "qcacld2"`) gates the four
  qcacld2-specific actions: the module derivation, `boot.kernelModules`,
  the `ath10k_sdio` blacklist, and the vendor firmware.
- Added an assertion rejecting `ath10k` on kernels < 7.3.
- `ath10k_sdio` is *not* added to `boot.kernelModules`: udev autoloads it from
  the SDIO modalias (`sdio:c*v0271d0701*`) once it is no longer blacklisted.
- `mnt_sc`'s certificate fallback now points at the panel driver when qcacld2
  is not in use, instead of failing the build.

### `packages/mnt-sc.nix`

- Argument `qcacld2` renamed to `certFallback`; the fallback copies whichever
  `*.cer` that package ships instead of hard-coding `qcacld2.ko.cer`.
- Error messages no longer tell you to enable qcacld2.

### `flake.nix`

- `mnt-sc` package call passes `certFallback = qcacld2;` (arg rename).
- `qcacld2` / `qcacld2-firmware` outputs are **kept** for now: `checks`
  references `qcacld2-firmware`, and they are the escape hatch for anyone
  pinned below 7.3. Remove them in the cleanup step (§8), not before.

### Not changed yet (deliberately)

- `README.md` option table still says `wifi.enable` builds qcacld2, and the
  "missing MNT pieces" list still includes `qcacld2`. Update after the switch
  is proven.
- `packages/qcacld2*.nix` still exist. Delete in §8.

## 5. Switch procedure

Work from the machine's own console (or a local `tmux`), not over SSH: at two
points in this procedure the only network link is being replaced.

### 5.1 Optional but recommended: dry run without rebuilding

This proves `ath10k_sdio` works *before* you commit a generation to it. The
blacklist stops autoload only — an explicit `modprobe` ignores it.

```bash
sudo systemctl stop NetworkManager iwd
sudo modprobe -r qcacld2            # if "in use": ip link set wlan0 down first
sudo modprobe ath10k_sdio
sudo dmesg | tail -60               # see expected lines below
iw dev                              # expect wlan0 with a phy
sudo systemctl start iwd NetworkManager
```

Expected `dmesg` (device id may differ, look for `ath10k_sdio`):

```
ath10k_sdio mmc1:0001:1: firmware: direct-loading firmware ath10k/QCA9377/hw1.0/firmware-sdio-5.bin
ath10k_sdio mmc1:0001:1: firmware: direct-loading firmware ath10k/QCA9377/hw1.0/board-2.bin
ath10k_sdio mmc1:0001:1: qca9377 hw1.0 target 0x05020000 chip_id ...
ath10k_sdio mmc1:0001:1: firmware ver ... api 6 features ...
ath10k_sdio mmc1:0001:1: htt-ver ... wmi-op 4 htt-op 3 ... hwcrypto 1
```

**Record the MAC now**, it will not be the vendor driver's:

```bash
cat /sys/class/net/wlan0/address        # vendor driver: 38:7c:76:23:33:26
```

Then exercise it: associate, `ping`, `systemctl suspend` + resume, `iw dev`,
`rfkill list`. Revert instantly if anything is off:

```bash
sudo systemctl stop NetworkManager iwd
sudo modprobe -r ath10k_sdio
sudo modprobe qcacld2
sudo systemctl start iwd NetworkManager
```

### 5.2 Build (network-safe)

```bash
cd ~/Documents/nixos-config
nixos-rebuild build --flake .#pocket-reform \
  --override-input nixos-mnt-pocket-reform \
  path:/home/david/Documents/nixos-mnt-pocket-reform
```

Cheap pre-switch assertions on the result — these catch a wrong wiring without
touching the running system:

```bash
ls result/kernel-modules/lib/modules/*/extra/     # only panel + mnt-sc, no qcacld2.ko
grep -c ath10k result/etc/modprobe.d/nixos.conf    # 0
nix path-info -Sh ./result                         # closure size, for the record
```

### 5.3 Switch

```bash
sudo nixos-rebuild switch --flake .#pocket-reform \
  --override-input nixos-mnt-pocket-reform \
  path:/home/david/Documents/nixos-mnt-pocket-reform
```

(the `--override-input` is only needed until the change is pushed and the
flake lock updated: `nix flake update nixos-mnt-pocket-reform`.)

### 5.4 Verify

```bash
lsmod | grep -E 'ath10k|qcacld'      # ath10k_sdio + ath10k_core, no qcacld2
dmesg | grep -i ath10k | tail -30
ip -br link                          # wlan0 up, new MAC
iw dev wlan0 link
iw reg get
```

Then the functional checklist:

- [ ] associates to the home network (WPA2 or WPA3-SAE)
- [ ] `ping -c3 1.1.1.1`, then a DNS lookup
- [ ] DHCP lease obtained (check the router's client list / `nmcli` IP)
- [ ] `systemctl suspend`, resume, still associated (`iw dev wlan0 link`)
- [ ] `rfkill block wifi` / `unblock` recovers
- [ ] throughput: `iperf3 -c <host>` — record it, SDIO is the bottleneck
- [ ] battery drain over ~1 h idle vs. before (ath10k_sdio has no WoWLAN)

## 6. If it breaks

| Symptom | Meaning | Action |
|---|---|---|
| `modprobe: ERROR: could not insert 'ath10k_sdio': No such device` | another driver still owns the SDIO function | `modprobe -r qcacld2`, or you are on a kernel < 7.3 |
| `failed to fetch board data` / `failed to fetch board-2.bin` | `linux-firmware`'s board file does not match the module | set `wifi.driver = "qcacld2"` and report with `dmesg` |
| interface appears, no scan results | rfkill or iwd stale state | `rfkill list`, `systemctl restart iwd` |
| no `wlan0` at all | module not loaded | `dmesg | grep -i ath10k`, `lsmod` |
| works then dies after resume | ath10k SDIO PM regression | stay on `qcacld2` for now |

Nothing here is fatal: the boot path, storage and the rest of the system do not
depend on the Wi-Fi driver. Worst case you boot the same system with no
network and roll back (§7).

## 7. Rollback

```bash
sudo nixos-rebuild switch --rollback
```

This is fully offline and restores the previous generation, which still
contains `qcacld2.ko`, its firmware, and the `ath10k_sdio` blacklist. Your
`boot.scr` has no boot menu, so rollback is a rebuild, not a boot-time choice —
which means **do not garbage-collect** until you are confident:

```bash
# not before a week of stable use
# sudo nix-collect-garbage -d
```

If the machine is ever unreachable, the old generation is still in
`/nix/var/nix/profiles/system-*-link` and can be activated from a TTY with
`sudo /nix/var/nix/profiles/system-<N>-link/bin/switch-to-configuration switch`.

## 8. Cleanup, once proven

1. `README.md`: update the options table (`wifi.enable` → `wifi.enable` +
   `wifi.driver`), drop `qcacld2` from the "missing MNT pieces" list, drop the
   `mnt_sc` certificate-fallback paragraph, drop the `qcacld2` license note.
2. Delete `packages/qcacld2.nix`, `packages/qcacld2-pin.nix`,
   `packages/qcacld2-firmware.nix`.
3. `flake.nix`: remove the `qcacld2` and `qcacld2-firmware` outputs and the
   `qcacld2-firmware` entry in `checks`; make `mnt-sc`'s `certFallback`
   default `null`.
4. `modules/default.nix`: drop the `qcacld2`/`qcacld2Firmware` let bindings,
   the `vendorWifi` branches and the `wifi.driver` option (keep
   `wifi.enable` = "use ath10k_sdio"), keep the ≥ 7.3 assertion.
5. Keep the `ath10k_sdio` blacklist code path if you ever intend to pin
   pre-7.3 kernels; otherwise it goes with step 4.

## 9. Known unknowns

- **MAC address stability.** The vendor driver reports a fixed MAC
  (`38:7c:76:23:33:26`). ath10k on QCA9377 SDIO may report a different one and
  has been reported to randomise it per boot. Check `cat
  /sys/class/net/wlan0/address` across two reboots; if unstable, pin it with
  NetworkManager `cloned-mac-address` rather than fighting the driver. A DHCP
  reservation or an NM profile with a pinned `mac-address` will otherwise stop
  matching.
- **Suspend/resume.** The vendor driver had its own PM hooks; ath10k SDIO has
  no WoWLAN. Verify before relying on it.
- **Regulatory.** `CONFIG_CFG80211_REQUIRE_SIGNED_REGDB=y` applies to both
  drivers, so `iw reg get` limitations are not an ath10k regression.
- **Firmware version.** `linux-firmware`'s QCA9377 `firmware-sdio-5.bin` is
  what upstream tested; the vendor's `qwlan30.bin` is a different build.
- **iwd.** It caches the phy at start; always restart `iwd` after swapping
  drivers.

## 10. Checks run against the refactor (2026-11-20)

Everything below was evaluated/built on the Pocket Reform before any switch;
nothing here touches the running system.

| Scenario | `wifi.driver` | blacklist | extra modules | vendor fw |
|---|---|---|---|---|
| default (kernel 7.3.4) | `ath10k` (auto) | — | panel, mnt-sc | no |
| `wifi.driver = "qcacld2"` | `qcacld2` | `ath10k_sdio` | panel, mnt-sc, qcacld2 | yes |
| `kernelPackages = linuxPackages` (6.18.63) | `qcacld2` (auto) | `ath10k_sdio` | panel, mnt-sc, qcacld2 | yes |
| `wifi.enable = false` | — | — | panel, mnt-sc | no |
| `ath10k` forced on 6.18.63 | — | — | — | assertion fires with the intended message |

Also verified:

- `mnt-sc` builds with `certFallback = panel` (the path used once qcacld2 is
  gone);
- with `kmodigest` replaced by `exit 1`, the fallback branch runs and
  `mnt-sc.ko.cer` is byte-identical to `panel-mnt-pocket-reform.ko.cer`
  (`md5 1c1a3544b26dc253a2bc8bb5ff90c1e3`);
- `nixfmt --check` and `nix-instantiate --parse` clean on all three files.

Reproduce the matrix (eval only, no builds):

```bash
cd ~/Documents/nixos-mnt-pocket-reform
nix eval --impure --json --expr '
let
  f = builtins.getFlake (toString ./.); np = f.inputs.nixpkgs;
  pkgs = np.legacyPackages.aarch64-linux;
  mk = extra: np.lib.nixosSystem {
    system = "aarch64-linux";
    modules = [ f.nixosModules.pocket-reform (np.lib.recursiveUpdate {
      hardware.mnt-pocket-reform.enable = true;
      boot.loader.grub.enable = false;
      fileSystems."/".device = "/dev/null"; fileSystems."/".fsType = "ext4";
      system.stateVersion = "26.05";
    } extra) ];
  };
  pick = c: {
    driver = c.hardware.mnt-pocket-reform.wifi.driver;
    blacklist = c.boot.blacklistedKernelModules;
    modules = c.boot.kernelModules;
    extra = map (x: x.name) c.boot.extraModulePackages;
  };
in {
  default = pick (mk {}).config;
  vendor = pick (mk { hardware.mnt-pocket-reform.wifi.driver = "qcacld2"; }).config;
  oldKernel = pick (mk { hardware.mnt-pocket-reform.kernelPackages = pkgs.linuxPackages; }).config;
}'
```

Note: use `lib.recursiveUpdate`, not `//` — `//` is shallow and would replace
the whole `hardware` attribute, silently evaluating a config that is *not* the
one you think you are testing.

## 11. Appendix — evidence collected on 2026-11-20

```
$ uname -r
7.3.4

$ zgrep -E 'CONFIG_ATH10K|CONFIG_MODULE_SIG_FORCE|CONFIG_FW_LOADER_COMPRESS' /proc/config.gz
CONFIG_CFG80211=m
CONFIG_MAC80211=m
CONFIG_ATH10K=m
CONFIG_ATH10K_CE=y
CONFIG_ATH10K_PCI=m
CONFIG_ATH10K_SDIO=m
CONFIG_ATH10K_USB=m
CONFIG_ATH10K_SNOC=m
CONFIG_ATH10K_DFS_CERTIFIED=y
# CONFIG_MODULE_SIG_FORCE is not set
CONFIG_FW_LOADER_COMPRESS=y
CONFIG_FW_LOADER_COMPRESS_XZ=y
CONFIG_FW_LOADER_COMPRESS_ZSTD=y

$ ls /run/current-system/firmware/ath10k/QCA9377/hw1.0/
board-2.bin.zst  board.bin.zst  firmware-5.bin.zst  firmware-6.bin.zst
firmware-sdio-5.bin.zst  notice_ath10k_firmware-5.txt.zst

$ lsmod | grep -E 'ath10k|qcacld|hci'
hci_uart              135168  0
btqca                  28672  1 hci_uart
qcacld2              5337088  0
cfg80211             1343488  1 qcacld2

$ modinfo ath10k_sdio | head -3
filename: /run/booted-system/kernel-modules/lib/modules/7.3.4/kernel/drivers/net/wireless/ath/ath10k/ath10k_sdio.ko.xz
description: Driver support for Qualcomm Atheros 802.11ac WLAN SDIO devices
```

`/etc/static/modprobe.d/nixos.conf` contained `blacklist ath10k_sdio` before the
change; it is generated from `boot.blacklistedKernelModules`, so removing the
option removes the line in the next generation.

The three out-of-tree modules each had a distinct `.cer` from `kmodigest`,
i.e. the `mnt_sc` fallback had never actually been used — the fallback only
matters if `kmodigest` ever fails, which is why it must not break the build
when qcacld2 is gone.
