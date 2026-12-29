# Changelog

All notable changes to this project are documented in this file.
This changelog follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).
The Beelink GTR9 Pro reference and the BIOS use separate version numbers. Historical `-r1` and `-r2` suffixes denote post-hoc archive disambiguation rather than SemVer pre-releases.

Versions 1.14.1 through 1.14.6 are local archive revisions. The Unreleased link compares the public repository with its 1.14.0 snapshot.

## [Unreleased]

## 1.14.6 - 2026-12-29

### Fixed

- Kept words separated across wrapped lines in the accessible text. Preserved the spoken default and recommendation labels. Named all 26 command lines for assistive technology. Added dividers to the recommendation chart for grayscale printing. Clarified the reading order of both columns in the form and setting indexes.
- Corrected the [IOMMU filter](GTR9Pro_BIOS_Settings.pdf#page=98) for kernel whitespace byte `0xA0`. The filter now excludes arguments containing controls, non-ASCII bytes or spaces. Restored the redaction warning. Clarified how to interpret Secure Boot modes, CPU idle flags and counter resets.
- Distinguished automatic startup duty from the manual fan example, corrected the [fan default heading](GTR9Pro_BIOS_Settings.pdf#page=81) and identified the hidden system-fan changes in GTRPR09. Qualified the historical STAPM selections and the [function 9 slider mapping](GTR9Pro_BIOS_Settings.pdf#page=71).
- Clarified when controls are hidden, disabled or shared across declarations in Aptio, CBS, PBS, AMD Overclocking and PMF. Distinguished firmware display formats, bounds and help text from measured hardware behavior.
- Corrected the scope of [DASH and ASF fields](GTR9Pro_BIOS_Settings.pdf#page=72), array creation and disk selection conditions. Flagged misleading bulk selection help in [Delete Array](GTR9Pro_BIOS_Settings.pdf#page=75).

### Added

- Compared [four Intel E610 packages](README.md#intel-e610-packages) and [two PRO 495 packages](README.md#ryzen-ai-max-pro-495-packages). Documented the second Network Stack declaration and the different UMA defaults. Retained GTRPRPI1001C as the source of all 918 printed settings.
- Added read-only [CPU, storage and link checks](README.md#check-cpu-storage-and-links) and a [systemd activity check](README.md#check-sleep-target-activity). Distinguished the dashboard’s temporary-mask handling from the verifier’s persistence check.
- Reconciled the [companion documentation](README.md#companion-repositories) with the firmware records. Updated the [verification scope](README.md#verification-scope) and [PDF digest](README.md#verify-the-pdf).

## 1.14.5 - 2026-12-28

### Fixed

- Corrected the [Save & Exit count](GTR9Pro_BIOS_Settings.pdf#page=77). The 91 inputs are disabled numeric fields. Boot Override uses a reference. Reconciled all 1,819 declarations with the printed rows and omitted forms.
- Scoped the [Fish loops](GTR9Pro_BIOS_Settings.pdf#page=98) so they preserve existing variables. Selected only the five profile sleep targets and kept `masked-runtime` readable on narrow terminals.
- Kept both `STT_SKIN_TEMPERATURE_LIMIT` identifiers searchable in the [settings table](GTR9Pro_BIOS_Settings.pdf#page=37). Matched six default markers and the legend to the other markers.
- Included GTRPR05 in the automatic flash warning and the package digest reference on [pages 78–79](GTR9Pro_BIOS_Settings.pdf#page=78).

### Added

- Documented [menu dependencies](README.md#why-a-control-may-be-unavailable), the internal fan default selector, the PCI setup warning and the GTRPR09 power button question reassignment. Identified the PRO 495 graphics variant and distinguished firmware help from the marked defaults for Aggressor Channel, Audio IOs and Pluton UART.
- Clarified the [companion profiles](README.md#companion-repositories), including the STAPM label and code mismatch, mask persistence and kernel parameter handling.
- Expanded the descriptions of figures 2.1 and 6.1 with memory accounting guidance and driver row counts. The catalog retains 918 rows and the same defaults and recommendation categories.

## 1.14.4 - 2026-12-28

### Fixed

- Repaired [page 98](GTR9Pro_BIOS_Settings.pdf#page=98) parsing of quoted, multiline arguments. Kept IOMMU members visible when a domain type cannot be read. Requested the C locale for bootctl and moved the shared TTM reading outside the GPU loop.
- Distinguished CPU idle governor selection from hardware behavior and identified the state charged for a failed entry. Expanded the Linux source ranges for timer fallback and PerfOpt eligibility.
- Clarified Combo CBS, SCPC, GPU translation, thermal and anti-rollback conditions. Distinguished the XHCI4 label from a USB4 port map and the two RAID disk selection paths.
- Replaced two unavailable manual links, targeted four cross-references at the relevant sections, adjusted spacing on five pages and expanded three figure descriptions. Rejoined 26 split table rows and 63 paragraph continuations in the PDF tags.

### Added

- Checked the three primary images against fresh extractions. Documented the 16 additional GTRPR09 declarations, the separate [GTRPR05 comparison](README.md#historical-comparison-with-gtrpr05) and the automatic flash warning. The 918 catalog rows retain their prompts, options, default markers and recommendation categories.
- Added the system page size and GTT usage to the Linux checks. Updated the [verification scope](README.md#verification-scope) and [PDF checksum](README.md#verify-the-pdf).

## 1.14.3 - 2026-12-28

### Fixed

- Corrected the [page 98](GTR9Pro_BIOS_Settings.pdf#page=98) filter for quoted arguments, whitespace, the init separator, both AMD IOMMU spellings and `iommu.strict`. Preserved the boot loader and stub headings when systemd colors are forced.
- Linked the PerfOpt eligibility test separately from the optional enable step. Distinguished GTT capacity from usage, labeled binary units in Figure 2.1 and explained the repeated TTM value on multi-GPU systems.
- Distinguished ECO Mode from the System Configuration selector on page 34. Qualified fan hysteresis advice and clarified CPU idle, AVX-512, watchdog and sleep instructions.
- Added Windows TPM clearing guidance and BitLocker update precautions. Clarified when to keep the installed storage setting.
- Gave 1,256 index entries explicit page labels. The other 34 already identify the page and occurrence. Clarified the spoken distinction between firmware options, standard defaults and all 918 recommendations.
- Expanded the clickable area of all 400 footer links. Improved navigation labels and figure descriptions, restored details in the Global C-state link and identified row headers on pages 99 and 100.
- Restored the original inline example in the 1.12.0 history. Clarified the difference between the systemd STATE and PRESET columns.
- Updated the [verification scope](README.md#verification-scope) and [PDF checksum](README.md#verify-the-pdf). Firmware labels, option codes, marked defaults, recommendation categories and page numbers are unchanged.

## 1.14.2 - 2026-12-28

### Fixed

- Corrected the PBS example on pages 54 and 97. Question `0x94` changes from a touchpad address to a SoundWire selector. The shifted IDs include non-audio controls.
- Distinguished 130 forms with printed settings from 56 additional indexed forms and 16 omitted forms. Figure 0.1 identifies the eight drivers on page 72 as a subset of 17 compared drivers.
- Added the Setup key and fan menu path. Clarified the order of fan startup checks and distinguished two separate thermal controls.
- Repaired the low-contrast TPM recovery warning on page 9. Clarified the active TPM provider, Secure Boot policy, fuse values, ASF startup timers and NVMe cache settings.
- Corrected the description of the TTM page threshold and qualified the ROCm compatibility guidance. Page 98 now lists IOMMU group members and distinguishes boot loader and stub names.
- Distinguished USB controllers from ports, separated UART enablement from legacy address selection, and clarified fallback boot classes and the discrete GPU switch.
- Distinguished voltage and timing sweep codes and clarified sustained and peak current limits on the SOC and SR rails.
- Clarified AMD RAID support for internal drives, Thunderbolt exclusions and cache settings. Added checks for array size, visibility and power protection.
- Reflowed four line-end hyphens on pages 58, 69 and 70 so copied text preserves the original words. Matched the content stream order to the tag order for all 100 pages.
- Updated 25 navigation targets, including links to individual controls. Repaired outdated source descriptions in the PDF tags and annotation text.
- Aligned the order of figures, source rows and keyboard links with their position on the page. Tagged 13 additional tables with headers and gave each of the 26 Fish command lines its own code tag.
- Updated the [verification notes](README.md#verification-scope) and the [PDF digest](README.md#verify-the-pdf). All 918 rows retain their setting names, options and recommendation categories.

## 1.14.1 - 2026-12-28

### Fixed

- Corrected the indexed form counts in Figures 0.2 and E.1 and the ranges in Figure E.1. Pages 7 and 84 now use the 186 indexed forms. AMD Overclocking and RAID share IDs `0x100` and `0x110`.
- Distinguished all 1,819 input declarations from the 984 that map to 918 catalog rows. Corrected the description of the 16 omitted forms. Four of them contain input declarations.
- Restored UEFIExtract A77 as the extraction tool on page 4. Corrected the attribution of FIPS ROM to AMD PBS, the 90 repeated PMF fields and the RAID driver labels on page 72.
- Corrected the 15 USB notes on page 32 and clarified SEV, GPIO, graphics memory, curve controls and PMF behavior. Preserved the compiled prompts and option codes.
- Replaced the interpolated fan curve with documented thresholds and both conditional startup values. Removed the unconfirmed audio-jack reset procedure and distinguished CMOS, Secure Boot and TPM actions on page 100.
- Removed unsupported claims about fixed Ethernet addresses, the cause of a missing controller, USB4 throughput, guaranteed memory allocations, a required firmware threshold and automatic IOMMU policy.
- Corrected the Linux v7.4 CPU idle link to cover lines 307 and 338. Limited the page 98 output to selected boot fields and distinguished byte totals from a page limit.

### Changed

- Redrew the 12 vector figures and updated their alternative descriptions. Removed duplicate chapter labels on the cover and inset the chapter markers. Kept the original pagination and navigation.
- Matched the [companion project versions](README.md#companion-repositories) to dated snapshots. Pinned the 1.14.0 comparison and distinguished the two historical 1.3.6 records.
- Updated the [verification instructions](README.md#verify-the-pdf) and PDF digest. The [verification scope](README.md#verification-scope) records the limits of the archive, command and accessibility checks.

Earlier entries describe their respective releases. Use the corrected instructions in the current PDF and README when working on hardware.

## [1.14.0] - 2026-12-27

### Added

- Upgraded [page 1](GTR9Pro_BIOS_Settings.pdf#page=1) cover art into two bounded ISO 14289-1 `PDF/UA-1` `<Figure>` plates: a chamfered `Strix Halo` FP11 v2.2 MCM cutaway with wafer reticle micro-grid and concentric fiducials (`2× 8-core Zen 5` CCDs with `32 MB L3` each, dual-trace `GMI3` links, central `40-CU Radeon 8060S` `gfx1151` IOD with `2 MB L2` and `32 MB MALL`, `XDNA 2` NPU, `256-bit LPDDR5X-8000` PHY, perimeter BGA pads) and a dual-trace 7-node HII register backplane wired with seven tagged `/GoTo` chapter-launcher `<Link>` cards.
- Added ten pure-vector WCAG 2.2 AAA + SC 1.4.11 architectural `<Figure>` schematics across open chapter and appendix canvases without altering pagination: `Figure 0.1` HII/IFR extraction pipeline ([page 4](GTR9Pro_BIOS_Settings.pdf#page=4)), `Figure 0.2` HII form-set row density and IFR scope reconciliation ([page 7](GTR9Pro_BIOS_Settings.pdf#page=7)), `Figure 1.1` `CPU Smart Fan1` PWM transfer curve and rear-jack `CLR CMOS` recovery ([page 19](GTR9Pro_BIOS_Settings.pdf#page=19)), `Figure 2.1` 128 GiB `UMA`/`TTM` memory map and `IOMMU PerfOpt` routing ([page 40](GTR9Pro_BIOS_Settings.pdf#page=40)), `Figure 3.1` v2.2 `RTL8127` (`00:02.1` / `00:03.2`) `$A26` reset topology vs. v1.0 `E610-XT2` ([page 54](GTR9Pro_BIOS_Settings.pdf#page=54)), `Figure 5.1` AMD PMF `APTS` 16-state NVRAM mirror map ([page 71](GTR9Pro_BIOS_Settings.pdf#page=71)), `Figure 6.1` 8-driver `PE32` evolution matrix ([page 72](GTR9Pro_BIOS_Settings.pdf#page=72)), `Figure 7.1` dual-NVMe storage and pre-boot key recovery ([page 76](GTR9Pro_BIOS_Settings.pdf#page=76)), `Figure E.1` hex form-ID namespace map ([page 84](GTR9Pro_BIOS_Settings.pdf#page=84)) and `Figure I.1` pre-boot fault triage matrix ([page 100](GTR9Pro_BIOS_Settings.pdf#page=100)).
- Added a unified 7-chapter semantic visual navigation system (`/Artifact` tagged, `>= 8.1:1` AAA text and `>= 3.5:1` SC 1.4.11 border contrast) comprising [page 3](GTR9Pro_BIOS_Settings.pdf#page=3) TOC color swatches, vertical chapter-opener pillars and accented divider rules ([pages 8, 20, 41, 55, 67, 72, 73](GTR9Pro_BIOS_Settings.pdf#page=8)), stepped outer-margin thumb-index tabs across all 69 catalog pages ([pages 8–76](GTR9Pro_BIOS_Settings.pdf#page=8)), and `SIL Open Font License 1.1` attribution for embedded `Liberation Sans` and `Liberation Mono` subsets in [README.md](README.md).
- Added practitioner operational safeguards in [README.md](README.md) and [GTR9Pro_BIOS_Settings.pdf](GTR9Pro_BIOS_Settings.pdf) covering rear 3.5 mm audio-jack `CLR CMOS` pinhole recovery, primary (`00:02.1`) and secondary (`00:03.2`) `RTL8127` root-port topology alongside `r8169` (`6.18` / `6.17.11` suspend fix, `7.4` MSI-X RSS) and `r8127` DKMS `D3hot` checks, the 4 KiB `ttm.pages_limit` formula (`GiB × 262,144`), `CachyOS` `7.3.8+` `#1068` `IOMMU PerfOpt` tracking, a clickable `Linux · cpuidle.c (v7.4)` `#L313`/`#L352` row on [page 80](GTR9Pro_BIOS_Settings.pdf#page=80), visible `Ryan Musante` authorship on [pages 2](GTR9Pro_BIOS_Settings.pdf#page=2) and [79](GTR9Pro_BIOS_Settings.pdf#page=79), and Catalog `/PageLabels` (`1–100`).

### Changed

- Rebalanced vertical heading clearance and added `#07565A` left accent rails with `#738492` SC 1.4.11 borders across all five Fish `<Code>` blocks on [page 98](GTR9Pro_BIOS_Settings.pdf#page=98), synchronized [page 98](GTR9Pro_BIOS_Settings.pdf#page=98) captions (`r8169 6.18 / 6.17.11+`, `CachyOS 7.3.8+` `PerfOpt`, `amd_iommu=off`, `GiB × 262,144`, `Linux 6.15+`), equalized peer table-row and bullet prose density across [README.md](README.md), standardized `Fish` prose casing across [pages 3, 80, 98](GTR9Pro_BIOS_Settings.pdf#page=3) and [README.md](README.md), and updated the linearized `PDF 1.7` SHA-256 digest.

### Fixed

- Wrapped all twelve PDF `<Figure>` bounding boxes in ISO 32000-1 / ISO 14289-1 Layout attribute dictionaries (`/A << /O /Layout /BBox [...] >>`), populated XMP `dc:subject`, set `/F 4` (`Print`) across all `1,839` `/Link` annotations, darkened `171` `#D5D9DF` table-top hairline frames to `#738492` (`>= 3.53:1` SC 1.4.11), corrected `amdgpu.gttsize` deprecation to Linux `6.15+` on [pages 31, 40, 98](GTR9Pro_BIOS_Settings.pdf#page=31) and [README.md](README.md), aligned [page 4](GTR9Pro_BIOS_Settings.pdf#page=4) `Memory timing` link text and `<Link>` metadata with its `Tcl Ctrl` [page 23](GTR9Pro_BIOS_Settings.pdf#page=23) target, normalized four straight editorial apostrophes (`controller’s`) on [page 58](GTR9Pro_BIOS_Settings.pdf#page=58), updated redirecting Creative Commons wiki links to canonical URLs, pinned `[1.13.0]` to `b371e772a89245dfcc54bef5e1958848ed281415` and added the missing blank line before footer link definitions.

## [1.13.0] - 2026-12-27

### Added

- Added pure-vector dual-zone architectural cover art on [page 1](GTR9Pro_BIOS_Settings.pdf#page=1): a PDF/UA-1 tagged `<Figure>` (`Alt` + `BBox`, WCAG 2.2 AAA + SC 1.4.11 compliant) depicting the Beelink GTR9 Pro v2.2 `Ryzen AI Max+ 395` Strix Halo SoC (`2× 8-core Zen 5` CCDs, `Radeon 8060S` `gfx1151` 40-CU array, `XDNA 2` NPU, `256-bit LPDDR5X-8000` channels, dual `RTL8127` 10GbE, dual `USB4` and `PCIe 4.0`) paired with a lower 7-node UEFI form-set register bus schematic (`0x2710`, `0x7000`, `0x000B`, `0x0098`, `0x0064`, `0x0034`, `0x0001`).
- Added a tagged `AMD PBS revision deltas and v2.2 platform constraints` reference table and NVRAM offset safety callout on [page 54](GTR9Pro_BIOS_Settings.pdf#page=54), balancing chapter-end vertical density (`47.0%` → `~79%`) while documenting `GTRPR09` `SoundWire` question-ID shifts (`0x94–0xC1` → `0xA1–0xCE`), v2.2 AMD CPM `$A26` `GpioGroupId 0x13` (`00:03.2` `RTL8127` warm-reset dropout) and retimer/debug bring-up limits.
- Added practitioner technical notes in [GTR9Pro_BIOS_Settings.pdf](GTR9Pro_BIOS_Settings.pdf) and [README.md](README.md) covering [AMD-SB-7055](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7055.html) (`CVE-2025-62626`) for `GTRP112` `RDSEED` ([pages 78](GTR9Pro_BIOS_Settings.pdf#page=78) and [80](GTR9Pro_BIOS_Settings.pdf#page=80)), Linux `7.4+` AMD IOMMU `PerfOpt` (`CachyOS 7.3.8+`) and `amd_iommu=off` caveats ([pages 30](GTR9Pro_BIOS_Settings.pdf#page=30) and [98](GTR9Pro_BIOS_Settings.pdf#page=98)), `amdgpu.gttsize` deprecation (`7.3-rc4+`), `amd-smi set --mem-carveout` and `ROCm#5590` ([page 31](GTR9Pro_BIOS_Settings.pdf#page=31)), non-ErP standby behavior and `GTRPR09` rear USB4 `~20 Gbps` cap reports ([page 33](GTR9Pro_BIOS_Settings.pdf#page=33)), `ROCm/TheRock#8709` concurrent GPU+NPU `MC28` Data Fabric MCE guidance ([page 59](GTR9Pro_BIOS_Settings.pdf#page=59)), unprivileged CPU microcode and `r8127` DKMS checks ([page 98](GTR9Pro_BIOS_Settings.pdf#page=98)), `KB5085046` offline recovery parity ([page 100](GTR9Pro_BIOS_Settings.pdf#page=100)) and firmware-vs-prose label conventions ([page 2](GTR9Pro_BIOS_Settings.pdf#page=2)).
- Added dedicated clickable PDF/UA-1 `/URI` rows on [page 80](GTR9Pro_BIOS_Settings.pdf#page=80) for [UEFITool 0.40.0](https://github.com/LongSoft/UEFITool/releases/tag/0.40.0) and [AMD Security Bulletin AMD-SB-7055](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7055.html), and added `qpdf --check` and `pdfinfo` verification commands to [README.md](README.md).

### Changed

- Widened vertical clearance below all five Fish `<Code>` blocks on [page 98](GTR9Pro_BIOS_Settings.pdf#page=98) (`4.7pt` → `8.2pt`), synchronized running footers, XMP and `/Info` metadata to `1.13.0` (`27 December 2026`), re-linearized [GTR9Pro_BIOS_Settings.pdf](GTR9Pro_BIOS_Settings.pdf) (`qpdf --linearize`) and updated the SHA-256 verification digest in [README.md](README.md).

### Fixed

- Pinned `[1.12.0]` to commit `12fa94192a91631a5bc7a86ef6da972d89278749`, advanced `[Unreleased]` and `[1.13.0]` comparison bases, removed unlinked literal brackets from 51 pre-tag historical headings lacking footer link targets, and corrected the `#738492` thin-rule contrast ratio notation (`3.86:1` on white).

## [1.12.0] - 2026-12-26

### Added

- Added the solid diamond glyph (`◆`) to `CHANGE` in the Reader Guide legend on [page 2](GTR9Pro_BIOS_Settings.pdf#page=2) and all five `CHANGE` catalog rows on pages [31](GTR9Pro_BIOS_Settings.pdf#page=31), [60](GTR9Pro_BIOS_Settings.pdf#page=60) and [61](GTR9Pro_BIOS_Settings.pdf#page=61) (with PDF/UA-1 `<Span Alt="CHANGE">` tagging matching `▲ TUNE` and `● KEEP`) so every recommendation tier pairs color with a distinct geometric symbol.
- Added Beelink’s [AC power-loss recovery guide](https://doc.bee-link.com.cn/books/gtr9-pro-bios/page/gtr9-pro) as a zebra-shaded, tagged, clickable 17th source entry in Appendix C on [page 79](GTR9Pro_BIOS_Settings.pdf#page=79) and linked `Ac Power Loss Options` on [page 33](GTR9Pro_BIOS_Settings.pdf#page=33) from [README.md](README.md).
- Recorded vendor **AGESA 1.0.0.2b** attribution for `GTRPR09` (from Beelink’s `GTR9---GTRPR09--Upgrade-AGESA-to-1_0_0_2b-Use-USB-to-flash-BIOS-.pdf`) and `GTRP112` `RDSEED` applicability (`GTRP1XX` Intel E610 boards only) on [page 78](GTR9Pro_BIOS_Settings.pdf#page=78) (synchronizing both visible text and PDF/UA-1 `<Link>` `/Alt` metadata) and in [README.md](README.md).
- Added mainline NIC driver context (`r8169` on Linux 6.16+/6.18+/7.4 for `10ec:8127`; `ixgbe` on Linux 6.14+ for `8086:57b0`), `mem_info_vis_vram_total` and `/sys/module/ttm/parameters/pages_limit` inspection on [page 98](GTR9Pro_BIOS_Settings.pdf#page=98), and `systemd-pcrlock` plus Microsoft `SecureBootRecovery.efi` (KB5085046) recovery guidance on [page 100](GTR9Pro_BIOS_Settings.pdf#page=100).
- Added `## [Unreleased]`, bracketed Keep a Changelog 1.1.0 release headings across all historical entries and verified commit comparison links at the footer of this file.

### Changed

- Linearized [GTR9Pro_BIOS_Settings.pdf](GTR9Pro_BIOS_Settings.pdf) (`qpdf --linearize`, Fast Web View `PDF 1.7`, ISO 14289-1 `PDF/UA-1` `106/106` veraPDF rules passed) and updated `sha256sum --check --strict -` verification in [README.md](README.md).
- Unified first-party authorship (`Ryan Musante`) and host phrasing across [README.md](README.md), [page 1](GTR9Pro_BIOS_Settings.pdf#page=1), [page 2](GTR9Pro_BIOS_Settings.pdf#page=2), [page 79](GTR9Pro_BIOS_Settings.pdf#page=79) and PDF XMP/`Info` metadata, and cross-referenced the current `7.312.0` CachyOS GTR9 Pro workstation suite (`ry-install`, `ry-verify`, `cachyos-tuning-audit`) alongside historical `1.10.3` observations.
- Replaced volatile `codebrowser.dev` line anchors and mutable `torvalds/linux` `master` links in [README.md](README.md) and [page 80](GTR9Pro_BIOS_Settings.pdf#page=80) with immutable Linux `v7.4` tag permalinks (`cpuidle.c#L313` for `usage` and `#L352` for `rejected`), and noted [UEFITool 0.40.0](https://github.com/LongSoft/UEFITool/releases/tag/0.40.0) superseding `UEFIExtract A77`.
- Hardened 100% of PDF text contrast across both white and pastel callout/row surfaces to WCAG 2.2 AAA (`>= 7.06:1`), raised structural thin-rule divider contrast to WCAG 2.2 SC 1.4.11 (`#738492`, `3.86:1` on white, `3.53:1` on `#F3F5F8`), raised the `6.79pt` table-header floor to `7.5pt`, applied uniform `0.85 Tc` character tracking across all uppercase section eyebrows, and packaged the archive with standard POSIX permissions (`0755`/`0644`).

### Removed

- Removed duplicate embedded font subsets (`PRBNAA+LiberationSans-Bold` and `PRBNBA+LiberationSans`) so all 100 pages share three unified font subsets (`LiberationSans-Bold`, `LiberationSans` and `LiberationMono`).
- Removed the non-standard 18-line top preamble from [LICENSE](LICENSE) (relocating third-party firmware, setup-string and trademark exclusions to [README.md](README.md)) so GitHub’s SPDX license detector classifies the repository cleanly as `CC-BY-4.0`.
- Removed artificial inter-letter ASCII spaces from eyebrow headings (`NAVIGATION`, `CHAPTER 01`–`07`, `APPENDIX E`–`I`) and replaced unredacted `cat /proc/cmdline` on [page 98](GTR9Pro_BIOS_Settings.pdf#page=98) with an inline Fish `UUID`/`PARTUUID`/`luks` redaction pipeline.

### Fixed

- Restored all **14** dropped `²` glyphs (`I²C`, previously rendered as `I C`) across pages [31](GTR9Pro_BIOS_Settings.pdf#page=31), [32](GTR9Pro_BIOS_Settings.pdf#page=32), [46](GTR9Pro_BIOS_Settings.pdf#page=46), [51](GTR9Pro_BIOS_Settings.pdf#page=51), [53](GTR9Pro_BIOS_Settings.pdf#page=53) and [54](GTR9Pro_BIOS_Settings.pdf#page=54), and restored the dropped `×` multiplication sign in `200 × 10 ms = 2 s` (`Time for Blank Screen (10ms)`) on [page 54](GTR9Pro_BIOS_Settings.pdf#page=54).
- Widened two-column index `/Link` hitboxes across pages [5–7](GTR9Pro_BIOS_Settings.pdf#page=5) and [82–97](GTR9Pro_BIOS_Settings.pdf#page=82) so right-aligned two-digit page numbers (`11`) sit completely inside their clickable bounds.
- Fixed the terminology link in [README.md](README.md) (`#page=80` → `#page=81`) so it targets Appendix D (*Glossary and fan control example*) rather than Appendix C, and added glossary and AC power-loss discovery rows directly to *Find a setting*.

## [1.11.3] - 2026-12-16

### Changed

- Replaced the blank configuration worksheet on page 81 with an example of the two conditional CPU fan startup values. Updated navigation and recovery guidance.
- Reworked the catalog notes to identify manual timing defaults, distinguish processor and DRAM termination, and name the frequency and temperature bands used by Curve Shaper.
- Cross-referenced the two manual CAS latency values on pages 24 and 56. Added worked SPI divisor examples on page 34 and clarified the conditions for manual PPT limits.
- Updated the Linux guidance for AMD RDNA 3.5, IOMMU policies and XDNA driver checks. Added a read-only fish example to compare CPU0 measurements.
- Distinguished the two meanings of SPL. Clarified which CPU idle state receives each counter update and how AMD’s ROCm compatibility table applies to distribution packages.
- Distinguished the archived 1.11.1 extraction from the current Beelink listings and added exact package sizes from that extraction.

### Fixed

- Moved the entries for appendices H and I directly after G when copying text from page 3. The visual layout and tagged reading order are unchanged.
- Repaired 328 shared navigation annotations so each belongs to the correct page and accessibility record. Added 20 missing accessibility descriptions and aligned 34 repeated-setting labels with their occurrence numbers.
- Limited the page 20 link in the Global C-state Control callout on page 78 to the setting heading. The Linux checks links open page 98.
- Restored the missing named destinations for appendices H and I. Improved contrast for default markers and balanced line breaks in the advice column.
- Clarified how to distinguish a selected sleep mode from successful suspend. Added the separate rejected-request counter on page 98 and units for the worked example on page 99.
- Reconciled the 918 setting records and 30 digest entries with the [archived records](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/427d10061d1fd48dfbab573d04f07697d919a900). The document remains at 100 pages. Hardware behavior and firmware signatures require separate verification.
- Flagged the superseded System Configuration and SM3_256 codes in the 1.6.5 record. Explained the punctuation retained in the current RAID form title.

## 1.11.2-r2 - 2026-12-16

Expanded 100-page edition of release 1.11.2.

### Added

- Expanded the [reference](GTR9Pro_BIOS_Settings.pdf) from 98 to 100 pages without moving the 918 settings.
- Added [two Linux idle readings](GTR9Pro_BIOS_Settings.pdf#page=99) to distinguish CPU activity, the selected sleep mode and systemd policy.
- Added [recovery guidance](GTR9Pro_BIOS_Settings.pdf#page=100) for bootloader rejection, a BitLocker prompt and a failed TPM unlock on LUKS2.
- Added onboard PCI ID examples for Intel E610 and Realtek RTL8127 boards and linked vendor guidance on fans, power, NVMe RAID and shared graphics memory.

### Changed

- Clarified the GTRPR0X restriction for GTRPR07 and GTRPR09 and the USB guides listed beside the `WinFlash` archives. A matching Ethernet controller alone cannot establish flash compatibility.
- Confirmed the three ZIP names, dates and listed sizes. Distinguished ZIP dates from folder dates and restored the GTRPR07 and GTRPR09 ROM paths.
- Specified Beelink’s minimum recommended fan start PWM of 65 decimal in Automatic Mode.
- Clarified watts, milliwatts and seconds on pages 34–35. Distinguished the 90 °C firmware threshold from AMD’s 100 °C processor limit.
- Explained why the catalog shows six field types while the extraction counts seven. Checked all 918 entries and 30 firmware and driver digests against the 1.11.1 records.

## 1.11.2 - 2026-12-15

### Added

- Added product and PCI driver checks on page 98. Distinguished reported CPU0 idle entries from estimated time in each state.

### Changed

- Distinguished AMD’s 55 W default TDP and 45–120 W configurable range from Beelink’s Performance profile. A profile rating cannot establish safe manual limits.
- Clarified available and selected ACPI sleep modes on page 10.
- Separated the earlier firmware extraction from a review of 46 snapshots, including 28 distinct PDFs and 10 Word documents.
- Updated the separate research index with filters, page links and release records. This distribution excludes the index.

### Removed

- Omitted the Content Credentials of the [1.11.1 original](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/427d10061d1fd48dfbab573d04f07697d919a900) from the revised PDF.

### Fixed

- Improved contrast for all five CHANGE labels on pages 31, 60 and 61 and restored spacing in crowded rows.
- Reordered opening bookmarks and restored the title, author and accessibility metadata.

## [1.11.1] - 2026-12-12

### Added

- Added text alternatives for default and category symbols, grouped Linux commands and linked settings back to the index.

### Changed

- Clarified date and time templates, conditional fan defaults, USB slots, the hidden debug menu and Fast Boot storage behavior.
- Explained when SVM, Opcache and DMA controls become read-only, the SEV-ES identifier limit and the GTRPR09 FIPS condition.
- Distinguished vendor ZIP dates from firmware build dates. The standalone and packaged PDFs shared a SHA-256 digest and Content Credentials.

### Fixed

- Identified the two repeated RAID forms in historical counts.
- Made package names, hashes, SoundWire changes and wrapped setting names searchable.

## 1.11.0 - 2026-12-12

This independent revision used the [1.10.3 snapshot](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/a2280178c53c4e3e66c9a5034155dea067689d99).

### Added

- Added guidance on conflicting labels, bounds and help on page 66.
- Recorded GTRPR09 differences on page 97 after comparing 17 PE32 sections in each of three firmware images.
- Restored 12 entries from the [archived 1.4.0 changelog](https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/c6072f9c7b7ba31555f25f795303dfe8a29ee24c/CHANGELOG.md).

### Changed

- Matched 918 settings and 900 Standard Default marks to the English GTRPRPI1001C forms. Distinguished 186 indexed forms from 202 declarations in seven form sets.
- Revised 355 recommendations or explanations covering fan modes, boot lists, privileges, recovery, device routing, power and RAID.
- Updated read-only Linux checks, navigation, the worksheet and the separate technical index.

### Fixed

- Replaced the empty firmware directory link.

## [1.10.3] - 2026-12-06

Earlier tuning advice and measurements describe historical systems. Use the current [PDF](GTR9Pro_BIOS_Settings.pdf) and [README](README.md) before changing settings.

### Added

- Added password bounds for both fields, firmware comparisons and primary sources.

### Changed

- Revised 363 explanations or recommendations and 11 category assignments across the 918 settings.

### Fixed

- Corrected 14 option codes or defaults against GTRPRPI1001C.
- Corrected the claim that six modules were identical and distinguished the Global C-state defaults in 1001C and GTRPR07.

## 1.10.2 - 2026-12-06

### Changed

- Moved the 571 Appendix H notes into the catalog and placed guidance under every setting.
- Classified all 918 rows as 5 CHANGE, 370 TUNE and 543 KEEP. Updated both indexes.

## 1.10.1 - 2026-12-06

### Changed

- Restored the compact setting, type and value columns and the original 347 annotations with 5 CHANGE, 287 TUNE and 55 KEEP labels.
- Linked the other 571 settings to Appendix H and back, retaining the 1.10.0 guidance.

## 1.10.0 - 2026-12-06

### Added

- Added guidance for 571 previously unmarked settings, including hardware, boot and fan mode dependencies.

### Changed

- Paired every setting with a recommendation and explanation while keeping option codes, bounds and default marks visible.
- Revised 41 of 347 earlier recommendations, including unvalidated power, current, voltage and temperature targets and advice on protective features.

## 1.9.2 - 2026-12-06

### Added

- Added a form-set key, BIOS date and CPU0 idle checks, chapter counts and a PDF integrity check against the recorded digest.

### Changed

- Revised TPM unlock, Secure Boot and RAID recovery advice and linked AMD’s precautions.

### Fixed

- Corrected 32 notes covering PXE, raw fan PWM scales, ACPI limits, D3cold, power rails and zero values.
- Distinguished stored codes from displayed quantities and repaired recovery links, headings and spoken labels for repeated settings.

## 1.9.1 - 2026-12-06

### Changed

- Extended Linux checks to identify the IOMMU domain, match GPU memory to a PCI device and show systemd sleep targets.

### Fixed

- Linked each of the 918 alphabetical entries to its row and repaired reading order for the TPM note, contents and navigation.
- Clarified three ambiguous RAIDXpert2 selectors, SPI frequency labels and the 40-bit MMIO limit.

## 1.9.0 - 2026-12-06

### Added

- Added read-only Linux checks in Appendix G on page 67 and recovery precautions beside TPM and RAID settings.

### Changed

- Replaced five CHANGE labels with REVIEW for workload-dependent UMA and overclocking choices. Rewrote all 347 printed notes.
- Rebuilt both indexes, expanded PDF tagging and updated the worksheet, source guide and PDF verification instructions.

### Fixed

- Distinguished the UMA default from a host observation and AMD’s ROCm example.
- Separated processor specifications, firmware options and measured limits. Clarified Linux behavior for IOMMU, CPU idle, PCIe power and sleep.
- Qualified the six-module comparison and corrected the project link and duplicate annotations.

## 1.8.2 - 2026-12-06

### Added

- Added five appendices covering applicability, sources, terminology, a worksheet and indexes of 186 forms and 882 setting and page combinations.
- Linked 17 repeated forms and added five bookmarks, expanding the 49-page catalog to 66 pages.

### Changed

- Improved contrast, repeated column labels and added footer links while preserving all 918 catalog rows. Firmware binaries were unavailable for independent verification.

### Removed

- Removed the PDF/UA-1 claim because the supplement lacked complete tagging.

## 1.8.1-r2 - 2026-12-06

Packaging update for release 1.8.1.

### Added

- Added the CC BY 4.0 license, third-party exclusions and an archive inventory. The PDF and its SHA-256 digest stayed unchanged.

## 1.8.1 - 2026-12-03

### Added

- Cited AMD’s Strix Halo ROCm example of a small UMA reservation.

### Changed

- Made the Corrector Branch Predictor recommendation conditional on workload measurements.

### Fixed

- Identified 234 and 221 GB/s as write and check rates from one `memtest_vulkan` run. The separate pre-7.4 comparison reported about 6% faster iGPU reads and roughly 2% or less improvement in token generation.
- Described Linux 7.4 PerfOpt support for GPU bypass on compatible systems with the IOMMU enabled.
- Explained that a wider temperature hysteresis keeps the fan running faster as temperatures fall.
- Corrected the `LEGACY (CSM)` label and prevented isolated final table rows.

## 1.8.0 - 2026-12-03

### Added

- Added a cover, chapter summaries, repeated form headings and 17 links to related forms.
- Added PDF/UA-1 tagging and expanded navigation to 196 bookmarks. The 49-page edition passed the reported veraPDF 1.30.4 check.

## 1.7.12 - 2026-11-22

Four PDFs carried this version. The last was 208,846 bytes.

### Changed

- Distinguished CHANGE, TUNE and KEEP by symbol and color. Led each note with the recommended choice and standardized Auto labels.
- Made ten choices explicit and revised 15 fan-curve notes. Identified the compiled TjMax value `0x5A` as 90 °C.
- Clarified the 495 exclusion, GTRPR0X update restriction, NVMe RAID mode and historical power profile.

### Fixed

- Reclassified SoC/Uncore OC Mode as KEEP, corrected STAPM Boost Override and removed an unsupported fan performance claim.
- Restored native text in the platform profile and kept form headings with their first rows.

## 1.7.11 - 2026-10-29

### Added

- Recorded the host’s 85 W sustained and peak limits, disabled STAPM boost under override and `0x5A` thermal threshold.

### Changed

- Documented the NPU, VFIO and DMA isolation tradeoffs of disabling the IOMMU.
- Added light-load and single-thread tests for per-core Curve Optimizer errors. Flagged the unconfirmed graphics offset.

### Fixed

- Moved six memory, clock and AC limit recommendations from TUNE to KEEP.

## 1.7.10 - 2026-10-21

### Changed

- Standardized Auto and default labels and made the README platform profile easier to scan.

### Fixed

- Restored compact PDF content streams, reducing the file from 230,105 to 220,320 bytes.

## 1.7.9 - 2026-10-20

### Changed

- Set PDF viewers to display the document title and distinguished the embedded font subsets.

### Fixed

- Removed unsupported claims that four graphics controls could undervolt the Strix Halo iGPU.
- Added suspend reliability to the IOMMU tradeoffs.

## 1.7.8 - 2026-09-27

### Changed

- Marked SD7 L1 substates as TUNE and grouped them with ASPM and Clock PM. Traced the host’s default GTT policy to ry-install 7.217.0.

### Fixed

- Removed an unverified milliwatt unit from PMF limits, flagged the unresolved network driver and clarified that Array Size Unit has no compiled default.

## 1.7.7 - 2026-09-27

### Added

- Added TUNE markers to six USB and USB4 D3 controls and two PMF power limits across 16 APTS states.
- Added descriptive titles to contents links.

### Changed

- Distinguished runtime D3 and D3Cold behavior from sleep and wake settings. Recorded the host’s default GTT policy.

## 1.7.6 - 2026-09-27

### Changed

- Explained which forms came from shared drivers and linked the contents to each section.
- Moved LCLK Maximum Frequency to KEEP because the compiled default was already the maximum.

### Removed

- Removed five performance markers from sleep, Secure Boot, unused clock and battery controls.

### Fixed

- Corrected descriptions of ASPM, CLKREQ#, Slow PPT averaging, TjMax and AC power limits.
- Withdrew the claim that all KVM guests require an IOMMU.

## 1.7.5 - 2026-09-05

### Added

- Defined submenu, information and unmarked rows. Listed four driver form sets and explained why runtime prompts were excluded.

### Changed

- Counted every option in collapsed lists and identified South Bridge item 17113 as unresolved token `0x42D9`.
- Revised AC profile limits and the historical Curve Optimizer starting point.

### Removed

- Removed 22 performance markers from controls whose notes gave no performance rationale.

### Fixed

- Identified the IOMMU default as Auto `0xF`, which resolved to Enabled on the reference system.

## 1.7.4 - 2026-09-03

### Changed

- Shortened the README and changelog and refreshed the PDF version, date and digest without changing the catalog.

## 1.7.3 - 2026-09-02

### Fixed

- Reclassified eight PPC Adjustment rows as KEEP because the default ceiling already permitted boost.
- Corrected unavailable options, mismatched defaults and copied fan, power and device notes.
- Removed an incorrect submenu from Accept `0x7011`.

## 1.7.2 - 2026-08-29

### Fixed

- Removed the ineffective `amd_iommu=on` argument from the host profile and identified the role of `iommu=pt` in ry-install 7.164+.
- Corrected the Corrector Branch Predictor default to Disable and removed unsupported Auto labels from streaming and ACP power controls.

## 1.7.1 - 2026-08-15

### Added

- Identified the reference image and linked Beelink’s 1001C directory.

### Fixed

- Repaired 25 submenu lists and broken STT temperature labels.
- Corrected AC and DC guidance, PSPP and MWAIT options and the distinction between TjMax and AMD’s rating.

## 1.7.0 - 2026-07-27

### Changed

- Reduced the catalog from 120 to 48 pages by shortening notes, collapsing long lists and cross-referencing 17 repeated forms. Printed 918 rows for 1,010 settings.
- Revised UMA and SVM recommendations and distinguished AMD’s configurable TDP from Beelink’s profile. Version 1.8.1 later corrected the IOMMU comparison.

### Fixed

- Removed page headers and appendix text from RAID submenu lists and condensed runtime placeholders.

## 1.6.5 - 2026-07-26

### Changed

- Rebuilt the 120-page PDF with bookmarks, a contents page, subset fonts and tables that fit their cells.

### Fixed

- Version 1.6.5 reported `0xFF` for System Configuration Auto and `0x10` for SM3_256 PCR Bank. Both codes are superseded. In 1001C, [System Configuration](GTR9Pro_BIOS_Settings.pdf#page=34) uses `0xF` for both Auto and 28W. [SM3_256 PCR Bank](GTR9Pro_BIOS_Settings.pdf#page=9) uses `0x0` for Disabled and `0x1` for Enabled.
- Revised the STAPM Boost Override mapping. [Page 35](GTR9Pro_BIOS_Settings.pdf#page=35) distinguishes the displayed digits from the stored codes.
- Corrected misplaced explanations for 45 Curve Shaper rows and several memory, power and fan controls.
- Excluded appendix rows from the count, reducing it from 1,018 to 1,010 settings.

## 1.6.4 - 2026-07-04

### Fixed

- Corrected the Realtek controller name to RTL8127.

## 1.6.3 - 2026-06-25

### Added

- Added Unicode mappings to every PDF font for text extraction.

## 1.6.2 - 2026-06-25

### Fixed

- Removed the period from View Array Properties (`0x240`) in that edition. [Page 76](GTR9Pro_BIOS_Settings.pdf#page=76) retains the final period in the extracted 1001C title.

## 1.6.1 - 2026-06-25

### Added

- Embedded font subsets, added bookmarks, page labels and metadata, and optimized the PDF for web viewing.

## 1.6.0 - 2026-06-24

### Changed

- Replaced the introduction with a one-page legend in the 106-page reference.

## [1.5.2] - 2026-06-24

The published digest matches the [106-page upload](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/9ceb8610b33700a6469f8efa958c21e28e15d5f6). The [later two-page upload](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/0a984d99777210b497e42e90be56e115690a4d52) retained that digest in error.

### Added

- Added a revision guide and a BIOS download link to the README.

## 1.5.1 - 2026-06-24

### Fixed

- Corrected copied SATA, UFS, VGA and PS2 guidance and restored ten default markers.

## 1.5.0 - 2026-06-24

### Changed

- Adopted GTRPRPI1001C as the reference image and compared the catalog with GTRPR07.

## [1.4.1] - 2026-06-24

### Fixed

- Corrected the counts after deduplication to 421 performance markers and 978 defaults.

## [1.4.0] - 2026-06-23

### Removed

- Removed 35 duplicate rows while preserving distinct hardware controls, reducing the document from 113 pages to 106.

## 1.3.11 - 2026-06-23

### Changed

- Recounted the unchanged PDF incorrectly as 446 performance markers and 1,004 defaults. The [1.4.1 correction](https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/4b08eb837814da1661641e9c7e0375eb9d152381/CHANGELOG.md#L3-L20) confirms 442 and 1,005 for this table.

## 1.3.10 - 2026-06-23

### Fixed

- Corrected Markdown indentation so GitHub displayed release notes as lists. The PDF remained unchanged.

## 1.3.9 - 2026-06-23

### Changed

- Shaded the 1,005 default lines blue and 442 performance lines red, leaving the legend unshaded.
- Recorded the PDF SHA-256 shared by versions 1.3.9 through 1.3.11 as `41abf78997ffea37e89a905ef5efbd458e13a2bb716cb1c8dfb7cb80a3d86da9`.

## 1.3.8 - 2026-06-23

### Changed

- Switched distribution from Word to PDF with populated contents and page numbers.
- Recorded the PDF SHA-256 as `9f20e029be8b16b9cb1d0550097b872e083f8b9d7ce878fd030ab5cda02e6166`.

### Fixed

- Removed three duplicate heading styles that prevented Word from opening the source.

## 1.3.7 - 2026-06-22

### Changed

- Shortened the introduction and consolidated the reminder to record original settings.
- Reported 1,045 settings in 149 tables across 113 pages. The tables contained 442 performance marks and 1,005 defaults. The earlier count of 1,006 included a mark outside the tables.

## [1.3.6] - 2026-06-22

### Fixed

- Removed an orphaned Word comments relationship file in the [22 June account](https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/cd16834e9007bd5b40cfb3b8d7385dae6405708f/CHANGELOG.md#L14-L17).

## [1.3.6-r1] - 2026-06-21

Initial release record that shared version number 1.3.6.

The [21 June account](https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/89b2f5f5d9cefc73f337acf76c0d2684109df397/CHANGELOG.md#L3-L30) used the same version number.

### Changed

- Reduced the settings count from 1,045 to 1,021 and the performance markers from 442 to 432.
- Recorded the document SHA-256 as `3e40738731e360c294f5fa433bdb564b924f0ed7e66958a673e79245703fac94`.

### Removed

- Removed 24 repeated rows covering ten fan controls, two TPM entries, four DisplayPort entries and eight RAID disk properties. Retained distinct per-port controls.

## 1.3.5 - 2026-06-19

### Removed

- Removed performance markers from 603 rows unrelated to performance.

## 1.3.4 - 2026-06-19

### Fixed

- Restored 18 missing selection defaults while leaving eight platform-specific and two uncertain rows unmarked.

## 1.3.3 - 2026-06-19

### Fixed

- Added missing markers to 348 numeric rows with inline defaults.

## 1.3.2 - 2026-06-19

### Changed

- Adjusted default blue to `#2563EB` and performance red to `#D50000` for better color separation.

## 1.3.1 - 2026-06-19

### Changed

- Standardized blue markers for defaults and red markers for performance guidance.

## 1.3.0 - 2026-06-19

### Changed

- Moved recommendations into a three-column portrait layout.

## 1.2.3 - 2026-06-19

### Changed

- Standardized punctuation in 683 performance notes.

### Fixed

- Restored missing footer page numbers and removed an empty comments file.

## 1.2.2 - 2026-06-17

### Fixed

- Corrected the opening quotation marks in two performance notes.

## 1.2.1 - 2026-06-17

### Changed

- Condensed the runtime USB mass-storage list into one row.

## 1.2.0 - 2026-06-15

### Added

- Added tiered performance recommendations and a legend.

## 1.1.0 - 2026-06-15

### Added

- Added DASH/ASF and RAIDXpert2 chapters and listed excluded UEFI forms in Appendix A.

## 1.0.0 - 2026-06-15

### Added

- Published the first catalog of 1,134 settings in 167 forms across five form sets from `GTRPR05.rom`.

[Unreleased]: https://github.com/ryanmusante/gtr9-pro-bios-reference/compare/d8aed5cf553e49c7b742979f107043b0f0a1e875...HEAD
[1.14.0]: https://github.com/ryanmusante/gtr9-pro-bios-reference/compare/b371e772a89245dfcc54bef5e1958848ed281415...d8aed5cf553e49c7b742979f107043b0f0a1e875
[1.13.0]: https://github.com/ryanmusante/gtr9-pro-bios-reference/compare/12fa94192a91631a5bc7a86ef6da972d89278749...b371e772a89245dfcc54bef5e1958848ed281415
[1.12.0]: https://github.com/ryanmusante/gtr9-pro-bios-reference/compare/a5ca3248d90cd3f332f8d6f4646748b1559bb2de...12fa94192a91631a5bc7a86ef6da972d89278749
[1.11.3]: https://github.com/ryanmusante/gtr9-pro-bios-reference/compare/427d10061d1fd48dfbab573d04f07697d919a900...a5ca3248d90cd3f332f8d6f4646748b1559bb2de
[1.11.1]: https://github.com/ryanmusante/gtr9-pro-bios-reference/compare/a2280178c53c4e3e66c9a5034155dea067689d99...427d10061d1fd48dfbab573d04f07697d919a900
[1.10.3]: https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/a2280178c53c4e3e66c9a5034155dea067689d99
[1.5.2]: https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/9ceb8610b33700a6469f8efa958c21e28e15d5f6
[1.4.1]: https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/4b08eb837814da1661641e9c7e0375eb9d152381
[1.4.0]: https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/c6072f9c7b7ba31555f25f795303dfe8a29ee24c
[1.3.6]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/cd16834e9007bd5b40cfb3b8d7385dae6405708f/CHANGELOG.md#L14-L17
[1.3.6-r1]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/89b2f5f5d9cefc73f337acf76c0d2684109df397/CHANGELOG.md#L3-L30
