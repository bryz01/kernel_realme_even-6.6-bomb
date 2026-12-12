# Building and packaging the `even` kernel (Realme C25 / C25s / Narzo 50A)

This guide builds **Linux 6.6.111 / Android 15-6.6 vendor kernel**, produces `Image.gz-dtb`, and wraps it in an **AnyKernel3 recovery-flashable ZIP**.

> The Arena sandbox cannot run this build: it has no `flex`/`bison`/`clang`, no `android.googlesource.com` access, and the full tree is ~2 GB. Run these steps on a local x86_64 Linux machine.

---

## 0. Get the source **with the fixes**

The working branch **`arena/008090b7-kernel-realme-even-6-6-bomb`** contains:

* the screen-off reboot fix (ILITEK `fortify_panic`) — commit `af2249473`;
* the charger/USB-PD safety fix, removal of the committed signing key, config hardening and build-script pinning — the remediation commit after it (see `KERNEL_ANALYSIS.md` §9).

The repo's default branch `even-6.6` does **not** contain any of them.

```bash
git clone -b arena/008090b7-kernel-realme-even-6-6-bomb \
    https://github.com/bryz01/kernel_realme_even-6.6-bomb.git \
    kernel_realme_even
cd kernel_realme_even
```

If you already have a clone of `even-6.6`, apply the standalone patch instead:

```bash
git apply /path/to/build-fixes.patch
```

(That patch is in the Arena workspace and contains **all** source/config/build-script fixes relative to `928a2006a`; it is ignored by git, so copy it out if you want to keep it.)

---

## 1. Host prerequisites

Ubuntu 22.04 / 24.04 (or equivalent), x86_64:

```bash
sudo apt update
sudo apt install -y \
  git curl make bc zip unzip flex bison openssl libssl-dev libelf-dev \
  python3 perl cpio zstd lz4 device-tree-compiler \
  gcc g++ clang lld llvm \
  gcc-aarch64-linux-gnu binutils-aarch64-linux-gnu \
  gcc-arm-linux-gnueabihf binutils-arm-linux-gnueabihf
```

`run.sh` also calls `llvm-ar`, `llvm-as`, `llvm-nm`, `llvm-objdump` and `llvm-strip`. Verify they are on `PATH`; if not, install the matching `llvm-<version>-tools` package (or use the copies inside your AOSP Clang `./clang/bin`, which is already first in `PATH`).

Why each matters:

| Package | Needed for |
|---|---|
| `flex`, `bison` | Kconfig parser (`make even_defconfig` fails with `flex: not found` otherwise) |
| `libssl-dev`, `openssl` | `scripts/sign-file` / `extract-cert` (`CONFIG_MODULE_SIG=y`) |
| `libelf-dev` | `resolve_btfids`, vmlinux processing |
| `clang`, `lld`, `llvm-*` | `LLVM=1 LLVM_IAS=1` build |
| `gcc-arm-linux-gnueabihf` | 32-bit compat vDSO (`CONFIG_COMPAT=y`, `CROSS_COMPILE_ARM32`) |
| `gcc-aarch64-linux-gnu` | `CROSS_COMPILE=aarch64-linux-gnu-` / `CLANG_TRIPLE` |
| `zip` | AnyKernel3 packaging |
| `dtc` | device-tree compilation (kernel also builds its own) |

**Disk/RAM:** ~35 GB free (source 2 GB + Clang + `out/`), 16 GB RAM recommended, `-j$(nproc)`.

---

## 2. Toolchain (important)

`run.sh` expects a Clang toolchain at **`./clang/bin/clang`**. Two options:

**Option A — recommended: drop in a prebuilt Clang yourself.**  
Use the AOSP Clang that matches the defconfig banner (`clang-r596125`, Clang 22.0.2) or any Clang 18+ with `lld`/`llvm-*` tools:

```bash
mkdir -p clang
# extract / symlink your prebuilt so that ./clang/bin/clang, ld.lld, llvm-ar, ... exist
./clang/bin/clang --version
```

The script skips cloning when `./clang` exists.

