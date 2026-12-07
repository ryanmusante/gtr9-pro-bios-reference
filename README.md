# Beelink GTR9 Pro — UEFI BIOS Setup Reference

**Version 1.10.2 · December 6, 2026 · 92 pages**

Look up a firmware setting by menu name or form ID. Every setting has a colored line directly below its available options or numeric range. Read the recommended choice after the equals sign, followed by its explanation. The image of record is GTRPRPI1001C for the Beelink GTR9 Pro v2.2 with a Ryzen AI Max+ 395. [Open the BIOS reference (PDF)](GTR9Pro_BIOS_Settings.pdf).

## Find a setting

| Starting point | Where to look |
| --- | --- |
| You know the menu or chapter | Open the [contents, p. 3](GTR9Pro_BIOS_Settings.pdf#page=3), or use the PDF bookmarks. |
| You have a hexadecimal form ID | Open the [form index, p. 76](GTR9Pro_BIOS_Settings.pdf#page=76). Match the form-set as well as the ID. |
| You know the label shown in Setup | Open the [setting index, p. 79](GTR9Pro_BIOS_Settings.pdf#page=79). It links to every printed occurrence, including repeated labels. |
| You want to compare the PDF with your system | Record the values shown in Setup on the [worksheet, p. 75](GTR9Pro_BIOS_Settings.pdf#page=75). Compare them with the running system using the [read-only Linux checks, p. 92](GTR9Pro_BIOS_Settings.pdf#page=92). |

## Identify the hardware

The image of record is **GTRPRPI1001C** for the GTR9 Pro **v2.2**, an AMI Aptio V platform with AMD Strix Halo. The project records these identifying details.

| Product | Identifying detail | Coverage |
| --- | --- | --- |
| GTR9 Pro v2.2, Ryzen AI Max+ 395 | Realtek RTL8127 Ethernet and a GTRPR-series BIOS | GTRPRPI1001C is the image of record. The original author also compared its Setup modules with GTRPR07. |
| GTR9 Pro v1.0, Ryzen AI Max+ 395 | Intel E610-XT2 Ethernet and a P-series BIOS | Outside the catalog |
| GTR9 Pro, Ryzen AI Max+ 495 | Different processor and platform | Outside the catalog |

Check the installed BIOS version and board identification before using a row. Beelink lists **GTRPR07** specifically for the new-NIC v2.2 revision on the GTRPR0X branch. An Ethernet device is a useful cross-check. Firmware update eligibility depends on the vendor instructions for the exact installed revision and update package. [Beelink revision notes, item 29](https://www.bee-link.com/blogs/all/bios-update-summary-for-q1-2026).

### Source editions

| Edition | Role in this revision | PDF SHA-256 |
| --- | --- | --- |
| 1.10.1 | Source of all 918 recommended choices and explanations, and of the compact colored annotation style. | `d1691540a2ff5af6e76b27d08c28175ab26ef3d5d4033ebb0b7d35d4db874855` |
| 1.10.0 | Corrected guidance and conditions for the installed equipment, workload and cooling goal. | `5543c09ba2054ae36cfcba3e27ad23acfd211859872b2211c01c521f7f785170` |
| 1.9.2 | Supplied catalog, firmware values, marked defaults and corrected technical notes. Source archive revision `59d32a243aece9e4a2848eabd6f76798b834f5ed`. | `a5ea3efa04f92a26600df08e4e6c163e94e9abcbee98b47e115c9cc2499c7cb2` |
| 1.8.2 | Earlier edition with a suggested choice at the start of each annotated row, often for the author’s CachyOS performance profile. The PDF matches the checksum in the supplied README. Source archive revision `952534f76e5d02bbb36de93e7eaf2dbecc2d5673`. | `6502a97958a96b79ea6004a632a5595bd0df5312f41288de30a00f782c717b44` |

Version 1.10.0 checked all 347 earlier recommendations and revised 41, including power, current, voltage, thermal targets and protective features. Version 1.10.2 preserves the wording of all 918 choices and explanations from 1.10.1. It retains the original 347 classifications and applies the same key to the other 571 settings.

The original author reports a SHA-256 match for six Setup-bearing modules across GTRPRPI1001C and GTRPR07. The release archive contains the resulting catalog. It omits the original firmware images, individual module digests and extraction/build inputs needed to repeat that comparison. Consult Appendix B for provenance and Appendix C for sources.

## Catalog coverage

| Chapter | Form-set | Forms | Logical settings | Printed rows |
| --- | --- | ---: | ---: | ---: |
| Aptio Setup | Setup | 35 | 161 | 161 |
| AMD CBS | CbsSetupDxe | 51 | 318 | 318 |
| AMD PBS | AmdPbsSetupDxe | 14 | 202 | 202 |
| AMD Overclocking | AodDxe | 28 | 153 | 153 |
| AMD PMF | AmdCpmPmfBoardDxe | 28 | 139 | 49 |
| DASH/ASF | DashManagementDxe | 1 | 8 | 8 |
| RAIDXpert2 | RAID | 29 | 29 | 27 |
| **Total** | **7 form-sets** | **186** | **1,010** | **918** |

The PDF prints 918 settings. Another 17 forms point to a matching table. The 15 repeated APTS State Index forms account for 90 additional setting occurrences. Two RAIDXpert2 forms account for the remaining two. The form index covers all 186 forms. The setting index links all 918 printed occurrences.

Appendix A identifies seven network-driver forms and four driver menus referenced by Setup. Actions, confirmation dialogs, firmware update flows and runtime-generated choices such as boot-device lists are outside the row count.

## Read a catalog row

| Field | How to read it |
| --- | --- |
| **Setting** | Match the firmware spelling and form ID. The same label can appear more than once. |
| **Type** | Identifies a selection, numeric input, text field, password, date or time. |
| **Options or range** | Read the available values and stored codes. A blue square (■) marks the compiled Standard Default. Lists with 12 or more options are abbreviated. |
| **Recommendation** | Every row gives its category, recommended choice and reason together in the values column. Read the stated condition before changing the setting. |

### Color key

| Tag | What it tells you | Printed rows |
| --- | --- | ---: |
| **CHANGE** · red | A different value may suit the stated configuration. Read the choice and its conditions before deciding. | 5 |
| **▲ TUNE** · amber | Select for the workload, thermal goal, installed device, site policy or personal preference. | 370 |
| **● KEEP** · green | Retain the stated baseline or existing configuration, or read the value of a status or identity field. | 543 |
| **Total** | All printed settings. | **918** |

For example, [Smart Fan Function (0x2737), p. 9](GTR9Pro_BIOS_Settings.pdf#page=9) lists the available modes for **CPU Smart Fan1 Mode**. Its amber note leads with **TUNE = Automatic Mode** and explains how the temperature curve controls the fan. **Manual PWM Setting** is a separate numeric row. Its fixed-duty value applies in Manual Mode and uses the displayed raw range of `0x0` through `0xFF`.

The catalog contains 896 printed default marks, or 988 across all 1,010 logical settings. A compiled default describes the reference image. Check Setup for the saved selection. For an Auto policy, inspect the active device or driver when the effective value matters.

### Reading firmware values

- **Stored codes.** The `1X` Precision Boost Overdrive scalar in form `0x104` has stored code `[0x64]`. The displayed multiplier gives the quantity.
- **Raw fan scales.** In SMU Common Options (`0x7006`), `Medium Pwm` has a raw maximum of 101 and `High Pwm` has a raw maximum of 102. Read the scale of the individual field.
- **Unknown connector.** AMI Graphic Output Protocol Policy (`0x274B`) contains eight `Output Select` rows. Several codes use the label `Unknown Device`. Check available outputs on the unit.
- **Ambiguous units.** The HID SPI speed fields in SPI Configuration Options (`0x703C`) reproduce `33HMz` and `22NMz`. Their strings alone cannot establish a clock rate.
- **RAID device range.** Three selectors in RAIDXpert2 place the square after an entire range. Verify the device identity and capacity in the live utility before acting on an array or disk.

### Platform notes

- **IOMMU and NPU.** Firmware availability, the kernel's default DMA domain, driver binding and device isolation are separate observations. The earlier CachyOS host profile reports `iommu=pt`. Appendix G checks the boot arguments, the default DMA domain exposed for each group, and the NPU's driver binding separately. A default domain alone does not establish each active device or process mapping. [Linux kernel parameters](https://docs.kernel.org/admin-guide/kernel-parameters.html) · [Group-type ABI](https://github.com/torvalds/linux/blob/master/Documentation/ABI/testing/sysfs-kernel-iommu_groups).
- **Graphics memory.** The catalog lists `96G` as the compiled UMA frame-buffer default. The author's earlier host profile reports a `32G` reservation. AMD’s ROCm 7.2 guide gives 0.5 GB as an example for a Linux compute configuration that also uses shared GPU memory. Graphics APIs, applications and memory pressure affect the appropriate allocation. [AMD ROCm 7.2 Strix Halo guidance](https://rocm.docs.amd.com/en/docs-7.2.0/how-to/system-optimization/strixhalo.html).
- **Power and temperature.** The catalog lists `120W` as the compiled System Configuration default and exposes `140W` as a selectable profile. The original host notes record manual SPL and PPT controls with sustained, fast and slow limits of 85,000 mW, STAPM boost disabled under its override, and `TjMax` at `0x5A` (90 °C). AMD lists a configurable TDP of 45–120 W and a 100 °C maximum operating temperature for the 395. A manually entered power limit, an advertised system mode, and a processor specification describe different quantities. [AMD Ryzen AI Max+ 395 specifications](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html).
- **Idle, PCIe and sleep.** CPU idle-state limits depend on the active driver. PCIe power behavior depends on firmware, the OS and both ends of the link. Appendix G lists the idle states exposed for CPU0 and the installed systemd sleep targets. A masked sleep target describes a system sleep path. Device runtime power management has its own controls.

The PDF includes searchable text, chapter and form bookmarks, and links to the setting index and Linux checks. It contains a PDF structure tree. Independent PDF/UA certification is outside the scope of this edition.

## Files

| File | Contents |
| --- | --- |
| [GTR9Pro_BIOS_Settings.pdf](GTR9Pro_BIOS_Settings.pdf) | Searchable US Letter reference, seven chapters and Appendices A–G |
| [README.md](README.md) | Applicability, coverage, reading guide and integrity check |
| [CHANGELOG.md](CHANGELOG.md) | Dated release history, including prior catalog revisions |
| [LICENSE](LICENSE) | CC BY 4.0 legal code and the project’s third-party material notice |

The license covers the author's original documentation, commentary and layout to the extent the author holds the rights. The project excludes third-party firmware, vendor-owned strings and trademarks from that grant. [License terms](LICENSE).

## Verify the extracted PDF

From the directory containing this README and the PDF, run the following read-only check in fish. GNU `sha256sum` returns a nonzero exit status if the file is missing or the digest differs.

```fish
printf '%s  %s\n' 10a79c7e3a73a1eba6a3a87c778004ad82b98dc3cd81ba901ec0fae0c5ca7261 GTR9Pro_BIOS_Settings.pdf | sha256sum --check
```

Expected output for version 1.10.2

```text
GTR9Pro_BIOS_Settings.pdf: OK
```
