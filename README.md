# blueBerryOS 1.1 LTS Boreale

[Italiano · Note di rilascio](https://blueberrylinux.com/boreale/) · [English release notes](https://blueberrylinux.com/en/boreale/) · [Download](https://blueberrylinux.com/en/get-bluberry/) · [1.0 archive](https://blueberrylinux.com/en/get-bluberry/#archivio)

Boreale 1.1 LTS brings the GNOME desktop, the Aurea theme and local AI to PCs and Raspberry Pi. A separate Berry Server image is available for AMD64 infrastructure. Support for 1.1 LTS runs through **30 June 2027**.

## Quick start

### 1. Choose an image

| Edition | Direct download | Getting started |
| --- | --- | --- |
| Desktop · Intel/AMD x86-64 | [Live ISO · 5.13 GB](https://blueberrylinux.com/downloads/1.1-lts/blueberryos-1.1-lts-amd64.iso) | Use an 8 GB or larger USB drive. [Installer guide](https://blueberrylinux.com/en/guide/installer/) |
| VirtualBox · x86-64 | [OVA · 4.46 GB](https://blueberrylinux.com/downloads/1.1-lts/blueberryos-1.1-lts-amd64.ova) | 4 virtual CPUs, 6 GiB RAM and a 64 GiB dynamic disk. [Import guide](https://blueberrylinux.com/en/guide/ova/) |
| Raspberry Pi 4 and 5 · ARM64 | [IMG.GZ · 4.01 GB](https://blueberrylinux.com/downloads/1.1-lts/blueberryos-1.1-lts-raspberry-pi-arm64.img.gz) | Use a microSD card of at least 16 GB. [Raspberry Pi guide](https://blueberrylinux.com/en/guide/pi/) |
| Berry Server · AMD64 | [Server ISO · 2.13 GB](https://blueberrylinux.com/downloads/1.1-lts/berry-server-1.1-lts-amd64.iso) | Console installation with Berry Connect 0.5. [Server guide](https://blueberrylinux.com/en/guide/server/) |

Already running Boreale 1.0? Back up your files and settings, then follow the [Berry Upgrade guide](https://blueberrylinux.com/en/guide/upgrade/).

### 2. Verify the download

Save the [public keyring](https://blueberrylinux.com/blueberry-archive-keyring.gpg), your image and the matching signed files in the same folder.

| Images | SHA-256 manifest | OpenPGP signature |
| --- | --- | --- |
| Desktop, VirtualBox and Raspberry Pi | [SHA256SUMS](releases/1.1-lts/SHA256SUMS) | [SHA256SUMS.asc](releases/1.1-lts/SHA256SUMS.asc) |
| Berry Server | [SHA256SUMS-server](releases/1.1-lts/SHA256SUMS-server) | [SHA256SUMS-server.asc](releases/1.1-lts/SHA256SUMS-server.asc) |

Use the raw files. Check the key fingerprint against the [verification guide](https://blueberrylinux.com/en/guide/verifica/).

~~~sh
gpg --show-keys --fingerprint ./blueberry-archive-keyring.gpg
~~~

Expected fingerprint for blueBerryOS Boreale Archive

~~~
9844 CBE2 9B0A 36E9 A245  E9E0 C1C0 7A60 6B46 83A6
~~~

On Linux, use the following commands for Desktop, VirtualBox or Raspberry Pi. For Berry Server set `manifest=SHA256SUMS-server` instead.

~~~sh
manifest=SHA256SUMS
gpgv --keyring ./blueberry-archive-keyring.gpg "$manifest.asc" "$manifest" &&
  sha256sum --ignore-missing -c "$manifest"
~~~

Proceed only after a valid signature and an **OK** result for your exact filename. Check the Raspberry Pi image while it is still compressed.

### 3. Try or install Boreale

- **PC** — Write the ISO to USB and boot the live session. Test networking, sound and graphics before starting the graphical installer.
- **VirtualBox** — Import the appliance, review the network settings and create your administrator account on first boot.
- **Raspberry Pi** — Select the compressed image as a custom image in Raspberry Pi Imager and verify the target card before writing.
- **Server** — Follow the console installer, then configure the network and decide which Berry Connect services to enable.

Writing an image erases the destination media. Back up your data and check the target device first.

## What’s new

- **Aurea 1.1.6** and a graphical installer for the desktop.
- **Berry AI 1.2.3** with a local model catalog. The desktop live session includes Qwen2.5 1.5B Instruct.
- **BerryPilot 0.2.0** opens on demand next to the clock for voice, chat and local agents.
- **Berry Store 1.3.0-3** and **Berry Security 1.0.6**. Enterprise applications are optional.
- **Berry Server 1.1 LTS** pairs with BerryDesktop Enterprise through Berry Connect.

## Licensing

See [LICENSE](LICENSE), the [licensing overview](LICENSING.md) and each component’s notices. Third-party packages and models retain their own licenses.

## Support

[Report a bug](https://github.com/iervadev/blueberryOS-boreale/issues/new?template=bug-report.yml) with the edition, hardware or hypervisor, steps to reproduce and relevant logs. Remove credentials, invitation codes and personal information before posting.

[Guides](https://blueberrylinux.com/en/guide/) · [FAQ](https://blueberrylinux.com/en/faq/) · [Project website](https://blueberrylinux.com/en/) · [Debian Derivatives Census](https://wiki.debian.org/Derivatives/Census/blueBerryOS)
