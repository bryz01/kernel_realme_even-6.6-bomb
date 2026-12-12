# Kernel analysis — `kernel_realme_even-6.6-bomb`

**Scope:** static analysis of the checked-out tree on branch `arena/008090b7-kernel-realme-even-6-6-bomb` at `928a2006a` (`config: regen`). No kernel was compiled or booted here; the sandbox lacks `flex`, `bison`, `clang`, `dtc` and the `KernelSU` submodule contents. Findings are based on source, Kconfig, git history, the pinned KernelSU fork, and the GitHub repository metadata.

---

## 1. Executive summary

This is **not** a stock GKI kernel. It is a **full in-tree vendor kernel** for the MediaTek MT6768/MT6769-based Realme C25 / C25s / Narzo 50A ("even", RMX3430), derived from **Android Common Kernel (ACK) `android15-6.6`, Linux 6.6.111, KMI generation 8**. A single maintainer then added roughly **25.8 million lines** of MediaTek/OPlus vendor code in 120 commits during November–December 2026.

It is branded **"Mairong-Kernel V1"** by "Heliactyl"/Badmaneers and ships with **KernelSU (BakaSU fork) built into the kernel** (`CONFIG_KSU=y`), i.e. a permanent root solution with runtime SELinux policy patching.

Highest-priority findings:

| # | Finding | Severity |
|---|---------|----------|
| 1 | Recent charger changes raise the SGM41512 input over-voltage threshold from **6.5 V to 10.5 V unconditionally at every hardware init**, and add hand-written 9 V USB-PD negotiation. No corresponding lowering back to 6.5 V exists in that driver. | **High — hardware safety** |
| 2 | A **4096-bit private module-signing key is committed** (`certs/mtk_signing_key.pem`); module signing uses **SHA-1** and is **not forced**. | High — supply chain |
| 3 | The tree **does not build as checked out**: `KernelSU/` is empty, `drivers/kernelsu` is a dangling symlink, and `drivers/Kconfig` sources a missing Kconfig. `run.sh` also refuses to run unless it is mode `0777`. | High — reproducibility |
| 4 | Hardening is well below production Android/GKI: no CFI, no SCS, `SELINUX_DEVELOP=y`, unprivileged BPF on, `DEBUG_FS_ALLOW_ALL`, `KALLSYMS_ALL`, `IKCONFIG_PROC`, immediate reboot on oops, and **no upstream security merges after 6.6.111 (late 2025)**. | Medium–high |
| 5 | Build inputs are unpinned (Clang `main`, AnyKernel3 `master`) and the BakaSU submodule is pinned to an older commit while upstream has moved on. | Medium |

Despite the repository name, targeted scans found **no evidence of a time bomb, hidden destructive trigger, prompt injection, or exfiltration code**. The GitHub description is `for my bomb device`, which reads as a device nickname. A full audit of ~25.8M vendor lines is out of scope.

---

## 2. Identity and provenance

| Item | Value | Evidence |
|------|-------|----------|
| Kernel version | `6.6.111` | `Makefile` |
| Upstream base | ACK `android15-6.6`, tag `android15-6.6.111_r00`, KMI generation 8 | `build.config.common`, `build.config.constants`, git history |
| First local commit parent | `e148935a1` (`UPSTREAM: crypto: essiv ...`) | `git log` |
| Local development | **120 commits**, 2026-11-12 → 2026-12-10, all by `Badmaneers <dukebraham24@gmail.com>` | `git log --author=Badmaneers` |
| Total history available | 2,563 commits after deepening the shallow clone | `git rev-list --count HEAD` |
| Downstream delta | **14,648 files changed, 25,763,482 insertions, 18,837 deletions** | `git diff --shortstat e148935a1..HEAD` |
| Target SoC | MediaTek MT6768 / MT6769V-CZ ("Helio G70/G85" family), PMIC MT6358 | `arch/arm64/boot/dts/mediatek/mt6768.dts`, defconfig |
| Device | Realme C25 / C25s / Narzo 50A, codename `even`, RMX3430, `oplus6769_216AF` | `run.sh`, `realme-even.dtsi` |
| Firmware target | Realme UI 4 (`RUI4`) | `run.sh` |
| Branding | `Mairong-Kernel-V1-Even`, builder `Heliactyl`, `CONFIG_LOCALVERSION="-Mairong"` | `run.sh`, `even_defconfig` |
| License posture | GPL-2.0 kernel + large vendor drops; BakaSU fork is GPL-3.0 at repo level | `COPYING`, GitHub API |

