# SYS-CPU

## Major Features in 2.5.0

- **Advanced System Monitoring** — Detailed CPU, RAM, battery, thermal, storage, GPU, display, and hardware information.
- **Htop Process Explorer** — App-level CPU and memory monitoring, process search, per-core information, and optional root-enabled system-wide process monitoring.
- **Persistent System History** — Room-backed historical metrics with interactive graphs, configurable sampling intervals, and data retention.
- **Battery & Thermal Analytics** — Battery drain and charging history, temperature tracking, charging sessions, thermal events, and estimated battery statistics.
- **Network Diagnostics** — Internet speed tests, latency and packet-loss measurements, DNS lookup, connectivity diagnostics, network information, and historical test results.
- **Sensor Explorer** — Live sensor graphs, accuracy indicators, calibration hints, detailed hardware specifications, and sensor comparison.
- **Customizable ASCII FETCH Cards** — 32 original ASCII faces, automatic device-aware selection, animated effects, a card editor, and standalone PNG/GIF export.
- **System Widgets** — Overview, Battery, Memory, and Network widgets with real historical data and customizable appearance.
- **Hardware Benchmarks** — CPU, memory, and storage benchmarks with recorded results and device conditions.
- **Gaming Session Monitor** — Track session duration, battery drain, temperature, RAM usage, and thermal behavior while gaming.
- **Diagnostic Reports** — Export detailed system reports and shareable hardware profiles.
- **Terminal-Inspired Themes** — CRT Amber, Paper, Mono, Cyberpunk, and Deep Black themes.
- **Transparent Data Reporting** — Distinguishes measured, estimated, unavailable, and Android-restricted metrics instead of displaying fabricated values.






# AsciiSysInfo v2.0.0 — The Retro Telemetry & Power-User Update 🚀

A major feature update introducing home screen widgets, AGSL retro CRT visual shaders, network diagnostic suites, terminal process management, and dynamic audio-haptic feedback.

---

## 🚀 Key Highlights & New Features

### 📱 Glance Home Screen Widget

* **ASCII Telemetry at a Glance**: Track RAM usage, available internal storage, CPU thermal status, battery level, and system uptime directly from your launcher.
* **Mini Braille Sparklines**: Real-time 30-second system load trend visualization using ASCII Braille characters (`⣀⣤⣶⣿`).
* **Interactive Controls**: Instant dynamic refresh trigger (`↻ REFRESH`) and quick launcher link (`⭧ OPEN APP`).

### 📺 Hardware-Accelerated AGSL CRT Shader

* **Retro Visual Overlay**: Real-time barrel curvature distortion, scanlines, subtle phosphor flicker, and edge vignette (powered by AGSL on Android 13+).
* **Terminal Aesthetics**: Classic green-phosphor and cyber-cyan visual themes across all screens.

### 🌐 Network Speed & Visual Traceroute Engine

* **Speed & Quality Benchmark**: Latency, jitter, download/upload throughput tests with automatic ratings for Gaming, Video Calling, and 4K Streaming.
* **ASCII Packet Topology**: Interactive hop-by-hop traceroute node graph parsing IP targets and round-trip times in real time.
* **Wi-Fi Telemetry**: Detailed signal strength (RSSI), link speed, frequency band, and IP configuration monitoring.

### 📊 "htop" Terminal Process Explorer

* **Live Process Monitor**: Terminal-style process inspection listing PID, process names, memory allocation, and CPU load snapshots.
* **Dynamic Sorting**: Instant column sorting by PID, Name, RAM usage, or CPU load.

### 🖼️ ASCII "Neofetch" System Card

* **Hardware Profile Card**: Parses device SoC, kernel version, display resolution, Android version, and memory info into an ASCII logo footprint.
* **PNG Export**: One-tap export rendering high-resolution system spec cards directly to `Pictures/AsciiSysInfo`.

### 🔊 Audio-Tactile Retro Feedback Engine

* **Synthesized 8-Bit Audio**: Real-time PCM square-wave and sine-wave audio synthesis for keyboard clicks and thermal threshold alarms without external audio files.
* **Haptic Integration**: Synchronized tactile vibration pulses paired with physical button interactions.

---

## 🛠️ Technical Stack & Dependencies

* **Language**: Kotlin 1.9+
* **UI Framework**: Jetpack Compose & Jetpack Glance (Widgets)
* **Graphics**: Android Graphics Shading Language (AGSL) runtime shaders
* **Audio/Haptics**: `AudioTrack` PCM wave synthesis & `Vibrator` / `VibratorManager`
* **Target SDK**: Android 14 (API 34)
* **Minimum SDK**: Android 8.0 (API 26)

---

## 📋 Required Permissions

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" /> <!-- Wi-Fi SSID access on Android 10+ -->
<uses-permission android:name="android.permission.VIBRATE" />

```

---

## 📦 Installation & Setup

1. Download the latest `AsciiSysInfo-v2.0.0.apk` from the **Assets** section below.
2. Enable installation from unknown sources on your Android device if prompted.
3. Open the app and grant network/location permissions to unlock Wi-Fi link telemetry.
4. Add the **SysInfo Widget** to your home screen via your launcher's widget menu.
A terminal-inspired system monitor and hardware diagnostic tool for Android. with a paper terminal /
CRT amber aesthetic. Built with Kotlin + Jetpack Compose.

## Features

| Tab   | Content                                          |
|-------|--------------------------------------------------|
| CPU   | Model, ABI, cores, usage graph, frequencies      |
| GPU   | Renderer, vendor, OpenGL ES & GLSL versions      |
| RAM   | Total/used/available, swap, live graph           |
| BATT  | Level, chemistry, voltage, temp graph            |
| DISP  | Resolution, density, refresh rate, HDR           |
| SENS  | Accel, gyro, mag, barometer, light, proximity    |
| NET   | Type, IP, live speed graphs, session totals      |
| STOR  | Internal & external usage bars                   |

Theme toggle (Paper ↔ CRT Amber) is in the top-right header.

## Requirements

- Android Studio **Hedgehog (2023.1.1)** or newer
- Android **API 24+** (Android 7.0)
- Kotlin **1.9.20**
- Compose BOM **2024.04.01**

## Setup

1. Unzip this archive
2. Open the **AsciiSysInfo** folder in Android Studio
3. Let Gradle sync (it will download dependencies automatically)
4. Run on a physical device for accurate sensor + hardware data
5. Emulators will show limited sensor/GPU/frequency data

## Customisation hints

| File                  | What to change                              |
|-----------------------|---------------------------------------------|
| `Color.kt`            | PaperTheme / CrtTheme colour palettes       |
| `Type.kt`             | Font sizes and letter-spacing               |
| `AsciiPanel.kt`       | Box-drawing style, padding, border char     |
| `SystemViewModel.kt`  | `TICK_MS` refresh interval, `MAX_HIST` size |
| `MainActivity.kt`     | Tab labels, status-bar fields               |

## Package name

`com.necrosed.asciisysinfo` — change in `build.gradle.kts` and
`AndroidManifest.xml` before publishing.

## Permissions used

```
ACCESS_NETWORK_STATE   — connection type, IP
ACCESS_WIFI_STATE      — Wi-Fi RSSI & link speed
INTERNET               — TrafficStats baseline
```

No root required. Some sysfs paths (`/sys/class/thermal/`, `/proc/stat`)
may return partial data on locked-down OEM builds — the app handles this
gracefully with "N/A" fallbacks.
