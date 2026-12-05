# GAPD-7500 OpenWrt

OpenWrt port for the LG U+ GAPD-7500 (Davolink GAPD-7500). Images are built by
applying this repository's GAPD-7500 support patch to official OpenWrt source.
initramfs RAM boot and NAND installation have both been verified on real
hardware.

**English** | [العربية](README.ar.md) | [한국어](README.ko.md)

The verified device is a Davolink GAPD-7500 running stock firmware 1.06.08.
Board revisions and partition layouts may differ, so **do not flash factory
images without UART access and a full backup of the original MTD partitions.**

## Status

| Item | Status |
|---|---|
| Boot / root filesystem | NAND auto-boot; SquashFS root with UBIFS overlay verified |
| LAN1 / LuCI / SSH | Working |
| Firewall | firewall4/nftables rules load |
| 2.4/5 GHz Wi-Fi | ath11k brings up both PHYs and the AP interfaces; external client connection not yet verified |
| LED | sysfs control verified |
| USB / LAN2 / WAN / buttons | Controller, PHY and driver detection only; some real-use tests are incomplete |
| sysupgrade | Intentionally blocked |
| Stock restore | Original slot preserved and rollback scripts prepared; an actual restore boot is not yet verified |

A `nss_crypto_clk_src` kernel warning appears once during early boot. It has
not affected any verified function so far, but it is not resolved. The full
test matrix is in
[docs/14-custom-build-test-report.md](docs/14-custom-build-test-report.md)
(Korean) and [docs/09-test-results.md](docs/09-test-results.md).

## Images

Two image types are used:

- `...initramfs-uImage.itb` - RAM test boot before writing anything to NAND.
- `...squashfs-factory.ubi` - written to the inactive rootfs slot after the
  RAM boot and partition layout have been verified.

`sysupgrade.bin` is not supported yet. The factory UBI is also not a file for
the stock web upgrade page.

When using distributed files, compare their hashes against the accompanying
`SHA256SUMS` first.

## Requirements

- 3.3 V TTL USB-UART adapter
- Wired LAN between the PC and the router
- Windows or Linux PC that can run a TFTP server
- Separate storage for the original MTD backup read from the device

Connect only GND, TX and RX on the UART header. Cross the wires: adapter TX to
router RX, adapter RX to router TX. Do not connect VCC. Console settings are
`115200 8N1`.

## Installation overview

1. On the stock system, record the model, firmware version and MTD/UBI layout.
2. Back up at least `mtd0` through `mtd18` to the PC, and compare SHA-256 on
   both device and PC.
3. Confirm that you can enter U-Boot recovery over UART.
4. TFTP the initramfs to `0x44000000` and RAM-boot it with
   `bootm 0x44000000#config@cp03-c1`.
5. At the default address `192.168.1.1`, re-check LAN, SSH, ART/caldata and
   both rootfs slots.
6. Write the factory UBI only to the currently inactive slot.
7. Manually boot the new slot and verify it before switching BOOTCONFIG.

The commands and verification steps used on the real device are documented in:

- [RAM boot log](docs/12-official-openwrt-ram-boot.md)
- [Persistent installation log](docs/13-persistent-openwrt-install.md)
- [Backup and recovery conditions](docs/08-backup-and-recovery.md)

The write scripts under `scripts/device` contain safety checks based on the
test device. If another GAPD-7500 stops on a hash mismatch, do not bypass it:
re-check the backup and partition layout first. RAM boot is treated as the
common path; NAND installation still requires per-device verification.

## Building

On WSL2, build inside the Linux filesystem.

```bash
./scripts/build/build-openwrt-gapd-7500.sh
```

Output is written to `artifacts/openwrt-gapd-7500-release`. The script checks
the FIT/BDF and partition sizes, then prints image sizes and SHA-256 values.
GitHub Actions uses the same build script.

See [docs/06-openwrt-build.md](docs/06-openwrt-build.md) for the detailed build
requirements.

## Documentation

See the [documentation index](docs/README.md). Highlights:

- [Project status](docs/00-project-status.md)
- [Hardware notes](docs/01-hardware.md)
- [UART](docs/02-uart.md)
- [Stock firmware analysis](docs/04-stock-firmware.md)
- [Hidden web surface and security audit](docs/11-hidden-web-and-security-audit.md)
- [Backup and recovery](docs/08-backup-and-recovery.md)

For the Windows tools used when the existing network overlaps the router's
subnet, see [`scripts/windows/README.md`](scripts/windows/README.md).

## Credits and license

- Original GAPD-7500 OpenWrt port and documentation:
  [udonsari0101/gapd-7500-openwrt](https://github.com/udonsari0101/gapd-7500-openwrt).
  This repository is a republished continuation of that work.
- The early port referenced LiBwrt's IPQ60xx work. Current images are built
  from a pinned official OpenWrt commit with this repository's GAPD-7500 patch.

Licensed under GPL-2.0. See [LICENSE](LICENSE).
