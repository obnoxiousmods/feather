# Building Feather (Trezor Safe 7 fork)

Clone with submodules - the Safe 7 support lives in the `monero` submodule
([obnoxiousmods/monero](https://github.com/obnoxiousmods/monero), branch
`v0.18.5.1-safe7`):

```bash
git clone --recursive -b safe7-support https://github.com/obnoxiousmods/feather.git
cd feather
# already cloned without --recursive?
git submodule update --init --recursive
```

The binary ends up in `build/bin/` (`feather`, or `feather.exe` on Windows).

| Target | How | Verified |
|---|---|---|
| Windows x64 | Cross-compiled from Linux/WSL with `contrib/depends` | Yes - release binaries are built this way |
| Linux x86_64 | Native, system libraries | Yes - CI (Ubuntu 24.04, Arch) and release AppImage |
| macOS arm64 / x86_64 | Native, Homebrew libraries | Built by the release workflow |
| Reproducible (any) | Guix, `contrib/guix` | Upstream process; not yet run for this fork |

Useful CMake options:

| Option | Default | Meaning |
|---|---|---|
| `WITH_SCANNER` | `ON` | QR-code scanner (needs Qt Multimedia + ZXing) |
| `USE_DEVICE_TREZOR` | `ON` | Trezor support - leave on |
| `CHECK_UPDATES` | `OFF` | Forced off in this fork (upstream's updater would replace it) |
| `CMAKE_BUILD_TYPE` | - | Use `Release` for builds you will use |

---

## Linux (native)

### Ubuntu / Debian (24.04 or newer)

```bash
sudo apt install git cmake build-essential ccache libssl-dev libunbound-dev libboost-all-dev \
  libqrencode-dev qt6-base-dev qt6-svg-dev qt6-websockets-dev qt6-multimedia-dev \
  qt6-wayland-dev libzip-dev libsodium-dev libgcrypt20-dev libx11-xcb-dev \
  protobuf-compiler libprotobuf-dev libhidapi-dev libzxing-dev libusb-dev libusb-1.0-0-dev
```

### Arch Linux

```bash
sudo pacman -S --needed git cmake base-devel unbound boost qrencode qt6-base qt6-svg \
  qt6-websockets qt6-wayland qt6-multimedia libzip hidapi protobuf zxing-cpp libsodium libgcrypt
```

### Fedora

```bash
sudo dnf install git cmake gcc-c++ ccache openssl-devel unbound-devel boost-devel \
  qrencode-devel qt6-qtbase-devel qt6-qtsvg-devel qt6-qtwebsockets-devel qt6-qtmultimedia-devel \
  qt6-qtwayland-devel libzip-devel libsodium-devel libgcrypt-devel protobuf-devel \
  protobuf-compiler hidapi-devel zxing-cpp-devel libusb1-devel
```

### Build

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
./build/bin/feather
```

Bluetooth support on Linux uses BlueZ over QtDBus; it is enabled automatically
when Qt DBus is found (CMake prints `Trezor: Bluetooth Low Energy enabled`).
For USB access, install the udev rules described in [INSTALL.md](INSTALL.md#usb-access-required-once).

---

## Windows (cross-compiled from Linux or WSL2)

This is how the release `.exe` is built. It produces a single self-contained
binary. Tested on Arch Linux in WSL2.

### 1. Host tools

Arch:

```bash
sudo pacman -S --needed base-devel cmake ninja git python protobuf mingw-w64-gcc
```

Debian/Ubuntu:

```bash
sudo apt install build-essential cmake ninja-build git python3 protobuf-compiler \
  g++-mingw-w64-x86-64-posix gcc-mingw-w64-x86-64-posix
```

### 2. Build the dependencies (one time, slow)

`contrib/depends` builds Qt, Boost, OpenSSL and the rest from source for the
Windows target. Expect an hour or more the first time.

```bash
env -i PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin HOME="$HOME" \
  make -C contrib/depends HOST=x86_64-w64-mingw32 -j"$(nproc)"
```

> **Why the `env -i PATH=...`:** under WSL the Windows `PATH` is appended to
> Linux's, and it contains spaces and parentheses (`/mnt/c/Program Files (x86)/...`).
> `contrib/depends` interpolates `PATH` unquoted into shell commands, so Qt's
> configure step fails with a shell syntax error. A clean `PATH` avoids it. It
> also stops depends from picking up unrelated host libraries.

### 3. Build Feather

```bash
env -i PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin HOME="$HOME" \
  cmake -S . -B build-win \
    -DCMAKE_TOOLCHAIN_FILE=contrib/depends/x86_64-w64-mingw32/share/toolchain.cmake \
    -DCMAKE_BUILD_TYPE=Release -DARCH=x86-64 -DSTACK_TRACE=OFF
env -i PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin HOME="$HOME" \
  cmake --build build-win -j"$(nproc)" --target feather
```

The result is `build-win/bin/feather.exe`. From WSL you can copy it straight to
Windows, e.g. `cp build-win/bin/feather.exe /mnt/c/Users/<you>/Desktop/`.

> Do not pipe the build into `| tail` or append `; echo $?` when checking for
> success - both hide the real exit status.

---

## macOS (native)

Requires Xcode Command Line Tools (`xcode-select --install`) and
[Homebrew](https://brew.sh).

```bash
brew install cmake pkgconf qt boost openssl@3 unbound libsodium hidapi protobuf \
  zxing-cpp qrencode libzip libusb libgcrypt

cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DWITH_SCANNER=OFF \
  -DCMAKE_PREFIX_PATH="$(brew --prefix qt);$(brew --prefix openssl@3)" \
  -DOPENSSL_ROOT_DIR="$(brew --prefix openssl@3)"
cmake --build build -j"$(sysctl -n hw.ncpu)"
```

To make a self-contained app you can copy to other Macs, run
`$(brew --prefix qt)/bin/macdeployqt` on the `.app`, then ad-hoc sign it with
`codesign --force --deep --sign - Feather.app`. The release workflow
(`.github/workflows/release.yml`) does exactly this, and also adds the
`NSBluetoothAlwaysUsageDescription` key macOS requires before an app may use
Bluetooth.

---

## Reproducible builds (Guix)

Upstream Feather's bootstrappable release process lives in
[`contrib/guix`](../contrib/guix/README.md) and works the same way here. It has
not yet been run for this fork's releases, which are built as described above.

---

## Making a release

1. Bump `VERSION` in the top-level `CMakeLists.txt`.
2. Build the Windows binary as above.
3. Commit, then tag and push - the tag triggers `.github/workflows/release.yml`,
   which builds the Linux AppImage and both macOS zips and attaches them to the
   GitHub release:
   ```bash
   git tag -a v1.3.3.7 -m "v1.3.3.7"
   git push origin safe7-support v1.3.3.7
   ```
4. Upload the Windows binary to the same release:
   ```bash
   cp build-win/bin/feather.exe feather-safe7-v1.3.3.7-windows-x64.exe
   gh release upload v1.3.3.7 feather-safe7-v1.3.3.7-windows-x64.exe
   ```

Remember to push the `monero` submodule branch before the feather commit that
points at it, or the submodule checkout fails for everyone else.

---

## Tests

THP has unit tests in the monero submodule (`tests/unit_tests/trezor_thp.cpp`),
with vectors generated from the `trezorlib` reference implementation by
`contrib/thp/gen_vectors.py`.
