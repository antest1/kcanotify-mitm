# kcanotify mitm addon

A [kcanotify](https://github.com/antest1/kcanotify) addon which uses [mitmproxy](https://mitmproxy.org) to decrypt the TLS/SSL connections and show the decrypted data in the app.

The project is a fork of [PCAPdroid-mitm](https://github.com/emanuele-f/PCAPdroid-mitm) by [Emanuele Faranda](https://github.com/emanuele-f). See [NOTICE](NOTICE.md) for the license, the modifications and the bundled third-party components.

The addon uses the open source framework [chaquopy](https://chaquo.com/chaquopy) to bundle and run python modules.  
The native python modules are pre-built and installed from the chaquopy [pip repository](https://chaquo.com/pypi-13.1/) and from the [chaquopy-wheels](https://github.com/emanuele-f/chaquopy-wheels) submodule.


# Prerequisite

Assuming you are building the project on Windows + Android Studio.  
If you want to build on Linux(Ubuntu), check out the instructions in the [original repository](https://github.com/emanuele-f/PCAPdroid-mitm).

1. Clone with the submodules: `git submodule update --init`

2. Set Gradle JDK version to 17 or later from `Build, Execution, Deployment > Build Tools > Gradle` (e.g. jbr-21)

3. Install [Python 3.13](https://www.python.org/downloads/) for the 64-bit builds and [Python 3.10](https://www.python.org/downloads/) for the 32-bit builds (required to correctly build with Chaquopy)

4. Build the signed release APKs of the `armeabi-v7a`, `arm64-v8a`, `x86` and `x86_64` flavors. They are named `kcanotify-mitm_v<version>_<abi>.apk`, the names kcanotify downloads from the GitHub release
