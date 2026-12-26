# ADB GUI ToolBox

A lightweight Windows Forms GUI for **Android Debug Bridge (ADB)** built with **VB.NET (.NET Framework 4.8)**.

Designed to make managing Android devices, diagnosing issues, and removing unwanted adware apps fast and easy—without needing to memorize terminal commands.

![ADB GUI ToolBox Screenshot](adb_gui_screenshorts.png)

---

## Download

Get the latest binary release (`AdbGui.exe`) here:  
**[Download ADB GUI ToolBox v1.0](https://github.com/yu-video/ADB-GUI-ToolBox/releases/tag/v1.0)**

> **Note:** This repository provides **binary releases only**. Source code and Android SDK Platform-Tools are not included.

---

## Features

- **Device Info & Dashboard**
  - View device model, manufacturer, OS/SDK version, battery status & temperature, RAM/Storage usage bars, and Wi-Fi IP address.
  - Quick utilities: Toggle Show Touches, Open Developer Options, Take Screenshot, Record Screen, View Live Logcat, and Input Text.
  - **Drag & Drop APK Installer** for quick app sideloading.
  - Export full device properties (`getprop`) to a `.txt` file.

- **App Manager**
  - Filter installed packages by **All Apps**, **User Apps**, **System Apps**, or **Disabled Apps**.
  - **User Apps** are automatically sorted by **install date (newest first)** to help spot recently installed or suspicious adware apps quickly.
  - Real-time package name search.
  - Actions: Uninstall, Disable/Freeze, Enable, Clear Data, Force Stop, and Export APK.

- **Quick Actions & Reboot**
  - Reboot modes: System, Recovery, Bootloader (Fastboot), Safe Mode, EDL Mode (Qualcomm), and Shutdown.
  - Hardware key events: Power, Home, Back, Recent Apps, Volume +/-, Wake Up, and Lock/Sleep.
  - Display & utility controls: Keep Screen Awake (USB), Restore Default Sleep, Open Device Settings, and Clear Logcat Buffer.

- **Wireless ADB**
  - Enable TCP/IP mode on port `5555` over USB and connect/disconnect wirelessly.
  - Supports **Android 11+ Wireless Debugging Pairing** (IP:Port + 6-digit pairing code).

- **Terminal / Shell with Command Presets**
  - Run custom `adb` / `adb shell` commands directly inside the app or open an interactive Windows CMD window.
  - Built-in **Command Presets** list for quick diagnostics, including:
    - Find Active App (catch full-screen adware)
    - List Recent Installed Apps (New → Old)
    - List 3rd-Party Apps with APK Path
    - List Disabled Apps
    - Top 10 CPU/RAM Usage
    - Check Battery & Temperature Details
    - Check Active Device Admins
    - List System / Global / Secure Settings

---

## Requirements & Setup

1. **Operating System:** Windows with **.NET Framework 4.8** installed.
2. **Android SDK Platform-Tools:** Download the official Platform-Tools from Google's Android Developers website.
3. Extract the ZIP file and copy the following **3 required files** into the **same folder** as `AdbGui.exe`:
   - `adb.exe`
   - `AdbWinApi.dll`
   - `AdbWinUsbApi.dll`
4. On your Android device, enable **Developer Options** and turn on **USB Debugging**.
5. Connect your phone to your PC via USB, launch `AdbGui.exe`, and click **Refresh Devices**.
6. Approve the USB Debugging authorization prompt on your phone screen.

---

## Troubleshooting

- **`ADB Server: Missing adb.exe`:** Make sure `adb.exe`, `AdbWinApi.dll`, and `AdbWinUsbApi.dll` are placed in the exact same directory as `AdbGui.exe`.
- **`Device: Disconnected`:** Check your USB cable (ensure it supports data transfer), verify USB Debugging is enabled, and click **Refresh Devices**.

---

## Support the Developer

If you find this program useful and would like to support future updates, you can buy me a coffee at:

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/P0Z52BQEBZ)

Thank you for your support!
