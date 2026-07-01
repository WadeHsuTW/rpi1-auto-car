# rpi1-auto-car
Raspberry Pi 1 嵌入式驅動與自走車開發專案。基於 Raspberry Pi OS Lite (32-bit, Debian 11/12)，專注於 Kernel v6.x 現代驅動架構（Device Tree, gpiod, libcamera），全程採用無 GUI、SSH 遠端連線開發，最大化利用 512MB RAM 硬體資源。
# rpi1-auto-car 🏎️

[![Kernel Version](https://shields.io)](https://kernel.org)
[![Platform](https://shields.io)](https://raspberrypi.com)
[![OS](https://shields.io)](https://raspberrypi.comsoftware/operating-systems/)
[![License](https://shields.io)](LICENSE)

本專案專注於在資源極度受限的 **樹莓派一代 (Raspberry Pi 1, 512MB RAM)** 硬體平台上，進行基於 **Linux Kernel v6.x** 現代內核架構的嵌入式驅動與自走車控制系統開發。

---

## 🎯 專案亮點與設計哲學

### 1. 極致資源優化 (Lightweight Development)
* **無 GUI 架構**：採用 **Raspberry Pi OS Lite (32-bit)**，基於 Debian 11 (Bullseye) / Debian 12 (Bookworm)。
* **記憶體最佳化**：完全屏除圖形介面 (GUI) 資源消耗，為 512MB RAM 爭取最大作業空間。
* **正規開發模式**：全程採用 **SSH 遠端連線 (Headless Mode)** 進行部署、編譯與除錯，貼近業界正規嵌入式開發流程。

### 2. 現代 Linux 內核驅動開發 (Modern Kernel v6.x+)
捨棄 LDD3 (Linux Device Drivers 3rd Edition) 的老舊過時範例，本專案直接挑戰並實作現代核心子系統：
* **Device Tree (裝置樹)**：硬體與驅動解耦，動態配置硬體資源。
* **gpiod (GPIO 核心子系統)**：淘汰舊版 `/sys/class/gpio` 檔案系統，全面改用新版核心控制字元裝置。
* **libcamera 整合**：採用現代相機架構，取代過時的 V4L2 鏡頭控制。

---

## 🛠️ 開發環境

| 項目 | 規格 / 工具 |
| :--- | :--- |
| **硬體平台** | Raspberry Pi 1 Model B/B+ (512MB RAM) |
| **作業系統** | Raspberry Pi OS Lite (32-bit) |
| **內核版本** | Linux Kernel v6.1+ |
| **工具鏈** | arm-linux-gnueabihf-gcc (Cross Compilation / Native Compilation) |
| **開發工具** | Neovim / VS Code (Remote-SSH), Git, tmux |

---

## 📂 專案目錄結構

```text
rpi1-auto-car/
├── drivers/             # Linux 核心驅動程式 (Kernel Modules)
│   ├── motor/           # 馬達驅動 (Device Tree + PWM/gpiod)
│   └── sensor/          # 超音波/感測器驅動
├── app/                 # 上層自走車控制應用程式 (C/Python)
├── dts/                 # Device Tree Source (.dts) 檔案
├── README.md            # 專案說明文件
└── .gitignore           # Git 忽略規則 (專為內核編譯設計)
```

---

## 🚀 快速上手 (Quick Start)

### 1. 複製本專案
```bash
git clone https://github.com
cd rpi1-auto-car
```

### 2. 編譯核心模組範例 (以馬達驅動為例)
```bash
cd drivers/motor
make
# 載入核心模組
sudo insmod rpi1_motor.ko
```

---

## 📄 授權條款

本專案採用 [MIT License](LICENSE) 授權。
