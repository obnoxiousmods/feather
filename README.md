# Feather Wallet - Trezor Safe 7 Edition

[![Release](https://img.shields.io/github/v/release/obnoxiousmods/feather?label=release)](https://github.com/obnoxiousmods/feather/releases/latest)
[![Trezor Safe 7](https://img.shields.io/badge/Trezor%20Safe%207-USB%20%2B%20Bluetooth-success)](#trezor-safe-7-support)
[![Fork of](https://img.shields.io/badge/fork%20of-feather--wallet%2Ffeather-blue)](https://github.com/feather-wallet/feather)

> ### ⚠️ This is an unofficial fork - not official Feather Wallet
> **Feather Wallet - Trezor Safe 7 Edition** is a fork of
> [feather-wallet/feather](https://github.com/feather-wallet/feather) that adds
> **Trezor Safe 7 support over USB and Bluetooth**, which upstream Feather does
> not have. It is not made, signed or supported by the Feather developers -
> please report problems [here](https://github.com/obnoxiousmods/feather/issues),
> not upstream.

### What this fork adds

| | Upstream Feather | This fork |
|---|---|---|
| Trezor Safe 7 over USB | ❌ detected but unusable | ✅ |
| Trezor Safe 7 over Bluetooth | ❌ | ✅ (Windows, Linux) |
| Trezor-Host Protocol v2 (encrypted channel, code-entry pairing) | ❌ | ✅ |
| On-screen, step-by-step device guidance | - | ✅ |
| Trezor One, Model T, Safe 3, Safe 5, Ledger | ✅ | ✅ unchanged |
| Everything else (wallet, Tor, nodes, plugins) | ✅ | ✅ tracks upstream |

The fork is regularly synced with upstream Feather (currently Monero
v0.18.5.4 and upstream's fixes through December 2026), and uses its own version
line (`1.3.3.7`), so it is never confused with an upstream release. Wallets and
settings are shared with upstream Feather; you can switch back and forth.

---

Feather is a free Monero desktop wallet for Linux, Tails, macOS and Windows. It is written in C++ with the Qt framework.

- **easy-to-use**, **small** and **fast** - Feather runs well on any modern hardware, including virtual machines and live operating systems.
- **beginner friendly**, but also caters to advanced Monero users by providing a [feature set](https://docs.featherwallet.org/guides/features) that is on par with the official CLI.
- ships with **sane defaults** that suit most users, but can also be configured for high or uncommon threat models.
- serves as a testing grounds for **experimental features** that may later be adopted in the reference wallets.

## Download

**Latest release: [v1.3.3.7](https://github.com/obnoxiousmods/feather/releases/latest)** - Windows, Linux (AppImage) and macOS (Apple Silicon and Intel).

* **[Install & setup guide](docs/INSTALL.md)** - per-OS install steps, connecting a Trezor Safe 7 over USB or Bluetooth, troubleshooting.
* **[Build guide](docs/BUILDING.md)** - building from source on Linux, Windows (cross-compiled) and macOS, and how releases are made.

This fork is **not** signed with upstream Feather's release key. For upstream Feather itself, see
[featherwallet.org](https://featherwallet.org/download/).

## Trezor Safe 7 support

Upstream Feather cannot talk to a Trezor Safe 7. This fork can, over **USB and
Bluetooth**.

In short:

| | Status |
|---|---|
| USB on Windows | Works, tested against a device |
| USB on Linux | Works, tested against a device |
| USB on macOS | Should work, but has not been built or tested there |
| Bluetooth on Windows | Works, tested against a device |
| Bluetooth on Linux | Works, tested against a device |
| Bluetooth on macOS | Written, not yet built or tested against a device |
| Older Trezors (One, Model T, Safe 3, Safe 5) | Unaffected, work exactly as before |

Nothing in the USB path is platform-specific — the protocol, the cryptography
and the framing are ordinary portable C++, and the only place the operating
system is consulted is where the pairing credential is stored. So USB is
expected to work everywhere. It simply has not been built or tried anywhere but
Windows and Linux, and that is a different claim.

### Why it needed changing

The Safe 7 (internal model `T3W1`) uses the same USB vendor/product id as the
Model T, Safe 3 and Safe 5, and Monero's device layer has no model whitelist, so
the device is *detected* by unmodified Feather. It just cannot be *talked to*.

Safe 7 firmware is built with the `thp` feature, which replaces the legacy
Codec v1 framing (`##` / `?##`) with the **Trezor-Host Protocol v2** — an
encrypted, authenticated channel built on the Noise `XX` pattern. That switch is
a compile-time either/or in the firmware, so a Safe 7 does not serve the legacy
codec at all, and Monero's device layer only implemented the legacy codec. There
was no fallback to fall back to.

### What was added

A complete THP v2 client in the Monero submodule
([obnoxiousmods/monero](https://github.com/obnoxiousmods/monero), branch
`v0.18.5.1-safe7`), under `src/device_trezor/trezor/`:

| File | Contents |
|------|----------|
| `thp_curve25519.{hpp,cpp}` | X25519 against an arbitrary base point, and the Elligator2 map. Neither OpenSSL nor libsodium exposes these in the form THP needs. |
| `thp_crypto.{hpp,cpp}` | Noise HKDF, AES-256-GCM with Noise nonces, and the CPace255 generator. |
| `thp_wire.{hpp,cpp}` | Transport layer: CRC-32, 64-byte packet segmentation, control bytes, alternating-bit sequencing. |
| `protocol_thp.{hpp,cpp}` | Channel allocation, the Noise handshake, CodeEntry pairing, credential issuance and storage, sessions, encrypted transport. |

`ProtocolV1` is untouched. Which protocol to use is decided by probing the
device on connect, so **Trezor One, Model T, Safe 3 and Safe 5 continue to work
exactly as before**.

### Bluetooth

The Safe 7 is the first Trezor with Bluetooth, and this fork supports it.

To use it, tick **"Connect over Bluetooth (Trezor Safe 7)"** on the hardware
device page when creating or restoring a wallet, and put the device into
Bluetooth pairing mode first.

Two things are worth knowing, because both look like faults when they are not:

* **The device is only findable while it is in pairing mode.** It stops
  advertising otherwise, so Feather cannot see it. Searching can take up to a
  minute, and Feather shows a dialog explaining what it is waiting for.
* **You will see two different codes.** The first appears on the Trezor and is
  Bluetooth's own pairing step — confirm it on the device. The second is the
  Trezor's pairing code described below, which Feather asks you to type in.
  Getting two codes is expected.

Bluetooth is used only to reach the device; everything above it — the protocol,
the pairing, the signing — is identical to USB.

### Pairing

The first time you connect a Safe 7, the device shows a **six-digit pairing
code** and Feather prompts you to type it in. This is not a formality: typing
the code back is what completes the CPace exchange and rules out a
man-in-the-middle on the connection. It cannot be confirmed on the device
alone the way a passphrase can.

After pairing, Feather stores the resulting credential and reconnects without
prompting. The credential lives outside your wallet file, since it belongs to
the (host, device) pair rather than to a wallet:

* Windows — `%APPDATA%\feather\trezor_thp_credentials.json`
* Linux/macOS — `$XDG_CONFIG_HOME/feather/trezor_thp_credentials.json` (or `~/.config/feather/...`)

Deleting that file simply means pairing again. It contains no wallet keys.

### Known limitations

* **Bluetooth is tested on Windows and Linux.** The macOS (CoreBluetooth)
  backend is written but has not yet been run against a device. USB works
  everywhere.
* **Reconnecting over Bluetooth may need pairing mode again.** Feather finds
  devices by listening for them, and a Trezor that is asleep is not
  advertising. Re-entering pairing mode also makes the device generate a new
  identity, which invalidates the previous Bluetooth pairing; Feather detects
  that and pairs again rather than failing.
* **The device sleeps sooner over Bluetooth than over USB.** On USB it is
  powered by the cable and never idles. On battery it does.
* **CodeEntry pairing only.** Production Safe 7 firmware enables no other
  method — `SkipPairing`, `QrCode` and `NFC` are gated behind debug builds
  upstream — so the other methods would be untestable and are not implemented.

### Checking a Bluetooth connection

If a Bluetooth connection is not working, this runs the same code the wallet
does and reports which step failed, without going through the wizard:

```
feather --test-ble
```

It scans, connects, pairs and performs a protocol round trip, printing each
stage as it reaches it.

### Building for Windows

Full instructions for every platform are in [docs/BUILDING.md](docs/BUILDING.md).

Cross-compiled from Linux (tested on Arch in WSL2) using the standard
`contrib/depends` route:

```bash
# host toolchain: base-devel cmake ninja git python protobuf mingw-w64-gcc
make -C contrib/depends HOST=x86_64-w64-mingw32 -j"$(nproc)"

cmake -B build \
  -DCMAKE_TOOLCHAIN_FILE=contrib/depends/x86_64-w64-mingw32/share/toolchain.cmake \
  -DARCH=x86-64 -DSTACK_TRACE=OFF
cmake --build build -j"$(nproc)"
```

> **Building under WSL:** run `make` with a sanitised `PATH`. WSL appends the
> Windows `PATH`, which contains directories with spaces and parentheses
> (`/mnt/c/Program Files (x86)/...`); `contrib/depends` interpolates `PATH`
> unquoted into a shell command, so Qt's configure step dies with a shell syntax
> error. Prefix the build with
> `env -i PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin HOME="$HOME"`.

### Tests

THP has unit test coverage in the Monero submodule
(`tests/unit_tests/trezor_thp.cpp`): X25519 and Elligator2 against RFC 7748 and
reference vectors, the Noise HKDF and AEAD construction including tag, nonce and
associated-data rejection, the CPace generator and exchange, CRC-32, message
encoding and reassembly with checksum rejection, the fixed handshake sequence
bits, and credential persistence.

Vectors are generated from the `trezorlib` reference implementation by
`contrib/thp/gen_vectors.py` rather than written by hand, so they can be
regenerated if the protocol changes.

## Resources

> **For this fork** (anything Trezor Safe 7 related, or problems with these builds), use
> [GitHub issues on obnoxiousmods/feather](https://github.com/obnoxiousmods/feather/issues).
> The links below are **upstream Feather's** - only use them for questions about Feather itself.

* [Official Site](https://featherwallet.org)
* [Documentation](https://docs.featherwallet.org)
* [Git Repository](https://github.com/feather-wallet/feather)
* [Matrix](https://matrix.to/#/#feather:monero.social)
* IRC: `#feather` on [OFTC](https://www.oftc.net/)
* Mail: dev@featherwallet.org

If you need help with your wallet, please contact us via Matrix or IRC.
If you don't have an IRC client, you can join the room via [webchat](https://webchat.oftc.net/?randomnick=1&channels=feather).
If you don’t receive a response immediately please idle in the room.

## Release Builds

To learn how to run a bootstrappable release build, see: [contrib/guix/README.md](https://github.com/feather-wallet/feather/blob/master/contrib/guix/README.md)

For release attestations, see the [feather-sigs](http://github.com/feather-wallet/feather-sigs) repo.

For release policy, see: [RELEASE.md](https://github.com/feather-wallet/feather/blob/master/RELEASE.md)

## Development

If you are looking to set up a development environment for Feather, see [HACKING.md](https://github.com/feather-wallet/feather/blob/master/HACKING.md).

It is highly recommended that you join our Matrix or IRC channel if you are hacking on Feather.
Idling in this channel is the best way to stay updated on best practices and new developments.

For information on how Feather is maintained, see: [MAINTENANCE.md](https://github.com/feather-wallet/feather/blob/master/MAINTENANCE.md)

To report a security vulnerability, see: [SECURITY.md](https://github.com/feather-wallet/feather/blob/master/SECURITY.md)

## License

Feather is free and open-source software, [licensed under BSD-3](https://raw.githubusercontent.com/feather-wallet/feather/master/LICENSE).

Copyright (c) 2020-2026, The Monero Project
