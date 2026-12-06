# HaptixLink

![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-0078D6?logo=windows&logoColor=white)
![Android](https://img.shields.io/badge/Android-10%2B%20Companion-3DDC84?logo=android&logoColor=white)
![Release](https://img.shields.io/badge/Release-v1.0.0-black)
[![VirusTotal](https://img.shields.io/badge/VirusTotal-0%2F62%20Clean-2ea44f)](https://www.virustotal.com/gui/file/ad23b472b3e1fca901a25980db7506d96c4fab0809aa72e44b942e7d0fc7b022)

**Native Sony DualSense™ Adaptive Triggers & Haptic Feedback over Wi-Fi (via Android USB-C OTG) or Direct PC Connection.**

HaptixLink turns your Android smartphone into a low-latency wireless bridge for your DualSense controller—delivering full native DualSense haptics, adaptive trigger resistance, lightbar control, and live telemetry to your desktop PC **without requiring PC Bluetooth or a long USB cable across the room**.

> **[Get HaptixLink v1.0.0 on itch.io ($4.99)](https://daniil-02.itch.io/haptixlink)**

![HaptixLink PC Server](https://github.com/user-attachments/assets/6eccd1ea-c3e1-4326-b477-9982897090b5)

---

## Key Features

* **Android Wi-Fi Bridge (USB-C OTG):** Connect your DualSense to your Android phone via a short USB-C to USB-C cable and stream full native DualSense HID, haptics, and adaptive triggers over local Wi-Fi (`UDP 7777` / `TCP 7778`).
* **Direct PC Mode (USB / Bluetooth):** Connect directly to Windows when playing at your desk with instant profile switching, stick deadzone tuning, and real-time trigger/LED overrides.
* **Game-Native Auto Mode + Custom Profiles:** Keep **Auto (Game Native)** enabled for games with native DualSense support, or build per-game custom profiles for trigger force, vibration intensity, and RGB lightbar colors.
* **External Mod UDP Listener:** Built-in local JSON UDP listener (`127.0.0.1:6969`) for community game mods with automatic fallback to your active profile.
* **Background-Resilient Android Companion:** Foreground service (`connectedDevice`) with `PARTIAL_WAKE_LOCK` and low-latency `WifiLock` keeps the controller bridge responsive even when your phone screen is locked.

---

## System Requirements

* **PC Server:** Windows 10 or Windows 11 (64-bit). Includes one-click setup for required virtual USB components (`VIIPER Service` & `usbip-win2` driver) and Windows Firewall rules.
* **Android Companion App (`HaptixLink.apk` included in release):**
  * **Android 10+** for wired USB-C OTG controller connection *(recommended for full native haptics)*.
  * **Android 12+** for wireless Bluetooth controller pairing.

<p align="center">
  <img src="https://github.com/user-attachments/assets/bd136d02-fa1c-44ee-a413-90bd1112655f" alt="HaptixLink Android Companion" width="260" />
</p>

---

## Quick Start

1. Extract `HaptixLink-Win64.zip` and run `HaptixLink.exe`.
2. Enter your license key from **itch.io** *(supports up to 2 PCs with a 14-day offline grace period)*.
3. Under **System Environment**, click **Download & Install** next to `VIIPER Service` and `usbip-win2 Driver`, then click **Configure** for Windows Firewall.
4. Click **Get Android App (QR)** to install the bundled `HaptixLink.apk` on your phone, plug your DualSense in via USB-C OTG, and tap **Start**.

---

## Troubleshooting & Notes
* **Release Verification:** `HaptixLink-Win64.zip` passes **[VirusTotal (0/62)](https://www.virustotal.com/gui/file/ad23b472b3e1fca901a25980db7506d96c4fab0809aa72e44b942e7d0fc7b022)** — SHA-256: `ad23b472b3e1fca901a25980db7506d96c4fab0809aa72e44b942e7d0fc7b022`.
* **Windows SmartScreen Prompt:** HaptixLink is an independent utility without a commercial EV code-signing certificate. If Windows displays an *"Unknown publisher"* warning on first launch, click **More info → Run anyway**, or install via the official **itch.io Desktop App**.
* **Screen-Off Stability (Xiaomi / MIUI / HyperOS):** When prompted on first bridge start, allow HaptixLink to ignore battery optimizations. On Xiaomi devices, also set *Battery saver* to **No restrictions** in App Info to prevent aggressive background throttling.
* **Android 10 vs. Android 12+:** Android 10 devices must connect the DualSense via **USB-C OTG** cable (native Bluetooth DualSense kernel mapping was introduced in Android 12).

---

## Support & Bug Reports

Have a question or found a bug? Open an issue in the **[Issues](../../issues)** tab and include your Windows version, Android device model, and active mode (`Android Wi-Fi Bridge` or `Direct PC`).

## Legal

* [End User License Agreement (EULA)](./EULA.txt)
* [Third-Party Open Source Licenses](./THIRD_PARTY_LICENSES.txt)

*Disclaimer: "PlayStation" and "DualSense" are registered trademarks or trademarks of Sony Interactive Entertainment Inc. HaptixLink is an independent third-party utility and is not affiliated with, endorsed, or sponsored by Sony Interactive Entertainment Inc.*
