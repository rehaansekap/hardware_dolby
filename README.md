# Dolby Atmos Hardware & SoundFX Stack

Comprehensive Dolby Atmos audio processing stack, Codec2 media decoders, and management application for Qualcomm SM6150 (Snapdragon 732G / `sweet2`) and compatible Qualcomm Android devices.

Maintained by [rony1duet](https://github.com/rony1duet).

---

## Architecture Overview

```text
┌────────────────────────────────────────────────────────┐
│                   LunarisDolby UI                      │
│     (Material 3 Compose App + Real-Time QS Tile)       │
└───────────────────────────┬────────────────────────────┘
                            │ (AudioEffect IPC / Broadcasts)
┌───────────────────────────▼────────────────────────────┐
│              Dolby DSP Volume Synchronizer             │
│   (Synchronizes stream volumes with DSP hardware)      │
└───────────────────────────┬────────────────────────────┘
                            │ (HIDL 2.0: vendor.dolby.hardware.dms@2.0)
┌───────────────────────────▼────────────────────────────┐
│           vendor.dolby.hardware.dms@2.0-service        │
│          (Vendor Media Server / Hardware HAL)          │
└───────────────────────────┬────────────────────────────┘
                            │ (DAX Tuning / SoundFX Libraries)
┌───────────────────────────▼────────────────────────────┐
│      libswdap.so │ libdlbvol.so │ libspatialaudio.so    │
│            Qualcomm Hexagon DSP Audio HAL              │
└────────────────────────────────────────────────────────┘
```

---

## Components

| Component | Path | Description |
|:---|:---|:---|
| **LunarisDolby** | `LunarisDolby/` | Material 3 Jetpack Compose settings application with real-time Quick Settings tile state synchronization, parametric equalizer, and per-app audio profiles. |
| **DSPVolumeSynchronizer** | `DSPVolumeSynchronizer/` | Background service that continuously aligns Android audio stream attenuation with Dolby DSP volume parameters, preventing volume jumps during media switching. |
| **RemovePackagesDolby** | `RemovePackagesDolby/` | System module that overrides stock equalizer packages (`MusicFX`, `AudioFX`) to prevent conflicting effect engines. |
| **DMS HAL 2.0** | `proprietary/vendor/bin/hw/` | Hardware abstraction daemon (`vendor.dolby.hardware.dms@2.0-service`) communicating directly with Qualcomm audio DSP. |
| **Codec2 Decoders** | `proprietary/vendor/lib64/` | AC-4 (`libcodec2_soft_ac4dec.so`), E-AC-3/DDP (`libcodec2_soft_ddpdec.so`), and Dolby Vision decoders (`c2.dolby.*`). |
| **DAX Parameter Storage** | `proprietary/vendor/etc/dolby/` | Device-specific acoustic tuning files (`dax-default.xml`, `dax-default-spatializer.xml`). |
| **SEPolicy** | `sepolicy/vendor/` | Complete SELinux contexts and access rules for vendor services, media codecs, and platform apps. |

---

## Project Structure

```text
hardware_dolby/
├── dolby.mk                                  # Central makefile included by device tree
├── dolby_framework_matrix.xml                # VINTF framework compatibility matrix
├── Android.bp                                # Soong blueprint for vendor libs & binaries
├── README.md                                 # Architecture and integration documentation
├── manifests/
│   └── dolby.xml                             # Local manifest for repo sync
├── LunarisDolby/                             # Material 3 Compose control panel & QS tile
├── DSPVolumeSynchronizer/                    # Volume alignment service
├── RemovePackagesDolby/                      # Overrides conflicting stock equalizers
├── overlay/                                  # Framework overlays for spatial audio
├── configs/                                  # Dynamic head-tracker sensor configuration
├── proprietary/                              # Vendor HAL binaries, shared libraries, and DAX configs
└── sepolicy/vendor/                          # SELinux domain and file contexts
```

---

## ROM Integration (AOSP / PixelOS / LineageOS)

### 1. Local Manifest Setup

Add the repository to your ROM source tree's local manifests at `.repo/local_manifests/dolby.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
  <remote name="rony1duet"
          fetch="https://github.com/rony1duet/"
          revision="PixelOS-17-base" />

  <project path="hardware/dolby"
           name="hardware_dolby"
           remote="rony1duet"
           revision="PixelOS-17-base" />
</manifest>
```

Sync the repository:
```bash
repo sync hardware/dolby
```

### 2. Device Tree Makefile Inclusion

Inherit `dolby.mk` from your device makefile (e.g. `device/xiaomi/sweet2/device.mk` or `sm6150.mk`):

```makefile
# Inherit Dolby Atmos audio stack and LunarisDolby UI
$(call inherit-product-if-exists, hardware/dolby/dolby.mk)
```

> [!NOTE]
> `dolby.mk` automatically adds `LunarisDolby`, `DolbyDSPVolumeSynchronizer`, `RemovePackagesDolby`, `init.dolby.rc`, and all required vendor HAL binaries and shared libraries to `PRODUCT_PACKAGES`.

### 3. BoardConfig Setup (`BoardConfig.mk`)

Append the Dolby framework compatibility matrix so VINTF validation passes during compilation:

```makefile
# Dolby Atmos VINTF Matrix
DEVICE_FRAMEWORK_COMPATIBILITY_MATRIX_FILE += \
    hardware/dolby/dolby_framework_matrix.xml
```

> [!IMPORTANT]
> Ensure you use `+=` (append) rather than `:=` (assignment) to prevent overwriting your device or ROM compatibility matrices.

### 4. Audio Effects Configuration

In your device's `audio_effects.xml` (located in `vendor/etc/audio_effects.xml` or device tree source), declare the Dolby DAP library and effect:

```xml
<libraries>
    <!-- Dolby Atmos DAP library -->
    <library name="dap" path="libswdap.so"/>
</libraries>

<effects>
    <!-- Dolby Atmos effect definition -->
    <effect name="dap" library="dap" uuid="9d49200e-bb39-4ec2-a3a2-3f8510d4817a"/>
</effects>
```

### 5. Media Codecs Configuration

In your device's `media_codecs.xml` (located in `vendor/etc/media_codecs.xml` or device tree source), include the Dolby audio codecs:

```xml
<MediaCodecs>
    <Include href="media_codecs_dolby_audio.xml" />
</MediaCodecs>
```

---

## Verification & Debugging

After building and flashing the ROM, verify that all Dolby services and HALs operate normally:

### 1. Check Running Services

```bash
adb shell "ps -A | grep -E 'dms|dolby'"
```

Expected output includes:
- `vendor.dolby.hardware.dms@2.0-service` (Vendor HAL daemon)
- `vendor.dolby.media.c2@1.0-service` (Codec2 service)
- `org.lunaris.dolby` (LunarisDolby app process)
- `org.lineageos.dspvolume.xiaomi` (Volume synchronizer)

### 2. Monitor Logcat

```bash
adb logcat -s dms-hal LunarisDolby DolbyEffectService
```

### 3. Test Quick Settings Tile

Pull down the Quick Settings shade, locate the **Dolby Atmos** tile, and tap to toggle:
- The tile state should switch immediately between Active and Inactive.
- If the LunarisDolby application is open, the main power switch updates in real-time without requiring an app relaunch.

---

## License

- Build configurations, makefiles, and `LunarisDolby` application code are licensed under the [Apache 2.0](LICENSE) license.
- Proprietary binaries, shared libraries, and audio tuning parameters are copyright © Dolby Laboratories and respective device OEMs.
