# 👻 Ghost Spotify DeskThing App — Setup Guide

## What You'll Need
- Spotify Car Thing running DeskThing firmware
- DeskThing Server (v0.11+) installed on your PC/Mac
- Spotify App installed in DeskThing

---

## STEP 1 — Flash Your Car Thing with DeskThing

If not already done:

1. Go to **https://terbium.app** — this is the official flashing tool
2. Connect your Car Thing via USB
3. Follow the on-screen instructions to flash DeskThing firmware
4. Once flashed, your Car Thing will show the DeskThing client

---

## STEP 2 — Install DeskThing Server on Your Computer

1. Go to **https://deskthing.app** → click Downloads
2. Download the installer for your OS:
   - **Windows**: `deskthing-win-0.11.17-setup.exe`
   - **Mac (Apple Silicon)**: `deskthing-mac-arm64-0.11.17-setup.dmg`
   - **Mac (Intel)**: `deskthing-mac-x64-0.11.17-setup.dmg`
   - **Linux**: `deskthing-linux-0.11.17-setup.AppImage`
3. Install and launch the DeskThing Server app

---

## STEP 3 — Connect Your Car Thing

1. Plug Car Thing into your computer via USB
2. Open DeskThing Server
3. It should auto-detect your device — you'll see it listed
4. Click **Connect**

---

## STEP 4 — Install the Spotify App in DeskThing

1. In DeskThing Server, go to the **App Store** tab
2. Search for **Spotify**
3. Click Install → it will prompt you to authorize with Spotify
4. Follow the Spotify OAuth flow (it opens a browser window)
5. Once authorized, Spotify data will start flowing to your device

---

## STEP 5 — Install the Ghost Spotify App

**Method A — Manual install (easiest):**

1. Create a folder called `ghost-spotify-thing` anywhere on your PC
2. Copy the `index.html` file from this package into that folder
3. In DeskThing Server → go to **Apps** tab → click **Add Custom App**
4. Browse to your `ghost-spotify-thing` folder
5. Select it and click **Install**

**Method B — If DeskThing asks for a zip:**

1. Put `index.html` inside a folder called `ghost-spotify-thing`
2. Zip the folder → `ghost-spotify-thing.zip`
3. In DeskThing Server → **Apps** → **Upload App** → select the zip

---

## STEP 6 — Set Ghost Spotify as the Active App

1. In DeskThing Server → **Display** tab
2. Set the active app to **Ghost Spotify**
3. Your Car Thing screen will now show the Ghost interface!

---

## STEP 7 — Start Listening & Leveling Up!

Once everything is connected:

- **Play music on Spotify** on your computer — it will appear on the Car Thing
- **Physical buttons** on the Car Thing control playback (skip, pause, etc.)
- The **dial** controls volume
- **XP is earned** automatically:
  - +10 XP when a new song starts
  - +1 XP every 30 seconds of listening
  - +5 XP when you skip a track

---

## Ghost Level System

| Level | XP Required | Title |
|-------|-------------|-------|
| 1 | 0 | Wandering Soul |
| 2 | 100 | Haunted |
| 3 | 250 | Poltergeist |
| 4 | 500 | Shadow |
| 5 | 900 | Specter |
| 6 | 1,500 | Banshee |
| 7 | 2,400 | Phantom |
| 8 | 3,700 | Wraith |
| 9 | 5,500 | Elder Ghost |
| 10 | 8,000 | VOID MASTER |

## Unlockable Ghost Spirits

| Ghost | XP Required |
|-------|-------------|
| 👻 Classic Boo | Starter |
| 💀 Spooky Skull | 500 XP |
| 🫧 Neon Wisp | 1,500 XP |
| 🦋 Phantom | 3,000 XP |
| 🔥 Inferno Spirit | 6,000 XP |
| ❄️ Frost Specter | 10,000 XP |

---

## Troubleshooting

**Car Thing not detected?**
- Try a different USB cable (data cable, not charge-only)
- Install ADB drivers on Windows: https://developer.android.com/tools/releases/platform-tools

**Spotify not showing track info?**
- Make sure Spotify is playing on the SAME computer as DeskThing Server
- Re-authorize the Spotify app in DeskThing

**Ghost app not appearing?**
- Check the DeskThing Server logs for errors
- Make sure your folder/zip name matches the app name

**Running in Demo Mode?**
- If no DeskThing server is detected, the app runs with demo tracks automatically
- This is normal when testing in a browser outside of DeskThing

---

## Navigation (on-screen)

| Button | Action |
|--------|--------|
| 🎵 NOW | Now Playing screen |
| 👻 STATS | Your ghost level & stats |
| ✨ SPIRITS | Ghost unlock collection |

Your XP and level are saved automatically between sessions.