**Option B — let `run.sh` clone it.**  
`CLANG_REPO` / `CLANG_BRANCH` are already set at the top of `run.sh` (`android.googlesource.com/platform/prebuilts/clang/host/linux-x86`, branch `main`). Just delete/omit `./clang` and the script will `git clone --depth=1 ... -b main clang-temp`, then move the highest `clang-r*` folder to `./clang`. Be aware: that AOSP prebuilts repo is **very large** and `main` is unpinned. To pin a toolchain directory, set `CLANG_DIR` (and optionally `CLANG_BRANCH`):

```bash
CLANG_DIR=clang-r510928 CLANG_BRANCH=main bash run.sh --choose=1
```

`build.config.constants` names `CLANG_VERSION=r510928`. Option A is still strongly preferred.

AnyKernel3 is fetched automatically at a **pinned revision** (`ANYKERNEL_REV=41f04bdb4ee30a44e429c2c1131d5e8bb32b15f1`), so `master` moving cannot break `anykernel.sh` parsing. Override with `ANYKERNEL_REV=<sha> bash run.sh --choose=1`. To do it manually:

```bash
git init -q anykernel
git -C anykernel remote add origin https://github.com/osm0sis/AnyKernel3.git
git -C anykernel fetch -q --depth=1 origin 41f04bdb4ee30a44e429c2c1131d5e8bb32b15f1
git -C anykernel checkout -q --detach FETCH_HEAD
```

---

## 3. Initialise the KernelSU submodule (mandatory)

`drivers/kernelsu` is a symlink to `../KernelSU/kernel`, and `drivers/Kconfig` sources `drivers/kernelsu/Kconfig`. Without this, `make even_defconfig` dies immediately. **`run.sh` now does this automatically** (`check_submodules()` at the start of `clone_dependencies()`); the manual step below is still useful for a direct `make` build:

```bash
git submodule update --init --recursive
# verify:
test -f KernelSU/kernel/Kconfig && echo OK
git submodule status
```

Pinned commit: `99ff0a27` of `Baka-SU/BakaSU`. BakaSU's `Kbuild` **requires a real git submodule** (it errors if you just copy the files) and may run `git fetch --unshallow` during the build if you cloned it shallow — so use a full submodule clone and keep network available on the first build.

---

## 4. Build with `run.sh`

```bash
chmod 755 run.sh          # script now requires >=0755, not 0777
bash run.sh --choose=1    # 1 = "Build a whole Kernel"
```

It will prompt you twice:

1. **"Select the defconfig you want to process"** — only two exist:
   ```
   0: even_defconfig      <- choose this
   1: gki_defconfig
   ```
   Type `0` or `even_defconfig`.
2. **"Use incremental build? (Y/n)"** — answer `n` for a clean first build.

What it does:

```bash
make O=out ARCH=arm64 even_defconfig
make -j$(nproc) O=out ARCH=arm64 \
     CC=clang LD=ld.lld AR=llvm-ar AS=llvm-as NM=llvm-nm \
     OBJDUMP=llvm-objdump STRIP=llvm-strip \
     CLANG_TRIPLE=aarch64-linux-gnu- \
     CROSS_COMPILE=aarch64-linux-gnu- CROSS_COMPILE_ARM32=arm-linux-gnueabihf- \
     LOCALVERSION=-V1-Even V=0 SKIP_DTBO_CHECK=true
```

Output:

```
out/arch/arm64/boot/Image.gz-dtb        <- kernel + appended mt6768.dtb
out/target/Mairong-Kernel-Even-RUI4-<timestamp>.zip   <- flashable zip
```

The script also prints a SHA512 of the zip. `CONFIG_BUILD_ARM64_APPENDED_DTB_IMAGE=y` with `..._NAMES="mediatek/mt6768"` is why the image is `Image.gz-dtb`; `realme-even.dtsi` is already included by `mt6768.dts`, so **no `.dtbo` needs to be flashed**.

There are **zero `=m` modules** in `even_defconfig` (`grep -c '=m$' ...` → 0), so `do.modules=0` in the zip is correct and no `modules_install` step is needed.

> **Signing key changed:** the committed `certs/mtk_signing_key.pem` was deleted and `CONFIG_MODULE_SIG_KEY` now points at `certs/signing_key.pem`, which `certs/Makefile` generates into `out/certs/` with openssl on a clean build. Signing uses SHA-256 and `MODULE_SIG_FORCE=y`. If you build with a stale `out/`, run `rm -rf out && bash run.sh --choose=1` once so the key is regenerated. The old key is still in git history — treat it as compromised and never reuse it.

