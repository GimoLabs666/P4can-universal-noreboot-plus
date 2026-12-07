# P4can-universal-noreboot-plus (`3.35.3.12`)

> **Language / 语言**: **English** | **[简体中文说明 (README.zh-CN.md)](README.zh-CN.md)**

An enhanced ESP32-P4 Tesla CAN gateway firmware built upon **[CARyanChan/P4can-universal-noreboot](https://github.com/CARyanChan/P4can-universal-noreboot)** (`v3.35.3-norestart2`) and integrated with verified lighting & pilot interactions inspired by **[i520e3e4/p4can-unlock-more](https://github.com/i520e3e4/p4can-unlock-more)**. Maintainer / Authors: **一缕微光**, LP_YL, XBmod, Frizull, 3dfx, SupXL.

While adding new lighting, networking, and diagnostic capabilities, **TLSSC Anti-Reboot (`0x331` via `tlssc_norestart.h`) strictly retains the highest TX and task priority** on CAN-B (`P4_TLSSC_NR_PRIORITY_YIELD`). Both **ESP32-P4 + ESP32-C5** (5 GHz Dual-Band & Wi-Fi 6) and **ESP32-P4 + ESP32-C6** (2.4 GHz Wi-Fi 6) boards are supported with 32 MB flash builds.

### 📱 Companion Control Apps Download (`v1.3.1` — Android & Apple iOS) / 手机控制端 App 下载

| Platform / 平台 | Version | Direct Download (Repo) / 仓库直链下载 | GitHub Release Download / 发布页下载 | Notes / 安装说明 |
| --- | --- | --- | --- | --- |
| **Android (安卓)** | `v1.3.1` | **[P4can-App-v1.3.1-zh-CN.apk](https://github.com/VictorHall6055/P4can-universal-noreboot-plus/raw/main/Final-Build/P4can-App-v1.3.1-zh-CN.apk)** | **[Release APK](https://github.com/VictorHall6055/P4can-universal-noreboot-plus/releases/download/v3.35.3.12/P4can-App-v1.3.1-zh-CN.apk)** | Supports `192.168.4.1`, Phone Hotspot Relay (`UDP 42100`), & `100.100.1.1` (uninstall old `1.2.1` first). |
| **Apple iOS (苹果 iPhone / iPad)** | `v1.3.1` | **[P4can-App-v1.3.1-zh-CN.ipa](https://github.com/VictorHall6055/P4can-universal-noreboot-plus/raw/main/Final-Build/P4can-App-v1.3.1-zh-CN.ipa)** | **[Release IPA](https://github.com/VictorHall6055/P4can-universal-noreboot-plus/releases/download/v3.35.3.12/P4can-App-v1.3.1-zh-CN.ipa)** | iOS 15.0+ native `arm64`; install via **Sideloadly / 爱思助手 (i4Tools) / AltStore / TrollStore (巨魔)**. |

> **v3.35.3.12 Notice & Updates / 重要声明与更新内容**:
>
> **Important Notice (EN / 中文):** Due to unauthorized commercial reselling and pirated redistribution of this firmware, starting with **v3.35.3.11**, updated **source code** and **32 MB full-flash (`FULLFLASH`) images** are no longer uploaded publicly. Only **C5 and C6 OTA upgrade packages (`.OTA.REV3.X.bin`)** and the compiled **Android & iOS Companion Apps (`v1.3.1`)** are released for existing owners. (Source code and full-flash files in this repo remain at `v3.35.3.10`.) / 由于近期发现存在未经授权倒卖本固件的情况，自 **v3.35.3.11** 起不再更新公开源码与 32 MB 全量刷机包（`FULLFLASH`），仅发布 **C5 与 C6 OTA 升级包** 及 **安卓 / 苹果 iOS 控制端 App（`v1.3.1`）**，供现有用户升级与连接使用（仓库内源码及全量包维持在 `v3.35.3.10`）。
>
> - **Fixed AP Forced High Beam strobing instead of steady ON**: Engaging Autopilot with AP Forced High Beam enabled now holds steady high beam cleanly instead of triggering strobe. / 修复 **AP 强制远光**开启后在车辆开启 AP 时推远光变成远光爆闪而非远光常亮的问题。
> - **New anti-forget High-Beam Strobe Mode & Adjustable Strobe Speed (`40–250 ms`)**: Added `Tap 2x · Hold Continuous · Release Off` mode (pull once to flash twice, hold to strobe continuously, release to turn off immediately) plus a shared `40–250 ms` speed slider (default `70 ms`). / 新增**「拉一下闪两次远光、拉住不松手持续频闪、松手即关」**远光模式（防止触发爆闪后忘关），并新增 **远光频闪速度可调**（`40–250 ms`，爆闪与喇叭联动共用）。
> - **Fixed Stalkless / Refreshed Vehicle High-Beam Strobe & Horn Flash**: Added `0x3C2` MUX1 steering-wheel high-beam switch control and `0x2E1` horn detection fallback (filtering walk-away lock chirps) for Model 3 Highland & Model Y Juniper. / 修复**无怀挡拨杆 / 焕新版车型**无法使用远光爆闪及按喇叭不触发远光联动的问题（自动过滤锁车鸣笛误闪）。
> - **Added Unlimited-Range Summon**: Unlocks Summon range restriction via `10 Hz` GPS heartbeat sync on Chassis CAN with live goal distance display while strictly yielding to `0x331` Anti-Reboot. / 新增**无限距离召唤**功能（严格让行 `0x331` 防重启最高优先级）。
> - **Wholesale SmartShift Upgrade + Scroll-Wheel Shifting**: Upgraded to the new SmartShift engine (`Auto / V12 / V13·V14`, park brake-light sync, dynamic steering-angle gate, shift limit) plus left/right scroll-wheel gear shifting and `0 km/h` right-wheel press-to-Park (`P`). / **自动换挡整套升级**并新增方向盘左右滚轮换挡与 `0 km/h` 右滚轮按压挂 `P` 挡。
> - **Added Apple iOS Companion App (`v1.3.1`)**: Native iPhone/iPad control app (`P4can-App-v1.3.1-zh-CN.ipa`) alongside Android `v1.3.1` (`P4can-App-v1.3.1-zh-CN.apk`). / 新增**苹果手机 iOS 控制端 App（`v1.3.1`）**，与安卓 `v1.3.1` 双端同步提供下载。

<p align="center">
  <img src="docs/images/wifi-dns-filter.png" alt="Repeater DNS Domain Filter & 200/204 Probe Spoof" width="380" />
  <img src="docs/images/about-v33533.png" alt="About Firmware Version 3.35.3.3" width="380" />
</p>

---

## Key New Highlights

### 1. Horn-to-High-Beam Flash & Extended Lighting (`lighting/`)
Reads the physical steering-wheel horn switch directly on the BODY CAN bus (`0x3C2` MUX0 bit 2, `VCLEFT_hornSwitchPressed`) so Walk-Away Lock or Sentry Mode horn chirps do **not** trigger accidental flashes:
- **Tap Horn**: Triggers **2 quick high-beam flashes** (70 ms half-period).
- **Hold Horn**: Continuously strobes high beam until released, then issues an automatic release frame (with a 600 ms stale-input safety timeout).
- **Stalk & Non-Stalk Support**: Uses `0x249` on stalk vehicles (`TURN_SIGNAL_STALK`) and safely falls back to `0x3E9` on stalkless vehicles, yielding immediately whenever `0x331` Anti-Reboot is active.
- **Full Lighting Suite**: Also includes **AP Forced High Beam**, **3x-Pull High-Beam Strobe Gesture**, **Immediate High-Beam Strobe**, **Dynamic Brake Light (Off / Light / Hard)**, **Rear Fog Pilot Mode** (`0x273` 20x Burst / 1 Hz Pulse / Steady), and **Reverse Gear Rear Fog Assist** (`0x118` Gear R → `0x273`).

> Note: Unverified or BLE-only items (such as cabin ambient lighting or BLE seat/HVAC controls without verified CAN bus frames) are intentionally **not** fabricated on CAN to protect vehicle bus stability.

<p align="center">
  <img src="docs/images/lighting-horn-flash.png" alt="Lighting Features & Horn-to-High-Beam Flash" width="380" />
</p>

### 2. Wi-Fi Repeater Mode with Fixed DNS & NAPT (`p4_uplink.h`, `p4_network.h`)
Turn your P4-CAN module into an internet-sharing **AP + STA NAPT repeater** so phones or laptops connected to the `P4-CAN` Wi-Fi AP can access the internet through a nearby 2.4 GHz / 5 GHz router or phone hotspot:
- Fixed ESP-IDF / Arduino DHCPS DNS forwarding by setting `ESP_NETIF_DNS_MAIN/BACKUP` via `esp_netif_set_dns_info()` and properly passing `dhcps_offer_t` (`OFFER_DNS`) to `esp_netif_dhcps_option()` (instead of raw IPv4 bytes), plus initial AP DNS (`223.5.5.5`) configured at AP boot.
- Enforces `WiFi.STA.setDefault()` + `WiFi.AP.enableNAPT(true)` when the uplink joins, and flags `subnet-conflict` cleanly if the upstream hotspot uses `192.168.4.0/24` (same subnet as P4's default AP `192.168.4.1`).
- Displays real-time **AP DNS / NAPT** readiness (`223.5.5.5 · NAPT ✓`), RSSI, gateway/DNS, and station count in the dashboard.

<p align="center">
  <img src="docs/images/wifi-repeater.png" alt="Wi-Fi Repeater Mode with NAPT & DNS" width="380" />
</p>

### 3. ESP32-P4 + ESP32-C5 Wi-Fi Fix, Dual-Band Wi-Fi 6 (`802.11ax`) & Access Address (`192.168.4.1` / `100.100.1.1`)
- **ESP-Hosted C5 Compatibility Fix (`tools/patch_c5_hosted.py`)**: Patches `libespressif__esp_hosted.a(transport_drv.c.obj)` (`process_priv_communication`) so ESP32-P4 recognizes the ESP32-C5 slave chip ID (`23` / `esp32c5`) instead of rejecting it as C6-only (`13`), resolving the "C5 board boots with no Wi-Fi" issue.
- **Dual-Band & Wi-Fi 6 UI Controls (`#panelWireless`)**: On C5 hardware (`P4CAN_HOSTED_C5`), exposes **Band Mode** (`2.4G+5G Auto` / `5G Only` / `2.4G Only`), **AP Channel** (`Auto`, 2.4 GHz Ch 1–11, 5 GHz Ch 36–165), and **Wi-Fi 6 (`802.11ax`)** toggle persisted in NVS (with a toggleable compatibility fallback to 11n/ac for older client devices). Automatically hides 5 GHz controls on C6 hardware.
- **Selectable Dashboard Access IP**: Choose between **`192.168.4.1`** (default) and **`100.100.1.1`** (pseudo-public IP) persisted in NVS, enabling access on devices/clients that restrict `192.168.x.x` private subnets.

<p align="center">
  <img src="docs/images/wifi-c5-wifi6.png" alt="ESP32-C5 Dual-Band 5GHz & Wi-Fi 6 Radio Settings" width="380" />
</p>

### 4. Top-Right MCU Temp / Uptime & Dynamic C5/C6 CAN GPIO Editor
- **Live MCU Temp & Uptime (`#topSysMeta`)**: Samples ESP32-P4's internal thermal sensor (`temperatureRead()`, cached every 2 s) and streams `chipTempC` + `uptimeS` across snapshot endpoints to the global top-right status header.
- **Editable CAN GPIO Mapping for Both C5 & C6**: Fixed `canGpioResponse` validation mismatch when C5 firmware allows `GPIO 6`, and added a **Custom CAN Wiring? Edit CAN GPIO** button directly on the first-boot Vehicle Setup screen so boards with non-default transceiver pinouts can be reconfigured before selecting a vehicle profile.

<p align="center">
  <img src="docs/images/home-overview.png" alt="Home Dashboard with MCU Temperature and Uptime" width="380" />
</p>

### 5. Multi-Mode Android & Apple iOS Companion Apps (`v1.3.1`)
Download the Android `.apk` or Apple iOS `.ipa` directly below (also attached to **GitHub Releases**):
- **Android (`v1.3.1`, zh-CN)**: **[P4can-App-v1.3.1-zh-CN.apk](https://github.com/VictorHall6055/P4can-universal-noreboot-plus/raw/main/Final-Build/P4can-App-v1.3.1-zh-CN.apk)** ([Release Mirror](https://github.com/VictorHall6055/P4can-universal-noreboot-plus/releases/download/v3.35.3.12/P4can-App-v1.3.1-zh-CN.apk)) — Android 13+ predictive back navigation, WebView history back, double-back-to-exit confirmation (uninstall any older `1.2.1` signature build before installing).
- **Apple iOS / iPhone (`v1.3.1`, zh-CN)**: **[P4can-App-v1.3.1-zh-CN.ipa](https://github.com/VictorHall6055/P4can-universal-noreboot-plus/raw/main/Final-Build/P4can-App-v1.3.1-zh-CN.ipa)** ([Release Mirror](https://github.com/VictorHall6055/P4can-universal-noreboot-plus/releases/download/v3.35.3.12/P4can-App-v1.3.1-zh-CN.ipa)) — Native `arm64` iOS 15.0+ app with left-edge swipe back, top `‹ 连接` quick switcher, Keychain-protected profiles, OTA `.bin` upload, and chunked CAN log export to iOS Files (install via **Sideloadly / 爱思助手 i4Tools / AltStore / TrollStore**).
- **Android (`v1.3.0`, multi-mode)**: **[P4can-App-v1.3.0-multi-mode.apk](android-app/P4can-App-v1.3.0-multi-mode.apk)**.

Connection modes (`v1.3.1` Android & iOS):
- **Mode 1 — Default AP (`192.168.4.1`)**: Direct ESP32 Wi-Fi AP connection (on iPhone, automatically probes and opens the console when returning from iOS Wi-Fi Settings).
- **Mode 2 — Phone Hotspot Relay (No Wi-Fi Switch Needed)**: Keep your phone's Personal Hotspot enabled for ESP32 STA uplink; the app locates ESP32 automatically via **UDP `42100` broadcast** (`P4CAN_DISCOVER`) + fast hotspot subnet probing (including iPhone `bridge100` `172.20.10.0/28`) without disconnecting cellular data.
- **Mode 3 — Pseudo-Public AP IP (`100.100.1.1`)**: Direct HTTP access to `http://100.100.1.1/` or custom private IPv4 addresses without HTTPS certificate prompts.

### 6. Passenger Seat Adjustment / Seat Memory (Experimental, `seat_memory.h` / `seat_memory_pure.h`)
- Reads real-time passenger seat position feedback from the BODY CAN bus (`0x4E3`) and applies saved positions via the seat control template (`0x4F3`), with occupancy & seatbelt awareness, a dedicated task and HTTP API endpoints (`/api/seat/stats`, `/api/seat/config`, `/api/seat/action`); observe-only on Model YL.
- ⚠️ **Beta — still being tuned**: validate thoroughly on your own vehicle before relying on it.

---

## Core Inherited Features
- **TLSSC Anti-Reboot (`0x331`)**: Single-shot NVS frame caching, 60 s / 10 Hz / 600-frame replay window on power-up, bus recovery, and >15 s head-unit silence (`wakeRearms`), yielding immediately once vehicle `0x331` resumes.
- **Auto Blinker / NAG Suppression (Mode H & TSL9)**, **R79 Summon Timing Fix**, **SmartShift (Beta)**, **Battery Preheating (Beta)**, **Continuous AP**, **Service Mode**, **FSD Visualisation**, **S3XY BLE Button Integration**, and **PSRAM Packet Capture** (CSV export).

---

## Building & Flashing Firmware

> ⚠️ **32 MB ESP32-P4 REV3.X boards ONLY** (`app5M_fat24M_32MB`). Do **not** flash onto 16 MB boards, and do **not** mix up **C5** and **C6** builds (wrong companion firmware causes missing Wi-Fi).

### Build Targets (`Compile-P4-C5-C6.ps1`)
Requires **Arduino CLI** + **esp32 Arduino core `3.3.12`** (3.3.13 renamed TWAI HAL symbols and will not compile) + Python 3:

```powershell
cd P4can-universal-noreboot
powershell -NoProfile -ExecutionPolicy Bypass -File .\Compile-P4-C5-C6.ps1
```

Outputs to `Final-Build/`:
| Variant | Companion Radio | Language | OTA Update (`.bin`) | Full Flash Merged (`.merged.bin`) |
| --- | --- | --- | --- | --- |
| C5 中文版 | ESP32-C5 (5 GHz + Wi-Fi 6) | 简体中文 | `P4can-universal-noreboot.C5.zh-CN.OTA.REV3.X.bin` | `P4can-universal-noreboot.C5.zh-CN.FULLFLASH.REV3.X.merged.bin` |
| C5 English | ESP32-C5 (5 GHz + Wi-Fi 6) | English | `P4can-universal-noreboot.C5.en.OTA.REV3.X.bin` | `P4can-universal-noreboot.C5.en.FULLFLASH.REV3.X.merged.bin` |
| C6 中文版 | ESP32-C6 (2.4 GHz Wi-Fi 6) | 简体中文 | `P4can-universal-noreboot.C6.zh-CN.OTA.REV3.X.bin` | `P4can-universal-noreboot.C6.zh-CN.FULLFLASH.REV3.X.merged.bin` |
| C6 English | ESP32-C6 (2.4 GHz Wi-Fi 6) | English | `P4can-universal-noreboot.C6.en.OTA.REV3.X.bin` | `P4can-universal-noreboot.C6.en.FULLFLASH.REV3.X.merged.bin` |

Check [Final-Build/manifest.json](Final-Build/manifest.json) and GitHub **Releases** for prebuilt binaries and SHA-256 checksums.

---

## Acknowledgements / 致谢

Heartfelt thanks to the authors and contributors of the two source projects that made this build possible, as well as the original upstream authors:
- **[CARyanChan/P4can-universal-noreboot](https://github.com/CARyanChan/P4can-universal-noreboot)** — Core Anti-Reboot (`0x331`), clean modular UI, Wi-Fi Uplink & PSRAM Capture architecture, and stability baseline.
- **[i520e3e4/p4can-unlock-more](https://github.com/i520e3e4/p4can-unlock-more)** — Feature inspiration and CAN/TSL research for Horn-to-High-Beam linkage, Strobe, and Rear Fog Pilot interactions.
- Upstream lineage: **[06066060606060/P4can-universal-unlock](https://github.com/06066060606060/P4can-universal-unlock)**, **[baicyber/P4can-No-Reboot](https://github.com/baicyber/P4can-No-Reboot)**, and **[kl79613/P4Can-automatic-shifting](https://github.com/kl79613/P4Can-automatic-shifting)**.

---

## ⚠️ Risk Warning & Safety Disclaimer / 风险提示与免责声明

> [!CAUTION]
> 1. **Private / Closed-Course Testing Only**: Modifying or injecting CAN bus frames alters vehicle lighting, Autopilot/Summon prompts, and drivetrain/shift behaviors. **Never** test unverified configurations or strobe/high-beam/rear-fog features on public roads; always comply with local traffic regulations.
> 2. **Hardware & Flash Compatibility**: Flash **only** onto compatible **ESP32-P4 (REV3.X, 32 MB Flash)** boards and match the exact companion chip (**C5** vs **C6**). Flashing a 16 MB board or wrong GPIO wiring can brick the device or damage CAN transceivers. **Always disconnect vehicle power before changing CAN wiring or GPIO assignments.**
> 3. **No Warranty / No Affiliation**: Provided "AS IS" under **GPL-3.0-or-later** (see [LICENSE](LICENSE) and [THIRD_PARTY.md](THIRD_PARTY.md)). This project is **not** affiliated with or endorsed by Tesla, Inc. All risks related to vehicle safety, warranty, insurance, or regulatory compliance rest solely with the user.

---

## Support / 赞赏支持

If this open-source firmware helped your build, feel free to buy the maintainer a coffee! / 如果这个开源固件帮到了你，欢迎请作者喝杯咖啡：

<table align="center">
  <tr>
    <td align="center" width="300">
      <a href="https://buymeacoffee.com/victorhall6055" target="_blank">
        <img src="https://img.shields.io/badge/Buy%20Me%20A%20Coffee-Sponsor-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black" alt="Buy Me A Coffee" width="240" />
      </a>
      <br/><br/>
      <a href="https://buymeacoffee.com/victorhall6055">BUY ME A COFFEE</a>
    </td>
    <td align="center" width="300">
      <img src="https://github.com/VictorHall6055/P4can-universal-noreboot-plus/blob/main/docs/images/sponsor.jpg?raw=true" alt="Sponsor QR Code / 赞赏码" width="220" />
    </td>
  </tr>
</table>
