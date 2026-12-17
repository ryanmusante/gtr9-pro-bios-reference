# Changelog

This changelog follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).
The Beelink GTR9 Pro reference and the BIOS use separate version numbers.

## 1.11.3 - 2026-12-16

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

## Expanded reference 1.11.2 - 2026-12-16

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

## 1.11.1 - 2026-12-12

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

## 1.10.3 - 2026-12-06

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

## 1.8.1 packaging update - 2026-12-06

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

## 1.5.2 - 2026-06-24

The published digest matches the [106-page upload](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/9ceb8610b33700a6469f8efa958c21e28e15d5f6). The [later two-page upload](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/0a984d99777210b497e42e90be56e115690a4d52) retained that digest in error.

### Added

- Added a revision guide and a BIOS download link to the README.

## 1.5.1 - 2026-06-24

### Fixed

- Corrected copied SATA, UFS, VGA and PS2 guidance and restored ten default markers.

## 1.5.0 - 2026-06-24

### Changed

- Adopted GTRPRPI1001C as the reference image and compared the catalog with GTRPR07.

## 1.4.1 - 2026-06-24

### Fixed

- Corrected the counts after deduplication to 421 performance markers and 978 defaults.

## 1.4.0 - 2026-06-23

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

## 1.3.6 - 2026-06-22

### Fixed

- Removed an orphaned Word comments relationship file in the [22 June account](https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/cd16834e9007bd5b40cfb3b8d7385dae6405708f/CHANGELOG.md#L14-L17).

## 1.3.6 earlier record - 2026-06-21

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
