# Fixes applied — top findings from the kernel audit

**Branch:** `arena/008090b7-kernel-realme-even-6-6-bomb`
**Commit:** `a49aa90c1` (pushed), on top of `af2249473` (the earlier ILITEK screen-off fix)
**Status:** source changes complete, `scripts/checkpatch.pl` 0 errors / 0 warnings, `bash -n run.sh` OK. **Not compiled or booted here** — this sandbox has no flex/bison/Clang and no AOSP network access.

---

## Build fix (from your `build.log`)

Your build stopped at `drivers/power/oplus/v1/charger_ic/oplus_sgm41512_charger.o` with **9 × `use of undeclared identifier 'REG06_SGM41512_OVP_*'`**. That was my mistake in the charger patch: I used the OVP bit macros from `oplus_sgm41512.h`, but the driver that is actually compiled (`oplus_sgm41512_charger.c`) includes **`oplus_sgm41512_charger.h`**, which had no OVP definitions at all. `v1/charger_ic` is a symlink to `../charger_ic`, so it is the same file.

Fixed by adding `REG06_SGM41512_OVP_MASK` / `_5P5V` / `_6P5V` / `_10P5V` / `_14P0V` to `oplus_sgm41512_charger.h` next to `REG06_SGM41512_ADDRESS`. Values match the standalone driver's header: `BIT(6)` = 6.5 V, `BIT(7)` = 10.5 V, mask `0xC0`; the reset value `0x56` selects 6.5 V and `0x96` selects 10.5 V.

Everything else in that log built cleanly, including `ilitek_v3_spi.o` (touch fix), `pd_core.o` (PD defaults) and `GENKEY certs/signing_key.pem` (new signing key). The `make[3..7] *** ... Error 2` lines are just the cascade from this one file. Rebuild after pulling this commit — an incremental `make` is enough, no clean needed.

---

## 1. Charging / USB-PD — the main fix

`5c3895cd4` made the charger write `0x96` to REG06 on **every hardware init**, raising the SGM41512 input over-voltage threshold from **6.5 V → 10.5 V unconditionally**, with no path that ever lowered it again. A plain 5 V charger therefore ran without that hardware protection. The 9 V PD code also accepted any PDO whose voltage range contained 9 V (including PPS/battery/variable), and never restored the threshold on step-down or unplug.

New invariant: **REG06[7:6] is 6.5 V unless a 9 V fixed PD contract is live and VBUS has actually been measured above 7.5 V.**

| Change | File |
|---|---|
| Reset writes vendor value `0x56` (6.5 V); state reset on every init | `oplus_sgm41512_charger.c` |
| Runtime OVP writes are **masked** to `REG06[7:6]`, so VINDPM/OTG bits survive | same |
| 9 V allowed only for a `FIXED` 9 V PDO with ≥1500 mA; `cap.nr` bounded; second any-type PDO loop removed | same |
| 10.5 V set only immediately before the 9 V request; restored synchronously if the request fails | same |
| Delayed work verifies measured VBUS after 2 s and polls every 5 s while 9 V is intended; restores 6.5 V if VBUS falls back, PD is lost, a hard reset occurs or the cable is unplugged | same |
| Step-down path (`VBUS > 7.5 V` → request 5 V) clears state and schedules the restore | same |
| "Report DCP for non-USB-comm PD chargers" now requires a **verified** 9 V fixed PDO, so a 5 V-only PD brick is not treated as a 1.5 A+ DCP | same |
| Fabricated PD defaults now log a warning and use sink-only `dpm_caps` (no unsolicited dual-role swaps) | `pd_core.c` |
| `vac_ovp_lock` mutex serialises OVP state against PD notifier / charging core / guard work | `oplus_sgm41512_charger.c` |

⚠️ **Bench validation still required before daily use:** with a current-limited programmable PD supply, confirm REG06[7:6] = `01` for 5 V, `10` only while a 9 V contract is live, and back to `01` on unplug / hard reset / step-down. Check against the SGM41512 and MT6358 absolute-maximum ratings. If you cannot do this, 9 V PD effectively stays off unless a real 9 V fixed PDO is advertised — that is the safe default.

## 2. Committed private signing key

Deleted `certs/mtk_signing_key.pem` and re-ignored it. `CONFIG_MODULE_SIG_KEY` now points at `certs/signing_key.pem`, which kbuild auto-generates into `out/certs/`. SHA-1 → **SHA-256**, `MODULE_SIG_FORCE=y` (safe: `even_defconfig` has **zero `=m` modules**).

> The key is still in **git history** (`7303806a9`). Treat it as permanently compromised — never reuse it, and consider a history rewrite if the repo is public.

## 3. Build blockers

`run.sh` now: requires `0755` (not `0777`), computes `KBUILD_COMPILER_STRING` **after** cloning Clang, and **auto-initialises the KernelSU submodule** (`drivers/kernelsu/Kconfig` is required by `drivers/Kconfig`). `BUILD_GUIDE.md` covers host packages, toolchain, build, packaging and flashing.

## 4. Hardening — applied (low risk)

`BPF_UNPRIV_DEFAULT_OFF=y` · `IKCONFIG_PROC` off · `MAGIC_SYSRQ_SERIAL` off · `PANIC_TIMEOUT=-1 → 5` (a panic is now visible for 5 s instead of an instant silent reboot).

**Deliberately not changed:** `SECURITY_SELINUX_DEVELOP`, `DEBUG_FS_ALLOW_ALL`, `KALLSYMS_ALL` (BakaSU/KernelSU SELinux patching + kallsyms lookups, MediaTek HALs reading debugfs), `CFI_CLANG` / `SHADOW_CALL_STACK` / `KASAN` / `UBSAN` (25.8 M-line 2022 vendor drop built with `-Werror`), and upstream 6.6 LTS security merges (a separate rebase). Flipping any of these needs a full build + boot test on the device.

## 5. Unpinned build inputs

AnyKernel3 is pinned to `41f04bdb4ee30a44e429c2c1131d5e8bb32b15f1` (2026-10-27). `CLANG_BRANCH` / `CLANG_DIR` are overridable (`CLANG_DIR=clang-r510928 bash run.sh --choose=1`); the resolved banner and both revisions are printed in the build log. Clang `main` remains the default because the AOSP prebuilts repo is not reachable from this sandbox. BakaSU stays pinned at `99ff0a27`.

---

## What to do next

1. Rebuild from a **clean `out/`** per `BUILD_GUIDE.md` (so the new signing key is generated): `rm -rf out && bash run.sh --choose=1`.
2. Flash; verify screen-off → power wakes without reboot (`console-ramoops-0` has no `fortify_panic`).
3. On a **5 V charger**: `adb shell dmesg | grep 'VAC OVP'` must show no 10.5 V transition.
4. Only then test 9 V PD with a current-limited supply.

Full detail: `KERNEL_ANALYSIS.md` §9 · build/flash steps: `BUILD_GUIDE.md` · combined patch for an `even-6.6` clone: `build-fixes.patch` (verified with `git apply --check`).
