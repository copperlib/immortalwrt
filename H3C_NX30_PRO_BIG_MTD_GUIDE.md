# H3C Magic NX30 Pro — Big-MTD (122.5 MiB) Build & Flash Guide

This branch modifies the **H3C Magic NX30 Pro** (`h3c,magic-nx30-pro`) SPI-NAND partition layout to expand the `ubi` partition from **64 MiB (`0x4000000`)** to **122.5 MiB (`0x7a80000`)** by reclaiming the unused stock H3C partitions (`pdt_data`, `pdt_data_1`, `exp`, and `plugin`).

## Summary of Changes

- **U-Boot DTS** (`package/boot/uboot-mediatek/patches/435-add-h3c_magic-nx30-pro.patch`): Expanded `ubi` (`partition@580000`) to `0x7a80000` (122.5 MiB) and removed `pdt_data`, `pdt_data_1`, `exp`, and `plugin`.
- **Kernel DTS** (`target/linux/mediatek/dts/mt7981b-h3c-magic-nx30-pro.dts`): Matched the U-Boot `ubi` size (`0x7a80000`) and removed the reclaimed stock partitions.
- **Image Size** (`target/linux/mediatek/image/filogic.mk`): Increased `IMAGE_SIZE` for `h3c_magic-nx30-pro` from `65536k` to `125440k`.
- **MAC Address Lookup** (`target/linux/mediatek/filogic/base-files/etc/board.d/02_network` and `11_fix_wifi_mac`): Updated to read `ethaddr` from `u-boot-env` (`mtd1`) first, with a fallback to `pdt_data_1` for compatibility, since `pdt_data_1` is reclaimed by `ubi`.

---

## Build Instructions

```bash
./scripts/feeds update -a
./scripts/feeds install -a
make menuconfig
# Select:
#   Target System: MediaTek ARM
#   Subtarget: Filogic 8x0 (MT798x)
#   Target Profile: H3C Magic NX30 Pro
make -j$(nproc)
```

Output artifacts in `bin/targets/mediatek/filogic/`:
- `immortalwrt-mediatek-filogic-h3c_magic-nx30-pro-bl31-uboot.fip` — Big-MTD U-Boot FIP (`ubi` = `0x7a80000` / 122.5 MiB)
- `immortalwrt-mediatek-filogic-h3c_magic-nx30-pro-initramfs-recovery.itb` — Big-MTD TFTP / NAND recovery image
- `immortalwrt-mediatek-filogic-h3c_magic-nx30-pro-squashfs-sysupgrade.itb` — Big-MTD production firmware
- `immortalwrt-mediatek-filogic-h3c_magic-nx30-pro-preloader.bin` — BL2 preloader (no need to reflash if already running ImmortalWrt/OpenWrt U-Boot)

---

## Prerequisites (Do This Before Flashing!)

1. **Back up critical MTD partitions** from your currently running router (`BL2`, `u-boot-env`, `Factory`, `FIP`, and `pdt_data_1`) and copy them off the router to a safe place:
   ```sh
   dd if=/dev/mtd0 of=/tmp/mtd0_BL2.bin
   dd if=/dev/mtd1 of=/tmp/mtd1_u-boot-env.bin
   dd if=/dev/mtd2 of=/tmp/mtd2_Factory.bin
   dd if=/dev/mtd3 of=/tmp/mtd3_FIP.bin
   dd if=/dev/mtd6 of=/tmp/mtd6_pdt_data_1.bin
   ```
2. **Save your factory MAC address (`ethaddr`) into `u-boot-env` (`mtd1`)** before reclaiming `pdt_data_1`:
   - Read the factory MAC from `pdt_data_1` (or from the sticker on the router):
     ```sh
     . /lib/functions/system.sh
     mtd_get_mac_ascii pdt_data_1 ethaddr
     ```
   - Ensure `ethaddr=<YOUR_FACTORY_MAC>` is stored in `mtd1` (`u-boot-env`) so the Big-MTD firmware automatically restores your WAN, LAN, and Wi-Fi MAC addresses on boot.

---

## Method 1: Flash Without Serial Cable (SSH + TFTP Recovery)

### Step 1 — Flash the New Big-MTD U-Boot (`FIP`)
1. Copy `bl31-uboot.fip` to the router:
   ```bash
   scp -O bin/targets/mediatek/filogic/immortalwrt-mediatek-filogic-h3c_magic-nx30-pro-bl31-uboot.fip root@<router-ip>:/tmp/
   ```
2. SSH into the router (`ssh root@<router-ip>`), verify the SHA-256 checksum against `sha256sums`, unlock `FIP`, and write it:
   ```sh
   sha256sum /tmp/immortalwrt-mediatek-filogic-h3c_magic-nx30-pro-bl31-uboot.fip

   apk update && apk add kmod-mtd-rw
   insmod mtd-rw i_want_a_brick=1
   mtd write /tmp/immortalwrt-mediatek-filogic-h3c_magic-nx30-pro-bl31-uboot.fip FIP
   ```
   > **Warning:** Do **not** power off while `mtd write ... FIP` is running. Wait until the shell prompt returns cleanly.

