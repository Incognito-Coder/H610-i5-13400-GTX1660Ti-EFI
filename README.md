# H610 + i5-13400 + GTX 1660 Ti OpenCore EFI (macOS Tahoe)

OpenCore EFI configuration for an **ASUS H610M-C D4** desktop running an **Intel Core i5-13400** and **NVIDIA GeForce GTX 1660 Ti** on **macOS Tahoe (26 / Darwin 25.x)**.

> [!CAUTION]
> **Personal SMBIOS identifiers have been cleared** from `EFI/OC/config.plist` (`SystemSerialNumber`, `MLB`, `SystemUUID`, and `ROM` are empty). You **must** generate your own unique `MacPro7,1` SMBIOS values (e.g., with GenSMBIOS) before booting or signing in to iCloud / Apple services.

> [!NOTE]
> This EFI is configured for the unofficial **NullMoth NVIDIA macOS driver** stack (`nvfb=1`, `nvaccel=1`, `nvfbheads=4`, `-nvkmsnosmooth`, `nvfbhidpi=1`) and blocks `com.apple.iokit.IONDRVSupport` so the firmware framebuffer does not claim display index `0` from `NVRMFB`. The NVIDIA driver kexts themselves are not bundled in `EFI/OC/Kexts`.

---

## Hardware & Configuration Overview

| Component | Details |
| :--- | :--- |
| **Chipset / Board** | ASUS H610M-C D4 (Intel H610) |
| **CPU** | 13th Gen Intel Core i5-13400 (CPUID spoofed to `0x000A0655`, Comet Lake) |
| **GPU** | NVIDIA GeForce GTX 1660 Ti (Turing) — NullMoth driver boot arguments |
| **Audio** | Onboard HDA at `PciRoot(0x0)/Pci(0x1f,0x3)` (`layout-id` `77`) via `AppleALC` + `SimpleHDA` |
| **Ethernet** | Intel Ethernet (`IntelMausiEthernet.kext`) |
| **USB Wi-Fi** | Realtek USB Wi-Fi (`macOS-RTL-WIFI.kext`, e.g., RTL8188EU / RTL8192CU & others) |
| **USB Bluetooth** | Realtek RTL8761B/BU — TP-Link UB500 `0x2357:0x0604` (`RTLBluetoothFirmware.kext`) |
| **Card Reader** | Realtek SD/Card Reader (`RealtekCardReader.kext` + `GenericCardReaderFriend.kext`) |
| **SMBIOS** | `MacPro7,1` (`ProcessorType: 3841`, `UpdateSMBIOSMode: Custom`) |
| **Boot Picker** | OpenCanopy (`Acidanthera/GoldenGate`, `Timeout: 5s`, `HideAuxiliary: true`) |
| **Target macOS** | macOS Tahoe (26 / Darwin 25.x) |

---

## Status

- **Working:** All configured devices with the active kexts (CPU, GPU, onboard audio, Ethernet, USB Wi-Fi, USB Bluetooth, and card reader).
- **Not Working:** AirDrop (requires native Apple/Broadcom Wi-Fi & AWDL support).

---

## Quick Start

1. **Generate SMBIOS**
   - Open `EFI/OC/config.plist` in ProperTree or OCAuxiliaryTools.
   - Generate `MacPro7,1` values for `PlatformInfo -> Generic`:
     - `SystemSerialNumber`
     - `MLB`
     - `SystemUUID`
     - `ROM` (6-byte MAC address)
2. **Copy EFI**
   - Copy the `EFI` folder to your USB installer's or target drive's EFI System Partition (ESP).
3. **Review USB Mapping**
   - This EFI ships with `USBToolBox.kext` + `UTBDefault.kext` (generic fallback). For best stability and sleep/wake support, generate a custom `UTBMap.kext` for your specific H610 board and replace `UTBDefault.kext`.
4. **Install/Configure Graphics Driver**
   - Because `com.apple.iokit.IONDRVSupport` is blocked and NullMoth NVIDIA boot arguments are enabled, make sure the matching NullMoth NVIDIA driver stack is installed (or temporarily adjust `boot-args` / `Kernel -> Block` if booting a fresh installer without it).
5. **Clean Up Debug Options (Optional)**
   - Once your system boots reliably, you can remove `-v`, `debug=0x100`, and `keepsyms=1` from `boot-args` and tighten `Misc -> Debug`.

---

## EFI Contents

### ACPI (`EFI/OC/ACPI`)

| SSDT | Enabled |
| :--- | :---: |
| `SSDT-BUS0.aml` | Yes |
| `SSDT-EC.aml` | Yes |
| `SSDT-PLUG-ALT.aml` | Yes |
| `SSDT-RTCAWAC.aml` | Yes |
| `SSDT-USB-Reset.aml` | Yes |
| `SSDT-USBX.aml` | Yes |

