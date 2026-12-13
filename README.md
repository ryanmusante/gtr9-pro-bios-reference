# Beelink GTR9 Pro · UEFI BIOS Setup Reference

**Version 1.11.1 · 12 December 2026 · 98 pages**

[Open the reference](GTR9Pro_BIOS_Settings.pdf) · [Search the audit](GTR9Pro_Audit.html) · [Release history](CHANGELOG.md) · [License](LICENSE)

The catalog covers the **Ryzen AI Max+ 395, GTR9 Pro v2.2, RTL8127 Ethernet and GTRPRPI1001C**. It compares the GTRPR07 and GTRPR09 images. These files contain documentation only. No firmware, updater or executable from a vendor package is included.

**Check the machine before using a default.** Compare its board, BIOS and Ethernet identifiers with [Beelink’s 395 directory](https://dr.bee-link.cn/?dir=uploads/GTR/GTR9-395/BIOS) and [Q1 notes, items 12 and 29](https://www.bee-link.com/blogs/all/bios-update-summary-for-q1-2026). Version 1 uses the Intel E610 branch. The 495 is a separate processor. The 1001C note names GTRPR05 and PI 1.0.0.1c, yet its heading includes 390 in the 395 directory. Confirm the exact serial number and permitted update path privately with Beelink. The comparisons below give no assurance that an image can be flashed on an individual unit.

## Find a setting

| Task | Page |
| --- | --- |
| Read a row and distinguish the historical CachyOS profile | [p. 2](GTR9Pro_BIOS_Settings.pdf#page=2) |
| Contents | [p. 3](GTR9Pro_BIOS_Settings.pdf#page=3) |
| Check dependencies | [p. 4](GTR9Pro_BIOS_Settings.pdf#page=4) |
| Find forms in catalog order | [p. 5](GTR9Pro_BIOS_Settings.pdf#page=5) |
| Compare CPU fan modes and start PWM | [p. 10](GTR9Pro_BIOS_Settings.pdf#page=10) |
| Check password and Secure Boot behavior | [p. 17](GTR9Pro_BIOS_Settings.pdf#page=17) |
| Check IOMMU and preboot DMA protection | [p. 30](GTR9Pro_BIOS_Settings.pdf#page=30) |
| Compare UMA graphics reservations | [p. 31](GTR9Pro_BIOS_Settings.pdf#page=31) |
| Compare board power profiles | [p. 34](GTR9Pro_BIOS_Settings.pdf#page=34) |
| Resolve conflicting help and values | [p. 66](GTR9Pro_BIOS_Settings.pdf#page=66) |
| Review RAID and data-loss precautions | [p. 73](GTR9Pro_BIOS_Settings.pdf#page=73) |
| Check driver menus and exclusions | [p. 77](GTR9Pro_BIOS_Settings.pdf#page=77) |
| Identify the three images | [p. 78](GTR9Pro_BIOS_Settings.pdf#page=78) |
| Open the technical sources | [p. 79](GTR9Pro_BIOS_Settings.pdf#page=79) |
| Print a configuration worksheet | [p. 81](GTR9Pro_BIOS_Settings.pdf#page=81) |
| Look up a hexadecimal form ID | [p. 82](GTR9Pro_BIOS_Settings.pdf#page=82) |
| Look up a setting alphabetically | [p. 85](GTR9Pro_BIOS_Settings.pdf#page=85) |
| Read GTRPR09 changes | [p. 97](GTR9Pro_BIOS_Settings.pdf#page=97) |
| Run read-only Linux checks in fish | [p. 98](GTR9Pro_BIOS_Settings.pdf#page=98) |

## Interpret the catalog

- A **blue square** marks the compiled Standard Default for 1001C. Saved values, runtime slots and live device identity require local checks. Date and time defaults are templates.
- **CHANGE** describes a conditional alternative. **▲ TUNE** depends on hardware, workload or policy. **● KEEP** preserves a working baseline or identifies an observation.
- An input maximum is a field bound. It cannot establish safe voltage, current, temperature or clock limits. AMD’s [processor limits](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html) and Beelink’s [system profiles](https://doc.bee-link.com.cn/books/gtr9-pro-bios/page/gtr9-pro-TFn) describe different quantities.
- The 918 printed entries contain 552 KEEP, 361 TUNE and 5 CHANGE notes. All 900 marked entries and 18 unmarked entries were checked. The audit maps the rows to 984 question declarations, including conditional copies.
- The two form indexes cover 186 of 202 forms in seven selected English form-sets. The earlier 1,010 count adds 90 PMF entries and the repeated RAID selectors in forms 0x211 and 0x320. The audit also inventories the 16 forms outside the indexes and all seven input types, counting checkboxes separately.
- Preserve a working boot and storage configuration. Test independent disk recovery before changing keys or TPM policy. Verify a restorable data backup before changing an array.

## Firmware comparison

| Image | Global C-state Control | Other differences |
| --- | --- | --- |
| GTRPRPI1001C | Auto [0x3] | Reference for every printed option and default. |
| GTRPR07 | Disabled [0x0] | Adds a visibility test. The other six selected form-sets match 1001C after normalization. |
| GTRPR09 | Disabled [0x0] | Retains the GTRPR07 CBS condition. Revises the hidden system fan and PBS button controls. Adds FIPS ROM and SoundWire controls. |

On 07 and 09, CBS suppresses Global C-state Control unless question 0x700B equals Display [0x2]. Its default is 0. Compare the running idle driver separately. The GTRPR09 FIPS ROM control warns of a permanent change. Leave it unchanged. The dates below are the ZIP modification dates shown by Beelink. They do not establish BIOS build dates.

### Vendor packages and ROMs

The [RTL8127 directory](https://dr.bee-link.cn/?dir=uploads/GTR/GTR9-395/BIOS/GTR9-Version2--RTL8127-Ethernet/) contains the three packages checked. Each extracted ROM is 33,554,432 bytes. Folder spellings are reproduced in the URLs. The SHA-256 values below identify the retrieved copies. They are locally computed digests, separate from vendor signatures.

**[GTRPRPI1001C](https://dr.bee-link.cn/?dir=uploads/GTR/GTR9-395/BIOS/GTR9-Version2--RTL8127-Ethernet/GTR9-Version2-GTRPRPl1001C-Note-secure-boot-update-AMD-AGESA-only-GTRPROX-can-flash) · 26 May 2026**

| File | SHA-256 |
| --- | --- |
| `GTRPRPI1001C(1).zip` | `e058414bea2fb4d0dcbe2e5c54914e81c5d528ccf2c86a6c4ad26cde75b732cd` |
| `GTRPRPI1001C.rom` | `9efad0c1cfb257c01efdf8eab09933fee7e5190411c3599fa195dd8df5bc3ff1` |

**[GTRPR07](https://dr.bee-link.cn/?dir=uploads/GTR/GTR9-395/BIOS/GTR9-Version2--RTL8127-Ethernet/GTR9-Version2-GTRPR07_Note-code-update-only-GTRPR0X-can-flash) · 16 April 2026**

| File | SHA-256 |
| --- | --- |
| `GTRPR07_WinFlash.zip` | `d49c14d3e7f055a7041d1a3bb68dca620014071097a1c25220f24d813f93dc6d` |
| `GTRPR07.rom` | `3aa361ed51ed9c480388406247d403cdb2179630ffe829cbfa3365f84553f610` |

**[GTRPR09](https://dr.bee-link.cn/?dir=uploads/GTR/GTR9-395/BIOS/GTR9-Version2--RTL8127-Ethernet/GTR9-Version2-GTRPR09--update-AGESA--update-only-GTRPR0X-can-flash) · 5 November 2026**

| File | SHA-256 |
| --- | --- |
| `GTRPR09_WinFlash.zip` | `4b1eb1c92fba4a324b397ed1b2fa7bf2e65e587d396650a7a4e56a9fd6497bf5` |
| `GTRPR09.rom` | `76fc981a8b9f590d9bdb0e6db6311f740e9c6a5b1c5b312d364e410bac799520` |

### Driver evidence

[UEFIExtract A77](https://github.com/LongSoft/UEFITool/releases/tag/A77) identified 17 matching driver GUIDs. Each comparison used the extracted PE32 section body. [IFRExtractor-RS 1.6.1](https://github.com/LongSoft/IFRExtractor-RS/releases/tag/v1.6.1) decoded English forms with opcode bytes. Comparisons removed the tool header and line-leading instruction offsets and retained the actual opcodes and help text. The main RAID form uses package 0 with English string package 0. Both RAID executables were hashed.

Between 1001C and 07, 13 of the 17 PE32 bodies match. Of the six principal non-RAID drivers only PMF and DASH are identical. Between 1001C and 09, 10 of the 17 bodies match. Both RAID bodies are identical across all three images. UEFIExtract reported AMD PSP directory and checksum warnings. These comparisons establish the selected form contents and payload identity only. Whole-image validity and firmware authenticity remain unverified.

The [audit](GTR9Pro_Audit.html) lists every driver GUID and the three corresponding hashes. The eight drivers historically listed in this file are reproduced below.

#### GTRPRPI1001C executable section bodies

| Driver | SHA-256 |
| --- | --- |
| Setup | `8c6fc2ea6683ce86bca9fb03faf33235ea53c1a3477abb440ad800f3f4b5b8e0` |
| CbsSetupDxeSTXH | `e775efb08f189d0c06287310f711acb7ca221ee5a9a112015e0e005785d4a289` |
| AmdPbsSetupDxe | `fe2223281e55a481020bf81fe15f5b14f591c287c57c674bf0a8041de00bff42` |
| AodDxe | `c6f453eac458b43634cbfd57bcc1fc658e8d7020d48813668ba9fbcdd0430ac8` |
| AmdCpmPmfBoardDxe | `feaaaa9cced090db9b53f3d10c89ca320f2b644621184860b7e5c161aef4b0df` |
| DashManagementDxe | `5e36b8b52df31a5e7c5574d55c9744872aac22ce4450fd31485fa0547e907814` |
| AmdRaid | `32a65ea04a65cd0aaaf088ad9e9bc24a1b476105109090becb2c2ed20f3f7c22` |
| Raid | `32a65ea04a65cd0aaaf088ad9e9bc24a1b476105109090becb2c2ed20f3f7c22` |

#### GTRPR07 executable section bodies

| Driver | SHA-256 |
| --- | --- |
| Setup | `ebddbbb2b4a889b03c493e7785c8666180edbed71dc9c81b2d0f9596b327c97f` |
| CbsSetupDxeSTXH | `c88ff40dc9039eb8b190bcd56e5aa85b889f1a7dcd70e278fd42d4fb8e69f4d4` |
| AmdPbsSetupDxe | `ef012733260f68b820b2e4b6e85dccfcdfa0f1ee47c2cdc988e0a97e22404581` |
| AodDxe | `48a002af4d46bdb96a517f4281b22c2f791dafdf12d212e45b1d8574c6e80577` |
| AmdCpmPmfBoardDxe | `feaaaa9cced090db9b53f3d10c89ca320f2b644621184860b7e5c161aef4b0df` |
| DashManagementDxe | `5e36b8b52df31a5e7c5574d55c9744872aac22ce4450fd31485fa0547e907814` |
| AmdRaid | `32a65ea04a65cd0aaaf088ad9e9bc24a1b476105109090becb2c2ed20f3f7c22` |
| Raid | `32a65ea04a65cd0aaaf088ad9e9bc24a1b476105109090becb2c2ed20f3f7c22` |

#### GTRPR09 executable section bodies

| Driver | SHA-256 |
| --- | --- |
| Setup | `34fd9523cd23c0d52752e6be210db8bcc227463e92cf121ed49c984d6f530863` |
| CbsSetupDxeSTXH | `f5654dbd53faa2f5b07aebb9b716cc14ef183e5cc1079b0ac97952476cc64bda` |
| AmdPbsSetupDxe | `25d2feaa50922b8aff94aeca0b6964445552e2af7b10e19fb7f22a9f20e565ed` |
| AodDxe | `6eb33e679415ac68342d7adf6664a5c24bb6c7597498716c504cfc05db2b02b0` |
| AmdCpmPmfBoardDxe | `feaaaa9cced090db9b53f3d10c89ca320f2b644621184860b7e5c161aef4b0df` |
| DashManagementDxe | `8f50e40442a62ed7b6108aabb2ceb230ed5324de0c1c71d5f60af60c46e42ba3` |
| AmdRaid | `32a65ea04a65cd0aaaf088ad9e9bc24a1b476105109090becb2c2ed20f3f7c22` |
| Raid | `32a65ea04a65cd0aaaf088ad9e9bc24a1b476105109090becb2c2ed20f3f7c22` |

## Verify the extracted PDF

Run this command in fish from the extracted folder. The separately downloaded PDF has the same digest under its versioned filename.

```fish
printf '%s  %s\n' 5b347eb799130c38733895d0a53fda61737b5d1a39195adcca96bd0a877061ba GTR9Pro_BIOS_Settings.pdf | sha256sum --check
```

Expected output

```text
GTR9Pro_BIOS_Settings.pdf: OK
```

Open the audit HTML in a browser for local search. The records are embedded. Only following a source link needs a network connection. Page 98 of the PDF uses fish, GNU utilities, pciutils, systemd and bootctl. The audit includes tests and limitations.

## Attribution

Based on [ryanmusante’s original catalog, version 1.10.3](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/a2280178c53c4e3e66c9a5034155dea067689d99). Version 1.11.1 is an independent documentation revision. Corrections are described in the [changelog](CHANGELOG.md). The original documentation and this revision are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) to the extent applicable. See [LICENSE](LICENSE) for the complete terms and third-party exclusions.
