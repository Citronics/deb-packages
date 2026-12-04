# Citronics APT Repository

APT package repository for Citronics Lime boards (Fairphone 2/FP2 and Fairphone 3/FP3) running Debian or Ubuntu.

How packages, kernels and images get built, released and promoted, from a
stable kernel update to the devices: [docs/release-process.md](docs/release-process.md).

## Adding the repository

**Recommended** (GitHub Pages):

```
. /etc/os-release
sudo tee /etc/apt/sources.list.d/citronics.sources <<EOF
Types: deb
URIs: https://citronics.github.io/deb-packages
Suites: stable $VERSION_CODENAME
Components: main
Trusted: yes
EOF
sudo apt update
```

The `stable` suite holds the Citronics packages; the codename suite (`trixie`,
`resolute`) the patched ModemManager. The repository is not signed
(`Trusted: yes`). rc kernels are in the `experimental` component: see
[Trying an rc kernel](docs/release-process.md#trying-an-rc-kernel-on-a-device).

The old `raw.githubusercontent.com/Citronics/deb-packages/main` URL is retired
and serves obsolete packages: use the URL above.

## Available packages

| Package | Arch | Status | Description | Source repo |
| --- | --- | --- | --- | --- |
| `citronics-lime` | armhf | ⚠️ legacy | Kept so existing FP2 installs using the old package name don't break — depends on `citronics-lime-fp2`. Do not use for new installs. | this repo |
| `citronics-lime-fp2` | armhf | ✅ current | FP2 meta-package (carrier-lime, board-fp2) | this repo |
| `citronics-lime-fp3` | arm64 | ✅ current | FP3 meta-package (carrier-lime, board-fp3) | this repo |
| `linux-image-citronics-lime-fp2` | armhf | ✅ current | FP2 kernel meta-package: depends on the current FP2 kernel (6.12) | [citronics-kernel](https://github.com/Citronics/citronics-kernel) |
| `linux-image-*-citronics-lime-fp2` | armhf | ✅ current | FP2 kernel image (6.12) | [citronics-kernel](https://github.com/Citronics/citronics-kernel) |
| `linux-headers-*-citronics-lime-fp2` | armhf | ✅ current | FP2 kernel headers | [citronics-kernel](https://github.com/Citronics/citronics-kernel) |
| `linux-image-citronics-lime-fp3` | arm64 | ✅ current | FP3 kernel meta-package: depends on the current FP3 kernel | [citronics-kernel](https://github.com/Citronics/citronics-kernel) |
| `linux-image-*-citronics-lime-fp3` | arm64 | ✅ current | FP3 kernel image | [citronics-kernel](https://github.com/Citronics/citronics-kernel) |
| `linux-headers-*-citronics-lime-fp3` | arm64 | ✅ current | FP3 kernel headers | [citronics-kernel](https://github.com/Citronics/citronics-kernel) |
| `linux-firmware-lime-fp2` | all | ✅ current | FP2 firmware | [citronics-firmware](https://github.com/Citronics/citronics-firmware) |
| `linux-firmware-lime-fp3` | all | ✅ current | FP3 firmware | [citronics-firmware](https://github.com/Citronics/citronics-firmware) |
| `linux-firmware-lime` | all | ⚠️ legacy | Kept so existing FP2 installs that depend on this name don't break. Superseded by `linux-firmware-lime-fp2`. Do not use for new installs. | [linux-firmware-lime](https://github.com/Citronics/linux-firmware-lime) |
| `citronics-initramfs` | all | ✅ current | Custom initramfs | [initramfs](https://github.com/Citronics/initramfs) |
| `citronics-net-id` | all | ✅ current | The USB network link's address (a /30 in 10.250.0.0/16) and MAC from the eMMC serial | this repo |
| `unudhcpd` | armhf, arm64 | ✅ current | USB DHCP helper | [unudhcpd-deb](https://github.com/Citronics/unudhcpd-deb) |
| `limeboard-io` | all | ✅ current | Limeboard header tools: limeboard-config, raspi-config, gpiozero/RPi.GPIO/Blinka compatibility, udev rules | [limeboard-extras](https://github.com/Citronics/limeboard-extras) |
| `limeboard-ha` | all | ✅ current | Limeboard Home Assistant agent (MQTT discovery) | [limeboard-extras](https://github.com/Citronics/limeboard-extras) |
| `python3-gpiozero`, `python3-lgpio`, `python3-rpi-lgpio` | all, armhf | ✅ current | GPIO libraries the Limeboard tools use, followed from PyPI | [limeboard-extras](https://github.com/Citronics/limeboard-extras) |
| `limeboard-io-firmware` | all | ✅ current | Limeboard I/O firmware for the Limeboard's STM32 | [limeboard-firmware](https://github.com/Citronics/limeboard-firmware) |
| `modemmanager`, `libmm-glib0` (suites `trixie`, `resolute`) | armhf, arm64 | ✅ current | The distribution's ModemManager with the fixes the FP2/FP3 need for 4G | [modemmanager-deb](https://github.com/Citronics/modemmanager-deb) |

Meta-packages follow the naming pattern `citronics-{carrier}-{board}` (e.g., `citronics-lime-fp2`, `citronics-lime-fp3`). To add a new carrier or board combination, create a new meta-package under `meta-packages/citronics-{carrier}-{board}/` in this repository. `update-repo.yml` builds every directory under `meta-packages/`, and never rebuilds a version already published: bump `Version:` in its `DEBIAN/control` to change a meta-package. `build-meta.sh` builds them locally.

To install for your device:

```
# Fairphone 2 (FP2)
sudo apt install citronics-lime-fp2

# Fairphone 3 (FP3)
sudo apt install citronics-lime-fp3

# Legacy (installs FP2)
sudo apt install citronics-lime
```

## How the repository works

Source repositories publish their `.deb` packages as GitHub releases, most of them from CI, which then asks this repository to update (`update-repo`); it also runs daily at 05:17 UTC. Versions are derived from git tags.

This repository has a GitHub Actions workflow (`update-repo.yml`) that downloads all `.deb` assets from the source repos ([citronics-kernel](https://github.com/Citronics/citronics-kernel), [citronics-firmware](https://github.com/Citronics/citronics-firmware), [linux-firmware-lime](https://github.com/Citronics/linux-firmware-lime), [initramfs](https://github.com/Citronics/initramfs), [unudhcpd-deb](https://github.com/Citronics/unudhcpd-deb) and [modemmanager-deb](https://github.com/Citronics/modemmanager-deb), among others), generates APT metadata with `apt-ftparchive`, and publishes the result to GitHub Pages via the `gh-pages` branch.

### Updating the repository after a new release

Releases from CI update the repository by themselves. Only unudhcpd-deb is
released by hand (`release.sh`); after it, run
`gh workflow run update-repo.yml --repo Citronics/deb-packages` (or the
[Actions tab](https://github.com/Citronics/deb-packages/actions/workflows/update-repo.yml)),
or wait for the daily run. The whole process:
[docs/release-process.md](docs/release-process.md).

## License

By using any of the packages in this repo, you accept the licenses of all the individual packages. Check each source repository for details.