Enabled DSDT patches (`ACPI -> Patch`):
- `Rebase guarded ACPI Scope for \_SB_.PC00.RP02.PXSX`
- `Rebase guarded ACPI Scope for \_SB_.PC00.RP06.PXSX`
- `Rebase guarded ACPI Scope for \_SB_.PC00.RP10.PXSX`

### Drivers (`EFI/OC/Drivers`)

| Driver | Enabled |
| :--- | :---: |
| `apfs_aligned.efi` | Yes |
| `HfsPlus.efi` | Yes |
| `OpenCanopy.efi` | Yes |
| `OpenRuntime.efi` | Yes |
| `ResetNvramEntry.efi` | Yes |

### Active Kexts (`EFI/OC/Kexts`, in `config.plist` load order)

| # | Kext | Version | `MinKernel` | Purpose |
| ---: | :--- | :--- | :--- | :--- |
| 1 | `Lilu.kext` | `1.7.3` | — | Kernel patcher framework |
| 2 | `VirtualSMC.kext` | `1.3.9` | — | SMC emulator |
| 3 | `AMFIPass.kext` | `1.4.1` | `20.0.0` | Selective AMFI bypass |
| 4 | `AppleALC.kext` | `1.9.9` | — | Native audio codec layouts (`layout-id` `77`) |
| 5 | `CpuTopologyRebuild.kext` | `2.0.2` | — | Hybrid P/E-core topology rebuild (`ctrsmt=full`) |
| 6 | `FeatureUnlock.kext` | `1.1.9` | — | Enable gated macOS features |
| 7 | `HibernationFixup.kext` | `1.5.5` | — | Hibernation compatibility fixes |
| 8 | `IntelMausiEthernet.kext` | `3.0.3` | — | Intel Ethernet driver |
| 9 | `NVMeFix.kext` | `1.1.4` | `18.0.0` | NVMe power management & compatibility fixes |
| 10 | `RealtekCardReader.kext` | `0.9.8` | — | Realtek SD/card reader driver |
| 11 | `RestrictEvents.kext` | `1.1.7` | — | CPU name spoofing & `sbvmm` OTA patch |
| 12 | `SMCProcessor.kext` | `1.3.9` | — | CPU temperature/monitoring plugin |
| 13 | `SMCSuperIO.kext` | `1.3.9` | — | SuperIO fan/voltage sensor plugin |
| 14 | `SimpleHDA.kext` | `1.0.4` | `25.0.0` | Restores AppleHDA audio stack on macOS Tahoe without root patches |
| 15 | `USBToolBox.kext` | `1.2.0` | — | USB port mapping engine |
| 16 | `UTBDefault.kext` | `1.0` | — | Generic USB fallback map (replace with custom `UTBMap.kext`) |
| 17 | `XHCI-unsupported.kext` | `0.9.2` | — | Extra XHC controller matching |
| 18 | `GenericCardReaderFriend.kext` | `1.0.5` | — | System Information card reader integration |
| 19 | `macOS-RTL-WIFI.kext` | `1.1.3` | — | Realtek USB Wi-Fi driver |
| 20 | `RTLBluetoothFirmware.kext` | `1.2.0` | — | Realtek RTL8761B/BU firmware loader (TP-Link UB500 `0x2357:0x0604`) |

### Inactive Kexts Present on Disk (Not in `config.plist`)

These kexts remain in `EFI/OC/Kexts/` for reference/swapping, but are **not** loaded by `config.plist`:

