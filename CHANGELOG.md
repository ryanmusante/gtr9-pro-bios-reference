# Changelog

Releases are listed newest first. Each entry describes that edition of the reference. Earlier tuning advice, figures and accessibility statements are retained as release history. Use the current PDF and README for applicable guidance.

## 1.10.3 - 2026-12-06

- Audited the 918 inherited settings against Beelink’s GTRPRPI1001C image and compared GTRPR07. Corrected 14 catalog code/default discrepancies. Added the firmware input bounds for both password fields.
- Revised 363 colored recommendation/explanation pairs and 11 category assignments. Explained linked controls, hidden questions, document coverage and operational limits.
- Corrected the earlier six-module identity claim and release-specific C-state default. The README records the vendor archive, ROM and executable-module hashes.
- Reviewed all 186 printed forms and both indexes. Added firmware comparison results and primary sources to the PDF.
- Packaged the audited PDF with the license, README and changelog.

## 1.10.2 - 2026-12-06

### Changed

- Applied the compact color-coded recommendation line to all 918 printed settings. The line gives the category, choice and explanation immediately below the firmware options or range.
- Preserved the 347 historical categories and classified the other 571 settings using the same key. The printed totals are 5 CHANGE, 370 TUNE and 543 KEEP. All 918 choices and explanations retain their 1.10.1 wording.
- Returned the guidance previously housed in Appendix H to its corresponding catalog rows. Updated both indexes, the reader guide, page links and the PDF checksum for the revised pagination.

## 1.10.1 - 2026-12-06

### Changed

- Restored the compact Setting, Type and Options/Values layout. On historically annotated rows, a colored note in the values column gives the category, recommended choice and reason together.
- Restored CHANGE, TUNE and KEEP to their historical rows. The 347 printed annotations comprise 5 CHANGE, 287 TUNE and 55 KEEP entries. The recommendation text incorporates the technical corrections carried forward from 1.10.0.
- Collected the 571 operating notes for unmarked settings in Appendix H. Each unmarked catalog name opens its note, and each note links back to that row. All 918 recommendations and explanations retain their 1.10.0 wording.
- Rebuilt navigation for the revised pagination and updated the README’s linked page references and SHA-256.

## 1.10.0 - 2026-12-06

### Changed

- Replaced the REVIEW, TUNE and KEEP bands and the unmarked-row convention with three fields on each of the 918 printed setting rows: Setting, Recommended and Explanation.
- Put the available selections or numeric limits on a firmware-values line within the same row. Preserved the source’s option codes and compiled-default marks.
- Checked all 347 earlier printed recommendations. Revised 41, including unvalidated power, current, voltage and thermal targets and advice affecting protective features. Stated the workload or cooling goal for performance targets.
- Added operating guidance for the 571 previously unannotated settings, including actions that depend on the selected fan mode, installed hardware or boot method.
- Revised the reader guide, chapter navigation and indexes for the new pagination. Repeated forms point to their corresponding tables. Updated the README and PDF checksum.

## 1.9.2 - 2026-12-06

### Fixed

- Corrected 32 printed editorial notes. The PXE ROM entry identifies its enabled default. Fan control entries retain their raw PWM scales. ACPI performance limits, PCI D3cold, the CCX-or-second-rail control and zero-valued limits now distinguish what Setup records from behavior that requires observation.
- Clarified the difference between a stored code and the device or quantity it represents. Appendix A covers duplicate display-output labels, runtime driver placeholders, a PBO scalar and a signed voltage offset.
- Connected the cover URL text to its link in the source table. Repaired the heading hierarchy and the lookup for tagged recovery notes. Repeated setting labels now have spoken occurrence numbers.
- Revised the recovery guidance for TPM-backed disk unlock, Secure Boot policy and RAID operations. The AMD link opens the precautions in section 7.2. Link descriptions match the titles printed on the page.

### Changed

- Identified the supplied 1.8.2 source by its PDF checksum and archive revision. The README now reports both logical and printed row counts by chapter and provides a pass/fail integrity check for the extracted PDF.
- Added a form-set abbreviation key to the hexadecimal index. Expanded the glossary and added BIOS date and CPU0 idle-state names to the read-only Linux checks.
- Rechecked all 67 pages, 202 bookmarks, 1,592 internal links and 18 external link annotations. The text and rendered appearance of the 918 source setting rows and 896 printed default marks match the supplied catalog.

