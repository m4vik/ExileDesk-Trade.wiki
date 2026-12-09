# Installation and Updates

## Install

1. Open [Releases](https://github.com/m4vik/ExileDesk-Trade/releases) and download the newest `ExileDesk-Trade-Setup-<version>.exe`.
2. Run it. The build is not code-signed, so Windows shows **"Windows protected your PC"** the first time. Click **More info → Run anyway**.
3. The app starts when setup finishes and adds a Start menu and desktop shortcut.


### Portable version

Prefer not to install? Download `ExileDesk-Trade-<version>-win-x64.zip`, unzip it anywhere and run `ExileDeskTrade.exe`. The portable copy does **not** update itself — download a new zip for each version.

## Updates

The installed app checks this repository for new releases and updates itself:

- The version chip in the top bar is also the updater. Click it to check now.
- While an update downloads, the chip shows progress; when it is ready, click it to restart into the new version.


## Moving from Arbiter

If Arbiter was installed on this PC, ExileDesk Trade copies its profile (searches, folders, settings, holdings) on first launch. Arbiter itself is left untouched.

**Tip:** don't run Arbiter and ExileDesk Trade at the same time — both use a local market-data service with the same name, and the second one to start will stop the other's.

## What gets installed

| | |
|---|---|
| App | `ExileDeskTrade.exe` and a local market-data service (runs only while the app is open) |
| Your data | `%APPDATA%\ExileDesk Trade` — settings, searches, holdings, market history |
| Network | pathofexile.com (trade, login), poe2scout.com (public prices), github.com (updates) |

## Uninstall

Windows Settings → Apps → **ExileDesk Trade** → Uninstall. Your data folder stays, so a reinstall picks up where you left off; delete `%APPDATA%\ExileDesk Trade` to remove it too.