The huge line count is mostly **generated data, not hand-written logic**: 45 files named `fdvt_fld_leafnode_forest*.h` under `drivers/media/platform/mtk-aie/` contain **13,824,375 lines** of AI face-detection model constants. This is the single biggest contributor to repository size (working tree ~1.9 GB).

---

## 3. Architecture: a "non-GKI" monolithic vendor tree

Rather than keeping vendor modules out-of-tree (GKI), this branch integrates them directly into the kernel source:

* `Kconfig` replaces the ACK `$(KCONFIG_EXT_PREFIX)Kconfig.ext` hook with `source "Kconfig.mtk"`; `Kconfig.mtk` sources **54** vendor `Kconfig.mtk` files.
* `Makefile` defaults `ARCH` to `arm64`, adds MediaTek include paths, `-Wno-macro-redefined`, and exports `DEVICE_MODULES_PATH`.
* `arch/arm64/Kconfig`/`Makefile` reintroduce the vendor **`Image.gz-dtb` appended-DTB** machinery. `even_defconfig` sets `CONFIG_BUILD_ARM64_APPENDED_DTB_IMAGE=y` and `..._NAMES="mediatek/mt6768"`.
* `arch/arm64/boot/dts/mediatek/mt6768.dts` (156 KB) includes `realme-even.dtsi` at line 6009, so board-specific nodes are in the base DTB. `realme-even.dtso` exists as an overlay source but is **not built** with the current appended-DTB config; `run.sh` also does not package any `.dtbo`. This is internally consistent, but means the overlay file is effectively unused.
* `kernel/oplus_cpu/`, `drivers/misc/mediatek/`, `drivers/power/oplus/`, `drivers/gpu/drm/mediatek/mediatek_v2/`, `drivers/gpu/arm/midgard/`, `sound/soc/mediatek/mt6768/`, etc. add OPlus CPU-tuning, camera/ISP, Mali r49p1 GPU, audio, sensors, charging and connectivity code.
* Core kernel edits are small and mostly KSU-related:
  * `fs/exec.c`, `fs/open.c`, `fs/stat.c`, `kernel/reboot.c` — manual `ksu_handle_*` hooks.
  * `block/partitions/efi.c` — rewrites legacy `opporeserve*`/`oppo_custom` GPT labels to `oplus*`.
  * `init/main.c`, `kernel/sched/core.c`, `kernel/kallsyms.c` were touched during the vendor drop but currently diff clean against the ACK base.

### Root implementation (KernelSU / BakaSU)

* `.gitmodules`: `KernelSU` → `https://github.com/Baka-SU/BakaSU`, pinned at `99ff0a27` (2026-11-28). Upstream `main` had moved to `ee6f4c6d` by 2026-12-11.
* `drivers/kernelsu` is a symlink to `../KernelSU/kernel`; `drivers/Kconfig:246` and `drivers/Makefile:206` wire it in.
* `even_defconfig`: `CONFIG_KSU=y`, `CONFIG_KSU_MANUAL_HOOK=y` (not the tracepoint hook), `CONFIG_KSU_MULTI_MANAGER_SUPPORT=y`, `CONFIG_KSU_DISABLE_MANAGER` / `..._DISABLE_POLICY` off, `CONFIG_KSU_SUSFS` off, `CONFIG_KSU_DEBUG` off.
* BakaSU's `Kbuild` verifies the manual hooks at compile time, requires BakaSU to be a real **git submodule**, and runs `git fetch --unshallow` during the build if the submodule is shallow — an unexpected network dependency in a kernel build.
* Manager APK verification accepts BakaSU, official KernelSU and KOWX712 signing certificates; a dynamic extra manager certificate can be added only by an already-root process (`only_root` permission check).
* BakaSU includes `selinux/rules.c`, `sepolicy.c`, `feature/selinux_hide/` and runtime policy patching — the root solution actively modifies SELinux state, which is expected for KernelSU but important for the threat model.

---

## 4. Configuration highlights (`arch/arm64/configs/even_defconfig`, 8,376 lines)

This file is a **full `.config` dump**, not a minimal `savedefconfig`: it contains `CONFIG_CC_VERSION_TEXT="Android ... clang version 22.0.2 ..."` and other host-toolchain-derived values. `build.config.constants` still names `CLANG_VERSION=r510928`. The last commit (`config: regen`) removed 882 lines and added 9, mostly dropping symbols absent from the newer Kconfig tree.