## 1.9.1 - 2026-12-06

### Fixed

- Gave every printed setting its own alphabetical index link. Repeated labels on the same page now show their position in print order. All 918 links resolve to their corresponding rows.
- Clarified the three RAIDXpert2 selectors whose source marks an entire range. Added examples of the source's ambiguous SPI frequency labels and clarified the 40-bit MMIO address ceiling.
- Updated the Linux checks to identify the default IOMMU domain, associate GPU memory with a PCI device, and show named systemd sleep targets and their states.
- Repaired logical reading order for the TPM note, contents entries and footer navigation. Updated the structure of the reference supplement for assistive reading.

### Changed

- Added upstream references for IOMMU group types and systemd sleep targets. Updated the README, release metadata and archive PDF checksum.
- Verified all 918 printed settings and their 896 default marks against the supplied catalog. The release contains 67 pages, 202 bookmarks, 1,592 internal links and 17 external link annotations.

## 1.9.0 - 2026-12-06

### Added

- Added Appendix G on page 67 with read-only Linux checks for comparing a local system with the catalog.

### Changed

- Replaced the five CHANGE markers with REVIEW. The affected UMA frame-buffer and AMD Overclocking rows now call for a workload-specific decision. The logical marker totals are 5 REVIEW, 377 TUNE and 55 KEEP.
- Rewrote all 347 printed editorial notes, including memory timings, fan control, PCIe device power states, boost, voltage and current limits. Widened the note text across each band while retaining its associated setting.
- Rebuilt the hexadecimal and alphabetical indexes from the printed catalog, added descriptive link labels and balanced entries across pages. All 186 form entries and 882 setting/page pairs were checked against their targets.
- Revised the reader guide, evidence notes, primary-source guide and printable configuration worksheet. Added the fourth footer link for quick access to the Linux checks.
- Organized the README around board identification, finding a setting, interpreting defaults and checking runtime behavior.
- Listed all four release files in the README and added a reproducible SHA-256 check for the PDF.
- Grouped prior release notes by type of change while retaining their historical details, including the packaging update for 1.8.1.

### Fixed

- Corrected the cover scope, canonical project link and contents. Added column labels to chapter openers and removed duplicated cross-reference annotations.
- Assigned links to their own pages and extended the tagged structure to the reader guide, supplement and navigation. All used font subsets are embedded with Unicode mappings.
- Verified all 918 printed setting names, types, values and default-marker positions against 1.8.2, along with all 17 repeated-form references. The 67-page PDF has 202 bookmarks, 1,556 internal links and 15 external link annotations.
- Added recovery-key and storage-mode context beside the TPM and RAID material.
- Qualified the six-module comparison between GTRPRPI1001C and GTRPR07 and identified the inputs needed to reproduce the original author's result.
- Distinguished the compiled UMA default, the earlier host observation and AMD's workload-specific ROCm example.
- Distinguished AMD's processor specifications, exposed firmware options and recorded host limits in the power guidance.
- Corrected the relationship between firmware configuration and Linux behavior for IOMMU, CPU idle states, PCIe power management and sleep.

## 1.8.2 - 2026-12-06

### Added

- Add five appendices: hardware applicability and evidence limitations,
  linked official sources, glossary and observed configuration worksheet,
  186-entry hexadecimal form index, and 882-entry alphabetical setting index.
- Link all 17 duplicate-form cross-references to their printed counterparts.
- Preserve all 196 original bookmark destinations; add five bookmarks.

### Changed

- Preserve original 49 catalog pages and all 918 printed setting rows;
  verified text equality except release and pagination fields.
- Darken secondary text, soften amber and green recommendation bands, add
  column labels on continued catalog pages and persistent footer navigation.
- Update cover, footers, document metadata, XMP license and README checksum.
- Retain CC BY 4.0 LICENSE, with third-party rights exclusions.
- Render all 66 pages in MuPDF and Poppler; 1,503 internal links and eight
  external links; no invalid destinations or out-of-page text detected.
- Original firmware binaries and editable build source were not supplied.
  Full reflow, independent firmware verification and accessibility certification
  are not included in this release.

### Fixed

- Original accessibility structure retained; supplemental content is not
  fully tagged. Remove the unverified PDF/UA-1 identification claim.

