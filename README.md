# Lutos

Lutos is a minimal, headless Debian live system. It aims to stay small,
compatible with Debian, and useful for general Linux work. The base image has
no desktop environment; future desktop editions can build on the same base
without changing its purpose.

## Principles

- Track Debian Stable and use Debian packages and conventions wherever possible.
- Ship only packages needed to boot, administer, troubleshoot, or use a general
  Linux system. Optional software belongs in Debian's repositories.
- Keep the default image headless. Desktop environments and desktop applications
  are not part of the base edition.
- Keep configuration explicit and builds understandable. Add a package only
  when it serves a clear base-system need.

## Build

The project uses a JSON manifest and a Python builder adapted from the
PersisOS live-image tooling. Configuration checks do not need root or build
dependencies:

```sh
python3 build.py Lutos-0.1-amd64.json --validate
```

Builds require a native Linux host running as root, with Debian live-image tools
installed. See the host dependency list below. Use a separate, empty work
directory; the output ISO and SHA-256 checksum are written to `output/`.

```sh
sudo python3 build.py Lutos-0.1-amd64.json --workdir build --outdir output
```

Install the amd64 host tools with:

```sh
sudo apt-get install debootstrap debian-archive-keyring ca-certificates \
  squashfs-tools grub2-common grub-pc-bin grub-efi-amd64-bin \
  grub-efi-ia32-bin xorriso mtools dosfstools python3
```

The initial manifest targets amd64. The builder supports amd64, arm64, and
armhf when built on a matching native host. Cross-architecture builds and
board-specific ARM boot support are not configured for Lutos yet.

## Project map

- `build.py` — generic Debian-family live ISO builder and manifest validation
- `Lutos-0.1-amd64.json` — initial minimal amd64 image definition
- `tests/` — builder configuration and boot-image regression checks

The builder supports package selection, system configuration, hooks, and boot
menu options. Lutos keeps its distribution-specific choices in the manifest so
the build logic remains reusable and easy to review.

Run the local regression checks with:

```sh
python3 -m unittest discover -s tests -v
```

The real GRUB/QEMU boot check is opt-in and requires the matching host tools:

```sh
RUN_BOOT_SMOKE=1 python3 -m unittest discover -s tests -v
```

## Scope

This repository currently defines a live system, not an installed-system
installer. The first image is a small headless foundation. A desktop edition,
graphical installer, server role, or additional image variants should be added
only when their user-facing goals and package sets are clearly defined.