**Good baseline present:** `STACKPROTECTOR_STRONG`, `STRICT_KERNEL_RWX`, `STRICT_MODULE_RWX`, `HARDENED_USERCOPY`, `SLAB_FREELIST_RANDOM/HARDENED`, `INIT_ON_ALLOC_DEFAULT_ON`, `LIST_HARDENED`, `SECCOMP_FILTER`, `RANDOMIZE_BASE`, `UNMAP_KERNEL_AT_EL0`, `RODATA_FULL_DEFAULT_ENABLED`, `ARM64_SW_TTBR0_PAN`, `DM_VERITY`, `MODULE_SIG_FORMAT`, `STATIC_USERMODEHELPER`.

**Notable gaps / exposure:**

| Config | Value | Why it matters |
|--------|-------|----------------|
| `CFI_CLANG`, `SHADOW_CALL_STACK` | off | No forward/backward-edge control-flow hardening; typical for non-GKI vendor kernels but weaker than GKI. |
| `KASAN`, `UBSAN`, `KFENCE`, `PAGE_TABLE_CHECK` | off | No runtime memory-error detection. |
| `SELINUX_DEVELOP` | `y` | Permissive mode is compiled in; `SELINUX_BOOTPARAM` is off, so not switchable from cmdline, but still a production-hardening deviation. |
| `BPF_UNPRIV_DEFAULT_OFF` | off, with `BPF_JIT_ALWAYS_ON=y`, `BPF_LSM=y` | Unprivileged BPF is enabled by default; larger attack surface. |
| `MODULE_SIG_FORCE` | off | Unsigned modules are still loadable (with taint). |
| `MODULE_SIG_SHA1` / `MODULE_SIG_HASH="sha1"` | `y` | Weak signature hash. |
| `MODULE_SIG_KEY` | `certs/mtk_signing_key.pem` | See finding #2. |
| `SYSTEM_TRUSTED_KEYS` | `""` | No separate trusted keyring pinned. |
| `DEBUG_FS`, `DEBUG_FS_ALLOW_ALL` | `y` | Full debugfs exposure. |
| `KALLSYMS_ALL`, `IKCONFIG_PROC`, `ANDROID_DEBUG_KINFO` | `y` | Symbol addresses and full config exposed. |
| `MAGIC_SYSRQ`, `MAGIC_SYSRQ_SERIAL` | `y` | Serial SysRq enabled. |
| `PANIC_ON_OOPS=y`, `PANIC_TIMEOUT=-1` | — | `kernel/panic.c` calls `emergency_restart()` immediately on any oops; combined with `WATCHDOG=y` this can produce hard reboot/boot-loop behaviour on a buggy vendor driver. |
| `CONFIG_LSM` | includes landlock/lockdown/yama/loadpin/... but those LSMs are disabled | Only SELinux is actually built; the LSM list is stock ACK boilerplate. |

**Feature set:** `ZRAM` + `ZRAM_WRITEBACK` (lzo-rle), `F2FS` with compression, `EROFS`, `NTFS3`, `EXFAT`, `OVERLAY_FS`, `DM_VERITY` (no root-hash signature), Android binder/ashmem/vendor hooks, `COMPAT` 32-bit support, `SECCOMP`, `PSI`, `MEMCG`, `schedutil`, Mali r49p1 GPU, MediaTek DRM v2, `DRM_PANEL_REALME_EVEN`, NT36xxx / ILITEK touch, SIA8101 PA, MT6358 codec, SGM41512 / SY6970 / RT9467 / RT9471 chargers, MT6370 / RT1711H Type-C TCPC, camera ISP6s/ISP4_T, WLAN built-in.

---

## 5. Detailed findings

### 5.1 Charger / USB-PD changes are the riskiest recent work

The last week of commits is dominated by charging work on a lithium-battery device:

`5c3895cd4` *oplus: sgm41512: implement 9V/5V USB-PD negotiation and 10.5V VAC OVP*,
`87c211567` *report DCP for non-USB-comm PD chargers so 9V PD triggers*,
`dd3cec2cf` *read PMIC AUXADC_VCDT when pmic_vbus_voltage DT chan is absent*,
`8740cd863` *pd_core: add default sink/source PDOs and dpm_caps when DT nodes are absent*,
`7aa8db3cd` *tcpc_rt1711h: match mediatek,usb_type_c*,
`e953e51ca` / `21254465b` *enable CHARGER_SY6970 / RT9467*.

In `drivers/power/oplus/charger_ic/oplus_sgm41512.h`:

```c
#define REG06_SGM41512_OVP_6P5V   BIT(6)
#define REG06_SGM41512_OVP_10P5V  BIT(7)
```

