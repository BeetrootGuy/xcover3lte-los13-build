
# Samsung Galaxy Xcover 3 (SM-G388F, `xcover3lte`) — LineageOS 13.0 Build Notes

Status as of this writeup: **`mka bacon` completes successfully, produces a flashable zip.**
No hardware available to test flashing/booting — all fixes below are verified at the
build level only, not on-device. Treat this as a solid source-level foundation, not a
confirmed-booting ROM.

---

## Device identity

- Codename: `xcover3lte` (also seen as `xcover3ltexx`, `vivalto3g` in unrelated/incorrect
  sources — don't confuse with those)
- SoC: Marvell PXA1908 (Cortex-A53, 64-bit capable)
- Chassis-mate / donor device: Samsung Galaxy Grand Prime VE (SM-G531F), same PXA1908
  platform — Nemirtingas's `grandprimevelte` LineageOS 13.0 tree was the primary
  cross-reference for this build.
- **Critical distinction**: the *other* Xcover 3 variant, G389F ("Xcover 3 VE"), is a
  completely different SoC (Exynos 3475, chassis-mate is the Galaxy J1 2016) — do not
  conflate the two despite the shared "Xcover 3" marketing name.

---

## Repos

- Device tree (fork, `lineage-13.0` branch): https://github.com/BeetrootGuy/android_device_samsung_xcover3lte
- `pxa1908-common` (fork, `cm-13.0` branch): https://github.com/BeetrootGuy/android_device_samsung_pxa1908-common
- Kernel, vendor tree: unmodified, synced from the `xcover3` GitHub org — see `local_manifest.xml`

## Reproducing this build

```bash
mkdir los13 && cd los13
repo init -u https://github.com/LineageOS/android.git -b cm-13.0
mkdir -p .repo/local_manifests
cp /path/to/local_manifest.xml .repo/local_manifests/
repo sync -j4
source build/envsetup.sh
lunch lineage_xcover3lte-userdebug
mka ramdisk        # workaround for missing root: dependency, see notes below
mka bacon
```

Requires OpenJDK 1.7 (see Toolchain section below) — most modern distros no longer
package this, plan accordingly.

---

Status as of this writeup: **`mka bacon` completes successfully, produces a flashable zip.**
No hardware available to test flashing/booting — all fixes below are verified at the
build level only, not on-device. Treat this as a solid source-level foundation, not a
confirmed-booting ROM.

---

## CRITICAL: Architecture — 32-bit userspace only, despite 64-bit kernel

**This is the single most important finding in this document.** Missing it produces a
ROM that compiles cleanly and fails to boot (or boots partway before `system_server`
dies on its first Binder call) — not a build error.

- The kernel defconfig (`pxa1908_xcover3lte_eur_defconfig`) has both `CONFIG_ARM64=y` /
  `CONFIG_64BIT=y` **and** `CONFIG_ANDROID_BINDER_IPC_32BIT=y` set simultaneously.
- `CONFIG_ANDROID_BINDER_IPC_32BIT` compiles Binder to speak only the old 32-bit-only
  protocol (protocol version 7). A 64-bit userspace process cannot use Binder against
  this kernel at all.
- **Confirmed against real stock firmware**: stock G388F firmware's `/system` has no
  `lib64` directory at all.
- Conclusion: this device shipped with a genuinely 64-bit kernel but 100% 32-bit
  Android userspace — a known pattern for early 64-bit-capable SoCs (2015-2016 era)
  that predates mature 64-bit Android userspace support.

**Fix applied** in `device/samsung/xcover3lte/BoardConfig.mk`:
- `TARGET_ARCH := arm` (was `arm64`)
- `TARGET_ARCH_VARIANT := armv7-a-neon`
- `TARGET_CPU_VARIANT := cortex-a53.a57`
- `TARGET_CPU_ABI := armeabi-v7a`
- `TARGET_CPU_ABI2 := armeabi`
- **Removed** all `TARGET_2ND_ARCH*` lines entirely — no secondary arch needed since
  there's no 64-bit userspace to support.
- `TARGET_KERNEL_ARCH := arm64` **left unchanged** — the kernel itself is genuinely
  64-bit; only the primary *userspace* arch was wrong.

This fix also resolved a separate `external/ffmpeg` NEON assembly build failure
(`aarch64/float_dsp_neon.S` being compiled under the 32-bit assembler) that was a
downstream symptom of the `FFMPEG_MULTILIB`/`FFMPEG_2ND_ARCH` detection logic getting
confused by the (incorrect) 64-bit-primary + 32-bit-secondary configuration.

**After this change, a full clean of the product output was required**
(`rm -rf out/target/product/xcover3lte`) — ABI/path assumptions run deep enough
through the build that a partial/surgical clean isn't trustworthy.

---

## Manifest / local_manifest.xml issues

Repo sources: `xcover3` GitHub org (device tree, kernel, vendor blobs) +
`Nemirtingas` GitHub repos (`pxa1908-common`, `mrvl-common`, Marvell HALs — proven
working via his released `grandprimevelte` LOS13 build).

- **`hardware/marvell/pxa1088`** (xcover3 org) — excluded. This is leftover/unrelated
  code for the older PXA1088 SoC generation (e.g. Tab 4 7.0), not PXA1908. Confirmed
  irrelevant to this device.
- **`android_hardware_mrvl_power`** — does not exist as a separate Nemirtingas repo.
  Power HAL is bundled inside `pxa1908-common/power/` already.
- **`android_hardware_marvell_bootimage`** — excluded. Its `mkbootimg.mk` declares a
  host module also named `mkbootimg`, colliding with AOSP's own `system/core/mkbootimg`
  regardless of `BOARD_CUSTOM_BOOTIMG_MK` routing (Android's build tree-walk discovers
  `Android.mk` files regardless of whether anything references them).
- **`xcover3/pxa-mkbootimg`** — path matters. Must sync to
  `hardware/marvell/pxa1088-mkbootimg` (matching what `custom_mkbootimg.mk` actually
  `include`s), *not* `device/samsung/xcover3lte/tools/pxa-mkbootimg` (that path is
  never referenced as a source location anywhere in the tree — an early, incorrect
  assumption in this project).
- **Duplicate path collisions with the base LOS13 manifest**: `hardware/marvell/bt` and
  `hardware/marvell/wlan` are already declared (behind `marvell_bt`/`marvell_wlan`
  groups) in the stock manifest. Needed explicit `<remove-project>` entries before
  re-adding the Nemirtingas versions at the same paths.

---

## Device tree bugs found and fixed

All of the following are genuine bugs in the upstream `xcover3` org tree, not
environment issues. Worth upstreaming if there's ever a receptive maintainer.

1. **`device.mk`**: `PRODUCTS_PACKAGES` (extra S) instead of `PRODUCT_PACKAGES` — silently
   a no-op, meant NFC packages were never actually included. Fixed by correcting the
   variable name.

2. **`device.mk`**: never inherited `device/samsung/pxa1908-common/pxa1908-common.mk`
   at the product level (only `BoardConfig.mk` had the board-level inherit). Without
   this, the system image would be missing camera HAL, audio HAL, GPS, wifi firmware,
   and other packages/copy-files that live in `pxa1908-common.mk`.

3. **`BoardConfig.mk`**: same missing-inherit problem at the board level — fixed by
   adding `-include device/samsung/pxa1908-common/BoardConfigCommon.mk`.

4. **`hardware/marvell/audio/pxa1088.disabled/Android.mk`**: a `.disabled` directory
   suffix does **nothing** to exclude a directory from Android's build tree-walk (only
   a leading `.` or `_` does). This stale PXA1088-era file declared a duplicate
   `LOCAL_MODULE := audio.primary.mrvl`, colliding with the real
   `hardware/marvell/audio/pxa1908/hal/Android.mk`. Fixed by deleting the directory
   entirely (genuinely dead code for the wrong SoC generation).
   **Watch for this pattern elsewhere** — if another duplicate-module error references
   a `.disabled`-suffixed path, this is almost certainly the same root cause.

