# Beelink GTR9 Pro · UEFI BIOS Setup Reference

**Version 1.10.3 · December 6, 2026 · 98 pages**

This edition covers the GTR9 Pro v2.2, Ryzen AI Max+ 395 and the GTRPRPI1001C BIOS. Each printed setting has its recommended choice and explanation together on the colored line under its firmware options. For repeated labels, use the form-set and form ID. [Open the PDF](GTR9Pro_BIOS_Settings.pdf).

| Find | Page |
| --- | --- |
| Read a row | [p. 2](GTR9Pro_BIOS_Settings.pdf#page=2) |
| Contents | [p. 3](GTR9Pro_BIOS_Settings.pdf#page=3) |
| Settings that work together | [p. 4](GTR9Pro_BIOS_Settings.pdf#page=4) |
| Smart Fan Function | [p. 10](GTR9Pro_BIOS_Settings.pdf#page=10) |
| Driver menus and catalog scope | [p. 77](GTR9Pro_BIOS_Settings.pdf#page=77) |
| Hardware and firmware comparison | [p. 78](GTR9Pro_BIOS_Settings.pdf#page=78) |
| Technical sources | [p. 79](GTR9Pro_BIOS_Settings.pdf#page=79) |
| Configuration worksheet | [p. 81](GTR9Pro_BIOS_Settings.pdf#page=81) |
| Form index | [p. 82](GTR9Pro_BIOS_Settings.pdf#page=82) |
| Setting index | [p. 85](GTR9Pro_BIOS_Settings.pdf#page=85) |
| Read-only Linux checks | [p. 98](GTR9Pro_BIOS_Settings.pdf#page=98) |

## Read the marks

- **Blue square** marks the compiled Standard Default for the reference image. RTC defaults are templates. A runtime slot has an identity only after the utility enumerates devices.
- **CHANGE** identifies a conditional alternative. Read its prerequisites and the reason before deciding.
- **▲ TUNE** identifies a choice that depends on the hardware, workload or operating policy.
- **● KEEP** identifies a working baseline, firmware-controlled field or value to observe.

## Applicability

Beelink identifies GTRPR07 with the new-NIC GTR9 Pro v2.2 GTRPR0X family. The reference image and GTRPR07 differ in the compiled Global C-state Control default. Consult the image-specific note. The information here does not establish the saved settings, attached disks, temperature or clock stability of an individual machine. [Beelink revision notes](https://www.bee-link.com/blogs/all/bios-update-summary-for-q1-2026).

## Files

| File | Contents |
| --- | --- |
| [LICENSE](LICENSE) | Attribution license and third-party notices |
| [README.md](README.md) | Navigation, firmware comparison and PDF integrity check |
| [GTR9Pro_BIOS_Settings.pdf](GTR9Pro_BIOS_Settings.pdf) | Audited 98-page BIOS reference |
| [CHANGELOG.md](CHANGELOG.md) | Changes by release |

## Firmware comparison

The audit compared the two Beelink ROMs offline. UEFIExtract A77 identified drivers by GUID. SHA-256 was computed on the complete firmware files and their PE32 executable payloads. IFRExtractor-RS v1.6.1 decoded the English Setup forms. The comparison retained the opcode bytes and help text and ignored relocated instruction offsets.

| Image | Vendor ZIP SHA-256 | ROM SHA-256 |
| --- | --- | --- |
| GTRPRPI1001C.rom | `e058414bea2fb4d0dcbe2e5c54914e81c5d528ccf2c86a6c4ad26cde75b732cd` | `9efad0c1cfb257c01efdf8eab09933fee7e5190411c3599fa195dd8df5bc3ff1` |
| GTRPR07.rom | `d49c14d3e7f055a7041d1a3bb68dca620014071097a1c25220f24d813f93dc6d` | `3aa361ed51ed9c480388406247d403cdb2179630ffe829cbfa3365f84553f610` |

| Driver | GTRPRPI1001C PE32 SHA-256 | GTRPR07 PE32 SHA-256 |
| --- | --- | --- |
| Setup | `8c6fc2ea6683ce86bca9fb03faf33235ea53c1a3477abb440ad800f3f4b5b8e0` | `ebddbbb2b4a889b03c493e7785c8666180edbed71dc9c81b2d0f9596b327c97f` |
| CbsSetupDxeSTXH | `e775efb08f189d0c06287310f711acb7ca221ee5a9a112015e0e005785d4a289` | `c88ff40dc9039eb8b190bcd56e5aa85b889f1a7dcd70e278fd42d4fb8e69f4d4` |
| AmdPbsSetupDxe | `fe2223281e55a481020bf81fe15f5b14f591c287c57c674bf0a8041de00bff42` | `ef012733260f68b820b2e4b6e85dccfcdfa0f1ee47c2cdc988e0a97e22404581` |
| AodDxe | `c6f453eac458b43634cbfd57bcc1fc658e8d7020d48813668ba9fbcdd0430ac8` | `48a002af4d46bdb96a517f4281b22c2f791dafdf12d212e45b1d8574c6e80577` |
| AmdCpmPmfBoardDxe | `feaaaa9cced090db9b53f3d10c89ca320f2b644621184860b7e5c161aef4b0df` | `feaaaa9cced090db9b53f3d10c89ca320f2b644621184860b7e5c161aef4b0df` |
| DashManagementDxe | `5e36b8b52df31a5e7c5574d55c9744872aac22ce4450fd31485fa0547e907814` | `5e36b8b52df31a5e7c5574d55c9744872aac22ce4450fd31485fa0547e907814` |
| AmdRaid | `32a65ea04a65cd0aaaf088ad9e9bc24a1b476105109090becb2c2ed20f3f7c22` | `32a65ea04a65cd0aaaf088ad9e9bc24a1b476105109090becb2c2ed20f3f7c22` |
| Raid | `32a65ea04a65cd0aaaf088ad9e9bc24a1b476105109090becb2c2ed20f3f7c22` | `32a65ea04a65cd0aaaf088ad9e9bc24a1b476105109090becb2c2ed20f3f7c22` |

PMF and DASH match among the six principal drivers. The two RAID drivers listed separately also match between images. The compared English forms differ only for Global C-state Control in CBS. Appendix B records its default and visibility difference.

## Verify the extracted PDF

Run in fish from the extracted archive.

```fish
printf '%s  %s\n' 653f71c1f7a112139df12d0359d457ced1742eb5c9835b2048c0ee16a936725c GTR9Pro_BIOS_Settings.pdf | sha256sum --check
```

Expected output

```text
GTR9Pro_BIOS_Settings.pdf: OK
```