`sgm41512_reset_charger()` was changed from `0x56` (OVP bits = `01` → 6.5 V) to `0x96` (OVP bits = `10` → 10.5 V):

* `drivers/power/oplus/charger_ic/oplus_sgm41512_charger.c:1271` — unconditional write at every hardware init; called from `sgm41512_hardware_init()` (line 1373) and probe (line 2653).
* `oplus_sgm41512_pd_setup()` (line 1614) writes `0x96` again before requesting 9 V, then calls `tcpm_dpm_pd_request(...)`.
* There is **no `sgm41512_set_ovp(REG06_SGM41512_OVP_6P5V)` restore path in this driver**. So the 6.5 V protection is removed even when a plain 5 V charger is attached or PD is inactive.

The new PD setup also requests 9 V if **any** advertised PDO range contains 9000 mV (second loop does not check `cap.type[i]`), and on `vbus_mv > 7500` it requests 5 V without restoring the lower OVP threshold. `pd_core.c` now fabricates default PDOs/`dpm_caps` when DT nodes are missing rather than failing probe.

**Assessment:** this is intentional enabling of 9 V PD, but it is safety-critical, hand-written power-management code with default/fallback behaviour added to make it work on this board. It deserves bench validation with a programmable PD supply and a check against the SGM41512/PMIC absolute-maximum ratings before daily use. This is the part of the tree I would treat as a potential literal "bomb" risk, not a software logic bomb.

Note on compilation: `CONFIG_CHARGER_SGM41512` is referenced only in `drivers/power/oplus/charger_ic/Makefile:54` and is **not defined in any Kconfig**, so that branch is dead. The file is nevertheless compiled through `drivers/power/oplus/v1/Makefile:356` because `CONFIG_OPLUS_CHG=y` and `CONFIG_OPLUS_CHARGER_MTK6769R=y` add it to the composite `oplus_chg.o`. The PD code is therefore active.

### 5.2 Committed private signing key

`7303806a9` deliberately removed `certs/mtk_signing_key.pem` from `.gitignore` and committed it. The file contains a **4096-bit RSA private key** plus a self-signed certificate (`CN = Build time autogenerated kernel key`, valid 2022-08-22 → 2122-07-29). Anyone can sign a kernel module with it; with `CONFIG_MODULE_SIG_FORCE` off and `SYSTEM_TRUSTED_KEYS=""`, module trust is effectively decorative. Treat the key as public/compromised and replace it with a build-local key.

### 5.3 Out-of-the-box build blockers

1. `KernelSU/` is empty and `git submodule status` shows `-99ff0a27... KernelSU` (uninitialised).
2. `drivers/kernelsu -> ../KernelSU/kernel` is a **dangling symlink**; `test -e drivers/kernelsu/Kconfig` fails.
3. `drivers/Kconfig:246` does `source "drivers/kernelsu/Kconfig"` → `make even_defconfig` cannot parse Kconfig. A trial `make O=/tmp/kbuild_out ARCH=arm64 even_defconfig` in this sandbox stopped earlier at missing `flex`; the missing Kconfig is a second, independent blocker.
4. `run.sh` is mode `0755` but line 53 rejects anything below `0777`, so it exits immediately with `error: Don't have enough permission` unless the user makes the script world-writable. That is both a usability bug and a bad security practice.

Other `run.sh` issues:

* `KBUILD_COMPILER_STRING` is evaluated at line 15, **before** `clone_dependencies()` creates `./clang`, so a fresh build reports an empty compiler string.
* Clang is cloned from `android.googlesource.com` branch `main`, AnyKernel3 from GitHub `master` — neither is pinned, while the defconfig records Clang 22.0.2.
* `do.modules` is set by checking `out/lib/modules`, but the script never runs `modules_install`; `out/lib/modules` will normally not exist, so modules are silently not packaged.
* Only `Image.gz-dtb` / `Image.gz` is copied into the zip; no DTBO or vendor modules are included. This is consistent with the appended-DTB config, but leaves `realme-even.dtso` unused.
* `SKIP_DTBO_CHECK=true` is passed as a make variable after `2>&1`, which works but is easy to misread.

### 5.4 Security and maintenance posture