5. **`custom_mkbootimg.mk`**: had a manual `include hardware/marvell/pxa1088-mkbootimg/Android.mk`
   line at the top, which duplicated Android's automatic tree-walk discovery of the
   same file — causing a `MODULE.HOST.EXECUTABLES.pxa-mkbootimg already defined by
   itself` error. Fixed by deleting the redundant explicit include.

6. **`custom_mkbootimg.mk`**: used `INSTALLED_BOOTIMG_TARGET` throughout — **not a real
   AOSP variable** (correct name is `INSTALLED_BOOTIMAGE_TARGET`, note the "A"). Since
   it was undefined, every rule using it silently became invalid. Fixed with a
   project-wide rename in that file. (Recovery's equivalent,
   `INSTALLED_RECOVERYIMAGE_TARGET`, was spelled correctly — likely why recovery got
   further than boot did before this was found.)

7. **`BoardConfig.mk`**: `BOARD_CUSTOM_MKBOOTIMG := device/samsung/xcover3lte/tools/pxa-mkbootimg`
   used immediate assignment (`:=`), which evaluates at `BoardConfig.mk` parse time —
   before `HOST_OUT_EXECUTABLES` is actually defined by the core build system. Result:
   silently baked in an empty value, producing a literal `/pxa-mkbootimg` path with no
   directory. **Fixed by using lazy assignment (`=`) instead of `:=`,** deferring
   evaluation until actual use:
   ```makefile
   BOARD_CUSTOM_MKBOOTIMG = $(HOST_OUT_EXECUTABLES)/pxa-mkbootimg
   ```

