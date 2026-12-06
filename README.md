# GT 30 Pro Thermal Kill - Disable Thermal Only

![version](https://img.shields.io/badge/version-v1.3--KSU-blue)
![platform](https://img.shields.io/badge/platform-KernelSU-green)
![chipset](https://img.shields.io/badge/chipset-MediaTek-orange)

A KernelSU module for the **Infinix GT 30 Pro (MediaTek)** that does one thing: **disables thermal throttling**, with a built-in **WebUI** to pick a profile and choose exactly which parameters to disable. All other features from earlier versions (CPU/GPU frequency lock, APU unlock, battery throttle disable, SchedTune, etc.) have been removed.

**Author:** afifcom321
**GitHub:** [github.com/afifcom321](https://github.com/afifcom321)

---

## Warning

This module turns off the device's built-in temperature protection. With thermal disabled:

- The phone can run much hotter, especially under heavy load or while charging.
- Prolonged overheating may shorten battery life and damage components.
- You use this module **at your own risk**. The author is not responsible for any damage to your device.

Monitor temperatures while using the device, and avoid heavy workloads in direct sunlight or inside thick cases.

---

## Features

| # | Feature | Description |
|---|---------|-------------|
| 1 | Stop other thermal HALs | `android.hardware.thermal-service.mediatek`, `thermal_core` and `thermald` are stopped |
| 2 | Disable kernel thermal zones | All `thermal_zone*` set to `disabled`, trip points raised to 200°C |
| 3 | Cooling devices to state 0 | All `cooling_device*` forced to state 0 |
| 4 | Remove MTK thermal limits | Zeroes thermal limit nodes under `/proc/cpufreq` and `/proc/mtk_thermal` |
| 5 | Watchdog | Resets cooling devices every 5 seconds and stops the thermal service if it restarts |
| 6 | Thermal props | `system.prop` contains thermal-related props only (MTK Thermal 2.0, DVFS/APU/PowerHAL thermal, thermal cutoff) |

`vendor.thermal-mediatek` is **left running** (it is not stopped), same as in v1.1.

---

## WebUI

Open **KernelSU > Modules > GT 30 Pro Thermal Kill** and tap the WebUI button (Magisk users can use KSUWebUI or MMRL).

- **Live readout:** hottest thermal zone, battery temperature, zones disabled, active cooling devices, watchdog and HAL status.
- **Profiles:** Off, Light, Balanced, Full, or Custom (selected automatically when you change a switch).
- **Per-parameter switches:** thermal zones, zone policy, trip points (with an adjustable limit from 60 to 200 C), cooling devices, MediaTek limits, thermal services, watchdog (adjustable interval) and six groups of system properties.
- **Apply changes:** kernel and service options apply immediately. System properties and reverted options take effect after a reboot, and a Reboot button appears when needed.

| Profile | What it does |
|---------|--------------|
| Off | Module does nothing |
| Light | Cooling devices to state 0, MediaTek limits removed, watchdog |
| Balanced | Light plus trip points at 95 C and core thermal props |
| Full | Everything on, trip limit 200 C (same as v1.2, and the default) |

Your selection is stored in `/data/adb/gt30pro_thermal/config.conf`, so it survives module updates. Delete that file to return to Full.

---

## Installation

1. Download `GT30Pro-ThermalKill-v1_3-WebUI.zip` from the Releases page.
2. Open **KernelSU**, go to **Modules**, tap **Install** and select the zip.
3. **Reboot** your device.
4. Done. The module applies automatically on every boot.

### Verify it is working

Check the log at `/data/local/tmp/gt30pro_thermal.log`:

```sh
su -c cat /data/local/tmp/gt30pro_thermal.log
```

The log shows how many thermal zones and cooling devices were disabled.

---

## Uninstall

1. Open KernelSU, go to **Modules**, and remove or disable **GT 30 Pro Thermal Kill**.
2. **Reboot**. Thermal behavior returns to the system default.

---

## Module Structure

```
module.prop        Module info
customize.sh       Install script
common.sh          Shared functions and config loader
ctl.sh             Backend for the WebUI (save, apply, read, status)
post-fs-data.sh    Applies thermal zone settings early in boot
service.sh         Applies the saved profile after boot
watchdog.sh        Background watchdog
system.prop        Thermal props (regenerated from your selection)
webroot/index.html The WebUI
```

---

## Changelog

### v1.3 (WebUI)
- Added a WebUI with profiles (Off, Light, Balanced, Full, Custom) and per-parameter switches
- Adjustable trip point limit and watchdog interval
- Settings persist in `/data/adb/gt30pro_thermal/config.conf`
- Default behavior is unchanged from v1.2 (Full profile)

### v1.2 (Thermal Only)
- Removed: CPU and GPU frequency lock, APU/NPU unlock, battery throttle disable, SchedTune/EAS, VM tuning, perf lock props
- Kept: all thermal disable features
- Added: GitHub credit (`afifcom321`) in `module.prop`, install messages and script headers

### v1.1
- `vendor.thermal-mediatek` left running; throttling prevented via cooling devices and thermal zones
- Safe watchdog

---

## Compatibility

- **Device:** Infinix GT 30 Pro (MediaTek chipset)
- **Root:** KernelSU
- Uses the standard module format, but has not been tested on Magisk or APatch.
- Other MediaTek devices may work, but sysfs paths can differ and are not guaranteed.

---

## Credits

Made by **afifcom321** - [github.com/afifcom321](https://github.com/afifcom321)

If this module is useful to you, consider starring the repo on GitHub.
