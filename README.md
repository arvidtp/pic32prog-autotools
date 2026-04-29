This is a fork of Serge's PIC32Prog with an improved cross-platform build system
using GNU AutoTools.

Compiling:
---------

    $ autoreconf -fi
    $ ./configure
    $ make

Supported Platforms
-------------------

Compiling is known to work on:

* Linux (Debian Jessie, etc)
* FreeBSD 10.3
* OpenBSD 5.9
* macOS 15 Sequoia arm64

Cross-compiling on Linux is known to work for:

* Windows (i686-w64-mingw)
* OpenWRT MIPS - Arduino Yun, Dragino, etc, without USB drivers (mips-linux-uclibc)
* ARM Linux - Raspberry Pi, etc (arm-linux-gnueabihf)

Cross-compiling for Windows:
----------------------------

    $ autoreconf -fi
    (you can skip that if already done before)
    $ ./configure --host=i686-w64-mingw32
    $ make

Enabling and disabling protocols:
--------------------------------

All protocols are enabled by default. Disable each one with

    $ ./configure --disable-<protocol>

For the full list run:

    $ ./configure --help

macOS Binaries:
-----------------

By default on OS X fat binaries (x86_64 + arm64) will NOT be built. For now we build them separately and then combine them with lipo or another tool.

Compiling for both architectures may depend on libusb-1.0 being built in *universal* mode on your system (using Homebrew), and on having extra stuff installed for cross-compilation to the other architecture.

Build for arm64, current macOS as minimum:

    $ autoreconf -fi
    $ ./configure MACOS_ARCH_FLAGS="-arch arm64"
    $ make

Build for arm64, macOS 11 as minimum (first release of macOS for arm64)

    $ autoreconf -fi
    $ export MACOSX_DEPLOYMENT_TARGET=11.0
    $ export SDKROOT="$(xcrun --sdk macosx --show-sdk-path)"
    $ ./configure MACOS_ARCH_FLAGS="-arch arm64 -mmacosx-version-min=11.0"
    $ make