8. **`custom_mkbootimg.mk`**: the boot image recipe used `-d $(INSTALLED_DTIMAGE_TARGET)`
   in its body but never listed it as a prerequisite, so `make` didn't know to build
   `dt.img` first. Fixed by adding `$(INSTALLED_DTIMAGE_TARGET)` to the target's
   dependency list.

9. **`custom_mkbootimg.mk`**: same missing-prerequisite pattern for `root` (the
   populated ramdisk staging directory) — builds fine standalone (`mka ramdisk`) but
   isn't wired as an explicit dependency of the boot image target. **Workaround in use:
   run `mka ramdisk` before `mka bacon`.** Proper fix (not yet applied) would add
   `$(TARGET_ROOT_OUT)` to the same prerequisite list as the `dt.img` fix above.

10. **`lineage.mk`**: last line of the boot ramdisk `PRODUCT_COPY_FILES` block had a
    typo — `...ueventd.pxa1908.rc:root:ueventd.pxa1908.rc` (two colons) instead of
    `...ueventd.pxa1908.rc:root/ueventd.pxa1908.rc` (one colon, slash before filename).
    This caused the copy-files parser to create a literal file named `root` at the
    product output root, colliding with the `root/` directory the build also needs at
    that same path (`make: *** No rule to make target '.../root'`). Fixed by
    correcting the colon/slash.

11. **`BoardConfig.mk`**: `RECOVERY_VARIANT := twrp` was set but **no actual TWRP
    source was ever synced** — only stock AOSP `bootable/recovery`. This variable
    triggers `project-set-path-variant` in `build/core/config.mk`, which redirects the
    entire recovery build to look at `bootable/recovery-twrp` (nonexistent), which is
    also what the persistent `"No private recovery resources for TARGET_DEVICE
    xcover3lte... bootable/recovery-twrp/res-xhdpi"` warning was pointing at the whole
    time. **Removed `RECOVERY_VARIANT := twrp`** — current build produces stock AOSP
    recovery, not TWRP. See TWRP section below for the real path forward.

12. **`make_ext4fs`**: rejects `0x`-prefixed hex values for `BOARD_*_PARTITION_SIZE`
    entries in `BoardConfig.mk`. Convert to decimal.

---

## SELinux / SEAndroid "not enforcing" recovery boot issue

This was originally reported on XDA as TWRP failing on this device past Android 4.4
("recovery is not seandroid enforcing" boot loop).

**Ruled out**: kernel `CONFIG_ALWAYS_ENFORCE` CFLAGS patching, and appending a literal
`SEANDROIDENFORCE` string to the boot image signature (both were investigated and
disproven against a real, working, community-verified recovery image — see below).

**Confirmed real fix**, verified against two independently working real-world
binaries — a Grand Prime VE (`grandprimevelte`) OmniROM 5.1.1 TWRP recovery that the
XDA community cross-flashes onto the G388F ("hackish TWRP"), and a genuine dedicated
`xcover3ltexx` OmniROM 6.0.1 TWRP build — both contain this in their ramdisk's
top-level `init.rc`:

```
service set_permissive /sbin/toolbox setenforce 0
    oneshot
    seclabel u:r:recovery:s0
```

No explicit trigger needed — no `disabled` flag means it's part of the default init
service class and runs automatically at boot.

**Applied** to `device/samsung/pxa1908-common/rootdir/init.recovery.pxa1908.rc` (the
proper device-specific recovery init file, auto-imported by Android's init system
alongside the main `init.rc` — preferred over hand-patching the generic AOSP
`bootable/recovery/etc/init.rc` template, which a future `repo sync` could clobber).

**Side finding**: the "hackish TWRP" XDA community members reference for this device is
not actually a custom G388F build at all — it's the Grand Prime VE's own OmniROM 5.1.1
TWRP recovery, cross-flashed as-is. Real-world independent confirmation that the
G388F/Grand Prime VE chassis-mate relationship holds at the recovery/bootimg level, not
just in theory.

**`--unknown 0x03000000` boot image header field**: confirmed genuine and necessary via
binary analysis of both real working recovery images (found at header offset 36,
non-standard position vs. stock AOSP header layout). Already correctly present in this
device tree's `BoardConfig.mk` (`BOARD_MKBOOTIMG_ARGS`) — this part was never actually
broken, despite significant time spent investigating it.

---


## TWRP — real source build achieved

Following the same architecture/toolchain groundwork as the ROM build above, a genuine
source-built TWRP recovery was achieved as a **separate concern from the ROM build**
(TWRP does not need a full ROM source tree — recovery-only builds are standard).