* **No security backports after 6.6.111.** Every commit after the ACK base is local vendor work; there are no `Linux 6.6.11x` merges, `UPSTREAM:` CVE fixes or ACK tag merges in the 120 downstream commits. The branch is ~14 months behind the 6.6 LTS/ACK security stream as of 2026-12-12.
* **Root by design.** `CONFIG_KSU=y` built-in, manual syscall hooks in core VFS/reboot paths, runtime SELinux policy patching, multi-manager certificate acceptance. This is expected for a hobbyist root kernel but changes the device's trust model fundamentally.
* **Non-GKI vendor monolith.** 25.8M added lines from a 2022-era MTK/OPlus drop ported onto 6.6; many drivers use deprecated patterns (`set_fs(KERNEL_DS)` appears in MediaTek/OPlus code), `-Werror` in parts of the OPlus charger Makefile, and `-Wno-macro-redefined` globally. Recent commits fixing an infinite loop in Mali `kbase_mmap`, a `fortify_panic` OOB read in the ILITEK touch driver, and touchscreen firmware selection show this porting is still stabilising.
* **Debug-heavy config.** `DEBUG_FS_ALLOW_ALL`, `KALLSYMS_ALL`, `IKCONFIG_PROC`, `MAGIC_SYSRQ_SERIAL`, `ANDROID_DEBUG_KINFO`, `PSTORE`/`AEE`/`mrdump` vendor crash infrastructure.
* **Panic behaviour.** `PANIC_ON_OOPS=y` + `PANIC_TIMEOUT=-1` means any oops triggers an immediate `emergency_restart()`. On a driver with remaining porting bugs, this can look like a random reboot loop.

### 5.5 What I did *not* find

Targeted scans across the tree for `curl|wget ... | sh`, base64 payloads, reverse-shell strings, hardcoded remote endpoints, date/time-triggered logic, AI-agent/prompt-injection text, and credential-changing code outside expected KernelSU/vendor locations produced only normal upstream kernel/documentation hits. There is **no obvious logic bomb, backdoor, or time trigger**. The only literal "bomb" string in vendor code is a comment in `wmt_dbg.c` about an unexpected buffer condition. This is not an exhaustive audit of the vendor drop.

---

## 6. Recommendations (ordered)

1. **Before flashing:** verify the 9 V PD path on real hardware with a current-limited PD supply. Restore `REG06` to 6.5 V OVP for non-PD chargers, or gate the 10.5 V setting strictly on a successfully negotiated 9 V contract and reset it on unplug/step-down. Avoid unconditional `0x96` in `sgm41512_reset_charger()`.
2. **Remove the private key from git**, rotate it, add `certs/mtk_signing_key.pem` back to `.gitignore`, use SHA-256+, set `MODULE_SIG_FORCE=y` if module trust matters, and pin `SYSTEM_TRUSTED_KEYS`.
3. **Make the tree buildable from a clean clone:** document `git submodule update --init --recursive`, or vendor the BakaSU kernel directory and adjust its `Kbuild` (which currently errors unless it is a git submodule). Fix `run.sh` to require `0755`, not `0777`; compute `KBUILD_COMPILER_STRING` after cloning; pin toolchain/AnyKernel revisions; fix module packaging.
4. **Rebase/merge current ACK 6.6 LTS security updates**, or explicitly document the supported patch level.
5. **Harden the config** for anything beyond a development device: disable `BPF_UNPRIV_DEFAULT_OFF` (i.e. enable unprivileged-BPF-off), `SELINUX_DEVELOP`, `DEBUG_FS_ALLOW_ALL`, `MAGIC_SYSRQ_SERIAL`, `IKCONFIG_PROC`; consider `PANIC_TIMEOUT=5` instead of `-1` for diagnosable crashes; enable CFI/SCS if the vendor drivers can be built with them.
6. **Trim generated blobs**: the 45 `fdvt_fld_leafnode_forest*.h` model headers (13.8M lines) dominate the repo; if only one AIE firmware variant is needed, keep that one.
7. **Clean up Kconfig**: either define `CHARGER_SGM41512` properly or remove the dead `obj-$(CONFIG_CHARGER_SGM41512)` line in `charger_ic/Makefile`; decide whether `realme-even.dtso` should be built/packaged or deleted.

---

## 7. Reproduction notes

```sh
git log --oneline -30
git diff --shortstat e148935a1d484f8a9a0742acbb22ca966f8067df HEAD
git log --author=Badmaneers --oneline | wc -l
git submodule status
ls -l drivers/kernelsu
grep -n 'CONFIG_KSU\|CONFIG_MODULE_SIG\|CONFIG_PANIC' arch/arm64/configs/even_defconfig
openssl x509 -in certs/mtk_signing_key.pem -noout -subject -dates
git show 5c3895cd4 -- drivers/power/oplus/charger_ic/oplus_sgm41512_charger.c
```

