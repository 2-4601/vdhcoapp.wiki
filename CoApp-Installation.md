Some operations required by Video DownloadHelper cannot be performed from within the browser. In order to be able to still do the job, the add-on relies on our external application that is called transparently. We call it the Companion Application (CoApp).

**It it safe?** Yes! And you don't have to trust our words: the Companion App is an Open Source software. It means anyone can read the source code of the app. You can find the code [here](https://github.com/aclap-dev/vdhcoapp/).

![](https://img.shields.io/github/v/release/aclap-dev/vdhcoapp?style=for-the-badge)

---

🚨🚨🚨 If the app is not recognized by the extension, please read [the troubleshooting section](CoApp-not-recognized). 🚨🚨🚨

## Download for Windows

⚠️ Make sure to close your browser before upgrading the Companion App.

[![Windows 8, 10, 11](https://img.shields.io/badge/64bits-grey?style=for-the-badge&logo=windows&label=Windows%208%2C%2010%2C%2011&labelColor=blue)](https://github.com/aclap-dev/vdhcoapp/releases/latest/download/vdhcoapp-windows-x86_64-installer.exe)
[![Windows 8, 10, 11](https://img.shields.io/badge/32bits-grey?style=for-the-badge&logo=windows&label=Windows%208%2C%2010%2C%2011&labelColor=blue)](https://github.com/aclap-dev/vdhcoapp/releases/latest/download/vdhcoapp-windows-i686-installer.exe)
[![Windows 7](https://img.shields.io/badge/64bits-grey?style=for-the-badge&logo=windows95&label=Windows%207&labelColor=darkgreen)](https://github.com/aclap-dev/vdhcoapp/releases/latest/download/vdhcoapp-win7-x86_64-installer.exe)
[![Windows 7](https://img.shields.io/badge/32bits-grey?style=for-the-badge&logo=windows95&label=Windows%207&labelColor=darkgreen)](https://github.com/aclap-dev/vdhcoapp/releases/latest/download/vdhcoapp-win7-i686-installer.exe)

## Download for MacOS 10.15 and above

[![MacOS Intel](https://img.shields.io/badge/Intel-grey?style=for-the-badge&logo=apple&label=MacOS&labelColor=black)](https://github.com/aclap-dev/vdhcoapp/releases/latest/download/vdhcoapp-mac-x86_64-installer.pkg)
[![MacOS Apple Silicon](https://img.shields.io/badge/Apple%20Silicon-grey?style=for-the-badge&logo=apple&label=MacOS&labelColor=black)](https://github.com/aclap-dev/vdhcoapp/releases/latest/download/vdhcoapp-mac-arm64-installer.pkg)

If you prefer a DMG, you can find them [here](https://github.com/aclap-dev/vdhcoapp/releases/latest), please start the app at least once to trigger the registration mechanism (not necessary for Pkg).

## Download for MacOS 10.14

[![Old MacOS](https://img.shields.io/badge/Intel-grey?style=for-the-badge&logo=apple&label=Old%20MacOS&labelColor=black)](https://github.com/aclap-dev/vdhcoapp/releases/latest/download/vdhcoapp-mac13-x86_64-installer.pkg)

## Download for Linux

All you need to do is run this command in a terminal:

----

```
curl -sSLf https://github.com/aclap-dev/vdhcoapp/releases/latest/download/install.sh | bash
```

----

This command will download and install (or update) the coapp.

If you prefer to do a manual install:

[![.deb 64bits](https://img.shields.io/badge/64bits-grey?style=for-the-badge&logo=ubuntu&logoColor=white&label=.deb&labelColor=orange)](https://github.com/aclap-dev/vdhcoapp/releases/latest/download/vdhcoapp-linux-x86_64.deb)
[![.deb 32bits](https://img.shields.io/badge/32bits-grey?style=for-the-badge&logo=ubuntu&logoColor=white&label=.deb&labelColor=orange)](https://github.com/aclap-dev/vdhcoapp/releases/latest/download/vdhcoapp-linux-i686.deb)
[![.deb ARM](https://img.shields.io/badge/ARM-grey?style=for-the-badge&logo=ubuntu&logoColor=white&label=.deb&labelColor=orange)](https://github.com/aclap-dev/vdhcoapp/releases/latest/download/vdhcoapp-linux-aarch64.deb)

[![tar.bz2 64bits](https://img.shields.io/badge/64bits-grey?style=for-the-badge&logo=linux&logoColor=white&label=.tar.bz2&labelColor=purple)](https://github.com/aclap-dev/vdhcoapp/releases/latest/download/vdhcoapp-linux-x86_64.tar.bz2)
[![tar.bz2 32bits](https://img.shields.io/badge/32bits-grey?style=for-the-badge&logo=linux&logoColor=white&label=.tar.bz2&labelColor=purple)](https://github.com/aclap-dev/vdhcoapp/releases/latest/download/vdhcoapp-linux-i686.tar.bz2)
[![tar.bz2 ARM](https://img.shields.io/badge/ARM-grey?style=for-the-badge&logo=linux&logoColor=white&label=.tar.bz2&labelColor=purple)](https://github.com/aclap-dev/vdhcoapp/releases/latest/download/vdhcoapp-linux-aarch64.tar.bz2)

⚠️ Run `./vdhcoapp install` (**not as root**) after extracting the binaries (not necessary for .deb).

We also have Linux packages that use the system ffmpeg (regular packages come with a prebuilt ffmpeg). These are for advanced users and are available as "noffmpeg" builds [here](https://github.com/aclap-dev/vdhcoapp/releases/latest).