### Step 2 — Boot Big-MTD `initramfs-recovery` via TFTP
1. Connect your PC directly to a LAN port of the NX30 Pro and set your PC Ethernet IP to **`192.168.1.254/24`**.
2. Start a temporary TFTP server on your PC pointing at the folder containing your built images:
   ```bash
   sudo dnsmasq --no-daemon --port=0 --enable-tftp \
     --tftp-root=/path/to/bin/targets/mediatek/filogic
   ```
   *(Or use `tftpd-hpa` / `atftpd` / `Tftpd64` serving the same folder.)*
3. Power off the router.
4. Hold the **Reset** button while powering on. Keep holding until the **red LED** stays on (~5–8 seconds), then release.
5. Watch the TFTP server log — U-Boot will automatically fetch `immortalwrt-mediatek-filogic-h3c_magic-nx30-pro-initramfs-recovery.itb` and boot into RAM at **`192.168.1.1`**.

### Step 3 — Format `ubi` to Full 122.5 MiB & Flash Sysupgrade
1. SSH into the recovery system (`ssh root@192.168.1.1`, no password) and verify `/proc/mtd`:
   ```sh
   cat /proc/mtd
   # Confirm mtd4 is now: mtd4: 07a80000 00020000 "ubi"  (122.5 MiB)
   ```
2. Cleanly format `mtd4` (`ubi`) to reclaim the full 122.5 MiB and remove all old 64 MiB / stock H3C volumes:
   ```sh
   ubidetach -p /dev/mtd4 2>/dev/null || true
   ubiformat /dev/mtd4 -y
   ubiattach -p /dev/mtd4
   ```
3. Copy both `.itb` files from your PC to `/tmp` on the router:
   ```bash
   scp -O bin/targets/mediatek/filogic/immortalwrt-mediatek-filogic-h3c_magic-nx30-pro-initramfs-recovery.itb \
       bin/targets/mediatek/filogic/immortalwrt-mediatek-filogic-h3c_magic-nx30-pro-squashfs-sysupgrade.itb \
       root@192.168.1.1:/tmp/
   ```
4. Create `ubootenv`, `ubootenv2`, and `recovery` volumes, then run `sysupgrade -n`:
   ```sh
   ubimkvol /dev/ubi0 -n 0 -N ubootenv -s 1MiB
   ubimkvol /dev/ubi0 -n 1 -N ubootenv2 -s 1MiB
   ubimkvol /dev/ubi0 -n 2 -N recovery -s 22MiB
   ubiupdatevol /dev/ubi0_2 /tmp/immortalwrt-mediatek-filogic-h3c_magic-nx30-pro-initramfs-recovery.itb

   sysupgrade -n /tmp/immortalwrt-mediatek-filogic-h3c_magic-nx30-pro-squashfs-sysupgrade.itb
   ```
5. The router will flash `fit`, create `rootfs_data` using all remaining space (~70+ MiB), and reboot into your new Big-MTD ImmortalWrt.

---

## Method 2: Flash With TTL Serial Cable (U-Boot Bootmenu)

1. Start a TFTP server at `192.168.1.254` serving `bin/targets/mediatek/filogic`.
2. In the U-Boot bootmenu:
   - Choose **Option 6** (*Load BL31+U-Boot FIP via TFTP then write to NAND*) and reboot into the new U-Boot.
   - Enter the U-Boot shell (or press Ctrl+C) and erase the old 64 MiB `ubi`:
     ```text
     ubi detach
     mtd erase ubi
     reset
     ```
   - On reboot, choose **Option 5** (*Load recovery system via TFTP then write to NAND*).
   - Choose **Option 4** (*Load production system via TFTP then write to NAND*), then **Option 2** (*Boot production system from NAND*).

---

## Post-Flash Verification

SSH into the router (`ssh root@192.168.1.1`) and verify:
```sh
cat /proc/mtd        # mtd4 should be 07a80000 "ubi" (122.5 MiB)
df -h                # /overlay should show ~70+ MiB available
ubinfo -a            # clean volumes: ubootenv, ubootenv2, recovery, fit, rootfs_data
ip link show eth0    # should match your factory MAC address
```

---

## Future Firmware Upgrades

- **Normal upgrades:** Use LuCI (*System → Backup / Flash Firmware*) or `sysupgrade` with any future `squashfs-sysupgrade.itb` built from this **Big-MTD** branch. You do **not** need to reflash `FIP` or reformat `ubi` again.
- **Important warning:** Never flash an official/upstream 64 MiB `h3c_magic-nx30-pro` image on top of the Big-MTD U-Boot (or vice versa) without also reflashing the matching `FIP` and reformatting `ubi`, or the router will fail to mount `ubi` and bootloop.
