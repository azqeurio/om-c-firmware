# db firmware

A user-made patch tool that adds features to Olympus / OM SYSTEM Micro Four Thirds cameras (**v0.5.0**, 24 bodies / 26 profiles).

[English](./README.md) | [한국어](./README.ko.md) | [Status and release notes](https://db-firmware-support.vercel.app) | [Full body × feature table](https://db-firmware-support.vercel.app/overview)

## Read before use

- **This program contains no OM SYSTEM or Olympus firmware.**
  - It is a user-made patch tool.
  - It edits the stock firmware you already have, locally on your PC.
  - From 0.5.0 the app no longer downloads firmware. Prepare the stock file yourself and open it.
- **Hardware test coverage**
  - **OM-1, OM-5 Mark II and the E-M10 series**, which I own, can be tested on the camera before release.
  - **All other bodies are checked by offline simulation only.** Please keep this in mind.
- **No liability**
  - I am not responsible for a broken camera or any other problem caused by updating firmware with this tool.
  - Charge the battery fully, keep your stock firmware file, and **install at your own risk.**
- **Feedback helps a lot.**
  - After use, report your result in the feedback window or on the [status page](https://db-firmware-support.vercel.app).
  - That way everyone can see which features work on bodies I don't own.

---

## What's new in 0.5.0

Changes since 0.4.8 (0.4.8a and 0.4.9 included).

- **Tracking improvement (R77)** *(OM-1, OM-1 Mk2 port, OM-1 Mark II, OM-3)*: replaces 0.4.8's "tracking improvement test". Checked in the developer's own camera use.
- **Panasonic Sync IS test** *(7 profiles)*: links Panasonic lens stabilisation with body stabilisation. Camera operation is unverified.
- **Film camera viewfinder** *(6 profiles)*: the Back to Film screen on its own.
- **Back to Film improvements**: half-turn winding and a winding lamp. Fixed ISO switching to Auto after a power cycle.
- **Q-LUT creative dial**: opens Q-LUT from the OM-3 creative dial or the E-P7 profile switch.
- **Port options**: EXIF model choice, LiveView/SH2 stability v4, and button unlock on the Mk2 port.
- **Korean font**: bundled with the tool, so no other firmware file is needed. Rebuilt with Pretendard (SIL OFL).
- **Fixes**: New UI value lists, the Super Control Panel WB shift cell (#74), E-M10 IV Q6/Q8 display (#78), and the OM-5 port front-dial direction.
- **On hold**: Panasonic aperture ring on E-P7 and E-PL6 (field reports).
- **Removed**: Quick Share photo transfer, and stock firmware download/save.

---

## Basic features

**Windows (x64)** and **macOS (Apple Silicon, macOS 15.0+)** builds, with Korean and English UI.

- Opens a local stock `.BIN`, checks its hash, then patches it.
- Patches only the features you choose, offline, and creates the SD card update folder (`DCOLYMP/`).
- **SD LUT editor/converter**: converts `.cube`, `.xmp`, `.lrtemplate` and presets to the camera colour model, with RAW/photo preview, and saves straight to the SD card.
- **E-shutter sound editor**
  - Loads `WAV / MP3 / FLAC / M4A / OGG` audio (up to 5 s).
  - Waveform trimming, preview at each burst rate (`12.5 / 16.7 / 25 / 50 fps`), and preset save/load.
- The `?` window shows the latest release notes and per-body status, and can send anonymous test results. No firmware files or PC paths are sent.

---

## Features

### Tracking improvement (4 profiles: TruePic X)
*OM-1 (1.9), OM-1 Mk2 port (1.9), OM-1 Mark II (1.3), OM-3 (1.1)*
- Replaces C-AF+TR tracking with a STAPLE tracker and a Sony α1 II-style tracking policy.
- You must supply a **Sony α1 II 4.00 file** (`cpapp-b.bin`) yourself.
  - Choose it when you export.
  - Only 4,224 bytes of hash-checked coefficient tables are read from it.
- **Subject detection off**: the improved tracker does the tracking.
- **Subject detection on**: the stock OM detector leads, and the tracker only bridges short detection gaps.
- After three direct-read failures in a row, the green tracking dot goes off and stock tracking takes over.

### Firmware ports (2 profiles)
- **OM-1 → OM-1 Mark II port**
  - Runs OM-1 Mark II (`FW 1.3`) firmware on an OM-1 body (Live GND, human AF and more).
  - Extended burst buffer (**85 frames** by default, or the 0.4.3b layout with 80 frames as an option).
  - Options: device identity (shown as OM-1 Mark II), photo EXIF model, LiveView/SH2 stability v4.
  - *(Camera settings are reset on first install and when returning to stock OM-1.)*
- **OM-5 → OM-5 Mark II port** *(test)*
  - Runs OM-5 Mark II (`FW 1.1`) firmware and the new menu UI on an OM-5 body.
  - Supports: Korean (or a Japanese/Traditional/Simplified Chinese replacement), Back to Film, film camera viewfinder, dual-dial buttons, photo EXIF model choice.
  - *(Camera settings are reset on first install and when returning to stock OM-5.)*

### Quasi LUT — SD card · mobile app (14 profiles)
*OM-1, OM-1 Mk2 port, OM-1 Mark II, OM-3, OM-5, OM-5 Mk2 port, OM-5 Mark II, E-M1X, E-M1 Mark III, E-M1 Mark II, E-M5 Mark III, E-M10 Mark IV, E-M10 Mark III, E-P7*
- **Colour controls**: channel mixing, shadow/highlight tint, 12-colour HSL, black/white points, 257-point R·G·B·luma curves, 6-colour saturation/hue, RGB output gain.
- **Film grain**: applies the monochrome profile's film grain to colour stills (on supported bodies).
- **Swapping LUTs**: the Q-LUT engine is flashed once. The LUTs themselves live on the SD card, **up to 8 (`Q1`–`Q8`)**, and can be swapped without reflashing.
- **Controls**
  - Assign `[Q-LUT]` to a button and turn the dial while holding it to switch slots.
  - A tap-to-toggle mode is also available.
  - The last state survives a power cycle.
- **Creative dial assignment**: the OM-3 creative dial or the E-P7 profile switch opens Q-LUT.
- With the [db_link Android app](https://play.google.com/store/apps/details?id=com.dblink) you can edit, reorder and delete the SD card LUTs from your phone over wireless.

### Panasonic Sync IS test (7 profiles)
*OM-1, OM-1 Mk2 port, OM-1 Mark II, OM-3, OM-5, OM-5 Mk2 port, OM-5 Mark II*
- Links the lens stabilisation of Panasonic O.I.S. lenses with body stabilisation.
- Still in development, camera operation unverified. It may fail together with other features.

### Back to Film · film camera viewfinder
- **Back to Film** *(OM-5 Mark II, OM-5 Mk2 port)*
  - In Wrench menu 2 > Back to Film, choose ISO, frame count, winding dial, look and shooting mode in advance.
  - You must wind with the rear dial before each shot (half or full turn). The lamp at the bottom left of the viewfinder is green when wound and red when not.
  - The mode survives power cycles until the chosen frame count is used up.
  - To exit: hold OK for 5 s or more then half-press, or turn the mode dial.
- **Film camera viewfinder** *(OM-1, OM-1 Mk2 port, OM-1 Mark II, OM-3, OM-5 Mark II, OM-5 Mk2 port)*: the film-camera EVF look only, with no shooting limits.

### OM-5 Mark II new UI port (8 profiles)
*E-M1X, E-M1 Mark III, E-M1 Mark II, E-M5 Mark III, E-M5 Mark II, E-M10 Mark IV, E-M10 Mark III, E-P7*
- Switches the menus and live view to the OM-5 Mark II style, Super Control Panel included.

### Hybrid shutter (9 profiles)
*OM-1, OM-1 Mk2 port, OM-1 Mark II, OM-3, OM-5, OM-5 Mark II, E-M1X, E-M1 Mark III, E-P7*
- Adds **Hybrid (`H□`)** next to single-frame drive.
- Uses the mechanical shutter up to its limit (`1/8000 s`, `1/4000 s` on E-P7), then switches automatically to the electronic shutter (up to `1/32000 s`, `1/16000 s` on E-P7).
- On OM-1, OM-1 Mk2 port, OM-1 Mark II and OM-3, electronic exposures play the e-shutter sound.
- **By exposure mode**
  - P/A with Auto ISO: switches before dropping to extended low ISO.
  - S/M: the dial opens into the fast electronic range only when Hybrid is selected.
- The last drive mode survives a power cycle.

### Panasonic aperture ring support (25 profiles)
*All except E-M5 (2.3). On hold on E-P7 and E-PL6 after field reports.*
- Lets Panasonic Leica / Lumix lenses with a physical aperture ring work in **A/M modes**.
- Applies only in A/M, so turning the ring in P/S does not change exposure.

### Infrared (IR)
- **IR white balance low range** *(all 26 profiles)*: custom WB from 1000 K.
- **IR red-blue channel swap** *(16 profiles)*
  - Bodies: E-M1 Mark II/I, E-M5 Mark III/II/I, E-M10 IV/III/II/I, PEN-F, E-P5, E-PL9/8/7/6/5.
  - Swaps the R and B channels of the colour matrix for IR-converted cameras. Original ORF RAW data is untouched.

### Korean menus and font (7 profiles)
*OM-1, OM-1 Mk2 port, OM-1 Mark II, OM-3, OM-5, OM-5 Mk2 port, OM-5 Mark II*
- Translates camera menus and help into Korean.
- Stock OM-1 also allows font, size, weight and spacing adjustment.

### E-shutter sound (4 profiles: TruePic X)
*OM-1, OM-1 Mk2 port, OM-1 Mark II, OM-3*
- Adds 3 custom sound slots (`Off / 1 / 2 / 3`) and 6 volume steps (SH1 / ProCap SH1 excluded).

### Other features
- **Focus stacking on all lenses** *(13 profiles)*: OM-1/Mk2 port/Mark II, OM-3, OM-5/Mk2 port/Mark II, E-M1X, E-M1 Mark III/II/I, E-M5 Mark III/II.
- **Button unlock** *(11 profiles)*: any function on any button. Bodies: OM-1/Mk2 port/Mark II, OM-3, OM-5, OM-5 Mark II, E-M1X, E-M1 Mark III, E-M5 Mark III, E-M10 Mark IV, E-P7.
- **Battery % display** *(6 profiles)*: OM-5, OM-5 Mark II, E-M5 Mark III, E-M10 Mark IV/III, E-P7.
- **Wi-Fi 5 GHz hotspot** *(6 profiles)*: OM-1/Mk2 port/Mark II, OM-5, E-M1X, E-M1 Mark III.
- **Auto ISO minimum shutter speed** *(6 profiles)*: E-M5 Mark II/I, E-M10 IV/III/II/I.
- **Body-specific features**
  - OM-1: extra SH2 / ProCap SH2 rates.
  - E-M1X: ISO Auto upper limit 25600.
  - E-P7: button, exposure and menu pack.
  - OM-5 Mark II and Mk2 port: OM-1-style drive/AF dual-dial buttons.

---

## Supported bodies (26 profiles)

| Body | Base FW | Korean | Aperture ring | IR swap | Hybrid | Wi-Fi 5 GHz | Quasi LUT | Tracking | Sync IS | New UI | Other |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| OM-1 | `1.9` | O | O | - | O | O | O | O | O | - | SH2 rates, shutter sound, film viewfinder |
| OM-1 (Mk2 port) | `1.9` *(Mk2 1.3)* | O | O | - | O | O | O | O | O | - | Shutter sound, film viewfinder, port options |
| OM-1 Mark II | `1.3` | O | O | - | O | O | O | O | O | - | Shutter sound, film viewfinder |
| OM-3 | `1.1` | O | O | - | O | - | O | O | O | - | Shutter sound, film viewfinder, creative dial |
| OM-5 | `1.2` | O | O | - | O | O | O | - | O | - | Battery % |
| OM-5 (Mk2 port) | `1.2` *(Mk2 1.1)* | O | O | - | - | - | O | - | O | - | Back to Film, film viewfinder *(test)* |
| OM-5 Mark II | `1.1` | O | O | - | O | - | O | - | O | - | Back to Film, film viewfinder, battery % |
| E-M1X | `2.4` | - | O | - | O | O | O | - | - | O | ISO Auto limit `25600` |
| E-M1 Mark III | `1.6` | - | O | - | O | O | O | - | - | O | - |
| E-M1 Mark II | `3.7` | - | O | O | - | - | O | - | - | O | - |
| E-M1 Mark I | `4.6` | - | O | O | - | - | - | - | - | - | - |
| E-M5 Mark III | `1.7` | - | O | O | - | - | O | - | - | O | Battery % |
| E-M5 Mark II | `4.1` | - | O | O | - | - | - | - | - | O | Auto ISO min shutter |
| E-M5 | `2.3` | - | - | O | - | - | - | - | - | - | Auto ISO min shutter |
| E-M10 Mark IV | `1.1` | - | O | O | - | - | O | - | - | O | Battery %, Auto ISO min shutter |
| E-M10 Mark III | `1.2` | - | O | O | - | - | O | - | - | O | Battery %, Auto ISO min shutter |
| E-M10 Mark II | `1.4` | - | O | O | - | - | - | - | - | - | Auto ISO min shutter |
| E-M10 Mark I | `1.4` | - | O | O | - | - | - | - | - | - | Auto ISO min shutter |
| PEN-F | `3.1` | - | O | O | - | - | - | - | - | - | - |
| E-P7 | `1.1` | - | On hold | - | O | - | O | - | - | O | Button/exposure/menu pack, battery % |
| E-P5 | `1.8` | - | O | O | - | - | - | - | - | - | - |
| E-PL9 | `1.1` | - | O | O | - | - | - | - | - | - | - |
| E-PL8 | `1.1` | - | O | O | - | - | - | - | - | - | - |
| E-PL7 | `1.4` | - | O | O | - | - | - | - | - | - | - |
| E-PL6 | `1.4` | - | On hold | O | - | - | - | - | - | - | - |
| E-PL5 | `1.6` | - | O | O | - | - | - | - | - | - | - |

IR white balance low range is supported on all 26 profiles.

---

## How to use

1. Download `db firmware 0.5.0` for your OS from [Releases](../../releases).
   - Windows (x64): `FirmwareStudio-0.5.0-R77-Windows.zip`
     - Unzip it and run `db firmware 0.5.0.exe`.
     - The `_internal` folder next to it is required.
   - macOS (Apple Silicon, macOS 15.0+): `DBFirmware-macOS-AppleSilicon-0.5.0.zip`
     - Unsigned build: if Gatekeeper blocks it, right-click → Open.
2. Choose the body profile and open the stock firmware file you prepared. Keep the original file safe.
3. Tick the features you want, and set SD LUT / shutter sound / font options if needed.
   - Tracking improvement asks for a Sony α1 II 4.00 file.
4. Copy the generated `DCOLYMP/` folder to the root of a formatted SD card.
5. Charge the battery fully, install through the SD card update, and do not power off until it finishes.
6. After use, report results in the in-app feedback window (`?`) or on the [status page](https://db-firmware-support.vercel.app). It helps track every body.

## Links

- Status and release notes: https://db-firmware-support.vercel.app
- Full body × feature table: https://db-firmware-support.vercel.app/overview
- `db_link` Android app: https://play.google.com/store/apps/details?id=com.dblink
- Support: https://buymeacoffee.com/modang
