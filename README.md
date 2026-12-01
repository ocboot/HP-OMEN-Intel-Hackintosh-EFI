# HP OMEN Intel — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-5-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **HP OMEN Intel** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **HP OMEN 2 Pro 15-ax** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-OMEN-Intel-Hackintosh-EFI/releases/download/latest/HP-OMEN-2-Pro-15-ax-EFI.7z) · [Details](https://ocboot.com/hp-omen-2-pro-15-ax-efi/) |
| **HP OMEN 3 Laptop 15-ce0xx** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-OMEN-Intel-Hackintosh-EFI/releases/download/latest/HP-OMEN-3-Laptop-15-ce0xx-EFI.7z) · [Details](https://ocboot.com/hp-omen-3-laptop-15-ce0xx-efi/) |
| **HP OMEN 4 5 Laptop 15 dc1xxx** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-OMEN-Intel-Hackintosh-EFI/releases/download/latest/HP-OMEN-4-5-Laptop-15-dc1xxx-EFI.7z) · [Details](https://ocboot.com/hp-omen-4-5-laptop-15-dc1xxx-efi/) |
| **HP OMEN 6 2020 Laptop 15-ek0xxx ep0xxx** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-OMEN-Intel-Hackintosh-EFI/releases/download/latest/HP-OMEN-6-2020-Laptop-15-ek0xxx-ep0xxx-EFI.7z) · [Details](https://ocboot.com/hp-omen-6-2020-laptop-15-ek0xxx-ep0xxx-efi/) |
| **HP OMEN 6 Plus Laptop 15-ek1xxx** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-OMEN-Intel-Hackintosh-EFI/releases/download/latest/HP-OMEN-6-Plus-Laptop-15-ek1xxx-EFI.7z) · [Details](https://ocboot.com/hp-omen-6-laptop-15-ek1xxx-efi/) |

## Model Notes & BIOS Settings

### HP OMEN 2 Pro 15-ax

For the special variant of HP OMEN 2 Pro equipped with an AMD Radeon RX 460 dGPU.

Feature Notes: macOS natively/OOB supports the RX 460 dGPU with full hardware acceleration and Metal rendering, delivering great video editing and graphics performance. In BIOS, disable Secure Boot and enable AHCI mode.

Disable Secure Boot in BIOS.

The best part about this laptop is that the RX 460 dGPU can be fully driven!

Working: SD card reader, Wi-Fi, iGPU, audio (rebooting from Windows into macOS results in no sound; shut down and cold-boot directly into macOS to get audio), trackpad, battery readout, mapped USB ports, webcam, CPU power management, and Turbo Boost. Known Issues: Bluetooth may not work.

### HP OMEN 3 Laptop 15-ce0xx

For HP OMEN 3 (15-ce series) and 17-an series gaming laptops (7th-gen Intel H-series platform).

Installation & Display Output Notes:

1. Graphics & Power: Only the HD 630 iGPU is supported; the GTX 1050 / 1050Ti dGPU cannot be driven and is disabled to reduce heat.
2. External Display Limitation: HDMI and MiniDP ports are typically wired directly to the dGPU, so external display output is unavailable in macOS.

### HP OMEN 4 5 Laptop 15 dc1xxx

For HP Coffee Lake gaming laptops: Pavilion 15-cx and OMEN 15-dc. Both are based on the HM370 chipset with very similar ACPI hardware layouts (e.g., ALC295 audio and Intel Wi-Fi) and share a common OpenCore EFI.

Tested working on macOS Sonoma 14, and backward-compatible with Monterey and Ventura. In BIOS, disable Secure Boot and enable AHCI mode.

Notes: Cannot be installed on a SATA drive, and avoid updating to the latest BIOS if possible. Some sub-models are dGPU-only and cannot install macOS—only hybrid/iGPU-enabled units can be installed.

### HP OMEN 6 2020 Laptop 15-ek0xxx ep0xxx

For HP OMEN 15-ek0xxx and ep0xxx series (2020 OMEN 6), based on the 10th-gen Intel Comet Lake platform; verified working on macOS Sonoma.

Key Installation Notes (Must Read):

1. dGPU-Only Variants: Some OMEN sub-models are wired for dGPU-only direct output (with the iGPU disabled); those units cannot install macOS.
2. BIOS Storage Mode: Some BIOS revisions lack the option to switch SATA mode to AHCI (or removed it). If both SATA and NVMe are locked in RAID mode, internal drives will not be detected and you will need to install macOS onto an external USB drive.
3. Compatibility: Theoretically compatible with all HP OMEN 15-ek/ep models using 10th-gen H-series CPUs (such as i5-10300H, i7-10750H, i7-10870H).

To install macOS on this model, you MUST switch graphics mode to Hybrid—dGPU-only mode will not work!

### HP OMEN 6 Plus Laptop 15-ek1xxx

For HP OMEN 6 Plus 15-ek1xxx series gaming laptops (10th-gen Intel 8-core H-series platform).

Installation Tips: Make sure your unit is not a dGPU-only variant; the BIOS must allow switching the storage controller to AHCI mode; the RTX 30-series dGPU cannot be driven in macOS and is disabled.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/HP-OMEN-Intel-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
