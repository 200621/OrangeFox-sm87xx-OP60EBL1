# OrangeFox Recovery R12.0 (Unofficial) — OnePlus Ace 5 Pro (OP60EBL1 / sm87xx)

Unofficial OrangeFox build for the **OnePlus Ace 5 Pro** (`ro.product.device=OP60EBL1`, platform `sm87xx`).

- OrangeFox: **R12.0**, manifest `fox_16.0` (AOSP 16 / BP2A), build type `Unofficial`
- Arch: arm64-v8a
- Device: **A/B partitions with a dedicated recovery partition** (the combination that makes the stock installer trip — see "Build notes")

Releases live on the [Releases](../../releases) page.

## Downloads

| File | Size | MD5 |
|---|---|---|
| `OrangeFox-R12.0-Unofficial-sm87xx.zip` | 66,304,698 B | `117f457fbe28e8e9ccc8be205000d122` |

Verify before flashing:

```sh
md5sum OrangeFox-R12.0-Unofficial-sm87xx.zip
# 117f457fbe28e8e9ccc8be205000d122
```

The zip is signed with the stock OrangeFox build key (`CN=Android`) by `vendor/recovery/signature/sign_zip.sh` (zipsigner-3.0). The certificate public key is in this repo as `certificate.pem` — only the public half; the private key is **not** included.

## What's inside the zip

```
META-INF/com/google/android/update-binary   (TARGET_DEVICE="sm87xx", TARGET_DEVICE_ALT="OP60EBL1")
META-INF/com/google/android/updater-script
META-INF/debug/default.prop
META-INF/debug/fox_build_vars.txt
magiskboot                                   (1,250,088 B, md5 f15b1273b062362ce7cdb8109a735a44, Magisk v31.1)
recovery.img                                 (104,857,600 B)
sdcard/Fox/FoxFiles/AromaFM/AromaFM.zip
sdcard/Fox/FoxFiles/Magisk.zip
sdcard/Fox/FoxFiles/uninstall.zip
sdcard/Fox/fox.bashrc
META-INF/MANIFEST.MF / CERT.SF / CERT.RSA
```

`fox_build_vars.txt` of this build:

```
FOX_AB_DEVICE="1"
FOX_BUILD_DEBUG_MESSAGES="0"
FOX_BUILD_TYPE="Unofficial"
FOX_DELETE_INITD_ADDON="1"
FOX_DEVICE="sm87xx"
FOX_INTERNAL_RELEASE="R12.0"
FOX_MANIFEST_VER="16.0"
FOX_OUT_NAME="OrangeFox-R12.0-Unofficial-sm87xx"
FOX_TARGET_DEVICES="OP60EBL1"
FOX_VARIANT="default"
OF_USE_MAGISKBOOT="1"
OF_USE_MAGISKBOOT_FOR_ALL_PATCHES="1"
```

## Build notes — two installer fixes, both done at build time via env vars

The sm87xx device tree only sets `AB_OTA_PARTITIONS`. It does **not** set `AB_OTA_UPDATER`, `BOARD_USES_RECOVERY_AS_BOOT`, `FOX_AB_DEVICE` or `OF_AB_DEVICE`. Two things go wrong as a result, and both are fixed by injecting environment variables into the build process — **no source file is modified**.

### 1. `E3004: This package is for sm87xx. This device (OP60EBL1) is not supported`

The installer template (`vendor/recovery/installer/META-INF/com/google/android/update-binary`) ships with `TARGET_DEVICE_ALT=""`. `OrangeFox_vendor.sh` fills it in at build time **only** if `FOX_TARGET_DEVICES` (or `OF_TARGET_DEVICES`) is exported:

```sh
# vendor/recovery/OrangeFox_vendor.sh:350-355
if [ -z "$TARGET_DEVICE_ALT" ]; then
   if [ -n "$FOX_TARGET_DEVICES" ]; then
        export TARGET_DEVICE_ALT="$FOX_TARGET_DEVICES"
```

### 2. `The device is an A/B device. But it also has a recovery partition! I cannot find magiskboot. Quitting!`

`OrangeFox_vendor.sh` decides whether to copy `magiskboot` into the zip from `IS_AB_DEVICE`, which is only set when one of `FOX_AB_DEVICE=1` / `OF_AB_DEVICE=1` / `AB_OTA_UPDATER=true` / `BOARD_USES_RECOVERY_AS_BOOT=true` is visible to the script.

**Important:** setting `FOX_AB_DEVICE := 1` in `BoardConfig.mk` does **not** work. `OrangeFox_vendor.sh` is invoked as a separate shell by the build system, and a plain make `:=` assignment is not exported to it. `fox_build_vars.txt` stays without the variable and the zip ships without `magiskboot`. It must be an environment variable:

```
vendor/recovery/orangefox.mk:607
$(error "OF_AB_DEVICE" is obsolete. Use "export FOX_AB_DEVICE=1" instead)
```

### Build command

```sh
cd <source>
source build/envsetup.sh
lunch twrp_sm87xx-bp2a-eng          # three-segment form required; "twrp_sm87xx-eng" panics with "Missing config trunk_staging"
export FOX_BUILD_DEVICE=sm87xx
export ALLOW_MISSING_DEPENDENCIES=true
export LC_ALL=C
export FOX_AB_DEVICE=1              # -> magiskboot is copied into the zip
export FOX_TARGET_DEVICES=OP60EBL1  # -> TARGET_DEVICE_ALT="OP60EBL1" written into update-binary
mka recoveryimage -j32
```

Build log confirms both steps:

```
-- A/B device - copying magiskboot to zip installer ...
-- Adding the alternative device codename(s): "OP60EBL1"
```

## Flashing

Device has a dedicated recovery partition, so this is a normal recovery-install zip:

1. Boot current recovery (OrangeFox / TWRP)
2. Install → select zip → swipe
3. Reboot → Recovery

The installer will print `for OP60EBL1` and flash `recovery.img` to the recovery partition.

## Upstream

- OrangeFox source: <https://gitlab.com/OrangeFox/OrangeFox> (branch `fox_16.0`)
- Device tree: `device/oplus/sm87xx` (`twrp-16.0` branch)
- `vendor/recovery` commit `1998cfc` — "Update magiskboot binaries from Magisk v31.1"

This repo only contains the **build artifacts**. The source is upstream OrangeFox under its own licence (GPL-3.0); nothing here re-distributes it.

## Disclaimer

Unofficial build. Not supported by the OrangeFox team. Flashing a custom recovery can brick your device — you are solely responsible for what you do with it.
