# Installing Feather (Trezor Safe 7 fork)

This is a fork of [Feather Wallet](https://featherwallet.org) that adds
**Trezor Safe 7** support over USB and Bluetooth. Everything else works exactly
like upstream Feather, so upstream's [documentation](https://docs.featherwallet.org)
applies to the wallet itself.

Download the file for your system from the
[**Releases page**](https://github.com/obnoxiousmods/feather/releases/latest):

| System | File | Notes |
|---|---|---|
| Windows 10/11 (64-bit) | `feather-safe7-<version>-windows-x64.exe` | Portable, no installer |
| Linux (x86_64) | `feather-safe7-<version>-linux-x86_64.AppImage` | Built on Ubuntu 24.04; needs a 2024-or-newer distro (glibc 2.39+). No webcam QR scanner* |
| macOS, Apple Silicon (M1+) | `feather-safe7-<version>-macos-arm64.zip` | Not notarized - see below. No webcam QR scanner* |
| macOS, Intel | `feather-safe7-<version>-macos-x86_64.zip` | Not notarized - see below. No webcam QR scanner* |

\* The webcam QR-code scanner needs Qt 6.5+, which the Linux build platform
doesn't ship, so it is left out of the Linux and macOS downloads. Everything
else works, including all Trezor features. Build from source
([BUILDING.md](BUILDING.md)) if you need the scanner.

Each release lists SHA-256 checksums. Check the file you downloaded against
them before running it:

* Windows (PowerShell): `Get-FileHash .\feather-safe7-*.exe`
* Linux: `sha256sum feather-safe7-*.AppImage`
* macOS: `shasum -a 256 feather-safe7-*.zip`

> **This fork is not signed with upstream Feather's release key.** It is built
> from the public source in this repository. If you need reproducible,
> GPG-verified builds, build it yourself - see [BUILDING.md](BUILDING.md).

> **Upgrading from upstream Feather:** your wallets, settings and address book
> are shared - nothing needs migrating. The fork turns off upstream's built-in
> updater so it never "updates" you to a build without Safe 7 support.

---

## Windows

1. Download `feather-safe7-<version>-windows-x64.exe`.
2. Move it somewhere permanent, e.g. your Desktop or `C:\Users\<you>\Apps\`.
3. Double-click it.
   - If **"Windows protected your PC"** appears, click **More info → Run anyway**.
     This happens because the build is not code-signed.
4. **Nothing else to install.** You do not need Trezor Bridge or Trezor Suite
   for Feather to talk to the device; plugging in USB or using Bluetooth is enough.

**Bluetooth:** make sure Bluetooth is on (Settings → Bluetooth & devices). You
do **not** need to pair the Trezor in Windows Settings first - Feather does it.

**Where things are stored**

| What | Path |
|---|---|
| Settings and log | `%APPDATA%\FeatherWallet\` |
| Trezor pairing credential | `%APPDATA%\feather\trezor_thp_credentials.json` |
| Wallets (default) | `Documents\Monero\wallets\` |

---

## Linux

1. Download `feather-safe7-<version>-linux-x86_64.AppImage`.
2. Make it executable and run it:
   ```bash
   chmod +x feather-safe7-*-linux-x86_64.AppImage
   ./feather-safe7-*-linux-x86_64.AppImage
   ```
   If it complains about FUSE, install it (`sudo apt install libfuse2t64` on
   Ubuntu/Debian, `sudo pacman -S fuse2` on Arch, `sudo dnf install fuse-libs`
   on Fedora) or run it with `--appimage-extract-and-run`.

### USB access (required once)

Linux only lets root talk to USB devices unless a udev rule says otherwise.
Install Trezor's rules:

```bash
sudo curl -fsSL https://data.trezor.io/udev/51-trezor.rules -o /etc/udev/rules.d/51-trezor.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
```

Then unplug and replug the Trezor. If you prefer not to download the file, this
minimal rule covers the Safe 7, Safe 5, Safe 3 and Model T:

```
SUBSYSTEM=="usb", ATTR{idVendor}=="1209", ATTR{idProduct}=="53c1", MODE="0660", GROUP="plugdev", TAG+="uaccess"
SUBSYSTEM=="usb", ATTR{idVendor}=="1209", ATTR{idProduct}=="53c0", MODE="0660", GROUP="plugdev", TAG+="uaccess"
```

### Bluetooth

Feather talks to BlueZ, the standard Linux Bluetooth stack, over D-Bus.

```bash
sudo systemctl enable --now bluetooth
bluetoothctl power on
```

You do not need to pair the Trezor with `bluetoothctl` first - Feather does it.

**Where things are stored**

| What | Path |
|---|---|
| Settings and log | `~/.config/feather/` |
| Trezor pairing credential | `~/.config/feather/trezor_thp_credentials.json` |
| Wallets (default) | `~/Monero/wallets/` |

---

## macOS

> **Status:** USB is expected to work. The Bluetooth (CoreBluetooth) backend
> has not yet been tested against a real device - please report how it goes.

1. Download the zip for your Mac: `arm64` for Apple Silicon (M1 and later),
   `x86_64` for Intel. (Apple menu → About This Mac shows which you have.)
2. Double-click the zip to extract **Feather.app** and drag it into
   **Applications**.
3. The app is not notarized by Apple, so the first launch is blocked:
   - **Right-click** (or Control-click) Feather.app → **Open** → **Open**, or
   - open it once, then go to **System Settings → Privacy & Security** and click
     **Open Anyway**, or
   - from Terminal: `xattr -dr com.apple.quarantine /Applications/Feather.app`
4. When asked to allow Bluetooth access, click **Allow** (needed only for
   Bluetooth; USB works without it).

**Where things are stored**

| What | Path |
|---|---|
| Settings and log | `~/Library/Application Support/FeatherWallet/` |
| Trezor pairing credential | `~/.config/feather/trezor_thp_credentials.json` |
| Wallets (default) | `~/Monero/wallets/` |

---

## Setting up your Trezor Safe 7

Feather shows what it is doing and what you need to do at every step. This is
the same sequence written down.

### Over USB

1. Plug in the Trezor and unlock it.
2. In Feather: **Create or restore a wallet → Restore from hardware wallet**
   (or open an existing hardware wallet).
3. **First time only:** the Trezor shows a **6-digit code**. Type it into
   Feather. This pairs Feather with your Trezor; you will not be asked again on
   this computer.
4. Choose whether to enter your **passphrase** on the Trezor (recommended) or
   in Feather. If you do not use a passphrase, leave it empty.
5. If the Trezor asks whether to **allow Feather to connect** or to **export the
   view key**, confirm on the device.

### Over Bluetooth

1. Turn the Trezor on and unlock it. Turn on Bluetooth in its settings.
2. **First time, or after "Forget all devices" on the Trezor:** put the Trezor
   into **Bluetooth pairing mode** (in its Bluetooth settings). It can only be
   found by a new computer while it is in pairing mode.
3. In Feather, tick **"Connect over Bluetooth (Trezor Safe 7)"** on the hardware
   device page, or open an existing Bluetooth wallet.
4. **Bluetooth pairing - step 1 of 2:** the Trezor shows a 6-digit code and
   Feather shows the same code. If they match, **confirm it on the Trezor**.
5. If the Trezor then shows a "paired" / "done" / "continue" screen, tap
   through to its **home screen**.
6. **Feather pairing - step 2 of 2 (first time only):** the Trezor shows a
   *different* 6-digit code. **Type it into Feather.**
7. Passphrase and "allow Feather" prompts work exactly as over USB.

Getting **two different codes** the first time is expected: the first is
Bluetooth's own pairing, the second is the Trezor's secure pairing with Feather.

---

## Troubleshooting

**Feather can't find the Trezor over Bluetooth**
- Wake and unlock it, keep it close, check Bluetooth is on in its settings.
- If you chose *Forget all devices* on the Trezor, or it has never been paired
  with this computer, put it into Bluetooth pairing mode.
- Windows: if it still fails, remove "Trezor Safe 7" under
  Settings → Bluetooth & devices → Devices, then try again in pairing mode.
  (Feather normally detects a stale pairing and removes it for you.)

**"The Trezor is not answering"**
- Tap through any screen left on the Trezor until you are on its home screen.
- Make sure no other app is connected to it (Trezor Suite on your phone or PC).
- Restart the Trezor (power off and on), then try again.

**Stuck at the passphrase / "opening wallet" step**
- Look at the Trezor: it may be asking for the passphrase or to allow Feather.

**Pairing again from scratch**
- Delete the pairing credential file listed for your system above, and (for
  Bluetooth) remove the Trezor from your system's Bluetooth devices. Feather
  will pair again on the next connection. The file contains no wallet keys.

**Getting a log to report a problem**
1. Close Feather.
2. Open `settings.json` in the settings folder listed for your system, and set
   `"disableLogging": false`.
3. Reproduce the problem; the log is `libwallet.log` in the same folder.
   Lines starting with `Trezor status:` show each step Feather reached.

**Check a Bluetooth connection without opening a wallet**

```
feather --test-ble=45
```

This scans, connects, pairs and does a protocol round trip, printing each stage.
