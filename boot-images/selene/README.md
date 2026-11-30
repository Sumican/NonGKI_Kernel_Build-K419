# Stock boot image input (Selene)

`config-finasu.env` points `SOURCE_BOOT_IMAGE` at `boot-images/selene/boot.img`
and keeps `BUILD_BOOT_IMG=false`, so nothing here is read until you switch
`BUILD_BOOT_IMG` to `true`.

## What belongs here

The **exact stock `boot.img` of the firmware you are running** on your Redmi 10
(`selene`). The kernel is packed back into a copy of that image, so the ramdisk,
kernel command line, header version, offsets and (if present) AVB/DTB fields stay
the ones your device expects. An image from a different model, a different MIUI
build, or a ROM port will produce a boot image that does not match your phone.

This repository cannot ship that file for you: it is a vendor blob tied to a
specific firmware release.

## How to obtain it

From the official fastboot ROM (recommended - it is the untouched image):

1. Download the full fastboot ROM for your exact region/build (e.g. from the
   official MIUI download or `xiaomifirmwareupdater`).
2. Extract `images/boot.img` from the archive. Leave the file byte-identical.

Or from the device (only if it is already rooted / has a recovery you trust):

```sh
adb shell su -c 'dd if=/dev/block/by-name/boot of=/sdcard/boot.img'
adb pull /sdcard/boot.img
```

Or from the recovery dump of the same firmware (`/dev/block/by-name/boot`).

## How to use it

1. Put the file at `boot-images/selene/boot.img`.
2. Set `BUILD_BOOT_IMG=true` in the env file you build with
   (`config-finasu.env` for this target).
3. Run the workflow. It unpacks the stock image, repacks it with the freshly
   built `Image.gz-dtb`, and uploads the result.

With `KERNEL_IDENTITY` set, the uploaded artifact is `NotAlice-boot` and the file
inside it is named `NotAlice-boot.img`.

## When you do not need this

The AnyKernel3 ZIP (`NotAlice-Selene.zip`) flashes the kernel onto the device's
existing boot partition and needs no stock image at all. That is the normal
delivery path; this directory only matters for `BUILD_BOOT_IMG=true`.

## Known limits of the repack step

* It relies on `tools/unpack_bootimg.py --format mkbootimg` accepting the stock
  header (v0/v1/v2). MTK boot images sometimes carry vendor-specific extensions
  that this tool cannot round-trip; if unpacking or `mkbootimg` fails, the step
  stops with an error instead of producing a broken image.
* `Image.gz-dtb` already contains the appended `mt6768.dtb` (and the `selene`
  overlay), so no separate DTB/DTBO image is written. This tree has no
  `dtbo.img` build rule at all, which is why `NEED_DTBO=false`.
