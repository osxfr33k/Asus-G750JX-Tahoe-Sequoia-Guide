# ASUS ROG G750JX — OpenCore UEFI Guide (macOS Sequoia & Tahoe)

**Maintained by:** `oSxFr33k`  
**Repository:** `github.com/osxfr33k/Asus-G750JX-Tahoe-Sequoia-Guide`  
**Supported OS:** macOS Sequoia (15.x) & macOS Tahoe (26.x)  
**Bootloader:** OpenCore UEFI  
**Release Status:** Final Archived Release (No Further Updates Planned)

> **Final Release & Maintenance Notice:**  
> This guide and the attached OpenCore UEFI `EFI` folder represent the **final release** for the ASUS ROG G750JX after years of maintaining support across successive macOS generations through **macOS Sequoia** and **macOS Tahoe**. This project is now feature-complete and archived—no further updates or maintenance will be provided by the author. Anyone who wishes to update OpenCore, kexts, or documentation for future releases is welcome to fork this repository, maintain their own build, or update the guide themselves.

---

## 1. Overview & Scope
This repository provides a complete, pre-configured, and stable **OpenCore UEFI `EFI` folder**—attached directly in the GitHub repository (`github.com/osxfr33k/Asus-G750JX-Tahoe-Sequoia-Guide`) - specifically tailored for the **ASUS ROG G750JX** laptop running **macOS Sequoia** and **macOS Tahoe**.

* **What This Guide Covers:** Critical BIOS/NVRAM precautions, pre-installation SMBIOS setup, hardware-specific OpenCore configurations, post-install root patching with OpenCore Legacy Patcher (OCLP), audio/wireless setup, and known hardware quirks.
* **What This Guide Does NOT Cover:** Step-by-step instructions on how to create a macOS installer USB or walk through the standard macOS installation wizard. For general Hackintosh setup procedures, refer to the official **[Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/)** as well as the **InsanelyMac**, **tonymacx86**, and **Olarila** forums.

---

## 2. Hardware Specifications & Compatibility

| Component | Specification | macOS Sequoia / Tahoe Status |
| :--- | :--- | :--- |
| **CPU** | Intel Core i7-4700HQ (Haswell) | **Working** — Native CPU power management (`SSDT-PLUG` / `EC` patches) |
| **Chipset** | Intel HM87 Express | **Working** |
| **Graphics (dGPU)** | NVIDIA GeForce GTX 770M (Kepler, 3GB GDDR5) | **Working** — Requires OpenCore Legacy Patcher (OCLP) root patches |
| **Graphics (iGPU)** | Intel HD Graphics 4600 | **Disabled in Hardware** (ASUS G750JX uses dedicated MUX routing to dGPU) |
| **Memory** | 4x 204-Pin DDR3L 1.35V SODIMM (up to 32GB) | **Working** — All 4 slots supported cleanly with `UEFI -> ReservedMemory` |
| **Audio** | Realtek ALC282 (with internal subwoofer) | **Working** — `VoodooHDA_BL.kext` + Audio MIDI Setup Multi-Output |
| **Ethernet** | Qualcomm Atheros AR8171 Gigabit | **Working** — `AtherosE2200Ethernet.kext` |
| **Wi-Fi / Bluetooth** | Upgraded AzureWave AW-CE123H (BCM94352HMB) | **Working** — `AirportBrcmFixup` + `BrcmPatchRAM3` / `BlueToolFixup` |
| **Keyboard / Trackpad** | PS/2 Keyboard w/ Backlight + Synaptics/ELAN | **Working** — `VoodooPS2Controller` + `AsusSMC` + `AppleBacklightFixup` |

---

## 3. CRITICAL: BIOS Backup & NVRAM Precautions

The ASUS G750JX uses an older AMI Aptio IV UEFI firmware that is prone to **NVRAM bloat** over time, which can cause slow boots, boot loops, or inability to enter BIOS setup. **Read these warnings carefully before making any changes.**

### Step A: Mandatory BIOS Backup
Before flashing or clearing NVRAM, create a complete backup of your current BIOS:
1. **Recommended:** Use an external **CH341A / SPI hardware flash programmer** to dump a raw backup of the BIOS chip.
2. **Alternative (Included Tool):** Boot into FreeDOS using a FAT32 USB drive containing the included `AFUDOS.exe` utility and run:
   ```cmd
   AFUDOS backup.rom /O
   ```
   Store `backup.rom` safely off the laptop.

