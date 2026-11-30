# AdrenoSW-by-Omar network switcher toggle
# 5G Network Switcher

A lightweight, root-based 5G network mode toggle for Android. Easily force and switch between **5G (NR)**, **4G (LTE)**, and **3G (WCDMA)** preferred network modes without digging through hidden engineering menus (`*#*#4636#*#*`).

---

## ✨ Features

* **Quick Mode Switching:** Seamlessly toggle preferred cellular network types on the fly.
* **Force 5G or 4G:** Lock your connection to **NR Only** (5G Standalone/Non-Standalone depending on carrier) or **LTE Only** to prevent unwanted fallback in weak signal areas.
* **Systemless & Lightweight:** Works cleanly without modifying system partitions directly.
* **Broad Root Compatibility:** Supports **Magisk**, **KernelSU / KernelSU-Next**, and **APatch**.

---

## 📡 Supported Network Modes

| Mode | Description | Best Use Case |
| :--- | :--- | :--- |
| **`LTE/NR`** | 4G LTE + 5G NR Auto | Standard daily usage with automatic 5G/4G switching. |
| **`LTE Only`** | Forces 4G LTE only | Saving battery or avoiding unstable 5G signals. |
| **`NR Only`** | Forces 5G NR only | Locking onto 5G networks for maximum data speeds. |
| **`LTE/NR/WCDMA`** | 5G + 4G + 3G Auto | Fallback support in areas with legacy 3G coverage. |

---

## 📋 Requirements

* Android device with **5G (NR)** hardware and carrier support.
* Root access via **Magisk**, **KernelSU**, or **APatch**.
* Supports Android ~12-17.
---

## 📥 Installation

1. Download the latest module `.zip` from the [Releases](https://github.com) page.
2. Open your root manager app (**Magisk**, **KernelSU**, or **APatch**).
3. Go to the **Modules** tab and tap **Install from storage**.
4. Select the downloaded `.zip` file and wait for the installation to finish.
5. **Reboot** your device to apply the changes.

---

## 🚀 Usage

> *(Customize this section based on how your module is triggered—for example, Quick Settings tile, WebUI, or terminal command)*

* **Via Quick Settings Tile / App:** Open your Quick Settings panel, add the **5G Switch** tile, and tap to cycle through network modes.
* **Via KernelSU / APatch WebUI:** Open your root manager, tap **Open / WebUI** next to the module, and select your preferred network mode.
* **Via Terminal / Termux:**
  ```bash
  su -c [code will be shared]
  ```

---

## ⚠️ Disclaimer

* **VoLTE / Calls:** Forcing `NR Only` or `LTE Only` may prevent incoming or outgoing voice calls if your carrier does not support **VoNR** (Voice over 5G) or **VoLTE** in your area. Switch back to `LTE/NR` or `LTE/NR/WCDMA` if you experience call drops.
* Use at your own risk. Always keep a backup before flashing root modules.

---

## 📄 License
* This project is completely developed from scratch by omarwanii (any bugs reported shall be fixed accordingly).
* This project is open-source and available under the [MIT License](LICENSE).
