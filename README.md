# Beelink GTR9 Pro — UEFI BIOS Setup Reference

**Version 1.9.2 · December 6, 2026 · 67 pages**

Look up a Setup label, its available values, and its compiled default for the Beelink GTR9 Pro v2.2 with a Ryzen AI Max+ 395. The catalog identifies settings by form name and hexadecimal ID, including menus that may be hidden on a particular machine. [Open the BIOS reference (PDF)](GTR9Pro_BIOS_Settings.pdf).

## Find a setting

| Starting point | Where to look |
| --- | --- |
| You know the menu or chapter | Linked contents, pp. 3–4 |
| You have a hexadecimal form ID | Appendix E, pp. 53–55. Match the form-set as well as the ID. |
| You know the label shown in Setup | Appendix F, pp. 56–66. Each printed occurrence has its own link. For a label repeated on the same page, 2/3 identifies the second of three rows. |
| You want to compare the PDF with your system | Print the worksheet in Appendix D, p. 52, to record the values shown in Setup. Use the read-only Linux checks in Appendix G, p. 67. |

## Identify the hardware

The image of record is **GTRPRPI1001C** for the GTR9 Pro **v2.2**, an AMI Aptio V platform with AMD Strix Halo. The project records these identifying details.

| Product | Identifying detail | Coverage |
| --- | --- | --- |
| GTR9 Pro v2.2, Ryzen AI Max+ 395 | Realtek RTL8127 Ethernet and a GTRPR-series BIOS | GTRPRPI1001C is the image of record. The original author also compared its Setup modules with GTRPR07. |
| GTR9 Pro v1.0, Ryzen AI Max+ 395 | Intel E610-XT2 Ethernet and a P-series BIOS | Outside the catalog |
| GTR9 Pro, Ryzen AI Max+ 495 | Different processor and platform | Outside the catalog |

