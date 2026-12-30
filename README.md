# OrangeFox for the Xiaomi Mi 9 (cepheus)

Unofficial OrangeFox R11.3_3 with the InfiniR kernel, for ROMs with retrofit
dynamic partitions. Fork of
[raystef66/ofox_cepheus_a16](https://github.com/raystef66/ofox_cepheus_a16).

Download: at the end of the first post in the
[XDA thread](https://xdaforums.com/t/kernel-4-14-357-a14-a15-a16-revenir-1-2-1-mi-9-cepheus-kernelsu-next-susfs.4810083/)

## What's new since R11.3

- The PIN prompt works again. The old recovery used up a place in the protected
  key storage of the phone on every start, until it was full.
- One image for every ROM update. The recovery takes the Android version and
  the patch level from the installed ROM.
- New kernel: InfiniR 4.14.357, without KernelSU and without drivers a recovery
  doesn't need
- /data can be formatted as F2FS (optional, this erases all data)
- "System Image" and "Vendor Image" are now called "Super part 1 of 2" and
  "Super part 2 of 2". They can't be flashed as single images anymore, this
  could break the system.
- The app list shows all installed apps, missing German texts are added

## Install

In your current recovery: Install, choose the image, select Recovery. Or from
your PC:

```
fastboot flash recovery OrangeFox-R11.3_3-Unofficial-InfiniR-cepheus-20261230.img
```

You don't need to format data.

## Good to know

- **Was your PIN prompt missing before?** It works again now, but the key
  storage stays full. Make a backup and format data once **before** you install
  a ROM with a new patch level. Otherwise the recovery will most likely not be
  able to read /data after that update.
- After a ROM update, start Android first, then the recovery. The recovery then
  restarts once by itself, this is normal.
- Tested with crDroid 12 (Android 16). crDroid 11 is not tested yet.
- For bug reports, please add `last_ofox_dmesg.txt` and `last_ofox_logcat.txt`
  from `/cache/recovery` (root needed).

## Build

The released image was made from the R11.3 image of raystef66 with the changes
in this repo. A full build from source is not tested yet.

1. Get the OrangeFox source (fox_12.1), see the
   [OrangeFox wiki](https://wiki.orangefox.tech/en/dev/building).
2. In the source folder, clone this repo:

   ```
   git clone https://github.com/b3zib3zi/infinir_ofox_cepheus_a16 device/xiaomi/cepheus
   ```

3. Apply the patches for the source tree, see
   [patches/README.md](patches/README.md). Don't build without them, the fix
   for the PIN prompt needs them.
4. Build:

   ```
   export ALLOW_MISSING_DEPENDENCIES=true
   . build/envsetup.sh
   lunch twrp_cepheus-eng && mka adbd recoveryimage
   ```

The image is `out/target/product/cepheus/recovery.img`.

Kernel source: branch
[ofox-infinir](https://github.com/b3zib3zi/infinir_kernel_xiaomi_cepheus/tree/ofox-infinir)

## Device

| Device                  | Xiaomi Mi 9                                                   |
| ----------------------: | :------------------------------------------------------------ |
| SoC                     | Qualcomm SDM855 Snapdragon 855                                |
| CPU                     | 1x2.84 GHz Kryo 485 + 3x2.4 GHz Kryo 485 + 4x1.8 GHz Kryo 485 |
| GPU                     | Adreno 640                                                    |
| Memory                  | 6GB / 8GB RAM (LPDDR4X)                                       |
| Shipped Android version | 9.0                                                           |
| Storage                 | 64GB / 128GB / 256GB UFS 2.1 flash storage                    |
| Battery                 | Non-removable Li-Po 3300 mAh                                  |

## Thanks

- The OrangeFox and TWRP teams
- raystef66 for the R11.3 A16 Retrofit image and this device tree
- chematelegram for the retrofit device tree it is based on
- @PeterCxy for the commits and the base: https://github.com/PeterCxy/android_device_xiaomi_violet-twrp
- @mauronofrio for the initial cepheus twrp tree: https://github.com/mauronofrio/android_device_xiaomi_cepheus
- @Pranav-Talmale for the android 12.1 raphael trees base: https://github.com/Pranav-Talmale/android_device_xiaomi_raphael-twrp