| Kext | Version | Notes |
| :--- | :--- | :--- |
| `HoRNDIS9.2.kext` | `9.2` | Android USB tethering driver |
| `IntelBluetoothFirmware.kext` | `2.5.4` | Intel Bluetooth firmware loader |
| `IntelBluetoothInjector.kext` | `2.5.4` | Intel Bluetooth injector |
| `IntelBTPatcher.kext` | `2.5.4` | Intel Bluetooth patcher |
| `RTL8188EAirport.kext` | `0.9.10` | Native IO80211 Airport driver for RTL8188EU/EUS ([RTL8188EAirport](https://github.com/Incognito-Coder/RTL8188EAirport)) |

> macOS AppleDouble files (`._*`) are ignored via `.gitignore`.

---

## Notable `config.plist` Settings

### Boot Arguments (`NVRAM -> 7C436110-AB2A-4BBB-A880-FE41995C9F82 -> boot-args`)

```text
-v debug=0x100 keepsyms=1 ctrsmt=full nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth amfi_get_out_of_my_way=0x1 amfi=0x80 ipc_control_port_options=0 revpatch=sbvmm,cpuname nvfbhidpi=1 -ibtcompatbeta
```

| Argument | Purpose |
| :--- | :--- |
| `-v` | Verbose boot output |
| `debug=0x100 keepsyms=1` | Keep kernel symbols and halt on panic instead of auto-rebooting |
| `ctrsmt=full` | Enable full SMT topology reporting via `CpuTopologyRebuild` |
| `nvfb=1 nvaccel=1 nvfbheads=4` | Enable NullMoth NVIDIA framebuffer, acceleration, and 4 display heads |
| `-nvkmsnosmooth` | Disable NVKMS smooth scaling for cleaner timing/pixel mapping |
| `nvfbhidpi=1` | Enable HiDPI framebuffer mode handling |
| `amfi_get_out_of_my_way=0x1 amfi=0x80 ipc_control_port_options=0` | Relax AMFI/code-signing restrictions for unsigned kernel extensions |
| `revpatch=sbvmm,cpuname` | `RestrictEvents` VMM spoofing for OTA updates and custom CPU naming |
| `-ibtcompatbeta` | Beta macOS compatibility flag for Intel Bluetooth (safe to remove if unused) |

### Additional NVRAM & Security Settings

- **SIP (`csr-active-config`)**: `430A0000` (`0x0A43` — allows untrusted kexts, unrestricted FS, unrestricted NVRAM, any recovery OS, and unauthenticated root)
- **RestrictEvents (`4D1FDA02-38C7-4A6A-9CC6-4BCCA8B30102`)**:
  - `revcpu`: `1`
  - `revcpuname`: `13th Gen Intel(R) Core(TM) i5-13400`
  - `revpatch`: `sbvmm,cpuname`
- **Security**: `SecureBootModel: Disabled`, `DmgLoading: Signed`, `ScanPolicy: 0`, `Vault: Optional`, `BlacklistAppleUpdate: true`, `AllowSetDefault: true`

### Kernel Patches, Blocks & Quirks

- **Kernel -> Block**: `com.apple.iokit.IONDRVSupport` (prevents firmware framebuffer from claiming display index `0` from `NVRMFB`)
- **Kernel -> Emulate**: `Cpuid1Data = 55060A00000000000000000000000000`, `Cpuid1Mask = FFFFFFFF000000000000000000000000`
- **Kernel -> Patch**: 3 Hyper-Threading enablement patches covering High Sierra through Sequoia+
- **Booter Quirks**: `AllowRelocationBlock`, `AvoidRuntimeDefrag`, `DevirtualiseMmio`, `EnableSafeModeSlide`, `ProtectUefiServices`, `ProvideCustomSlide`, `RebuildAppleMemoryMap`, `SetupVirtualMap`, `SyncRuntimePermissions` (`EnableWriteUnprotector: false`, `ResizeAppleGpuBars: -1`)
- **Kernel Quirks**: `AppleXcpmCfgLock`, `CustomSMBIOSGuid`, `DisableIoMapper`, `DisableLinkeditJettison` *(required by `SimpleHDA.kext`)*, `DisableRtcChecksum`, `PanicNoKextDump`, `PowerTimeoutKernelPanic`, `ProvideCurrentCpuInfo` (`XhciPortLimit: false`)
- **UEFI Quirks**: `ReleaseUsbOwnership`, `RequestBootVarRouting` (`ResizeGpuBars: -1`)

### Recommended BIOS Settings (General H610 Checklist)

- **Disable**: Fast Boot, Secure Boot, CSM (Compatibility Support Module), Serial/COM Port, CFG Lock *(if available; `AppleXcpmCfgLock` is already enabled)*
- **Enable**: UEFI Boot, AHCI (SATA Mode), XHCI Hand-off, Above 4G Decoding, VT-x, Hyper-Threading

---

## Credits

- **Acidanthera** — OpenCore, Lilu, VirtualSMC, AppleALC, FeatureUnlock, HibernationFixup, NVMeFix, RestrictEvents
- **laobamac** — [SimpleHDA](https://github.com/laobamac/SimpleHDA)
- **chris1111** — [macOS-RTL-WIFI](https://github.com/chris1111/macOS-RTL-WIFI)
- **bennetzakaria** — [RTLBluetoothFirmware](https://github.com/bennetzakaria/RTLBluetoothFirmware)
- **Incognito-Coder** — [RTL8188EAirport](https://github.com/Incognito-Coder/RTL8188EAirport)
- **0xFireWolf** — RealtekCardReader & GenericCardReaderFriend
- **b00t0x** — CpuTopologyRebuild
- **dhinakg** — AMFIPass & USBToolBox
- **IntelMausiEthernet** contributors
- **NullMoth** — NVIDIA macOS driver stack
- **Dortania** — OpenCore Install Guide
