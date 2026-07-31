# 🟢 NVIDIA Broadcast - Icon Pack for Ulanzi Studio

<p align="center">
  <img src="NVIDIA Broadcast Icon Pack.jpeg" alt="NVIDIA Broadcast Banner" width="100%">
</p>

![Ulanzi Studio](https://img.shields.io/badge/Ulanzi%20Studio-Compatible-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS-lightgrey?style=for-the-badge)

A state-aware icon pack (`.png`) designed for **Ulanzi Studio** and **Ulanzi Deck** users.

Track NVIDIA Broadcast's recording, streaming, replay and broadcast states directly from your deck — three-frame on/off sets for a clear visual read of what's currently active.

---

## ✨ Features

- 🎨 **High Quality & Optimized**
  - Crisp PNG icons tailored for Ulanzi Deck displays.

- 🟢 **NVIDIA Broadcast-Accurate Design**
  - Icons that mirror NVIDIA Broadcast's own recording, streaming and replay indicators.

- 🔄 **On/Off State Pairs**
  - Every control ships with matching `_on` / `_off` sets (including 3-frame variants), so you can build clear visual feedback on your deck.

- ⚡ **Automated Installers**
  - One-click installation for:
    - **Windows** (`.bat`)
    - **macOS** (`.command`)

- 📁 **Organized Structure**
  - Automatically installs into a dedicated `NVIDIA_Broadcast` folder inside your Ulanzi Studio icon library.

---

## 📁 Repository Structure

```text
NVIDIA Broadcast Icon Pack/                    (repo root)
├── NVIDIA Broadcast Icon Pack/                # Icons + manifest
│   ├── Soft_Home-028-NVIDIA_broadcast_on_ulanzi.png
│   ├── Soft_Home-028-NVIDIA_recording_on1_ulanzi.png
│   ├── ...                                    # 23 icons total
│   └── manifest.json
├── NVIDIA Broadcast Icon Pack.jpeg
├── instalar_icones_ulanzi.bat
├── instalar_icones_ulanzi.command
└── README.md
```

> ⚠️ The **README, banner and installer scripts must stay at the repo root**, outside the `NVIDIA Broadcast Icon Pack/` folder. Only the icons and `manifest.json` belong inside it — that's the exact folder the installers copy from and the one Ulanzi Studio expects to import.

---

# 🚀 Installation

## 🖥️ Windows

1. Download or clone this repository.
2. Double-click **`instalar_icones_ulanzi.bat`** (at the repo root, next to the `NVIDIA Broadcast Icon Pack` folder).
3. Restart **Ulanzi Studio**.
4. Your icons will be available under:

```
Icons → NVIDIA_Broadcast
```

---

## 🍎 macOS

1. Download or clone this repository.
2. Open **Terminal** and make the installer executable (if needed):

```bash
chmod +x instalar_icones_ulanzi.command
```

3. Double-click **`instalar_icones_ulanzi.command`** (at the repo root, next to the `NVIDIA Broadcast Icon Pack` folder).
4. Restart **Ulanzi Studio**.
5. Your icons will be available under:

```
Icons → NVIDIA_Broadcast
```

---

# 🔧 Manual Installation

If you prefer to install the icons manually:

### Windows

```text
%APPDATA%\Ulanzi\UlanziDeck\Icons\NVIDIA_Broadcast
```

### macOS

```text
~/Library/Application Support/Ulanzi/UlanziDeck/Icons/NVIDIA_Broadcast
```

Copy everything from the inner `NVIDIA Broadcast Icon Pack/` folder (all `.png` files + `manifest.json`) into the destination folder above.

---

# 🎛️ Icon List

**23 icons**, grouped by function:

| Group | Icons |
|---|---|
| **Broadcast** | broadcast_on, broadcast_off |
| **Recording** | recording_on1 / on2 / on3, recording_off1 / off2 / off3 |
| **Replay** | replay_on1 / on2 / on3, replay_off1 / off2 / off3 |
| **Streaming** | stream_on1 / on2 / on3, stream_off1 / off2 / off3 |
| **App Launchers** | Soft_Home-012-SOFTWARE_nvidia, nvidia-broadcast, nvidia-geforce-now (app shortcut icons) |

---

# 💬 Community & Support

Found a bug or have an icon request?

- Open a GitHub **Issue**
- Share your setup with the Ulanzi community

---

# 📄 License

This project is released under the **MIT License**.

Feel free to use, modify, expand, and share it.

---

# ⭐ Support the Project

If you enjoy this icon pack, consider giving this repository a **⭐ Star** on GitHub.

It helps other Ulanzi users discover the project and supports future updates.