**Source**: `omnirom/android_bootable_recovery`, `android-6.0` branch — this is the
actual upstream TWRP 2.8.7.x/3.x-era source for the Marshmallow timeframe (confirmed
via a contemporaneous XDA TWRP release thread for an unrelated Samsung device using
the identical source/branch). Synced into the existing LOS13 tree at `bootable/recovery`,
replacing stock AOSP recovery, with no `RECOVERY_VARIANT` path-redirection needed since
there's only one recovery source in this tree (see the `RECOVERY_VARIANT := twrp`
dead-end documented earlier in this file — not needed once TWRP source is synced directly
to the standard `bootable/recovery` path).

### New issues found and fixed, specific to the TWRP source

1. **`libcryptfs_hw` — Qualcomm-only crypto dependency, real bug with real-world
   impact.** TWRP's `crypto/lollipop/Android.mk` links `libcryptfs_hw`
   (Qualcomm hardware-accelerated disk encryption) whenever
   `TARGET_HW_DISK_ENCRYPTION := true` — and this device tree's `BoardConfig.mk` had
   that flag set to `true`, despite the device being Marvell PXA1908, not Qualcomm.
   The code even defaults to `device/qcom/common/cryptfs_hw` if no
   `TARGET_CRYPTFS_HW_PATH` is set — unambiguously a Qualcomm-only path enabled by an
   unreconsidered copy-paste from a Qualcomm reference device tree.
   **This very likely explains real "can't decrypt /data in TWRP" complaints reported
   on XDA for this device** — not a build-only issue, a genuine functional bug.
   **Fix**: `TARGET_HW_DISK_ENCRYPTION := false` in `BoardConfig.mk`. Software
   `dm-crypt`-based decryption (`libcryptfslollipop` without the hardware add-on)
   should still work; only the nonexistent hardware acceleration path is disabled.
   **Same flag should be checked/fixed in the ROM's `BoardConfig.mk` too** — `vold`
   would hit the identical Qualcomm-only code path for normal OS-level disk
   encryption, independent of TWRP. Not yet verified whether the ROM tree has the
   same flag set.

2. **`libbmlutils` → `system/xbin/busybox` missing.** Base LOS13 manifests don't
   include `external/busybox` (LineageOS uses toolbox/toybox). Added
   `omnirom/android_external_busybox` (`android-6.0` branch) to the manifest.

3. **`BOARD_CHARGING_MODE_BOOTING_LPM` — missing `charger` binary/symlink.** No
   `charger` module or ramdisk symlink exists anywhere in this device tree or in the
   synced `omnirom android-6.0` recovery source (stock AOSP normally symlinks this
   from `healthd`). **Not investigated further** — disabled
   `BOARD_CHARGING_MODE_BOOTING_LPM` in `BoardConfig.mk` instead. Real but minor
   feature loss (no dedicated charging-screen UI when powered off charging; device
   should still charge normally).

### Result

`mka recoveryimage` completes successfully — genuine source-built **TWRP 3.0.2** for
`xcover3lte`, built against the correct 32-bit-primary architecture and the same
validated kernel as the ROM build, with the verified `set_permissive` SELinux fix
already present via the `pxa1908-common` fork.

### Known-working interim/reference binaries (for real hardware, pending this build's own hardware verification)

Two real TWRP binaries were obtained and analyzed during this project, useful as
fallback/verification references:
- A Grand Prime VE (`grandprimevelte`) OmniROM 5.1.1 TWRP, cross-flashed onto G388F by
  the XDA community as the "hackish TWRP" workaround for the 4.4-only official build.
- A genuine dedicated `xcover3ltexx` OmniROM 6.0.1 TWRP 3.1.1 build — real device
  identity confirmed via ramdisk build properties, already has the `set_permissive`
  fix. This is likely already the de facto working solution real 5.1.1+ users use
  today, independent of this project's own build.

Both were used to verify the SELinux fix and the `--unknown 0x03000000` boot image
header field via direct binary analysis, not just documentation/forum claims.

---

## Open items / not yet investigated

- Check whether `TARGET_HW_DISK_ENCRYPTION := true` is also set in the ROM's own
  `BoardConfig.mk` (not just the TWRP build) — if so, normal OS-level disk encryption
  via `vold` likely hits the same Qualcomm-only `libcryptfs_hw` dead end.
- `charger`/`BOARD_CHARGING_MODE_BOOTING_LPM` gap in the TWRP build — not
  investigated, disabled instead.
- No hardware available for this project — everything above is verified at the
  **build/source level only**. Nothing has been flash-tested.
- Camera, RIL, GPS, and hardware video decode should all be expected to have real
  issues once actual hardware testing begins, per Nemirtingas's own documented
  experience porting the same PXA1908 platform to the Grand Prime VE (hardware video
  decode is very likely a permanent limitation — Marvell's codec driver is closed and
  they declined to open it on request).