The `KernelSU` analysis used a temporary checkout of `Baka-SU/BakaSU` at the pinned commit `99ff0a27ca5477180da6d70e7387b91b0a9aa5b7`; nothing from it was copied into this repository.

---

## 8. Follow-up: screen-off reboot diagnosed from ramoops (2026-12-12)

**Logs read from Google Drive:** `console-ramoops-0` (262,132 bytes) and `pmsg-ramoops-0` (48 bytes; the user wrote `psmg`, the actual file is `pmsg`). The pmsg record is a binary `TENS` record with no additional text.

**Symptom chain** (`console-ramoops-0`, ~54.388 s):

```
MTK_DISP_BLANK_POWERDOWN (screen off)
  -> ili_disp_notifier_callback
  -> ili_sleep_handler(TP_DEEP_SLEEP)
  -> ili_switch_tp_mode(P5_X_FW_GESTURE_MODE)
  -> ili_move_gesture_code_iram
  -> ili_set_tp_data_len
  -> ili_set_gesture_symbol            ("Dump Gesture symbol data")
  -> ilits->wrapper()                 (SPI)
  -> ili_spi_pll_clk_wakeup()
  -> ipio_memcpy()  -> "detected buffer overflow in memcpy"
  -> fortify_panic / BUG / mrdump / ipanic_die
  -> reboot
```

`CONFIG_PANIC_ON_OOPS=y` with `CONFIG_PANIC_TIMEOUT=-1` makes that BUG an immediate `emergency_restart()`, which is exactly "screen off → won't wake → reboots".

**Running kernel:** `6.6.111-Mairong-gdd3cec2cf4bb-dirty #10`. `dd3cec2cf` is newer than `a62ecd172` (`input: touchscreen: ilitek_v3_spi: fix fortify_panic out-of-bounds read in ili_spi_wrapper`), so the first FORTIFY fix is already present. This is a **second, independent occurrence of the same bug class**.

**Root cause:** `ili_spi_pll_clk_wakeup()` in `drivers/input/touchscreen/ILITEK9882/ilitek_v3_spi.c`:

```c
u8 wakeup[9] = {...};
u32 wlen = sizeof(wakeup);      /* 9 */
...
wlen += 3;                      /* 12, includes SPI header */
ipio_memcpy(&wdata[3], wakeup, wlen, wlen);   /* copies 12 bytes from a 9-byte array */
```

FORTIFY detects the source-buffer overread and panics. The missing `ILI_INFO("Write dummy to wake up spi pll clk")` line is expected: the panic happens in the `memcpy` *before* that print. The `ili_fw_dump_iram_data+0x0/0x284` frame in the unwound stack is an LTO/ICF symbolisation artifact for the inlined copy, not a real call from `ili_set_gesture_symbol()`.

**Fix applied** (same file, `scripts/checkpatch.pl`: 0 errors, 0 warnings):

* copy `payload_len = sizeof(wakeup)` bytes with `dest_size = sizeof(wdata) - index`;
* compute the SPI transfer length as `payload_len + index` after the copy;
* guard the MP-test CDC checksum branch so it cannot write `wdata[sizeof(wdata)]` when `wlen` is already 128.

**Relation to the replacement LCD:** this is a **touch-controller driver bug, not a panel mismatch**. The OEM/second-source panel routes through the ILITEK ILI9882 SPI touch path added in `04a7c17e3` ("even: Add Ilitek ILI9882N/ILI7807S TDDI touch + multi-panel display support"), which is why the gesture-mode suspend path is now exercised. No `panel-realme-even.c` change is needed for this crash.

**Verification:** rebuild and reflash, then pull the next `console-ramoops-0`. If any reboot remains, the next suspects are the other unchecked copy sites in this driver: `ilitek_v3_hostdl.c:491/496/508/729`, `ilitek_v3_touch.c:744/832`, `ilitek_v3_node.c:2414`, and `memcpy(&ilits->update_buf[5], w_buf, w_len)` in the firmware-upgrade path. Optionally set `CONFIG_PANIC_TIMEOUT=5` (instead of `-1`) so a future oops is visible on-screen before the reboot instead of looking like a silent hang.

---

## 9. Remediation applied to the five top findings (2026-12-12)

All changes are on `arena/008090b7-kernel-realme-even-6-6-bomb`.  Source diffs pass `scripts/checkpatch.pl --no-tree` with 0 errors / 0 warnings; `bash -n run.sh` passes.  **No kernel was compiled or booted in this sandbox** (no flex/bison/Clang, no AOSP network access), so every change below still needs a real build and on-device validation.