### Step B: Safe BIOS Reflashing Rules
If you ever need to reflash your BIOS ROM using `AFUDOS.exe`, **only** use the following flags:
```cmd
AFUDOS your_bios.rom /P /B /N
```
* `/P` — Program main BIOS image
* `/B` — Program Boot Block
* `/N` — Program NVRAM
* **WARNING — NEVER USE `/K`:** Do **not** include the `/K` flag (non-critical blocks). Using `/K` or doing a full-chip overwrite without preserving board data will wipe your laptop's unique **MAC address, motherboard serial number, UUID, and factory Windows activation key**.

### Step C: Periodic NVRAM Clearing (`AFUDOS /N`)
Because macOS and OpenCore write variables to NVRAM, the G750JX's NVRAM region can eventually fill up.
* Periodically boot into your FreeDOS USB drive and run:
  ```cmd
  AFUDOS /N
  ```
* This safely resets the NVRAM storage area without touching your BIOS firmware or hardware identifiers.
* **Note:** Standard OpenCore `ResetNvramEntry.efi` alone does not always reclaim fragmented Aptio IV NVRAM blocks—`AFUDOS /N` is the definitive fix.

### Step D: Keep `UEFI -> ReservedMemory` Intact
Do **not** delete or disable the `UEFI -> ReservedMemory` entries in `config.plist` (specifically blocking the `0x1000c8000` region). The G750JX firmware leaves a memory hole that macOS attempts to map, causing `pmap_recycle_page` kernel panics and random desktop freezes if `ReservedMemory` is removed.

---

## 4. Pre-Installation & `EFI` Folder Setup

1. **Download the Attached `EFI` Folder:** Download the pre-configured OpenCore UEFI `EFI` folder attached directly in this GitHub repository (`github.com/osxfr33k/Asus-G750JX-Tahoe-Sequoia-Guide`). This same `EFI` structure is designed to work on both your **macOS Installer USB** and your **internal macOS SSD**.
2. **Generate Unique SMBIOS Serials (Mandatory Before SSD Use):**
   Before copying the `EFI` folder to your internal SSD (and before signing into Apple ID / iCloud), generate unique serial numbers using **[GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)**:
   * Update the following fields under `PlatformInfo -> Generic` in `config.plist`:
     * `SystemSerialNumber`
     * `MLB` (Board Serial)
     * `SystemUUID`
     * `ROM` (set to your `en0` MAC address)
3. **BIOS Settings Checklist:**
   * **SATA Mode:** `AHCI`
   * **Secure Boot:** `Disabled`
   * **Fast Boot:** `Disabled`
   * **XHCI Hand-off:** `Enabled`
   * **Launch CSM:** `Disabled` (Pure UEFI mode)

---

## 5. Key OpenCore Configuration Details

### Boot Arguments (`boot-args`)
The `config.plist` in this repository uses the following exact `boot-args` string:
```text
-v keepsyms=1 applbkl=0 -applbklbeta agdpmod=vit9696 -no_compat_check -amfipassbeta -btlfxboardid ipc_control_port_options=0
```
* `-v` — Enables verbose boot output for troubleshooting.
* `keepsyms=1` — Prints kernel panic symbols so diagnostics remain readable.
* `applbkl=0 -applbklbeta` — Configures `AppleBacklightFixup.kext` behavior for macOS Sequoia/Tahoe compatibility.
* `agdpmod=vit9696` — Prevents black screen issues on the dedicated NVIDIA Kepler GPU.
* `-no_compat_check` — Bypasses SMBIOS board-ID compatibility checks on newer macOS releases.
* `-amfipassbeta` — Enables `AMFIPass.kext` support on macOS Sequoia and Tahoe for OCLP root patching.
* `-btlfxboardid` — Ensures `BlueToolFixup.kext` initializes properly across SMBIOS board IDs.
* `ipc_control_port_options=0` — Prevents Mach IPC control port panics on newer macOS kernels.

### Key Kexts & ACPI Patches Included
* **`ForgedInvariant.kext`** — Fixes TSC / invariant timestamp synchronization on Haswell systems.
* **`AppleBacklightFixup.kext`** — Smooth display brightness control paired with custom ACPI backlight patches.
* **`VoodooHDA_BL.kext`** — Bootloader-injected `VoodooHDA` build with embedded `IOAudioFamily` for SIP-enabled audio on Sequoia and Tahoe.
* **`AsusSMC.kext` & `VoodooPS2Controller.kext`** — Paired with `EC0 to EC` rename and `SSDT-FNLevel.aml` for native **Fn+F3 / Fn+F4** keyboard illumination and hotkeys.
* **Custom USB Port Mapping** — Tailored specifically to the G750JX's 4x USB 3.0 ports, internal webcam, and Bluetooth controller.

---

