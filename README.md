# NotRufus

NotRufus is a Windows utility for formatting drives and writing bootable media from ISO and
disk images. This build adds an **ISO output mode**: instead of writing to a USB drive, it builds
a bootable installation ISO from a source image.

Experimental test build. Not for production media.

## Features

* Format USB flash drives, memory cards and virtual disks as FAT, FAT32, NTFS, UDF, exFAT,
  ReFS, ext2, ext3 or ext4
* Create BIOS or UEFI bootable media, including UEFI-bootable NTFS
* Write bootable media from ISO images and from raw/compressed disk images
* Build a bootable ISO file from an existing ISO, with Windows answer-file support
* Prepare Windows installation media with unattended-setup options (local account, privacy
  settings, TPM/Secure Boot checks disabled)
* Compute MD5, SHA-1, SHA-256 and SHA-512 checksums of the selected image
* Check for bad blocks and detect fake flash drives
* Portable: no installation, no background services, Secure Boot compatible

## ISO output mode

The **Device** dropdown ends with the entry *"Create ISO file instead of using a USB drive"*.

Selecting it switches to ISO mode:

* Drive-only options are disabled: partition scheme, target system, file system, cluster size,
  volume label, quick/extended format, bad blocks and media validation.
* The image options and START remain available.
* START then extracts the selected ISO into a temporary directory, writes the Windows User
  Experience answer file to `sources/$OEM$/$$/Panther/unattend.xml` (or runs the full
  customization path), rebuilds the image with `oscdimg -bootdata`, and fixes the UEFI El Torito
  load size so the result boots on firmware that rejects the default value.

The ISO engine's temporary files live in `%TEMP%`; allow about twice the image size in free
space on the system drive.

### Command line

```
NotRufus.exe -i <input.iso> -o <output.iso> [-u <unattend.xml>]
```

| Option | Meaning |
| --- | --- |
| `-i`, `--input` | Source ISO or image |
| `-o`, `--iso-out` | Select ISO output mode, write here, start immediately |
| `-u`, `--answer-file` | Use this answer file instead of the User Experience dialog |

## Download

* `NotRufus.exe` in the repository root, with `NotRufus.exe.sha256`
* The same binary attached to the latest release

Verify before running:

```
sha256sum NotRufus.exe
```

## Build

Cross-compile from Linux with MinGW-w64:

```bash
docker run --rm -v $PWD:/src -w /src archlinux:latest sh -c \
  "pacman -Sy --noconfirm --quiet base-devel mingw-w64-gcc autoconf automake libtool \
   pkgconf >/dev/null 2>&1; autoreconf -fi; make -j\$(nproc)"
```

The binary is produced as `src/rufus.exe` and is published here as `NotRufus.exe`.

A native MSVC build is also possible using the solution file in the repository.

## Compatibility notes

* The on-media layout keeps the EFI directory name and MBR signature used by earlier builds, so
  existing media keeps being recognised. Do not rename these.
* Settings and logs live under `%LOCALAPPDATA%\NotRufus\`.

## License

GNU General Public License v3.0 or later. See `LICENSE.txt`.

Source files retain their original copyright notices; this repository is distributed under the
same license.