## 1.8.1 packaging update - 2026-12-06

### Added

- Add CC BY 4.0 LICENSE for original documentation, with explicit
  exclusions for third-party material.
- Add README license and archive inventory entries.

### Changed

- Preserve the PDF byte-for-byte; its published SHA-256 is unchanged.

## 1.8.1 - 2026-12-03

### Added

- cbs: UMA Frame buffer Size adds AMD's ROCm Strix Halo guide, which
  also recommends a small BIOS reservation (e.g., 0.5 GB).

### Changed

- cbs: Corrector Branch Predictor says what Enable turns on and to
  keep it only if the workload benchmarks faster.
- pdf: the Aptio Setup opener reads "CPU configuration" (was "CPU");
  the About band reads "Legend and conventions, plus the host profile
  its recommendations assume."; the profile's IOMMU note reads "~6%
  faster iGPU reads in pre-7.4 community runs", and its GTT figure
  no longer splits between number and unit.
- readme: version; IOMMU and UMA notes as above; SHA-256.
- 372,101 -> 372,497 bytes; 49 pages. Tallies unchanged: 437
  performance (5 CHANGE / 377 TUNE / 55 KEEP); 988 default.

### Fixed

- cbs: IOMMU -- 234 and 221 GB/s were the written and checked rates
  of one memtest_vulkan run, not IOMMU off vs. on; the rationale now
  cites lhl's amd_iommu=off result (iGPU reads ~6% faster, token
  generation ~2% or less) and Linux 7.4, which lets the APU's GPU
  bypass the enabled IOMMU (PerfOpt, where supported).
- cbs: Temperature Hysteresis = higher (1.7.12 said default on the
  claim that the smallest deadband sheds heat soonest; it slows the
  fan soonest). A wider deadband holds fan speed longer as the
  temperature falls: more cooling, less fan hunting.
- setup: Boot mode select names the option as printed, LEGACY (CSM)
  (was Legacy/CSM).
- pdf: a form no longer carries its last row alone onto the next
  page (USB0 2.0 port enable now carries two).
- changelog: 1.8.0 reads "scope note" and says Appendix A's tables
  gain column headers.

## 1.8.0 - 2026-12-03

### Added

- pdf: new cover -- a full-bleed navy title page with the image of
  record, the coverage figures and a version, author and source
  block; the legend and platform profile move to page 2 (About this
  reference). Catalog text unchanged.
- pdf: chapter openers -- a numbered navy band with the form-set, a
  scope note and the chapter's forms, settings, defaults and marker
  tallies; Appendix A opens the same way and its tables gain column
  headers.
- pdf: contents open with a chapters-at-a-glance table; chapter
  entries are numbered and dot leaders align.
- pdf: tagged PDF/UA-1 (structure tree, row-header cells, link
  descriptions, artifacts, en-US); veraPDF 1.30.4 UA-1 passes.
  Bookmarks add About this reference and Contents (196).

### Changed

- pdf: running heads name the chapter; footers right-align the page
  number; form IDs print gray; a form that breaks across pages
  repeats its title as a continued line; the 17 cross-references
  link to their sibling form.
- pdf: rationale bands share one height per line count; RAIDXpert2
  forms sit slightly closer so the chapter ends on its second page.
  46 -> 49 pages; 208,846 -> 372,101 bytes.
- readme: version, page count, PDF/UA-1 and SHA-256.
- Tallies: 437 performance (5 CHANGE / 377 TUNE / 55 KEEP); 988
  default.

## 1.7.12 - 2026-11-22

### Changed

- Markers: CHANGE prints as a white-on-red badge, TUNE as an amber
  triangle, KEEP as a green dot (all three were one red square); each
  tagged rationale line sits on a full-width band of its color.
- Rationales: every tagged one opens with TAG = recommended setting,
  then the reason ("Label -- ..." leads are gone); Auto that resolves
  reads Auto (Enabled), not 1.7.10's Enabled (Auto). A legend row
  explains the lead.
- Rationales: 10 now name a choice their text left open (Global
  C-state Control, Power Down Enable, Link ECC and TSME = Disabled;
  System Configuration = 140W; Fast PPT, Slow PPT and PPT Limit = up to
  140000; Temperature Hysteresis = default; Max GPU Boost Clock
  Override = 25 MHz, then step up).