## 6. Post-Installation Setup

### A. Graphics Acceleration (OpenCore Legacy Patcher)
Because Apple dropped native Kepler GPU support after macOS Monterey, you must apply root patches after installing macOS Sequoia or Tahoe:
1. Install **OpenCore Legacy Patcher v3.0.0 RC5**.
2. **Offline Method (Recommended):** Download the exact matching **Kernel Debug Kit (KDK)** for your macOS build number beforehand, install the KDK `.pkg`, and run **Post-Install Root Patch** in OCLP.
3. **Online Method:** Connect via **Ethernet** (Atheros AR8171 works out of the box), launch OCLP, and let it download the matching KDK automatically during root patching.
4. Reboot once patching completes.
5. **Future Updates:** Once the final stable release of OCLP 3.0.0 is published, users can update OCLP and re-run root patches.

### B. Audio Configuration (`VoodooHDA_BL` + Multi-Output)
`VoodooHDA_BL.kext` injects directly from OpenCore and provides full analog and HDMI audio on macOS Sequoia and Tahoe, including the G750JX's built-in bottom subwoofer:
1. To enable **both** the front/top speakers and rear/subwoofer channels simultaneously:
   * Open **Audio MIDI Setup** (`/Applications/Utilities/Audio MIDI Setup.app`).
   * Click the **`+`** button at the bottom left and select **Create Multi-Output Device**.
   * Check both the **Front/Internal Speakers** output and the **Rear/Subwoofer** output in the list.
   * Right-click the new **Multi-Output Device** and select **Use This Device For Sound Output**.

### C. Wi-Fi & Bluetooth (AzureWave AW-CE123H / Broadcom)
* **Kext Load Order:** `Lilu.kext` -> `BlueToolFixup.kext` -> `BrcmFirmwareData.kext` -> `BrcmPatchRAM3` (alongside `AirportBrcmFixup.kext`).
* **Bluetooth NVRAM Keys:** Ensure `bluetoothExternalDongleFailed` (`<00>`) and `bluetoothInternalControllerInfo` (`<00000000 00000000 00000000 0000>`) are present under `NVRAM -> Add -> 7C436110-AB2A-4BBB-A880-FE41995C9F82`.
* **AirDrop & Continuity:** Verify your Wi-Fi (AzureWave AW-CE123H / BCM94352HMB) is assigned as en0 (Built-In) and your Ethernet (AtherosE2200Ethernet) is assigned as en1 so awdl0 (Apple Wireless Direct Link) initializes properly for AirDrop and Apple services.


### D. Power Management & Sleep Stability
Run the following in Terminal to force pure S3 sleep / disable hibernation and prevent wake crashes:
```bash
sudo pmset -a hibernatemode 0
sudo pmset -a standby 0
sudo pmset -a autopoweroff 0
sudo rm -f /var/vm/sleepimage
sudo touch /var/vm/sleepimage
sudo chflags uchg /var/vm/sleepimage
```

---

## 7. Known Issues & Hardware Quirks
* **Front Wi-Fi Status LED:** The physical amber/white Wi-Fi indicator LED on the front lip of the G750JX will **not** illuminate when using an aftermarket Wi-Fi card (such as the AzureWave AW-CE123H / BCM94352HMB). This is a hardware pin-out difference on the mini-PCIe card and does not affect Wi-Fi or Bluetooth performance.
* **macOS System Updates:** Whenever updating macOS Sequoia or Tahoe via Software Update, OCLP root patches will be reverted. Simply boot back into macOS and re-run **Post-Install Root Patch** in OCLP.

---

## 8. Credits & Acknowledgments
* **RehabMan** — For `AppleBacklightFixup.kext` and foundational ASUS laptop ACPI/DSDT patches.
* **The Dortania Team** — For the comprehensive OpenCore Install Guide, post-install documentation, and OpenCore Legacy Patcher (OCLP).
* **Slice (`SergeySlice`)** — For developing and maintaining `VoodooHDA` and integrating the Bootloader (`BL`) release.
* **chris1111** — For engineering the `VoodooHDA_BL` bootloader-injection build with embedded `IOAudioFamily` support.
* **ChefKiss (`ChefKissInc`)** — For developing `ForgedInvariant.kext`.
* **MaLd0n** — For past ACPI/DSDT patching assistance on the ASUS G750JX.
* **Acidanthera** — For OpenCorePkg, `Lilu`, `VirtualSMC`, `AirportBrcmFixup`, `BrcmPatchRAM`, `AppleALC`, and `AMFIPass`.
* **CorpNewt** — For `GenSMBIOS`, `ProperTree`, and `USBMap`.
