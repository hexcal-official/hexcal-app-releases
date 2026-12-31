# Hexcal

Downloads and update files for **Hexcal**, the desktop app for Hexcal desk products.

Hexcal Studio is a desk platform that brings power, cable routing and light together in one piece. The Hexcal app connects your computer to Hexcal Studio, the Hexcal Elevate dual-motor standing desk and Hexcal RGB. Use it to set up and pair your devices, control Studio's light, assign Studio's keys to actions on your computer, show the state of your AI coding agents on the light, connect Hexcal Studio to Home Assistant, and keep Hexcal Studio and Hexcal RGB firmware up to date. The app is in English and Simplified Chinese. Product details: [hexcal.com](https://www.hexcal.com).

## Download

The current version is on the [Releases page](https://github.com/hexcal-official/hexcal-app-releases/releases).

| System | File |
|---|---|
| macOS (Apple silicon) | `Hexcal_<version>_aarch64.dmg` |
| Windows 10 / 11, x64 (beta) | `Hexcal_<version>_x64-setup.exe` |

Version 1.1.0:

- macOS: [Hexcal_1.1.0_aarch64.dmg](https://github.com/hexcal-official/hexcal-app-releases/releases/download/v1.1.0/Hexcal_1.1.0_aarch64.dmg)
- Windows (beta): [Hexcal_1.1.0_x64-setup.exe](https://github.com/hexcal-official/hexcal-app-releases/releases/download/v1.1.0/Hexcal_1.1.0_x64-setup.exe)
- Checksums: [SHA256SUMS](https://github.com/hexcal-official/hexcal-app-releases/releases/download/v1.1.0/SHA256SUMS)

The other files in a release (`.app.tar.gz`, `latest.json`) are used by the app's built-in updater. You don't need to download them.

## System requirements

- **macOS**: a Mac with Apple silicon (M1 or later), macOS 13.3 Ventura or later. Intel Macs are not supported.
- **Windows (beta)**: Windows 10 or 11, 64-bit (x64). The app uses the Microsoft Edge WebView2 runtime, which is built into Windows 11; on Windows 10 the installer downloads it if it is missing, so stay online while installing.

## Install on macOS

The Mac app is signed by Hexcal but has not been notarized by Apple yet, so macOS blocks it the first time you open it. You only need to do this once.

1. Open `Hexcal_1.1.0_aarch64.dmg` and drag **Hexcal** to **Applications**.
2. Open **Hexcal** from Applications. macOS shows an alert that it could not verify the app. Click **Done** (not Move to Trash).
3. Open **System Settings** > **Privacy & Security** and scroll down to **Security**. Next to the message that Hexcal was blocked, click **Open Anyway**. The button appears for about an hour after you try to open the app.
4. If asked, enter your login password (or use Touch ID). If the warning appears again, click **Open**.

After this, Hexcal opens normally. Updates installed from inside the app should not ask again. If macOS blocks the `.dmg` itself when you open it, use the same **Open Anyway** steps for the disk image.

These steps follow Apple's guide [Open a Mac app from an unknown developer](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac).

When you first use a feature that needs it, macOS asks for permission, or asks you to turn Hexcal on in **System Settings** > **Privacy & Security**:

| Permission | Used for |
|---|---|
| Bluetooth | Finding, setting up and connecting to your devices |
| Location | Showing the names of nearby Wi-Fi networks while you set up a device (macOS only shows Wi-Fi names to apps with this permission) |
| Screen Recording (called Screen & System Audio Recording on macOS 15 and later) | Screen follow for Hexcal RGB |
| Accessibility | Studio keys that send keystrokes or run actions on your computer |
| Automation (System Events) | Studio key actions that control other apps |
| Notifications | Telling you that a key you pressed has steps waiting for your confirmation |

## Install on Windows (beta)

The Windows installer is not code-signed yet, so Microsoft Defender SmartScreen may stop it.

1. Run `Hexcal_1.1.0_x64-setup.exe`.
2. If you see **Windows protected your PC**, click **More info**, check that the app name is `Hexcal_1.1.0_x64-setup.exe`, then click **Run anyway**.
3. Follow the installer. Hexcal installs for the current user. Windows asks for administrator approval to add a firewall rule for Hexcal that applies to **private** networks only; approve it so your devices can reach Hexcal over your network.
4. Windows may ask for Location access while you set up a device, so Hexcal can list nearby Wi-Fi networks.

## Verify your download

Each release has a `SHA256SUMS` file. Compare the checksum of the file you downloaded with the line for it in `SHA256SUMS`.

macOS (Terminal):

```sh
shasum -a 256 ~/Downloads/Hexcal_1.1.0_aarch64.dmg
```

Windows (PowerShell):

```powershell
Get-FileHash $env:USERPROFILE\Downloads\Hexcal_1.1.0_x64-setup.exe -Algorithm SHA256
```

The two values must match exactly (Windows prints the value in upper case; the letters are the same). If they don't, delete the file and download it again.

## Updates

- **App**: Hexcal checks for new versions itself and shows them in **Settings** > **Updates & diagnostics**; when an update is ready, click **Restart and update**. Every update is signed with Hexcal's update key, and the app refuses an update whose signature does not match. Coming from 1.0.1? Read the [1.0.2 release notes](https://github.com/hexcal-official/hexcal-app-releases/releases/tag/v1.0.2) first: settings are not carried over by themselves.
- **Device firmware**: firmware for Hexcal devices ships inside the app. When a device has an update, the app shows it for that device. New firmware no longer waits for an app update.

## Command line tool

[hexcal](https://github.com/hexcal-official/hexcal-cli-releases) is a separate download for working with your Hexcal devices from a terminal, scripts and AI coding agents. It needs Hexcal 1.0.2 or later.

## Known limitations

- **macOS**: Apple silicon only. The app is not notarized yet; see [Install on macOS](#install-on-macos).
- **Windows is a beta.** The installer is not code-signed. Some features may not yet work on Windows as they do on macOS.
- Older Hexcal Studio units need a one-time upgrade before the app can control them. The app shows what is needed when it finds one.
- On Windows, set your network to Private. On a network marked Public, Hexcal may not find your devices over Wi-Fi.
- Two devices of the same model have the same name in the Bluetooth setup list.

## Support

Product information and contact details are on [hexcal.com](https://www.hexcal.com).