Check the installed BIOS version and board identification before using a row. Beelink lists **GTRPR07** specifically for the new-NIC v2.2 revision on the GTRPR0X branch. An Ethernet device is a useful cross-check. Firmware update eligibility depends on the vendor instructions for the exact installed revision and update package. [Beelink revision notes, item 29](https://www.bee-link.com/blogs/all/bios-update-summary-for-q1-2026).

The supplied version 1.8.2 PDF is the source for the setting rows, form names, and default marks in this edition. Its SHA-256 is `6502a97958a96b79ea6004a632a5595bd0df5312f41288de30a00f782c717b44`, matching the digest in its README. The supplied source ZIP records revision `952534f76e5d02bbb36de93e7eaf2dbecc2d5673`.

The original author reports a SHA-256 match for six Setup-bearing modules across GTRPRPI1001C and GTRPR07. The release archive contains the resulting catalog. It omits the original firmware images, individual module digests and extraction/build inputs needed to repeat that comparison. Consult Appendix B, p. 50, for provenance and Appendix C, p. 51, for sources.

## Catalog coverage

| Chapter | Form-set | First page | Forms | Logical settings | Printed rows |
| --- | --- | ---: | ---: | ---: | ---: |
| Aptio Setup | Setup | 5 | 35 | 161 | 161 |
| AMD CBS | CbsSetupDxe | 12 | 51 | 318 | 318 |
| AMD PBS | AmdPbsSetupDxe | 26 | 14 | 202 | 202 |
| AMD Overclocking | AodDxe | 33 | 28 | 153 | 153 |
| AMD PMF | AmdCpmPmfBoardDxe | 43 | 28 | 139 | 49 |
| DASH/ASF | DashManagementDxe | 46 | 1 | 8 | 8 |
| RAIDXpert2 | RAID | 47 | 29 | 29 | 27 |
| **Total** | **7 form-sets** | | **186** | **1,010** | **918** |

The total counts settings in each form, including repeated forms. The PDF prints **918 setting rows**. Seventeen additional forms point to a printed counterpart, accounting for the other 92 settings. The 15 repeated APTS State Index forms account for 90 settings. Two RAIDXpert2 forms account for the remaining two. The form index covers all 186 forms. The setting index links **all 918 printed occurrences**. There are 882 distinct label-and-page pairs. For the 25 pairs with more than one row, the index adds a position in printed order. For example, the eight Output Select rows on page 8 are numbered 1/8 through 8/8.

Appendix A, p. 49, identifies shared-driver forms, including network-stack menus and four targets referenced by Setup. Action and confirmation dialogs, firmware update flows, and runtime-generated choices such as boot-device lists are outside the row count.

## Read a catalog row

| Field | How to read it |
| --- | --- |
| Setting and type | The name follows the firmware spelling. The type identifies a selection, a number, a text field or another input. Gray lines list submenu prompts and information fields. |
| Encoded choice | Square brackets show a stored option code. Read the displayed value and its unit separately. On page 38, for example, the `1X` PBO scalar has code `[0x64]`. |
| Numeric range | The row lists the minimum, maximum, increment and default where the source supplies them. Use the printed scale. Two fan PWM fields on page 24 have raw maxima of 101 and 102. |
| Long selection list | Lists with 12 or more choices show the option count, endpoints and, where available, the default. |
| Default marker | A blue square marks a compiled Standard Default. There are 988 marks across 1,010 logical settings and 896 across the 918 printed rows. A saved value, an `Auto` policy and a driver's active state may differ. |
| Visibility | Firmware conditions, attached devices and operating mode determine which rows and runtime choices appear on the unit. |

Three cases need the live system to resolve them.

- **Unknown connector.** On page 8, eight `Output Select` rows mark `Unknown Device [0x0]`. Other codes have the same label. Check the available outputs on the unit.
- **Ambiguous unit.** On pages 21–22, the HID SPI speed fields reproduce `33HMz` and `22NMz`. Those strings alone do not establish a clock rate.
- **RAID device range.** On page 48, three selectors place a square after an entire range. Verify the device identity and capacity in the live utility before acting on an array or disk.

Appendix A, page 49, explains these conventions with examples from the catalog.

### Editorial markers

| Tag | Interpretation | Logical settings | Printed rows |
| --- | --- | ---: | ---: |
| **REVIEW** | Examine the workload and supporting evidence before deciding on a value. | 5 | 5 |
| **TUNE** | A workload-specific control. Any comparison needs a measured baseline. | 377 | 287 |
| **KEEP** | The editorial guidance favors keeping the documented default. | 55 | 55 |
| **Total** | | **437** | **347** |

An unmarked row has no performance commentary. It may still control boot, storage or security. Retain the original selection in the worksheet before testing a change.

### Platform notes

- **IOMMU and NPU.** Firmware availability, the kernel's default DMA domain, driver binding and device isolation are separate observations. The earlier CachyOS host profile reports `iommu=pt`. Appendix G checks the boot arguments, the default DMA domain exposed for each group, and the NPU's driver binding separately. A default domain alone does not establish each active device or process mapping. [Linux kernel parameters](https://docs.kernel.org/admin-guide/kernel-parameters.html) · [Group-type ABI](https://github.com/torvalds/linux/blob/master/Documentation/ABI/testing/sysfs-kernel-iommu_groups).
- **Graphics memory.** The catalog lists `96G` as the compiled UMA frame-buffer default. The author's earlier host profile reports a `32G` reservation. AMD’s ROCm 7.2 guide gives 0.5 GB as an example for a Linux compute configuration that also uses shared GPU memory. Graphics APIs, applications and memory pressure affect the appropriate allocation. [AMD ROCm 7.2 Strix Halo guidance](https://rocm.docs.amd.com/en/docs-7.2.0/how-to/system-optimization/strixhalo.html).
- **Power and temperature.** The catalog lists `120W` as the compiled System Configuration default and exposes `140W` as a selectable profile. The original host notes record manual SPL and PPT controls with sustained, fast and slow limits of 85,000 mW, STAPM boost disabled under its override, and `TjMax` at `0x5A` (90 °C). AMD lists a configurable TDP of 45–120 W and a 100 °C maximum operating temperature for the 395. A manually entered power limit, an advertised system mode, and a processor specification describe different quantities. [AMD Ryzen AI Max+ 395 specifications](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html).
- **Idle, PCIe and sleep.** CPU idle-state limits depend on the active driver. PCIe power behavior depends on firmware, the OS and both ends of the link. Appendix G lists the idle states exposed for CPU0 and the installed systemd sleep targets. A masked sleep target describes a system sleep path. Device runtime power management has its own controls.

The PDF includes searchable text, chapter and form bookmarks, tagged headings and tables, and descriptive links. All 67 pages have tagged content. The audit checked the structure and reading order. Independent PDF/UA certification is outside the scope of those checks.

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
printf '%s  %s\n' a5ea3efa04f92a26600df08e4e6c163e94e9abcbee98b47e115c9cc2499c7cb2 GTR9Pro_BIOS_Settings.pdf | sha256sum --check
```

Expected output for version 1.9.2

```text
GTR9Pro_BIOS_Settings.pdf: OK
```
