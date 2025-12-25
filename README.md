# meta-ann

`meta-ann` is a minimal Yocto layer used to **fill the gap in the upstream `genericarm64` image** for **Poky (walnascar 5.2.4)** by adding the **missing MTK Genio 1200 kernel configuration**, so the resulting **minimum `genericarm64` image** can boot and run on the **MediaTek (MTK) Genio 1200 EVK**.


## What this layer does

1. **Enable kernel fragment for MTK Genio 1200 support**
   - Adds kernel configuration fragments required for booting and basic hardware enablement on the MTK Genio 1200 EVK.

2. **Enable packages for OS testing**
   - Appends essential testing/debug utilities to the image for basic OS bring-up and validation.

## Target output

- **DISTRO:** `poky`
- **Release:** `walnascar` / **5.2.4**
- **MACHINE:** `genericarm64`
- **Image:** `core-image-base`

## How to build

From the repo root:

```bash
./build.sh
```
## Output image

After a successful build, the image will be available at:
```bash
build/tmp/deploy/images/genericarm64/core-image-base-genericarm64.rootfs.wic
```
