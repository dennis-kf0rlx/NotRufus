# NotRufus

Rufus 4.16 plus one feature: build a bootable ISO instead of writing a USB drive.

- Based on Rufus 4.16, GPL-3.0 — see `LICENSE.txt`.
- Addition: a **Create ISO file instead of using a USB drive** entry at the end of the Device
  dropdown. It extracts the source ISO, applies the Windows User Experience answer file, rebuilds
  it with `oscdimg`, and fixes the UEFI El Torito load size.
- CLI: `NotRufus.exe -i in.iso -o out.iso [-u answer.xml]`.
- Binary: `NotRufus.exe` (also attached to the release).

![ISO output entry in the Device dropdown](docs/device-dropdown.png)

Windows only. Test build; not affiliated with the Rufus author.