### 9.1 Finding 1 — charger / USB-PD (hardware safety) — primary fix

`drivers/power/oplus/charger_ic/oplus_sgm41512_charger.c` and `drivers/power/oplus/pd_ext/pd_core.c`.

The invariant introduced is: **REG06[7:6] stays at 6.5 V (`0x56`) unless a 9 V fixed PD contract is live and VBUS has actually been measured above 7.5 V.**

| Before | After |
|---|---|
| `sgm41512_reset_charger()` wrote `0x96` (10.5 V OVP) on every probe / hardware init / watchdog reset, with no restore path | Writes the vendor reference `0x56` (6.5 V) and resets the software state. No boot or reset path can leave the relaxed threshold set. |
| `oplus_sgm41512_pd_setup()` wrote a full-register `0x96` before requesting 9 V, clobbering VINDPM/OTG bits | New `sgm41512_set_vac_ovp()` does a **masked** write of only `REG06[7:6]`, so `sgm41512_set_vindpm_vol()` values survive. |
| A second PDO loop matched **any** cap whose range contained 9000 mV (PPS APDO, battery, variable) and issued a fixed 9 V request | Only `TCPM_POWER_CAP_VAL_TYPE_FIXED` 9 V PDOs with ≥1500 mA qualify; `cap.nr` is clamped to `ARRAY_SIZE(cap.max_mv)`. |
| OVP was raised even when `tcpm_dpm_pd_request()` failed or the source never switched | Raise immediately before the request; on request failure restore 6.5 V synchronously. A delayed work verifies VBUS after 2 s and restores 6.5 V if it never exceeded 7.5 V. |
| Step-down (`vbus > 7500` → request 5 V) never restored the lower threshold | Clears the requested voltage and schedules the same guard work, which restores 6.5 V once VBUS has settled. |
| No handling for PD hard reset / PE_READY loss / Type-C unplug | `pd_tcp_notifier_call()` clears `pd_type`, `pd_request_mv` and `pd_9v_capable` and schedules an immediate OVP restore. |
| No monitoring while 9 V is active (a source can fall back to 5 V silently) | `vac_ovp_work` re-arms every 5 s while a 9 V contract is intended, reconciling the threshold with measured VBUS. It also retries if the 6.5 V restore is blocked (e.g. charger suspended). |
| `oplus_sgm41512_get_charger_type()` reported `USB_DCP` for **any** PD source without USB comms | Promotion to DCP now requires a cached, verified 9 V fixed PDO, so a plain 5 V PD brick is no longer treated as a 1.5 A+ DCP. |
| `pd_core.c` silently fabricated PDOs/`dpm_caps` including dual-role power/data | Still supplies 5 V-only fallbacks (needed on this board, DT nodes are absent) but logs `pr_warn` and uses **sink-only** `dpm_caps`, avoiding unsolicited role swaps. |

A per-chip mutex (`vac_ovp_lock`) serialises OVP state against PD notifier events, the charging core and the guard work; lock order is `vac_ovp_lock → sgm41512_i2c_access` everywhere.

**Still required — bench test before daily use:** with a current-limited programmable PD supply, verify (a) 5 V charger → `REG06[7:6] == 01`; (b) 9 V fixed-PD source → `10` only after `vbus > 7.5 V`; (c) unplug / hard reset / PD step-down → back to `01`; (d) `dmesg | grep 'VAC OVP'` shows both transitions. Check against the SGM41512 and MT6358 absolute-maximum ratings. If you do not have a bench supply, the safest option is to disable 9 V PD entirely (see §9.6).

### 9.2 Finding 2 — committed private signing key

* `certs/mtk_signing_key.pem` **deleted** from the tree and re-ignored via `certs/.gitignore` (`/mtk_signing_key.pem`, `/signing_key.pem`).
* `CONFIG_MODULE_SIG_KEY` → `certs/signing_key.pem`, so kbuild's `certs/Makefile` generates a fresh build-local key (into `out/certs/`) on every clean build. This is required: with the old path pointing at a deleted file the build would fail.
* `CONFIG_MODULE_SIG_SHA1` → off, `CONFIG_MODULE_SIG_SHA256=y`, `CONFIG_MODULE_SIG_HASH="sha256"`.
* `CONFIG_MODULE_SIG_FORCE=y`. Safe here because `even_defconfig` has **zero `=m` modules**; if you later enable loadable modules they must be signed.
* `CONFIG_SYSTEM_TRUSTED_KEYS` remains `""` — pinning a trusted keyring requires a key you control outside git, which cannot be done in this workspace.

