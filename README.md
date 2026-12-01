# ThinkPad T — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-8-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **ThinkPad T** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ThinkPad T14 Gen 1** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-T-Hackintosh-EFI/releases/download/latest/ThinkPad-T14-Gen-1-EFI.7z) · [Details](https://ocboot.com/thinkpad-t14-gen-1-efi/) |
| **ThinkPad T14s Gen 1** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-T-Hackintosh-EFI/releases/download/latest/ThinkPad-T14s-Gen-1-EFI.7z) · [Details](https://ocboot.com/thinkpad-t14s-gen-1-efi/) |
| **ThinkPad T15 Gen 1** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-T-Hackintosh-EFI/releases/download/latest/ThinkPad-T15-Gen-1-EFI.7z) · [Details](https://ocboot.com/thinkpad-t15-gen-1-efi/) |
| **ThinkPad T440** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-T-Hackintosh-EFI/releases/download/latest/ThinkPad-T440-EFI.7z) · [Details](https://ocboot.com/thinkpad-t440-efi/) |
| **ThinkPad T450s** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-T-Hackintosh-EFI/releases/download/latest/ThinkPad-T450s-EFI.7z) · [Details](https://ocboot.com/thinkpad-t450s-efi/) |
| **ThinkPad T460 T460p** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-T-Hackintosh-EFI/releases/download/latest/ThinkPad-T460-T460p-EFI.7z) · [Details](https://ocboot.com/thinkpad-t460-t460p-efi/) |
| **ThinkPad T470 T470s T470p** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-T-Hackintosh-EFI/releases/download/latest/ThinkPad-T470-T470s-T470p-EFI.7z) · [Details](https://ocboot.com/thinkpad-t470-t470s-t470p-efi/) |
| **ThinkPad T480s** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-T-Hackintosh-EFI/releases/download/latest/ThinkPad-T480s-EFI.7z) · [Details](https://ocboot.com/thinkpad-t480s-efi/) |

## Model Notes & BIOS Settings

### ThinkPad T14 Gen 1

ThinkPad T14 Gen 1 (10th Gen Comet Lake-U platform, i7-10510U + MX330 dGPU) Hackintosh, verified on Monterey 12.3. iGPU, audio, Ethernet, Wi-Fi, Bluetooth, battery, CPU power management, trackpad, card reader, USB, Type-C, and external display all work.

Refer to the installation video for BIOS settings.

### ThinkPad T14s Gen 1

ThinkPad T14s Gen 1 Hackintosh. The package includes three EFIs: Monterey 12.6 for i7-10610U, Ventura 13.4 for i7-10510U with MX230 dGPU, and Ventura 13.6.3 for i7-10510U (1080p, higher completeness).

Notes:
1. Many stock units ship with a Samsung PM981 SSD, which is incompatible with macOS and must be replaced or installed onto another drive.
2. The 4K display variant is difficult to get working.
3. Bluetooth fails to turn on in Ventura 13.4 (incompatible with this Bluetooth module on 13.4). External display is untested.

BIOS settings:
- Startup -> Boot Mode: UEFI Only
- Security -> Secure Boot: OFF
- Config -> Thunderbolt 3 -> Security Level: No Security

### ThinkPad T15 Gen 1

ThinkPad T15 Gen 1 (10th Gen Comet Lake-U platform, i7-10510U + MX330 dGPU) Hackintosh, verified on Monterey 12.6; upgrading to newer macOS versions can be attempted (theoretically compatible).

80-90% complete; external display is untested.

### ThinkPad T440

ThinkPad T440 (4th Gen Haswell-ULT platform, i5-4300U) classic Hackintosh build, verified on Big Sur 11.7.10.

Notes: Update BIOS first. In BIOS under Startup, set UEFI/Legacy Boot to UEFI Only and set CSM Support to Yes.

Display resolution is 1600x900; overall support is solid, up to Monterey 12 maximum.

### ThinkPad T450s

ThinkPad T450s (5th Gen Broadwell-ULT platform, i5-5300U) Hackintosh.

BIOS settings:
- Security Chip: Disabled
- Memory Protection -> Execution Prevention: Enabled
- Bottom Cover Tamper Detection: Disabled
- Anti-Theft / Computrace: Disabled
- UEFI/Legacy Boot: UEFI Only
- CSM Support: Yes

### ThinkPad T470 T470s T470p

ThinkPad T470 (7th Gen Kaby Lake-ULT platform, i5-7200U + 940MX dGPU) Hackintosh, verified on Monterey 12.6.1. Bluetooth, webcam, Wi-Fi, trackpad, and Type-C all work.

Supports ThinkPad T470 / T470p with 6th or 7th Gen CPUs, as well as HD 1366x768 and FHD 1080p panels. Recommended maximum is Ventura 13 (Sonoma 14 can also be attempted; Sequoia 15 is not recommended for 6th Gen models).

ALC298 audio codec: if there is no sound, shut down completely and cold-boot directly into macOS.

### ThinkPad T480s

ThinkPad T480s (i7-8550U) Hackintosh, a fairly complete EFI setup.

Supports i5-8250U, i5-8350U, i7-8550U, i7-8650U, i5-7200U, and i5-7300U.

Supports 1080p and 2K built-in display variants; 4K variants may require modifying BIOS DVMT settings.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/ThinkPad-T-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
