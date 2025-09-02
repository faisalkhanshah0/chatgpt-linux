# ChatGPT Linux

A minimal Electron desktop wrapper for **ChatGPT-LINUX** that runs the official web app in a clean, native window with persistent login and optional mic/camera access for voice.

> Not affiliated with OpenAI. Uses the official ChatGPT web UI.

---

## ✨ Features
- Native desktop window for ChatGPT
- Persistent login (separate app session)
- External links open in your default browser
- Optional mic/camera access (Linux Snap plugs)

---

## 📦 Installation

### Install via Snap (Recommended)
If your system supports Snap, you can install directly from the Snap Store:

[![Get it from the Snap Store](https://snapcraft.io/en/dark/install.svg)](https://snapcraft.io/chatgpt-linux)

```bash
sudo snap install chatgpt-linux
```

📹 Enabling Video Calls and Audio (Required Setup) To use video calls, voice calls, and microphone features in Teams, you need to manually enable camera and audio permissions after installation:

```bash
sudo snap connect chatgpt-linux:camera
sudo snap connect chatgpt-linux:audio-record
sudo snap connect chatgpt-linux:audio-playback
sudo snap connect chatgpt-linux:pulseaudio
```

Once installed, start the app from your system application menu or by running:

```bash
chatgpt-linux
```