⚠️ The key is still present in **git history** (added by `7303806a9`). Treat it as permanently compromised: rotate/never reuse it, and if this repository is public, consider a history rewrite. Deleting the file from HEAD does not remove old commits.

### 9.3 Finding 3 — out-of-the-box build blockers

* `run.sh` now requires mode `0755` (not `0777`) — from commit `af2249473`.
* `KBUILD_COMPILER_STRING` is resolved after the Clang clone — from commit `af2249473`.
* `run.sh` gained `check_submodules()`, called at the start of `clone_dependencies()`: it runs `git submodule update --init --recursive` when `drivers/kernelsu/Kconfig` is missing and aborts with a clear message if it still is. A clean clone can now build without a manual step.
* `BUILD_GUIDE.md` documents host packages, toolchain placement, submodule semantics (BakaSU's `Kbuild` needs a real submodule), build, packaging and flashing.

### 9.4 Finding 4 — hardening posture

Applied (low risk, no vendor-runtime dependency):

| Config | Change |
|---|---|
| `BPF_UNPRIV_DEFAULT_OFF` | `y` — unprivileged BPF disabled by default |
| `IKCONFIG_PROC` | off — `/proc/config.gz` no longer exposed |
| `MAGIC_SYSRQ_SERIAL` | off — `MAGIC_SYSRQ` itself stays enabled |
| `PANIC_TIMEOUT` | `-1` → `5` — a panic is visible for 5 s before reboot instead of an instant silent restart |

Deliberately **not** flipped, with reasons (each needs a full build + boot test, and this kernel is still stabilising vendor code):

* `SECURITY_SELINUX_DEVELOP`, `DEBUG_FS_ALLOW_ALL`, `KALLSYMS_ALL` — BakaSU/KernelSU does runtime SELinux policy patching and `kallsyms` lookups, and MediaTek/OPlus HALs read debugfs as non-root. Disabling these can produce a boot loop or a broken root solution.
* `CFI_CLANG`, `SHADOW_CALL_STACK`, `KASAN`, `UBSAN`, `KFENCE` — the 25.8 M-line 2022-era vendor drop is not known to build with them; `-Werror` is set for `CONFIG_OPLUS_CHARGER_MTK6769R`.
* Upstream 6.6 LTS/ACK security merges after 6.6.111 — a rebase is a separate project, not a config edit.

### 9.5 Finding 5 — unpinned build inputs

* `ANYKERNEL_REV` defaults to `41f04bdb4ee30a44e429c2c1131d5e8bb32b15f1` (osm0sis/AnyKernel3 `master`, 2026-10-27, "Fix unpack exit status handling in split_boot()"), fetched with `git fetch --depth=1 origin <sha>` and checked out detached. Override with `ANYKERNEL_REV=... bash run.sh --choose=1`.
* `CLANG_BRANCH` and `CLANG_DIR` are overridable (`CLANG_DIR=clang-r510928 ...`) so a specific AOSP Clang directory can be pinned; `build.config.constants` names `r510928`. The default still resolves to the newest `clang-r*` in `main` because the sandbox cannot query `android.googlesource.com`. The resolved banner and both revisions are printed in the build log.
* The BakaSU submodule remains pinned at `99ff0a27`; upgrading it is a separate decision (upstream `main` was `ee6f4c6d` on 2026-12-11).

### 9.6 Optional: disable 9 V PD entirely

If you cannot bench-validate the PD path, the conservative option is to keep 5 V only. With the fixes above this already happens automatically unless a 9 V fixed PDO is advertised, but you can additionally make `oplus_sgm41512_pd_setup()` return `-EINVAL` immediately. That guarantees `REG06` never leaves 6.5 V, at the cost of slower charging.

### 9.7 Verification checklist

1. Clean build per `BUILD_GUIDE.md` — confirm the auto-generated `out/certs/signing_key.pem` appears and no `certs/mtk_signing_key.pem` is required.
2. Flash; `adb shell cat /proc/config.gz | zgrep MODULE_SIG_HASH` → `sha256`; `adb shell uname -r` matches the new build.
3. `adb shell dmesg | grep -E 'VAC OVP|no usable 9V|step down to 5V'` on a plain 5 V charger → must show `VAC OVP = 6.5 V` (or no OVP transitions at all).
4. Screen off → power → wakes without reboot; `console-ramoops-0` has no `fortify_panic`.
5. Only after 1–4, test a 9 V PD source with a current-limited supply and confirm the 10.5 V threshold appears only while VBUS > 7.5 V and disappears on unplug.
