# Install

## Ready built programs

Every push to the repository builds the tools for these platforms:

`<version>` is the tools' version (year.month.patch, as shown by
`--version`). The archive and checksum file in an artifact carry the same
name.

| Artifact | Platform |
| :------- | :------- |
| `vscp-cli-<version>-linux-x86_64` | Linux x86_64 (Debian 12, Ubuntu 22.04 and newer) |
| `vscp-cli-<version>-linux-arm64` | Raspberry Pi OS 64-bit (bookworm) and other 64-bit ARM Linux |
| `vscp-cli-<version>-linux-armhf` | Raspberry Pi OS 32-bit (bookworm) |
| `vscp-cli-<version>-macos-arm64` | macOS on Apple silicon |
| `vscp-cli-<version>-windows-x64` | Windows 10/11 x64 |

Open the [Actions](https://github.com/grodansparadis/vscp-cli/actions) page,
pick a successful run of the platform's workflow (or click a build badge in
the README) and download the artifact at the bottom of the run page (GitHub
only serves artifacts to signed in users). Each artifact holds an archive (on
Linux also a Debian package) and a `SHA256SUMS-<artifact>` file to check it
with:

```bash
sha256sum -c SHA256SUMS-vscp-cli-*-linux-arm64
```

Or download the newest builds of all platforms at once with the
[download script](https://github.com/grodansparadis/vscp-cli/blob/main/scripts/download-artifacts.sh)
in the repository, which also checks the checksums. It needs the
[GitHub CLI](https://cli.github.com), signed in with `gh auth login`:

```bash
scripts/download-artifacts.sh                 # everything, into artifacts/
scripts/download-artifacts.sh linux windows   # only these platforms
scripts/download-artifacts.sh -b dev -o /tmp  # another branch and folder
```

### Install with apt

Released packages (`vscp-cli`) are served by the signed VSCP apt repository
[apt.vscp.org](https://apt.vscp.org), for Debian and Raspberry Pi OS (bookworm and trixie) and Ubuntu (jammy and noble).
Add the repository once:

```bash
curl -fsSL https://apt.vscp.org/vscp-archive-keyring.gpg \
  | sudo tee /usr/share/keyrings/vscp-archive-keyring.gpg >/dev/null
. /etc/os-release
echo "deb [signed-by=/usr/share/keyrings/vscp-archive-keyring.gpg] https://apt.vscp.org/ $VERSION_CODENAME main" \
  | sudo tee /etc/apt/sources.list.d/vscp.list
sudo apt update
```

then install with

```bash
sudo apt install vscp-cli
```

and `sudo apt upgrade` brings new releases. Not every release is built for
every distribution and architecture: if apt does not find the package or the
newest version, take it from the
[releases page](https://github.com/grodansparadis/vscp-cli/releases). See the
[VSCP apt repository](https://github.com/grodansparadis/vscp/wiki/VSCP-apt-repository) wiki page for more.

### Linux and Raspberry Pi

The artifact also holds a Debian package, `vscp-cli_<version>_<arch>.deb`.
It pulls in the libraries it needs and can be removed again with
`sudo apt remove vscp-cli`:

```bash
sudo apt install ./vscp-cli_*_arm64.deb
vscp-send --version
```

The package installs a man page for every tool and an overview page,
`vscp-cli(1)`:

```bash
man vscp-cli     # all tools and the options they share
man vscp-send    # one tool
```

The archive holds the files as installed below `/usr` (`usr/bin/vscp-*`,
the man pages in `usr/share/man/man1`, the examples and the documentation). Install the libraries and unpack it:

```bash
sudo apt install libmosquitto1 libexpat1 libcurl4 libssl3
sudo tar -xzf vscp-cli-*-linux-arm64.tar.gz -C /
vscp-send --version
```

Or unpack it anywhere and run the programs from `usr/bin` there.

### macOS

The tools use OpenSSL, libmosquitto and expat from Homebrew:

```bash
brew install mosquitto openssl@3 expat
mkdir -p ~/vscp-cli && tar -xzf vscp-cli-*-macos-arm64.tar.gz -C ~/vscp-cli
xattr -dr com.apple.quarantine ~/vscp-cli
export PATH="$HOME/vscp-cli/bin:$PATH"
```

The programs are not signed; the `xattr` command keeps macOS from refusing
to start them.

### Windows

Unpack the zip file, for example to `C:\Program Files\vscp-cli`. The `bin`
folder holds the programs and the DLLs they need (OpenSSL, libmosquitto,
expat, curl, pthreads). Add it to `PATH` or start the programs from there:

```bat
cd "C:\Program Files\vscp-cli\bin"
vscp-dump -i udp
```

The `socketcan` interface is Linux only. On Windows and macOS use `canal`
with a CANAL driver for CAN hardware.

## Building from source

The VSCP library and the header only libraries (nlohmann/json, spdlog,
Mustache, maddy) are fetched by CMake at pinned commits. CMake 3.16 or later
and a C++17 compiler are needed, plus OpenSSL, libmosquitto, expat and curl.

### Linux / Raspberry Pi

```bash
sudo apt install build-essential cmake git pandoc libmosquitto-dev libexpat1-dev libssl-dev libcurl4-openssl-dev
git clone https://github.com/grodansparadis/vscp-cli.git
cd vscp-cli
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
ctest --test-dir build --output-on-failure
sudo cmake --install build
```

The man pages (`man/*.1.md`) are converted with
[pandoc](https://pandoc.org) and installed in `share/man/man1`. Without
pandoc they are left out with a warning; `-DBUILD_MAN_PAGES=OFF` turns them
off.

### Packages

`cpack` in the build folder makes a Debian package and a `.tar.gz` archive
on Linux, and only the archive on other systems. Configure with
`-DCMAKE_INSTALL_PREFIX=/usr` so the archive has the same layout as the
package. The package's library dependencies are detected automatically when
`dpkg-shlibdeps` (from `dpkg-dev`) and `file` are installed:

```bash
sudo apt install dpkg-dev file
cd build
cpack                 # vscp-cli_<version>_<arch>.deb and vscp-cli-<version>-linux-<cpu>.tar.gz
cpack -G DEB          # only the Debian package
sudo apt install ./vscp-cli_*.deb
```

### macOS

```bash
xcode-select --install
brew install cmake ninja mosquitto openssl@3 expat
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DOPENSSL_ROOT_DIR=$(brew --prefix openssl@3)
cmake --build build --parallel
cmake --install build --prefix ~/vscp-cli
```

### Windows

Install Visual Studio 2022 (*Desktop development with C++*) and
[vcpkg](https://vcpkg.io). From a *x64 Native Tools Command Prompt*:

```bat
vcpkg install curl dlfcn-win32 expat mosquitto openssl pthreads --triplet x64-windows
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release ^
  -DCMAKE_TOOLCHAIN_FILE=C:\vcpkg\scripts\buildsystems\vcpkg.cmake ^
  -DVCPKG_TARGET_TRIPLET=x64-windows
cmake --build build --parallel
cmake --install build --prefix C:\vscp-cli
copy C:\vcpkg\installed\x64-windows\bin\*.dll C:\vscp-cli\bin
```

### Using a local VSCP checkout

```bash
cmake -S . -B build -DFETCHCONTENT_SOURCE_DIR_VSCP=../vscp
```
---

[filename](./bottom_copyright.md ':include')