> **Other config changes:** `BPF_UNPRIV_DEFAULT_OFF=y`, `IKCONFIG_PROC` off, `MAGIC_SYSRQ_SERIAL` off, `PANIC_TIMEOUT=5`. `SELINUX_DEVELOP`, `DEBUG_FS_ALLOW_ALL`, `KALLSYMS_ALL`, CFI/SCS/KASAN were intentionally left alone because they can break BakaSU/MediaTek HALs; see `KERNEL_ANALYSIS.md` §9.4.

### Manual alternative (no `run.sh`)

```bash
export ARCH=arm64 LLVM=1 LLVM_IAS=1
export PATH="$PWD/clang/bin:$PATH"
make O=out ARCH=arm64 even_defconfig
make -j"$(nproc)" O=out ARCH=arm64 \
     CC=clang LD=ld.lld AR=llvm-ar AS=llvm-as NM=llvm-nm \
     OBJDUMP=llvm-objdump STRIP=llvm-strip \
     CLANG_TRIPLE=aarch64-linux-gnu- \
     CROSS_COMPILE=aarch64-linux-gnu- CROSS_COMPILE_ARM32=arm-linux-gnueabihf- \
     LOCALVERSION=-V1-Even
test -f out/arch/arm64/boot/Image.gz-dtb && echo "kernel image OK"
```

Then copy `Image.gz-dtb` into `anykernel/`, add `anykernel/banner`, make sure `anykernel/anykernel.sh` has:

```sh
kernel.string=Mairong-Kernel-V1 by Heliactyl
device.name1=RMX3430
device.name2=RMX3191
device.name3=RMX3193
device.name4=RMX3195
device.name5=RMX3197
device.name6=even
BLOCK=/dev/block/by-name/boot;
IS_SLOT_DEVICE=0;
do.modules=0;
```

and zip it:

```bash
cd anykernel
zip -r9 ../Mairong-Kernel-Even.zip * -x .git README.md *placeholder
```

---

## 5. Flash it

**Before you start:** unlocked bootloader, a backup of your current `boot`, a known-good kernel ZIP to restore, and >50% battery. The charger fix now keeps the SGM41512 input OVP at **6.5 V** and only relaxes it to 10.5 V while a measured 9 V fixed-PD contract is live (`KERNEL_ANALYSIS.md` §9.1). Even so, **do the first boot and first charging test on a normal 5 V charger**; only test 9 V PD afterwards with a current-limited supply.

### A. Custom recovery (what the ZIP is for)

1. Copy `out/target/Mairong-Kernel-Even-RUI4-*.zip` to the phone.
2. Reboot to TWRP / OrangeFox.
3. **Backup → Boot**.
4. **Install** → select the ZIP → swipe to flash.
5. (Optional) wipe Dalvik/Cache, then **Reboot → System**.

Or from recovery with adb:

```bash
adb sideload Mairong-Kernel-Even-RUI4-*.zip
```

### B. Fastboot (no custom recovery)

The ZIP contains a **kernel image**, not a boot image — you cannot `fastboot flash boot` the ZIP. Repack your stock `boot.img`:

```bash
unzip -o Mairong-Kernel-Even-RUI4-*.zip Image.gz-dtb -d /tmp/k
# Use Android Image Kitchen / unpack_bootimg + mkbootimg with your stock boot.img:
#   replace the "kernel" entry with /tmp/k/Image.gz-dtb, keep ramdisk + dtb/dtbo as-is
fastboot flash boot new-boot.img
fastboot reboot
```

`IS_SLOT_DEVICE=0` means this is **not** an A/B device; the target is `/dev/block/by-name/boot`.

---

## 6. Verify the fixes

```bash
# touch / screen-off crash
adb shell uname -r                 # e.g. 6.6.111-Mairong-V1-Even-g<sha>
adb shell dmesg | grep -i ilitek   # "Write dummy to wake up spi pll clk" now reachable
adb shell dmesg | grep -i fortify  # should be empty
adb shell cat /sys/fs/pstore/console-ramoops-0 | grep -i fortify   # empty

# charger safety
adb shell dmesg | grep -E 'VAC OVP|no usable 9V|step down to 5V'
adb shell cat /proc/config.gz | zgrep -E 'MODULE_SIG_HASH|MODULE_SIG_FORCE|PANIC_TIMEOUT'
```