- Submenus and Information fields separate items with a middle dot, as
  options do (were the default marker's square and commas), and their
  labels take a colon. RAID runtime annotations all read "populated at
  runtime"; Text and Password rows read "field", like Date and Time.
- cbs: TjMax names its 0x5A default as 90 C and when to raise it; Fan
  Control drops an unsupported largest-gain claim; STAPM Boost Override
  hands boost to the STAPM Boost row instead of claiming to extend it.
- setup, cbs: 15 fan-curve rows lead with lower temperatures / higher
  PWM (1.7.11 said lower start temperature).
- aod: All Core CO Magnitude reads "e.g.,".
- Rationales tidied: "vs.", "I/O", "120 W", no "=" as a verb, "leave
  it to firmware", "the SMU default", PBO + Curve Optimizer spelled
  out; word order, parallel phrasing and missing objects fixed (AVX512,
  Core Count Control, TDC and CCX TDC Limits, EDC_VDDCR_VDD, Fan Table
  Control, LCLK Frequency Control, Platform Thermal Throttle Ctrl);
  Sustained Power Limit names the 140 W chassis ceiling.
- Legend: CHANGE reads "away from the default", Unmarked "leave them at
  default", Submenus "form-sets"; Columns names every list that uses
  the dot; Elisions counts options; Order is no longer a comma splice.
  Platform profile: the IOMMU, PCIe link-PM and C-states rows open "The
  host boots"; IOMMU Auto "resolves to Enabled".
- readme: GTR9 Pro 495 not covered; GTRPRPI1001C flashes only over
  GTRPR0X; RAIDXpert2 note covers NVMe RAID mode; power-limits row says
  chassis ceiling; TjMax note gives 90 C; markers text describes the
  lead and the tag table matches the legend; the separator is named;
  platform profile bullets read as the pdf does; form-set, SHA-256 and
  slash spelling match the pdf.
- Tallies: 437 performance (5 CHANGE / 377 TUNE / 55 KEEP); 988
  default.

### Fixed

- pdf: rebuilt from catalog data; the cover's platform profile is native
  text again (1.7.11 overlaid it) and two aod rationales wrap normally
  (221,588 -> 208,846 bytes).
- pdf: 4.5 pt above each form title, and a form's title and gray lines
  stay with its first row (two headings sat alone at a page bottom).
- Markers: SoC/Uncore OC Mode TUNE -> KEEP; its rationale says to leave
  the default, like the six rows 1.7.11 moved.
- Slashes close up between single words: AMISCE/SCEWIN,
  suppress-if/grayout-if, OK/Cancel/Yes/No, IPv4/IPv6, Decline/Accept,
  DASH/ASF Management, Sleep/D3.
- changelog: Markers prefixes capitalized; 1.7.2 and 1.6.5 tally lines
  match the rest; 1.7.5 spells form-sets.

## 1.7.11 - 2026-10-29

### Added

- cover: add a power-limits row for the flat 85 W (SPL, Fast and Slow
  PPT 85000 mW; STAPM Boost 0 under its override; TjMax 0x5A).

### Changed

- cover: fold the NPU row into IOMMU; offer amd_iommu=off, as ry-install's
  README does, for a box using no NPU, VFIO or DMA isolation.
- aod: call 140 W the chassis ceiling in PPT Limit and name the host's
  85000; mark the GFX CO Magnitude offset unconfirmed on Strix Halo.
- aod: test All Core CO Magnitude per core at single-thread and light
  load too; an all-core stress run misses Curve Optimizer errors.
- readme: replace the badge with a version line; add Files; match the
  platform profile to the cover.
- Tallies: 437 performance (5 CHANGE / 378 TUNE / 54 KEEP); 988
  default.

### Fixed

- Markers: 6 leave-the-default rows TUNE -> KEEP (Max Memory Data
  Clock Speed, AC limits x3, Memory Target Speed, UCLK DIV1 MODE).

## 1.7.10 - 2026-10-21

### Changed

- Rationales: Auto/Enabled, Auto/x2APIC and Auto (Enabled) labels
  read "X (Auto)" like the rest; "leave default" and "default is"
  gain "the"; "leave on" reads "leave it on"; PBO + CO spaced.
- readme: Platform profile table becomes a list; no line but the
  sha256sum one passes 80 columns.
- changelog: 1.7.9 entry trimmed; prefixes glued into 1.7.0 and 1.6.5
  bullets split out.
- Tallies: 437 performance (5 CHANGE / 384 TUNE / 48 KEEP); 988
  default.

### Fixed

- pdf: compact content streams restored (230,105 -> 220,320 bytes).

## 1.7.9 - 2026-10-20

### Changed

- pdf: ~ for approximations; distinct font subset tags; viewers show
  the document title.
- readme: angle-bracket link; tagged integrity block.
- Tallies: 437 performance (5 CHANGE / 384 TUNE / 48 KEEP); 988
  default.

### Fixed

- aod: GFX Curve Optimizer, its Sign row, GFX Clock Frequency and
  GFX Voltage no longer promise an iGPU undervolt (unconfirmed on
  Strix Halo).
- Rationales: shorthand spelled out, comma splices and "=" as a verb
  rewritten, missing articles restored; IOMMU adds reliable suspend
  to its costs.
- changelog: 1.7.8 Appendix A and raid items split; 1.6.4 and 1.5.2
  prefixes lowercased.

## 1.7.8 - 2026-09-27

### Changed

- pbs: Initial SD7 L1 Substates at OS runtime marked TUNE; it is the
  same link power management as the ASPM and Clock PM rows.
- Platform profile: the PCIe row covers ASPM, L1 substates and Clock
  PM (pcie_aspm.policy=performance governs all three); GTT at the
  kernel default is anchored to ry-install 7.217.0. Readme aligned.
- Tallies: 437 performance (5 CHANGE / 384 TUNE / 48 KEEP); 988
  default.

### Fixed

- pmf: power-throttler PPT limit rationales drop an unverified mW
  unit.
- Appendix A: Network Stack Configuration driver marked unresolved.
- raid: Array Size Unit notes that it has no compiled default.

## 1.7.7 - 2026-09-27

### Added

- Markers added for sibling consistency: 6 USB/USB4 D3 rows join the
  D3/D3Cold family as TUNE; PMF power-throttler PPT limits x2 join
  their STT siblings as TUNE (x16 via APTS State Index 0-15). 46
  pages.
- pdf: contents links carry their entry title.

### Changed

- Platform profile: D3/D3Cold rows still gate device idle at runtime
  (only S3 and wake-source rows are inert with sleep masked); GTT
  stays at the kernel default under the 32G carve; amd_iommu=off
  names its gain (~6% more iGPU read bandwidth). Readme aligned.
- Rationales: "Label -- ..." keeps a capital after the dash (13
  rows); 7 descriptive rationales take a semicolon instead of a
  label-style dash (Pstate0 Freq/VID, TDC/EDC_VDDCR_VDD, CCX TDC/EDC,
  STT Control); Fan Table Index names its lever; UCLK DIV1 MODE
  reads "i.e.,".
- readme: Gray, cataloged; RAID cross-reference names quoted
  verbatim; 918-row sentence reordered.
- changelog: 1.7.6 entry corrected (one two-dash rationale became two
  sentences, not a semicolon) and its comma splice fixed.
- Tallies: 436 performance (5 CHANGE / 383 TUNE / 48 KEEP); 988
  default.

## 1.7.6 - 2026-09-27

### Changed

- "Label -- ..." applied to the 10 rows 1.7.5 missed (PPC Adjustment
  x8, Curve Optimizer, iGPU Mem Bar Configuration); 9 rationales with
  two em dashes lose the second (8 take a semicolon, LCLK Frequency
  Control splits into two sentences); PBO Scalar reads 2X-4X.
- Appendix A: generic drivers ship in the image, so their forms come
  from shared drivers, not this board's Setup modules; readme aligned.
- pdf: footer separates version and page number; contents entries
  link to their sections.
- readme: short rationale (was one-line); IOMMU and UMA platform rows
  match the cover; USBC Port Harware Disable Support quoted in full.
- Tallies: 398 performance (5 CHANGE / 345 TUNE / 48 KEEP); 988
  default.

### Removed

- Markers removed from 5 rows with no performance dimension (ACPI
  Sleep State, Secure Boot, Unused GPP Clocks Off, Fake DC Level, APTS
  State Index of DC Battery Saver); LCLK Maximum Frequency TUNE ->
  KEEP (compiled default is already the maximum).

### Fixed

- Rationales corrected: ASPM Mode Control x8 (Disabled means no L0s/L1
  entry, not full link speed); Clock PM CLK_REQ0-6 x7 get their own
  CLKREQ# text; IOMMU drops "required for KVM guests"; Slow PPT Limit
  is an averaged short-window cap (long loads follow the Sustained
  Power Limit); TjMax no longer contradicts Thermal Control; AC
  power-profile limits x3 say AC, not AC/DC.

## 1.7.5 - 2026-09-05

### Added

- Legend defines the Submenus and Information fields lines. Appendix
  A lists the four Setup-referenced driver form-sets (Super IO
  Configuration, SIO Common Setting, PCI Subsystem Settings, NVMe
  Configuration) and notes that action, confirmation and
  runtime-generated prompts have no catalog entry.

### Changed

- Collapsed enumerations print the total option count (was the count
  of options other than the default); legend and readme say so.
- setup: South Bridge (0x2725) Submenus item 17113 annotated as an
  unresolved string token (0x42D9).
- Rationales that open with the recommended option use "Label -- ..."
  throughout (43 rows). AC power-profile limits reworded with a
  target (leave 0); Fan Control no longer cites an external post;
  All Core Curve Optimizer Magnitude starts at 10, not 15-20.
- changelog: 1.7.0 tally line notes the four unitemized marker
  additions; 1.7.4 entry records the PDF re-stamp.
- Tallies: 403 performance (5 CHANGE / 351 TUNE / 47 KEEP); 988
  default.

### Removed

- Markers removed from 22 rows whose rationale states no performance
  dimension (14 TUNE, 8 KEEP: PROCHOT Control, Critical Temperature,
  DXIO/link-training timers, PME Turn Off, D3Cold HPD / Force Gen1,
  DC power-profile limits, AC/DC debounce timers, Pcie Port Control,
  SATA/UFS/VGA/PS2 Support, Pwm Frequency, Fan polarity, Dynamic
  LID). Legend gains an Unmarked line.

### Fixed

- cbs: IOMMU rationale led with Auto/Enabled; the printed default is
  Auto [0xF], which resolves to Enabled. Cover and readme platform
  profile aligned.
- pdf: unused Helvetica font resource removed (LiberationSans only);
  XMP metadata added. 45 pages.

## 1.7.4 - 2026-09-03

### Changed

- readme, changelog: trimmed to vital information. Catalog text
  unchanged; pdf re-stamped (version, date, hash).

## 1.7.3 - 2026-09-02

### Changed

- Tallies: 425 performance (5 CHANGE / 365 TUNE / 55 KEEP); 988
  default.

### Fixed

- setup: PPC Adjustment x8 TUNE -> KEEP; _PPC only caps the OS
  P-state ceiling and the default already leaves boost open.
- Rationales corrected where they named options a row does not offer
  (Smart Fan 3 Mode, Prefetcher x3, PCIe x4 Slot D3 Cold),
  contradicted the printed default (Thermal Control, Dynamic P3T
  limit, LCLK Maximum Frequency) or carried mis-copied text (DC
  Battery Saver Limit, Discrete GPU D3Cold HPD Support, D3Cold Force
  Gen1, fan-curve rows).
- cbs: Accept (0x7011) drops a Submenus line belonging to Accept
  (0x7023). Stray separators removed from Mass Storage Device
  Emulation Type and APU PROCHOT# setting.

## 1.7.2 - 2026-08-29

### Changed

- Tallies: 425 performance (5 CHANGE / 373 TUNE / 47 KEEP); 988
  default.

### Fixed

- setup: platform profile drops amd_iommu=on (inert; iommu=pt is
  load-bearing); anchored to ry-install 7.164+.
- cbs: Corrector Branch Predictor KEEP -> TUNE (compiled default
  Disable, no Auto option). Spurious (Auto) dropped from REP-MOV/STOS
  Streaming and pbs ACP Power Gating.

## 1.7.1 - 2026-08-15

### Added

- readme: image-of-record header; lineage cites Beelink's 1001C
  folder.

### Fixed

- pdf: Submenus lines rebuilt from item lists (25 were glued or
  torn); torn STT_SKIN_TEMPERATURE_LIMIT names restored; contents
  two-column, 44 pages; LiberationSans base font, page labels,
  language and keywords in the catalog; American English.
- Rationales: DC rows no longer instruct setting AC limits; PSPP and
  MWAIT name only offered options; TjMax states the compiled 0x5A
  beside AMD's 100 C rating; en dashes for ranges.

## 1.7.0 - 2026-07-27

### Added

- readme: Elisions and Platform profile sections added.

### Changed

- pdf: trim pass. Inline values, legend on the cover, 120 -> 48
  pages; rationales cut to one sentence (mean 158 -> 109 chars)
  leading with the recommended option.
- Enumerations of 12 or more collapse to default plus first/last and
  a count; 17 byte-identical sibling forms cross-referenced. 918 rows
  printed, 1,010 settings counted.
- cbs: UMA Frame buffer Size TUNE -> CHANGE (512M under Linux); SVM
  Enable TUNE -> KEEP; IOMMU cites the 234 vs 221 GB/s delta.
- aod: PPT Limit separates AMD's 45-120 W cTDP from Beelink's 140 W
  ceiling; PBO/CO noted supported on the non-PRO 395.
- Tallies: 425 performance (5 CHANGE / 372 TUNE / 48 KEEP; net +4
  markers over 1.6.5, not itemized); 988 default.
- changelog: kernel.org style.

### Fixed

- raid: submenu lines had absorbed page headers and the Appendix A
  table; runtime filler collapsed to one range row each.

## 1.6.5 - 2026-07-26

### Changed

- pdf: renderer rebuilt (no cell overflow), table of contents and
  bookmarks, subset fonts, page N of total. 106 -> 120 pages.
- Tallies: 421 performance (4 CHANGE / 371 TUNE / 46 KEEP); 988
  default.

### Fixed

- Value fixes: System Configuration Auto 0xF -> 0xFF; STAPM Boost
  Override label/value mapping; SM3_256 PCR Bank 0x1 -> 0x10.
- Rationales retargeted or dropped where they described another
  setting (45 Curve Shaper rows, NUMA Nodes, Above 4GB MMIO Limit,
  ASPM/D3Cold/AC-DC/fan-curve carry-overs); rationales name only
  options the setting offers.
- Settings 1,018 -> 1,010 (appendix rows miscounted).

## 1.6.4 - 2026-07-04

### Fixed

- readme: Realtek NIC part number RT8127 -> RTL8127.

## 1.6.3 - 2026-06-25

### Added

- Add /ToUnicode CMaps to all fonts; rendering unchanged.

## 1.6.2 - 2026-06-25

### Fixed

- Remove stray trailing period from View Array Properties (0x240).

## 1.6.1 - 2026-06-25

### Added

- Embed fonts as subsets; add bookmarks, page labels, metadata;
  linearize.

## 1.6.0 - 2026-06-24

### Changed

- Replace prose intro page with a one-page legend. 106 pages.

## 1.5.2 - 2026-06-24

### Added

- readme: revision guide and BIOS download link.

## 1.5.1 - 2026-06-24

### Fixed

- Fix rationales mis-copied onto SATA/UFS/VGA/PS2 Support; default
  markers added to ten settings.

## 1.5.0 - 2026-06-24

### Changed

- Document of record set to BIOS GTRPRPI1001C; re-derived against
  GTRPR07.

## 1.4.1 - 2026-06-24

### Fixed

- Correct tallies: 421 performance, 978 default.

## 1.4.0 - 2026-06-23

### Removed

- Remove 35 duplicate rows; distinct-hardware rows retained. 113 ->
  106 pages.

## 1.3.5 - 2026-06-19

### Removed

- Drop performance marker from 603 rows with no performance
  dimension.

## 1.3.0 - 2026-06-19

### Changed

- Render performance recommendations inline; three-column portrait
  layout.

## 1.2.1 - 2026-06-17

### Changed

- Collapse runtime USB mass-storage dropdown to one row.

## 1.2.0 - 2026-06-15

### Added

- Add tiered performance recommendations with legend.

## 1.1.0 - 2026-06-15

### Added

- Add DASH/ASF and RAIDXpert2 chapters; Appendix A for excluded UEFI
  forms.

## 1.0.0 - 2026-06-15

### Added

- Initial catalog: 5 form-sets, 167 forms, 1,134 settings from
  GTRPR05.rom.
