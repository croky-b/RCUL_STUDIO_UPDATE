# RCUL Studio — Firmware and updates

[Français](README.md) · **English**

> **Credit:** the **RC Universal Link (RCUL)** protocol — *Radio Controlled Universal Link* — was created by **[Philippe Loussouarn (RC-NAVY)](http://p.loussouarn.free.fr/)**. See also the [introduction to the BURC/RCUL system on Modelisme.com](https://www.modelisme.com/forum/threads/boitier-universel-rc.214196/) and the [historical ESP32-BURC-Screen project](https://github.com/pierrotm777/ESP32-BURC-Screen).

This repository distributes firmware for the RCUL suite. Programming and updates take place directly over USB from **RCUL Studio Cartes (Boards)**, without Arduino IDE or compilation on the user's computer.

See the [main RCUL Studio repository in English](https://github.com/croky-b/RCUL_STUDIO/blob/main/README.en.md) for software installation, hardware documentation and manufacturing files.

The exact French menu and button names used in RCUL Studio are retained below, with English explanations in parentheses.

## First-time installation

### 1. Download the package corresponding to your board

Click the version in the table. If your browser displays the JSON contents, save the file while retaining its `.rcul-firmware.json` extension.

| Physical board | Package hardware | Complete package | Connection (step 4) |
| --- | --- | --- | --- |
| Sound & Smoke S3 | ESP32-S3 NANO N16R8 | [3.4.9](https://raw.githubusercontent.com/croky-b/RCUL_STUDIO_UPDATE/main/Sound_Smoke_S3_V3_3.4.9_complet.rcul-firmware.json) | Native USB |
| BURC | UEDX80480043E-WB-A · ESP32-S3 | [2.13.8](https://raw.githubusercontent.com/croky-b/RCUL_STUDIO_UPDATE/main/BURC_V2_2.13.8_complet.rcul-firmware.json) | Manual BOOT |
| Mini L&S | ESP32-S3 MINI N4R2 | [3.2.0](https://raw.githubusercontent.com/croky-b/RCUL_STUDIO_UPDATE/main/Mini_L_S_V3_3.2.0_complet.rcul-firmware.json) | Manual BOOT |
| Light & Servo | ESP32-WROOM-32 D1 MINI | [3.4.4](https://raw.githubusercontent.com/croky-b/RCUL_STUDIO_UPDATE/main/Light_Servo_V3_3.4.4_complet.rcul-firmware.json) | Automatic reset |
| Waveshare Servo ESP32 | ESP32 Servo Driver Expansion Board | [0.5.4](https://raw.githubusercontent.com/croky-b/RCUL_STUDIO_UPDATE/main/Waveshare_RCUL_0.5.4_complet.rcul-firmware.json) | USB port before BOOT |

The complete package contains the bootloader, partition table, OTA initialisation file (`boot_app0`) and program. Check the exact hardware reference before installing anything.

### 2. Load the package in RCUL Studio Cartes

1. Disconnect motors, ESCs, servos and other actuators. Close Arduino IDE, serial monitors and any RCUL session using the port.
2. Open [RCUL Studio](https://github.com/croky-b/RCUL_STUDIO/releases/latest) in Chrome or Edge. Use **Cartes 0.134 or later** and a USB data cable.
3. In **Mises à jour → Installer sur une nouvelle carte** (Updates → Install on a new board), load the `*_complet.rcul-firmware.json` file.
4. Select the **physical board**. Check the model, processor, version, flash capacity and the **4 segments vérifiés** (4 segments verified) indication.

### 3. Choose the installation mode

**A newly purchased board may already contain a factory program.**

> **Warning** — The **Réinstallation complète** (Complete reinstallation) and **Nouvelle carte** (New board) modes erase all internal flash, including the program, NVS settings and internal files. The external SD card remains intact.

| Mode | When to use it |
| --- | --- |
| **Réinstallation complète (effacement)** — Complete reinstallation (erase) | **Recommended for first-time installation if there is no flash content to retain**, even on a new board supplied with a factory program. |
| **Nouvelle carte (zone de démarrage vierge)** — New board (blank boot area) | Only if the boot area is blank. If it already contains data, installation is refused before any writing takes place. |
| **Mettre à jour une carte** — Update a board | To update an already operational RCUL board while retaining its settings. Back up the configuration, then select this separate entry in the **Mises à jour** (Updates) menu. |

### 4. Connect the board to the programming port

Connect the board via USB. Follow only the procedure appropriate for its interface.

#### Waveshare Servo ESP32 — select the port before BOOT

1. Select **BOOT manuel** (Manual BOOT) in Cartes.
2. Click **Choisir le port USB** (Choose USB port) and select the Waveshare **CP2102** port.
3. Check the model and tick the erase confirmation. Hold **BOOT / FLASH** (S1).
4. Press **RESET / RST** (S2), then release RESET while keeping BOOT held.
5. Release **BOOT** and immediately click **Installer complètement** (Install completely).
6. Continue to the final confirmation in step 5.

> On this Waveshare board, keep the CP2102 port already selected. If the log remains on `Connecting...` and then displays `Failed to connect with the device`, select the port again and repeat the sequence above.

#### Light & Servo — ESP32-WROOM-32 D1 MINI

1. Select **Reset automatique (adaptateur USB-série)** (Automatic reset — USB-to-serial adapter).
2. Click **Choisir le port USB** (Choose USB port) and select the board's port.
3. Proceed to step 5 without pressing RST. The programmer automatically handles entry into programming mode.

#### ESP32-S3 with native USB — Sound & Smoke S3

1. Select **BOOT manuel (recommandé, USB natif)** (Manual BOOT — recommended, native USB).
2. Hold **BOOT**, press **RESET** (EN or RST), then release RESET.
3. Release **BOOT** and wait for the programming port to be detected.
4. Click **Choisir le port USB** (Choose USB port) and select the ROM port, usually **USB Serial/JTAG** (VID `303A`, PID `1001`). Avoid the existing program's CDC/TinyUSB audio port.

#### BURC and Mini L&S

Use **BOOT manuel** (Manual BOOT).

### 5. Install

For the Waveshare, proceed directly to item 4 after the previous procedure.

1. Check that the physical model matches the package.
2. Tick the flash erase confirmation.
3. Click **Installer complètement** (Install completely).
4. Check the final confirmation request (processor, board and ROM MAC address).
5. Wait for programming to complete and all four segments to be verified.

Do not disconnect the board during erasing, programming or verification. RCUL Studio checks the processor and physical flash capacity, then verifies the integrity of each written segment.

### 6. Disconnect and reconnect the board after installation

> **For all five boards, completely disconnect power after every installation or complete reinstallation.** Pressing RESET alone may leave the board unable to start, even if all four segments have been verified.

1. Wait for confirmation that installation succeeded and all four segments were verified. Close the installation window.
2. Release **BOOT** if it is still held. **Disconnect the USB cable** and cut off any other power to the board. Keep the actuators disconnected.
3. Once the board is powered off, **reconnect the USB cable without pressing BOOT or RESET**.
4. Wait for the normal operating port to be detected. In RCUL Studio Cartes, click **Connecter** (Connect) and select that port.
5. Click **Lire les réglages** (Read settings) and check the firmware version listed in the table for the installed board.
6. For Sound & Smoke, separately install the necessary audio resources on the SD card if they are not already present.

## Subsequent updates

Each complete package provides a starting version. There is no need to completely reinstall the board to upgrade to a more recent version.

> **Important — standard update: do not press BOOT or RESET and leave the “Board already in BOOT mode” checkbox UNCHECKED.** Manual BOOT is reserved for first-time installations that require it or for troubleshooting when automatic reset fails.

Once the board has been initialised:

1. In RCUL Studio Cartes, open **Mises à jour → Vérifier sur GitHub** (Updates → Check on GitHub).
2. Select the desired board, model and version from the catalogue. For a version published in the test channel, enable the display of test versions.
3. Download the corresponding update package.
4. Use **Mettre à jour une carte** (Update a board), not complete reinstallation.
5. Connect the board via USB, let it start normally, then back up the configuration.
6. **Check that the “Board already in BOOT mode” checkbox is unchecked**, select and confirm the USB port, then start the update. Cartes attempts to enter programming mode automatically.

### Programming mode — rule for all boards

In **Update a board** (Mettre à jour une carte), the **“Board already in BOOT mode”** checkbox applies to all RCUL boards (no identification or prior reset):

| Checkbox state | When to use it |
| --- | --- |
| **Unchecked (default)** | Board running normally: Cartes attempts to enter programming mode automatically. |
| **Checked** | Board already placed manually in BOOT mode: Cartes connects to the bootloader without a prior reset. |

Never tick this checkbox simply because you are installing firmware: it confirms that the board is **already** in manual BOOT mode and disables the automatic reset attempt.

For the **BURC**, automatic entry works with the CH340 interface: there is no need to press BOOT or RESET or remove the screen from its TX16S mount. Automatic entry depends on the hardware; if it fails, follow the board-specific manual BOOT procedure, then tick the checkbox.

The first-time installation procedures described above remain separate.

| Package type | First-time installation | Standard update |
| --- | :---: | :---: |
| Complete package | Yes | Yes, if the partition layout is compatible |
| Update package | No | Yes |

The [catalogue.rcul.json](catalogue.rcul.json) catalogue lists versions offered by the update manager. Complete packages are available separately in the first-time installation table. Adding them to the catalogue is optional.

## Troubleshooting

| Message or situation | Solution |
| --- | --- |
| `Failed to connect with the device` | When updating a normally running board, make sure the “Board already in BOOT mode” checkbox is unchecked. If automatic reset fails, follow the board-specific manual BOOT procedure, then tick the checkbox. For first-time installation, repeat step 4 according to the board. For Waveshare, select the CP2102 port before BOOT and RESET. Check that the USB cable carries data and no other application is using the port. |
| Boot area is not blank | A new board may be preprogrammed. Choose complete reinstallation only if its contents can be erased. |
| Incompatible processor, flash capacity or package | Check the hardware model and download the appropriate package. Do not force installation. |
| Programming interrupted | Keep the actuators disconnected, put the board back into BOOT mode and restart a complete reinstallation if erasing has already begun. |
| Board does not start or cannot be found after successful installation | Repeat step 6. Disconnect USB and cut off any external power. Reconnect USB without touching the buttons, then select the normal operating port. |

**Note:** file hashes can detect corruption; they are not a digital signature of authenticity. Only use firmware from a trusted source.

## Translated catalogue release notes

The following are English translations of the non-empty release notes in the [firmware catalogue](catalogue.rcul.json) and [Studio application catalogue](studio/catalogue.studio.json), as recorded in [the source revision](https://github.com/croky-b/RCUL_STUDIO_UPDATE/commit/b94ffc16f1c60e873ec16bd0d60f7521db9b3465). The original catalogues remain authoritative for available versions, channels, files and future changes. Entries without notes are not listed here.

### Sound & Smoke 3.3.7 — test channel

- Fixed USB monitoring of SHORT and LONG sound playback.
- Use RCUL Studio Cartes configurator 0.92 or later.

### Light & Servo 3.4.4 — test channel

- Firmware version synchronised with AVM.

### Sound & Smoke 3.4.7 — test channel

- Single-engine and twin-engine stereo with decorrelation.
- Stereo spatialisation of all sound effects.
- USB Audio integration with simultaneous serial console.
- Fixed unexpected engine stops.
- Optimised internal RAM and PSRAM.
- Resized MiniCli2 tables and corrected parameter routing.
- Added the `MEM?` diagnostic.
- Restored ESP-NOW/BURC communication.
- Merged the workshops into Studio Audio v1.1.

### Sound & Smoke 3.4.8 — test channel

The catalogue note itself references **Sound & Smoke 3.4.6 — WORK MultiRPM-22-USB-Bootloader**:

- Added the MiniCli2 `BOOTLOADER` command for USB-OTG programming.
- Handles switching from TinyUSB to the ROM bootloader.
- Added the `soundUsbBootloader` capability to the JSON export.
- Compatible with RCUL Studio v0.125 and Hardware CDC/JTAG.
- Retains USB audio, NVS settings and SD data.
- Complete compilation and on-board validation still to be performed, as stated in the original note.

### Studio Cartes 0.136

- Direct USB sending of offline Sound & Smoke and Light & Servo projects.
- Automatically reads the native board configuration without replacing the open project.
- No firmware change.