On a **plain 5 V charger** there must be no `VAC OVP = 10.5 V` line — the register stays at 6.5 V. `MODULE_SIG_HASH` should be `sha256`, and the build should have created `out/certs/signing_key.pem` (no key is committed any more).

Then: **turn the screen off, wait ~10 s, press power**. It should wake without rebooting. If it still reboots, pull the new `console-ramoops-0` and check the next suspects listed in `KERNEL_ANALYSIS.md` §8.

Only after that, with a current-limited PD supply: plug a 9 V fixed-PD source and confirm `VAC OVP = 10.5 V` appears **only while VBUS > 7.5 V**, and that it returns to `6.5 V` on unplug / hard reset / step-down. See `KERNEL_ANALYSIS.md` §9.7 for the full checklist.

---

## 7. Troubleshooting

| Symptom | Fix |
|---|---|
| `flex: not found` / `bison: not found` | `sudo apt install flex bison` |
| `drivers/kernelsu/Kconfig: No such file or directory` | `git submodule update --init --recursive` |
| `-- Can't find BakaSU git submodule!` from Kbuild | Do not copy BakaSU files in; use the real git submodule |
| `clang: not found` / empty compiler banner | Put toolchain in `./clang/bin`; the script now computes `KBUILD_COMPILER_STRING` after cloning |
| `error: Don't have enough permission` | `chmod 755 run.sh` (the 0777 requirement was removed) |
| `use of undeclared identifier 'REG06_SGM41512_OVP_6P5V'` (9 errors in `oplus_sgm41512_charger.c`) | Fixed: the OVP bit macros are now defined in `oplus_sgm41512_charger.h`, which is the header the compiled driver actually includes. Pull the latest commit and rebuild (incremental is fine). |
| `scripts/sign-file` / openssl header errors | `sudo apt install libssl-dev` |
| `No such file: certs/signing_key.pem` / key generation errors | `sudo apt install openssl`; the key is now auto-generated into `out/certs/` — never commit one. The old `certs/mtk_signing_key.pem` is deleted and ignored. |
| `arm-linux-gnueabihf-gcc: not found` (vdso32) | `sudo apt install gcc-arm-linux-gnueabihf` |
| `fatal: couldn't find remote ref <AnyKernel SHA>` | Use `ANYKERNEL_REV=<valid sha> bash run.sh --choose=1`, or delete `anykernel/` and let the default pin fetch again |
| Build succeeds but "Kernel image not found!" | Confirm `out/arch/arm64/boot/Image.gz-dtb` exists; `CONFIG_BUILD_ARM64_APPENDED_DTB_IMAGE=y` |
| Wrong defconfig selected | Re-run and pick `0` / `even_defconfig`, not `gki_defconfig` |
| ZIP flashes but bootloops | Restore backed-up boot; check `console-ramoops-0` for a new panic |

---

## 8. Files in this workspace

| File | Purpose |
|---|---|
| `drivers/input/touchscreen/ILITEK9882/ilitek_v3_spi.c` | fixed screen-off `fortify_panic` (committed `af2249473`) |
| `drivers/power/oplus/charger_ic/oplus_sgm41512_charger.c` | charger/USB-PD VAC OVP safety fix (§9.1) |
| `drivers/power/oplus/pd_ext/pd_core.c` | conservative fabricated PD defaults (§9.1) |
| `arch/arm64/configs/even_defconfig` | SHA-256 module signing, no committed key, low-risk hardening (§9.2, §9.4) |
| `certs/.gitignore`, deleted `certs/mtk_signing_key.pem` | private key removed and re-ignored (§9.2) |
| `run.sh` | 0755, compiler banner, auto submodule init, pinned AnyKernel3, `CLANG_DIR` (§9.3, §9.5) |
| `build-fixes.patch` | standalone combined patch to apply to an `even-6.6` clone |
| `KERNEL_ANALYSIS.md` | full static analysis, §8 ramoops diagnosis, §9 remediation log |
| `google_drive/console-ramoops-0` | the crash log you uploaded |
| `google_drive/pmsg-ramoops-0` | the small binary pmsg record |
