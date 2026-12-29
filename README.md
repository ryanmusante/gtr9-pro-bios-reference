# Beelink GTR9 Pro · UEFI BIOS Setup Reference

**[Open the 100-page reference](GTR9Pro_BIOS_Settings.pdf)** · [Find a setting](#find-a-setting) · [Before making changes](#before-changing-a-value) · [Linux checks](#interpret-the-linux-checks) · [Firmware comparison](#firmware-comparison) · [Verify the PDF](#verify-the-pdf) · [Changelog](CHANGELOG.md) · [License](LICENSE)

Version 1.14.6 · 29 December 2026 · Local revision of Ryan Musante’s reference

Use this guide to compare a value in Setup with the default compiled into **GTRPRPI1001C**. The catalog covers **918 settings** on the Beelink GTR9 Pro with the Ryzen AI Max+ 395. A saved setting can differ from the compiled default. The operating system may use another value after startup.

**Check the board and BIOS first.** This archive contains documentation only. It does not include firmware or certify that any image is suitable for your machine.

## Match the machine first

| Check | Reference machine | If yours differs |
| --- | --- | --- |
| Product and processor | [GTR9 Pro with Ryzen AI Max+ 395](https://www.bee-link.com/products/beelink-gtr9-pro-amd-ryzen-ai-max-395) | The [Ryzen AI Max+ PRO 495 model](https://us.bee-link.com/products/beelink-gtr9-pro-amd-ryzen-ai-max-495) lists Radeon 8065S graphics. Use the [495 comparison](#ryzen-ai-max-pro-495-packages) for its distinct 128G and 192G packages. |
| Board and Ethernet | v2.2 with Realtek RTL8127 | Beelink lists separate [Intel E610 and Realtek RTL8127 branches](https://dr.bee-link.cn/?dir=uploads/GTR/GTR9-395/BIOS). |
| BIOS used for the catalog | GTRPRPI1001C | For GTRPR07 or GTRPR09, read the [firmware comparison](#firmware-comparison). For another build, confirm the values in that build. |

**Keep update media disconnected during inspection.** Beelink’s USB instructions for 1001C, 05, 07 and the Intel 110 and 112 builds describe a possible automatic flash. Use Setup on the installed system. Do not boot an update drive to identify the board.

### Enter Setup

Beelink’s [GTR9 Pro instructions](https://doc.bee-link.com.cn/books/gtr9-pro-bios/page/gtr9pro) say to press **Del** as the logo appears after powering on. Record the installed firmware and current settings before making changes. For a read-only visit, exit without saving. If you later change a setting, recheck the saved value and OS behavior after restart. Never copy raw NVRAM data between revisions.

To locate the fan settings, open **Advanced → Hardware Monitor → Smart Fan Function**. Compare the CPU fan controls on [page 10](GTR9Pro_BIOS_Settings.pdf#page=10) with the [startup example](GTR9Pro_BIOS_Settings.pdf#page=81). Check fan startup before applying a load. The full-speed request at 91 °C and the separate 90 °C thermal control on [page 35](GTR9Pro_BIOS_Settings.pdf#page=35) do not establish that both use the same sensor.

### Check the board in Fish

Run these read-only commands locally with Fish, GNU grep and pciutils. See [page 98](GTR9Pro_BIOS_Settings.pdf#page=98) for the full sequence. The microcode line is the first reported value. Before sharing output, redact device identifiers, private boot arguments and any sensitive diagnostics.

```fish
uname -r
grep -H . /sys/class/dmi/id/{product_name,board_name,board_version,bios_version,bios_date}
lspci -Dnnk -d ::0200
grep -m1 '^microcode' /proc/cpuinfo
```

Compare the DMI information with the label on the unit. The [PCI ID list](https://raw.githubusercontent.com/pciutils/pciids/master/pci.ids) identifies `10ec:8127` as Realtek RTL8127 and `8086:57b0` as an Intel E610-XT/E610-XT2 ID. Other E610 variants use different IDs. Use the vendor and device ID on the address line. A subsystem ID can repeat it. In [lspci](https://man7.org/linux/man-pages/man8/lspci.8.html) output, check the driver in use and distinguish built-in controllers from added adapters. If the board revision is missing or identifiers conflict, stop before updating. Ask [Beelink support](https://www.bee-link.com/pages/contact-us) privately to confirm your serial number and upgrade path.

Linux v7.4 lists the Realtek ID in [r8169](https://github.com/torvalds/linux/blob/v7.4/drivers/net/ethernet/realtek/r8169_main.c#L284) and the [Intel ID](https://github.com/torvalds/linux/blob/v7.4/drivers/net/ethernet/intel/ixgbe/ixgbe_type.h#L78) in [ixgbe](https://github.com/torvalds/linux/blob/v7.4/drivers/net/ethernet/intel/ixgbe/ixgbe_main.c#L140). A matching driver table shows support in that source revision. Use **Kernel driver in use** to check the binding. **Kernel modules** lists candidates.

### Which branch applies?

- **Version 2, Realtek.** [Beelink’s Q1 notes](https://www.bee-link.com/blogs/all/bios-update-summary-for-q1-2026) identify GTRPR05 in item 12 and restrict GTRPR07 to GTRPR0X in item 29. The GTRPR09 directory also specifies GTRPR0X. Its accompanying PDF filename identifies AGESA 1.0.0.2b.
- **Version 1, Intel.** Beelink lists GTRP112 in the Intel branch for the RDSEED issue and restricts it to GTRP1XX. [AMD-SB-7055](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7055.html) describes the underlying Zen 5 issue. The bulletin alone cannot establish a Beelink package’s applicability. See the [Intel comparison](#intel-e610-packages) for differences in Network Stack and C-state controls.
- **1001C.** The archived note mentions GTRPR05 and PI 1.0.0.1c, but its heading includes 390 in a 395 directory. Folder spellings include both `GTRPROX` and `GTRPR0X`. Ask Beelink whether your installed BIOS qualifies before choosing an image or flash method.

## Find a setting

The PDF is searchable offline. Read each index down the left column, then down the right. Some viewers move across the columns when you press Tab. After following a link near the foot of a page, check the setting at the top of the window. The toolbar can show the next page. For repeated prompts, match the chapter, form ID and parent mode. For example, `0x110` means DDR Options in AMD Overclocking and View Controller Information in RAIDXpert2.

| Task | Page |
| --- | --- |
| Read a row, interpret a symbol or check the original host profile | [2](GTR9Pro_BIOS_Settings.pdf#page=2) |
| Browse the contents and related controls | [3](GTR9Pro_BIOS_Settings.pdf#page=3), [4](GTR9Pro_BIOS_Settings.pdf#page=4) |
| Find a form in firmware order or compare chapter totals | [5–7](GTR9Pro_BIOS_Settings.pdf#page=5) |
| Compare automatic fan thresholds and startup PWM values | [10](GTR9Pro_BIOS_Settings.pdf#page=10), [19](GTR9Pro_BIOS_Settings.pdf#page=19), [81](GTR9Pro_BIOS_Settings.pdf#page=81) |
| Check passwords and Secure Boot | [17](GTR9Pro_BIOS_Settings.pdf#page=17) |
| Check the IOMMU and preboot DMA controls | [30](GTR9Pro_BIOS_Settings.pdf#page=30) |
| Compare fixed UMA reservations and shared GPU memory | [31](GTR9Pro_BIOS_Settings.pdf#page=31), [40](GTR9Pro_BIOS_Settings.pdf#page=40) |
| Check AC power-loss recovery and board power profiles | [33](GTR9Pro_BIOS_Settings.pdf#page=33), [34](GTR9Pro_BIOS_Settings.pdf#page=34) |
| Identify Ethernet branches and compare AMD PBS revisions | [54](GTR9Pro_BIOS_Settings.pdf#page=54) |
| Resolve conflicts between help text and field values | [66](GTR9Pro_BIOS_Settings.pdf#page=66) |
| Trace all 16 APTS states and compare eight driver bodies | [71](GTR9Pro_BIOS_Settings.pdf#page=71), [72](GTR9Pro_BIOS_Settings.pdf#page=72) |
| Check disk identity and RAID risks | [73–76](GTR9Pro_BIOS_Settings.pdf#page=73) |
| Check excluded forms and firmware evidence | [77](GTR9Pro_BIOS_Settings.pdf#page=77), [78](GTR9Pro_BIOS_Settings.pdf#page=78) |
| Open hardware, firmware and Linux sources | [79](GTR9Pro_BIOS_Settings.pdf#page=79), [80](GTR9Pro_BIOS_Settings.pdf#page=80) |
| Look up terminology or a hexadecimal form ID | [81](GTR9Pro_BIOS_Settings.pdf#page=81), [82–84](GTR9Pro_BIOS_Settings.pdf#page=82) |
| Search alphabetically or check what changed in GTRPR09 | [85–97](GTR9Pro_BIOS_Settings.pdf#page=85), [97](GTR9Pro_BIOS_Settings.pdf#page=97) |
| Run read-only Fish checks and interpret idle counters | [98](GTR9Pro_BIOS_Settings.pdf#page=98), [99](GTR9Pro_BIOS_Settings.pdf#page=99) |
| Diagnose a blank display, rejected loader or disk recovery prompt | [100](GTR9Pro_BIOS_Settings.pdf#page=100) |

## Interpret the catalog

The [UEFI specification](https://uefi.org/specs/UEFI/2.11/33_Human_Interface_Infrastructure.html) describes form sets, questions, options and defaults. The guide preserves firmware labels such as `I2C` and `Ac Power Loss Options` for searching. Some labels in Setup contain typographical errors. [Page 77](GTR9Pro_BIOS_Settings.pdf#page=77) explains how the guide abbreviates long lists and runtime placeholders.

| Mark | Meaning | Rows |
| --- | --- | ---: |
| ● KEEP | Preserve a working value or read the status field. | 552 |
| ▲ TUNE | Choose only with a reason, a baseline and a way to measure the result. | 361 |
| ◆ CHANGE | Consider the advice if its conditions apply. This may mean restoring a default. | 5 |

A separate blue **■** marks a 1001C Standard Default in **900 rows**. The other 18 entries cover 14 text fields, two passwords, array size and its unit. The RTC date and time templates do not establish the current clock. The six printed types are 659 selections, 241 numeric fields, 14 text fields, two passwords, one date and one time. The archived extraction also records checkboxes.

**Read the number in the correct base.** In this guide `0x` means hexadecimal. The UEFI numeric display flags request unsigned decimal for 160 rows and unsigned hexadecimal for 81. They do not specify how a particular Setup screen accepts input. For example, the automatic fan start value `0x64` means 100 decimal. Entering 64 decimal would mean `0x40`. The 182 numeric rows without a printed step have a step of zero in the form. UEFI 2.11 section 33.3.8.3.47 defines this as free-form input within the field’s limits. The other 59 rows have an explicit increment.

**Read the parent controls.** In 1001C, 25 rows each combine more than one declaration. Of the 984 mapped declarations, 613 sit inside a suppression, graying or disabling condition. They account for 547 rows. A condition can depend on another setting or a value the driver supplies. The remaining rows can still be unreachable through the menus. The 14 printed text rows represent 22 read-only declarations.

### How the counts reconcile

| Scope | Count | Interpretation |
| --- | ---: | --- |
| Declared forms | 202 | Seven selected English form sets in 1001C. |
| Indexed forms | 186 | 130 forms contain printed settings. The indexes include another 56 for navigation. Of the 16 omitted forms, four contain input declarations. |
| Distinct indexed IDs | 184 | `0x100` and `0x110` occur in both AMD Overclocking and RAID. See [page 84](GTR9Pro_BIOS_Settings.pdf#page=84). |
| Input declarations | 1,819 | All declarations in the seven form sets, including repeats and controls outside the printed rows. |
| Mapped declarations | 984 | The archived row records link these declarations to 918 printed entries. |
| Printed rows | 918 | The older 1,010 count also included 90 repeated PMF fields and two repeated RAID selectors. |

The 1,819 inputs divide into **984 mapped**, **400 others in indexed forms** and **435 in omitted forms**. Of the 400, 145 occur on forms with printed rows and 255 on navigation forms. The four omitted forms with inputs contain one Lock Legacy Resources checkbox, 91 unnamed numeric fields in Save & Exit, one Select Array question and 342 unnamed RAID fields (193 checkboxes and 149 numeric fields). The Boot Override heading and the reference below it do not count as inputs. One of the 91 fields, question `0xFE`, hides the reference when it equals `0xFFFF`. See [page 77](GTR9Pro_BIOS_Settings.pdf#page=77).

[Figure 0.2](GTR9Pro_BIOS_Settings.pdf#page=7) compares rows and forms. Setup has 35 indexed forms, CBS 51, PBS 14, AMD Overclocking 28, PMF 28, DASH 1 and RAID 29. [Figure 5.1](GTR9Pro_BIOS_Settings.pdf#page=71) explains why all 16 PMF states are indexed but only state 0 contributes six full rows.

## Before changing a value

Record the current value and parent mode. Treat each of the five **CHANGE** entries as a separate decision. Check the units, the reason for the change and the route back to the working configuration. An allowed range in a form can extend beyond safe operating limits.

| Area | What to verify |
| --- | --- |
| Boot and disk access | Test recovery media and an independent unlock method first. [Clearing the TPM](https://learn.microsoft.com/en-us/windows/security/hardware-security/tpm/initialize-and-configure-ownership-of-the-tpm) can destroy protected keys. If a Windows machine requires a TPM clear, start it from Windows. Leave the UEFI clear action alone. Restoring factory Secure Boot keys can remove Windows UEFI CA 2023 trust on affected systems. Follow [Microsoft’s troubleshooting guide](https://support.microsoft.com/en-us/servicing/os/secure-boot/2026/03/secure-boot-troubleshooting-guide) for the specific failure. |
| BitLocker and LUKS2 | Use the [BitLocker key ID](https://support.microsoft.com/en-us/windows/security/encryption/find-your-bitlocker-recovery-key) to locate the corresponding 48-digit recovery key. For [LUKS2](https://www.freedesktop.org/software/systemd/man/latest/systemd-cryptenroll.html), test an independent passphrase or recovery key. Preserve existing key slots while investigating a TPM policy change. |
| Storage | Preserve the installed NVMe mode. [AMD RAID](https://drivers.amd.com/relnotes/amd%20raid%20user%20guide%20-%2053987_3.31%20apr%202024.pdf#page=95) can take control of all internal NVMe drives. AMD [excludes Thunderbolt devices](https://drivers.amd.com/relnotes/amd%20raid%20user%20guide%20-%2053987_3.31%20apr%202024.pdf#page=96) from RAID support. Confirm the boot driver, disk identities and a restorable offline backup. AMD lists [RAID 0 and 1 for the 395](https://www.amd.com/en/support/downloads/drivers.html/processors/ryzen/ryzen-ai-max-series/amd-ryzen-ai-max-plus-395.html). |
| CPU fans | [Beelink’s fan guide](https://doc.bee-link.com.cn/books/gtr9-pro-bios/page/gtr9pro) recommends a startup PWM of at least 65 decimal in Automatic Mode. In 1001C, `OemSetupVar` selects 100 when zero and 70 otherwise. Setup question `0x14A` is an internal, disabled field. In Manual Mode, the marked fixed duty is `0x7F` (127 on a 0–255 scale). Beelink illustrates 255. The 65 minimum applies to automatic startup only. Verify both fans start and check the temperature on your unit. |
| Blank display | Check the cable, selected input and monitor first. Allow startup to finish. [Beelink support](https://bbs.bee-link.com/d/10584-bios-reset-grt9-pro) describes model-dependent reset locations. Confirm the exact control and procedure before using it. Never probe an unidentified port. Clearing CMOS, restoring Secure Boot keys and clearing the TPM are separate actions. |
| Power | [AMD](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html) specifies a default TDP of 55 W and a 45–120 W cTDP range. [Beelink’s profiles](https://doc.bee-link.com.cn/books/gtr9-pro-bios/page/gtr9-pro-TFn) describe Balance at 120 W and Performance up to 140 W. [AC loss recovery](https://doc.bee-link.com.cn/books/gtr9-pro-bios/page/gtr9-pro) controls what happens when power returns. |

**Check BitLocker before an update.** [Microsoft’s BitLocker FAQ](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/faq) explains when a firmware or Secure Boot database update may require temporary suspension. Check the update method and integrity policy. If suspension is required, keep the device physically secure and confirm that protection resumes afterward.

**Keep the timers separate.** [Setup Prompt Timeout](GTR9Pro_BIOS_Settings.pdf#page=18) sets the wait for the Setup key. The [ASF watchdogs](GTR9Pro_BIOS_Settings.pdf#page=72) monitor startup. The [ASF specification](https://www.dmtf.org/sites/default/files/standards/documents/DSP0136.pdf#page=76) describes a two-byte timer in seconds in the watchdog message (section 5.1.4.1, printed page 71). Confirm the units and meaning of zero in the board’s Setup fields with the management provider before changing them. A bootloader countdown serves a separate purpose.

**Verify the cache tag size before creation.** The two variants test internal question `0x6D`. Zero selects a blank default and grays out Create Array. A nonzero value selects the variant marked 64KB. Other conditions can hide either field. [AMD’s Table 14](https://drivers.amd.com/relnotes/amd%20raid%20user%20guide%20-%2053987_3.31%20apr%202024.pdf#page=37) lists 256 K for an all-NVMe array. Check the actual selection in Setup. AMD states that the tag size cannot be changed once the array is created.

**Check the cache layer.** The [array cache controls](GTR9Pro_BIOS_Settings.pdf#page=74) differ from physical-disk settings. [AMD RAID User Guide 3.31, April 2025, page 52](https://drivers.amd.com/relnotes/amd%20raid%20user%20guide%20-%2053987_3.31%20apr%202024.pdf#page=52) says that RAIDXpert2 disables physical-disk read-ahead and write-back controls for NVMe. This does not establish how the SSD manages its own volatile cache. Verify power-loss protection before using write-back caching.

**Read the title before using a bulk selection.** In [Delete Array](GTR9Pro_BIOS_Settings.pdf#page=75) (form `0x230`), the help for Check All and Uncheck All refers to disks for array creation. These actions apply to the array checkboxes on the deletion form. The Delete Array(s) link leads to a separate warning. Array numbers can change across boots and utilities. Match the live array, capacity and member disks before any destructive action. Do not initialize a disk belonging to an array.

**Read the memory example.** [Page 40](GTR9Pro_BIOS_Settings.pdf#page=40) interprets the firmware labels `512M` and `96G` as 512 MiB and 96 GiB for the illustration. Subtracting those amounts from 128 GiB gives 127.5 GiB and 32 GiB before other reservations. AMD’s compute example uses the wording “0.5 GB”. The figure uses the closest listed firmware choice. [Beelink’s graphics instructions](https://doc.bee-link.com.cn/books/gtr9-pro-bios/page/gtr9-pro-CDf) illustrate Dedicated Graphics Memory and include a screen showing Intel I225-V. Use those screens to understand the setting. Identify the actual board from its own labels and PCI inventory.

**Check the units.** On [pages 34–35](GTR9Pro_BIOS_Settings.pdf#page=34), system profiles use watts. The sustained power limit (SPL) and package power tracking (PPT) limits use milliwatts. The historical 85,000 mW limits on page 2 equal 85 W each. They constrain the same system over different intervals. Do not add them. TDC and EDC use milliamperes in these forms (1,000 mA = 1 A). The slow PPT time constant uses seconds. Leave SPL Control and PPT Control on Auto unless Beelink has validated overrides. The 90 °C threshold in the form and AMD’s 100 °C maximum operating temperature serve different purposes. [AMD warns](https://docs.amd.com/r/en-US/68886-ryzen-master-user-guide/Warning) that operation outside specifications can damage hardware and corrupt data.

**Check the form.** In System Configuration, both 28W and Auto use `0xF`. The [compiled default](GTR9Pro_BIOS_Settings.pdf#page=34) is 120W (`0x3`). Beelink illustrates Balance and Performance. The form lists 12 choices. In 1001C the System Configuration selector appears when ECO Mode is Auto. Both Enabled and Disabled hide it. The two fields have separate defaults. In the [firmware rollback controls](GTR9Pro_BIOS_Settings.pdf#page=39), SPL means security patch level. Changing these controls can permanently restrict the firmware revisions the CPU accepts.

### Why a control may be unavailable

- **Combo CBS.** In 1001C, the compiled value `0xFE` hides Combo CBS and [SCPC attribute control](GTR9Pro_BIOS_Settings.pdf#page=30). Both require `0xFF` to appear, as does MPM attribute control on [page 40](GTR9Pro_BIOS_Settings.pdf#page=40). SCPC values 1–3 gray out IOMMU, both SVM settings and [GPU Host Translation Cache](GTR9Pro_BIOS_Settings.pdf#page=31). Values 2 and 3 also gray out DMAr Support and DMA Protection. Leave undocumented profile codes unchanged.
- **Firmware anti-rollback.** Combo CBS at `0xFE` also grays out FAR enforcement and both SPL readings. Initial SPL requires the SPL update switch to be enabled. The zero in a compiled field gives no evidence of the actual fuse level.
- **Temperature.** The Thermal Control help calls the limit `TctlMax`. Manual mode exposes a field labeled `TjMax`. The compiled 90 °C value is a setting. It cannot identify the temperature sensor used for fan control or establish a measured junction temperature.
- **Memory menus.** An internal CBS question (`0x154`) on [page 40](GTR9Pro_BIOS_Settings.pdf#page=40) must equal 1 for the [LPDDR Options link](GTR9Pro_BIOS_Settings.pdf#page=23) to be active. Within that menu, Auto under Active Memory Timing Settings grays out the SPD and Non-SPD timing links. The separate [LPDDR Data Eye link](GTR9Pro_BIOS_Settings.pdf#page=29) requires MBIST Enabled.
- **I/O menus.** On [pages 31–33](GTR9Pro_BIOS_Settings.pdf#page=31), the I3C mode, UART legacy and USB4 PCIe tunnel fields depend on explicit controller selections. If Auto hides a field, check the controller in the OS before drawing conclusions about runtime behavior.
- **PCI resources.** The separate `PciDynamicSetup` form `0x1` falls outside the seven cataloged sets. Its 1001C standard defaults select Above 4G Decoding, Re-Size BAR Support and SR-IOV Support. These are distinct from the [PBS address limit](GTR9Pro_BIOS_Settings.pdf#page=41). Check menu visibility and active device support separately. The form warns that changing PCI settings can hang the system.
- **Curve controls.** In [AMD Overclocking](GTR9Pro_BIOS_Settings.pdf#page=61), the [Precision Boost Overdrive link](GTR9Pro_BIOS_Settings.pdf#page=55) requires [question `0xBD`](GTR9Pro_BIOS_Settings.pdf#page=66) to equal 1. Advanced and an internal flag (question `0xB4` equal to 1) gate the curve links. All Cores exposes sign and magnitude. Per Core uses dynamic entries, so the static form cannot tell you each core’s offset.

### Read a manual timing without applying it

The two `Tcl Ctrl` selectors default to Auto. The manual CAS latency fields have different starting values.

| Form | Compiled manual value | Where to look |
| --- | --- | --- |
| AMD CBS | `0x8` (8) | [Selector on p. 23](GTR9Pro_BIOS_Settings.pdf#page=23) and [value on p. 24](GTR9Pro_BIOS_Settings.pdf#page=24) |
| AMD Overclocking | `0x16` (22) | [Selector and value on p. 56](GTR9Pro_BIOS_Settings.pdf#page=56) |

Leave both selectors on Auto to retain trained timing. Neither manual value establishes the active latency. See [AMD’s DRAM timing definitions](https://docs.amd.com/r/en-US/68886-ryzen-master-user-guide/DRAM-Timing-Configuration).

## Interpret the Linux checks

[Page 98](GTR9Pro_BIOS_Settings.pdf#page=98) collects read-only checks. A missing file can mean that a driver or kernel does not expose it. For the complete sequence use Fish, GNU coreutils, grep and sed, pciutils, getconf, bootctl and systemctl. The [bootctl status](https://www.freedesktop.org/software/systemd/man/latest/bootctl.html) filter expects English labels. The command requests the C locale and disables [systemd colors](https://www.freedesktop.org/software/systemd/man/latest/systemd.html#%24SYSTEMD_COLORS) so formatting codes cannot hide headings from grep. Match each Product line to its heading. The current boot loader and the current stub can differ. Read the parenthesized Secure Boot mode. A [variable read failure](https://github.com/systemd/systemd/blob/117027911e0723a497885b6709775247357a206c/src/basic/efivars.c#L389-L401) can yield [`disabled (unsupported)`](https://github.com/systemd/systemd/blob/117027911e0723a497885b6709775247357a206c/src/bootctl/bootctl-status.c#L505-L517). Treat that as inconclusive. Review diagnostic messages separately. They can bypass the filters.

**IOMMU boot arguments.** Copy both lines of the page 98 pipeline together. It reads the text supplied at boot for `iommu`, `amd_iommu` (also `amd-iommu`), `iommu.passthrough` and `iommu.strict`. It preserves repetitions in order and stops at the standalone `--` separator for init. Consult the [kernel parameter documentation](https://docs.kernel.org/admin-guide/kernel-parameters.html) and compare with the running system.

The first GNU sed pass removes the final procfs newline and maps embedded line feeds and byte `0xA0` to spaces. [Linux v7.4](https://github.com/torvalds/linux/blob/v7.4/lib/cmdline.c#L244-L295) uses a [byte classification table](https://github.com/torvalds/linux/blob/v7.4/lib/ctype.c#L14-L34) that treats `0xA0` as whitespace, even within a multibyte character. Fish groups double-quoted text. The final filter prints only matching arguments made of visible, non-space ASCII. It deliberately skips arguments containing spaces, controls or non-ASCII bytes. Check the original locally if quoting looks incomplete.

An empty result can mean no match, a skipped argument or a read error. Review diagnostics and run `echo $pipestatus` immediately after a pipeline to check each stage. A Fish loop over an unmatched wildcard can finish without output. Review the output privately before sharing it.

For example, the [Linux v7.4 AMD parser](https://github.com/torvalds/linux/blob/v7.4/drivers/iommu/amd/init.c#L3863-L3898) has no `amd_iommu=on` option. The [x86 parser](https://github.com/torvalds/linux/blob/v7.4/arch/x86/kernel/pci-dma.c#L109-L168) treats `iommu=pt` as a request for passthrough by default. Neither string establishes any particular device’s current domain.

Copy every line of each shaded block on page 98. Keep `begin` and both closing `end` keywords so the loop variables stay local. Include the `grep` after `end; end` in the GPU example. It reads the shared TTM threshold once, even if the loop finds no GPU. The final `systemctl` command names the five sleep targets in the profile. Piping through `cat` keeps the state column intact on narrow terminals. If a target is absent from the output, check for missing unit files and diagnostics. A successful `cat` alone cannot confirm the lookup succeeded.

| Observation | How to interpret it |
| --- | --- |
| Ethernet and USB4 | Match each endpoint to its PCI ID, driver and position in the tree. A [report of a missing RTL8127](https://bbs.bee-link.com/d/12392-gtr9-pro-second-rtl8127-10gbe-port-pcie-00032-disappears) describes one system. It cannot establish a universal GPIO cause, port address or reset procedure. For USB4, check [speed per lane and lane count](https://github.com/torvalds/linux/blob/v7.4/Documentation/ABI/testing/sysfs-bus-thunderbolt#L144-L170) in each direction. Compare the same cable and device on both ports. File throughput alone cannot establish link speed. |
| IOMMU | The [group type](https://github.com/torvalds/linux/blob/v7.4/Documentation/ABI/testing/sysfs-kernel-iommu_groups) reports the default domain. The page 98 loop lists group members even if the type file is unreadable. In that case the default domain is unknown. Match the PCI addresses to `lspci -Dnnk`. The `-k` option reports drivers. `identity` bypasses translation, `DMA` translates and `DMA-FQ` translates with batched invalidation, which can reduce protection. Check [PerfOpt eligibility](https://github.com/torvalds/linux/blob/v7.4/drivers/iommu/amd/iommu.c#L3208-L3260) and the [optional enable step](https://github.com/torvalds/linux/blob/v7.4/drivers/iommu/amd/iommu.c#L2997-L3010) separately. The v7.4 graphics quirk checks vendor, class, upstream bridge, trust, memory encryption and hardware support. A group type cannot establish the isolation of a different device. |
| Device assignment and NPU | Confirm the entire [VFIO group](https://docs.kernel.org/driver-api/vfio.html) before assignment. For [XDNA](https://docs.kernel.org/accel/amdxdna/amdnpu.html), compare the [PCI ID](https://github.com/torvalds/linux/blob/v7.4/drivers/accel/amdxdna/amdxdna_pci_drv.c), revision, accelerator node and driver. Linux v7.4 lists revisions `0x10`, `0x11` and `0x20` for `1022:17f0`. Verify actual execution with a supported workload. |
| Graphics memory | [AMDGPU](https://docs.kernel.org/gpu/amdgpu/driver-misc.html) reports VRAM, CPU-visible VRAM and GTT totals in bytes. Visible VRAM overlaps VRAM. The historical GTT figure on page 2 is capacity. Compare `mem_info_gtt_total` with `mem_info_gtt_used` for current usage. [TTM](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/ttm/ttm_device.c#L91-L100) counts pages. Above the [page threshold](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/ttm/ttm_tt.c#L381-L404), TTM tries to reclaim memory. The threshold is shared. The command reads the module value once, even if no GPU matches. It does not reserve memory or guarantee an allocation. For GiB, multiply pages by the byte count from `getconf PAGESIZE` and divide by 1,073,741,824. With 4 KiB pages, divide the page count by 262,144. [Linux v7.4 AMDGPU](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/amd/amdgpu/amdgpu_ttm.c#L2208-L2238) initializes GTT from the page threshold unless overridden and caps it at total system RAM on an APU. A later threshold reading need not equal the initialized capacity. [amdgpu.gttsize is deprecated](https://docs.kernel.org/gpu/amdgpu/module-parameters.html). |
| ROCm | [AMD’s RDNA 3.5 guide](https://rocm.docs.amd.com/en/latest/reference/system-optimization/rdna3-5.html) gives a small fixed reservation as a compute example. AMD lists Linux 6.18.4 or later for the required kernel fixes outside its specified Ubuntu variants. Its compatibility table covers AMD prebuilt binaries. For `gfx1151` on CachyOS, check the installed package source and ROCm version. The guide treats native Arch Linux packages separately. |
| GPU and NPU hangs | [TheRock issue 8709](https://github.com/ROCm/TheRock/issues/8709) concerns specific hardware and firmware. If a combined workload hangs, stop it, record the versions, and isolate the workloads. Keep fabric clocks on Auto and seek board-specific guidance. |
| AMD PMF | The [function definitions](https://github.com/torvalds/linux/blob/v7.4/drivers/platform/x86/amd/pmf/pmf.h), [ACPI interface](https://github.com/torvalds/linux/blob/v7.4/drivers/platform/x86/amd/pmf/acpi.c) and [slider logic](https://github.com/torvalds/linux/blob/v7.4/drivers/platform/x86/amd/pmf/sps.c#L241-L266) describe the driver. Check the firmware’s advertised capabilities before interpreting a stored state as active. |
| CPU idle | [Linux v7.4](https://github.com/torvalds/linux/blob/v7.4/drivers/cpuidle/cpuidle.c#L234-L339) charges `usage` and `time` to the state the driver reports entering. A negative return increments `rejected` for the state passed to the driver. A timer fallback can change the governor’s original choice. The per-CPU [`disable` file](https://github.com/torvalds/linux/blob/v7.4/drivers/cpuidle/sysfs.c#L279-L285) reports the user-policy bit. A driver can [initialize it](https://github.com/torvalds/linux/blob/v7.4/drivers/cpuidle/cpuidle.c#L651-L656). Zero does not rule out driver restrictions. The [menu](https://github.com/torvalds/linux/blob/v7.4/drivers/cpuidle/governors/menu.c#L364-L366) and [TEO](https://github.com/torvalds/linux/blob/v7.4/drivers/cpuidle/governors/teo.c#L388-L391) governors can fall back to state 0 when all states are disabled. [CPU idle counters](https://docs.kernel.org/admin-guide/pm/cpuidle.html) cannot prove that the system suspended. |
| Suspend | In [mem_sleep](https://docs.kernel.org/admin-guide/pm/sleep-states.html), `[s2idle] deep` selects suspend-to-idle and offers suspend-to-RAM. The brackets do not prove actual hardware residency. A [masked unit](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) blocks activation through that [systemd path](https://www.freedesktop.org/software/systemd/man/latest/systemd.special.html). Read the STATE column. The PRESET column can say enabled even if STATE says `masked` or `masked-runtime`. A runtime mask lasts until removed or the next boot. A mask blocks new activation. A unit can still be active. |

### Check CPU, storage and links

These optional checks add util-linux (`lscpu`, `lsblk` and `findmnt`). They omit serial numbers, filesystem labels and volume IDs. Keep the results local. Check for errors after each command.

```fish
grep '^PRETTY_NAME=' /etc/os-release
LC_ALL=C lscpu | grep -E '^((CPU|Thread|Core|Socket)\(s\)[^:]*|Vendor ID|Model( name)?|CPU family|Stepping|L[1-3][di]? cache):'
grep -E '^(MemTotal|MemAvailable):' /proc/meminfo
lspci -Dnnk -d ::0108
lspci -Dt
lsblk -o KNAME,MAJ:MIN,TYPE,SIZE,TRAN,FSTYPE
findmnt -nro MAJ:MIN,FSTYPE,TARGET | grep -E ' /(boot(/efi)?|efi)?$'
bootctl --print-esp-path
```

- **CPU and memory.** [AMD’s 395 specifications](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html) list 16 Zen 5 cores, 32 threads, 16 MB L2, 64 MB L3, a 3 GHz base clock and boost up to 5.1 GHz. The boost figure is a peak. OS topology reflects the CPUs visible to this boot. The 128 GB product configuration uses soldered LPDDR5X. Linux `MemTotal` measures usable RAM after reservations. `MemAvailable` estimates memory available for new applications.
- **Storage.** Beelink lists two PCIe 4.0 M.2 2280 slots. Class `0108` finds nonvolatile memory controllers, including NVMe. Match kernel names and `MAJ:MIN` within this boot. The filter shows root and common boot mount points. Stacked devices, Btrfs and virtual filesystems can complicate the mapping. `bootctl --print-esp-path` reports the EFI system partition it finds. A FAT filesystem or a `/boot` mount alone cannot identify the partition used at startup. Missing paths or permission errors leave the question open.
- **Links.** Compare the PCI tree with the addresses below. The PCI loop checks nonvolatile memory, Ethernet, display and selected serial bus classes. It reports current and maximum rates and widths where exposed. The second loop checks USB4 or Thunderbolt routers that expose link speeds.

```fish
begin
    for dev in /sys/bus/pci/devices/*
        if grep -Eq '^0x(0108|0200|0c03|0c80|03)' $dev/class
            if test -e $dev/current_link_speed
                grep -H . $dev/{current,max}_link_{speed,width}
            else
                echo "No link speed for $dev"
            end
        end
    end
    for router in /sys/bus/thunderbolt/devices/*-*
        if test -e $router/rx_speed
            grep -H . $router/{rx,tx}_{speed,lanes}
        end
    end
end
```

A PCIe speed in GT/s is a transfer rate per lane. Check width separately. A device can negotiate a lower rate at idle. For USB4, compare lanes and speed separately in each direction. Beelink specifies two 40 Gbps USB4 ports. A router entry alone cannot prove that a particular peripheral, cable, tunnel or Thunderbolt feature works. Missing attributes leave the negotiated rate unknown.

### Check sleep target activity

Read the unit-file state on page 98 and compare it with current activity on a running systemd system.

```fish
systemctl show --no-pager -p Id -p LoadState -p ActiveState -p UnitFileState {sleep,suspend,hibernate,hybrid-sleep,suspend-then-hibernate}.target
```

Match each `Id` to its own fields. A missing unit, an inactive unit and a masked unit describe different conditions. If systemctl cannot reach the system bus, these checks cannot establish the active state.

### Companion repositories

The historical host values on [page 2](GTR9Pro_BIOS_Settings.pdf#page=2) come from [version 1.10.3](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/a2280178c53c4e3e66c9a5034155dea067689d99). The following snapshots distinguish those observations from later software releases. The manual and each project use independent version numbers. Compare the linked commits. The [older installer release](https://github.com/ryanmusante/ry-install/tree/ec412a554184bbece3e4adf16749073985f8c1ca) reports 7.154.1.

| Project | Version reviewed | Purpose |
| --- | --- | --- |
| [ry-install](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/ry-install.fish#L642-L678) | 7.312.0 | Installation and boot policy |
| [ry-verify](https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/ry-verify.fish#L442-L479) | 7.312.0 | Post-boot verification |
| [cachyos-gtr9-iso](https://github.com/ryanmusante/cachyos-gtr9-iso/tree/eec5804cbc15d136fc105981e168574e12a04e92) | 7.312.0 | Installation media |
| [cachyos-tuning-audit](https://github.com/ryanmusante/cachyos-tuning-audit/tree/296cb06223ab11461ebada6a6eaaf7a7f9942da1) | 7.312.0+rev.12.3 | Workstation tuning documentation |
| [ry-dashboard](https://github.com/ryanmusante/ry-dashboard/tree/7a587f9bfaa8bae7e7ea290dbb6868b5c093127b) | 1.9.0 | Monitoring |
| [cachyos-kvm-configuration](https://github.com/ryanmusante/cachyos-kvm-configuration/tree/7ddbe8337e4c558c00c2282390a55ffe041d91a4) | 7.3.0 | Virtualization |
| [gtr9-postboot-log-analysis](https://github.com/ryanmusante/gtr9-postboot-log-analysis/tree/663a1856e2df57debcbb368f89ee6177eb168fde) | 7.42.0 | Boot diagnostics |

The linked ry-install snapshot requests `iommu=pt`, `processor.max_cstate=1` and the performance ASPM policy. It also specifies sleep target masks. For installed profile units, the [ry-verify mask check](https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/ry-verify.fish#L1924-L1937) expects `masked`. The [dashboard](https://github.com/ryanmusante/ry-dashboard/blob/7a587f9bfaa8bae7e7ea290dbb6868b5c093127b/ry-dashboard.bash#L1194-L1209) accepts an inactive `masked-runtime` unit. That state fails the verifier’s persistence check. Its [runtime check](https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/ry-verify.fish#L2750-L2768) flags units that are still active. Compare these requests with actual groups, the idle driver and unit states. An unblocked amdxdna module and a passthrough request alone cannot demonstrate NPU execution.

The [ry-install BIOS note](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#L345-L349) describes an 85 W profile. Its `STAPM Boost Override = 1` does not distinguish the visible label from the stored code. In 1001C, Manual STAPM Control exposes both boost selectors. The override label `1` stores `0`, while the help associates `1` with using STAPM Boost. The [tuning guide](https://github.com/ryanmusante/cachyos-tuning-audit/tree/296cb06223ab11461ebada6a6eaaf7a7f9942da1) reports displayed Override `1` and Boost `0` on page 176. Both encode zero. These selections alone cannot confirm the active policy. See [page 35](GTR9Pro_BIOS_Settings.pdf#page=35).

**When comparing the tuning guide, pages 175–178**, use its BIOS reference version 1.13.0 for historical context. The 07 and 09 visibility test concerns Global C-state Control within CPU Common Options. The 09 change to 20/25/45 °C is for the hidden system fan. It leaves the two CPU fan curves separate. The PBS shifts on [page 97](GTR9Pro_BIOS_Settings.pdf#page=97) are question IDs. They do not specify NVRAM offsets. Consider each CHANGE condition separately and use [this edition’s checksum](#verify-the-pdf).

### Compare two CPU0 readings

Run this block on an otherwise steady system (syntax checked in [Fish](https://fishshell.com/docs/current/language.html) 3.6.0, 4.0.2, 4.9.3 and 4.10.1). A missing path can mean that the kernel or driver does not expose the counter.

```fish
begin
    for sample in 1 2
        date --iso-8601=seconds
        cat /sys/devices/system/cpu/cpuidle/current_driver
        for state in /sys/devices/system/cpu/cpu0/cpuidle/state*
            grep -H . $state/{name,disable,usage,rejected,time}
        end
        if test $sample -eq 1
            sleep 10
        end
    end
end
```

Compare the same CPU, state directory, state name and driver within one boot. Discard the sample if a counter falls or the state changes. The pause is ten seconds. Reading the files takes additional time. The [worked example](GTR9Pro_BIOS_Settings.pdf#page=99) assumes an interval of exactly ten seconds. The increase of 1,500,000 microseconds is 1.5 seconds, or 15% of that interval for the selected state on CPU0.

## Firmware comparison

The [1.11.1 records](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/427d10061d1fd48dfbab573d04f07697d919a900) document the firmware extraction. The 918 setting names, input types and option strings match the entries on the corresponding catalog pages. The six package and ROM digests and the 24 driver digest entries for those three builds match the archive. The comparisons below add GTRPR05, four Intel E610 packages and two PRO 495 packages. Only the 1001C forms supply the printed rows. The [archived extraction and row index](https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/427d10061d1fd48dfbab573d04f07697d919a900/GTR9Pro_Audit.html) provide the underlying comparison. Beelink may change its listings.

| Image | Global C-state Control | Other differences |
| --- | --- | --- |
| GTRPRPI1001C | Auto [0x3] | Reference for every printed option and default (note names `PI 1.0.0.1c`). |
| GTRPR07 | Disabled [0x0] | Adds a visibility test. The other six selected form sets match 1001C after normalization. |
| GTRPR09 | Disabled [0x0] | Vendor PDF names **AGESA 1.0.0.2b**. Retains the GTRPR07 CBS condition. Revises hidden system fan and PBS button controls. Adds FIPS ROM and SoundWire controls. |

Each of the three builds declares 202 forms in the seven selected sets. GTRPR07 retains 1,819 inputs. GTRPR09 has **1,835**, adding eight selections and eight numeric declarations in PBS. These include 13 SoundWire questions, a button override, FIPS ROM Enablement and its hidden flag. The additional questions do not change the 1001C catalog.

**Match by form and prompt.** In 1001C, PBS question `0x94` is Touchpad Slave address in form `0x12`. In GTRPR09, the same ID identifies SoundWire Controller Select in form `0x11`. The [archived comparison](GTR9Pro_BIOS_Settings.pdf#page=97) lists 13 SoundWire additions at `0x94–0xA0`. Later IDs shift. A question number alone cannot identify a setting across revisions.

**Power button.** In 1001C, PBS question `0x1C` selects Legacy (code 0, default) or Generic (code 1). In GTRPR09, method question `0x80C` offers Generic Button Device (code 0) and ACPI Control Method (code 1, default). Generic exposes question `0x1C`, now a press duration of four seconds (default) or ten seconds. Compare the [method](GTR9Pro_BIOS_Settings.pdf#page=42) and [override](GTR9Pro_BIOS_Settings.pdf#page=97) by function before interpreting a code.

On 07 and 09, CBS suppresses Global C-state Control unless question 0x700B equals Display [0x2]. The flag at 0x700B hides itself at its default of 0. The test applies to a question within CPU Common Options (0x7001). The CBS root is 0x7000. Compare the running idle driver separately. The GTRPR09 FIPS ROM control warns of a permanent change. Leave it unchanged. Dates below are the ZIP **Last change** dates in Beelink’s listings. Publication dates were not established. A modification date cannot establish the BIOS build date.

### Vendor packages and ROMs

On 29 December 2026, the [RTL8127 directory](https://dr.bee-link.cn/?dir=uploads/GTR/GTR9-395/BIOS/GTR9-Version2--RTL8127-Ethernet/) listed GTRPR05 as the original version alongside the three packages compared below. Open the individual folder to read **Last change** for the ZIP. The folders showed 11 December 2026 while the ZIP files retained their earlier dates.

The GTRPR07 and GTRPR09 archives contain Windows and EFI utilities. Their names include `WinFlash` and the accompanying PDF filenames mention USB. Confirm the procedure with Beelink for the installed BIOS and exact board before choosing an update method.

Each extracted ROM in the comparison was 33,554,432 bytes. The tables give the archive names and the ROM paths inside them. The URLs preserve Beelink’s folder spellings. Beelink displays rounded sizes with an MB label. The archived extraction records 10,419,356 bytes for 1001C, 10,990,217 for 07 and 12,790,893 for 09. The digests identify those copies. They cannot authenticate a firmware image.

**[GTRPRPI1001C](https://dr.bee-link.cn/?dir=uploads/GTR/GTR9-395/BIOS/GTR9-Version2--RTL8127-Ethernet/GTR9-Version2-GTRPRPl1001C-Note-secure-boot-update-AMD-AGESA-only-GTRPROX-can-flash) · 26 May 2026 · ZIP 9.94 MB**

| File | SHA-256 |
| --- | --- |
| `GTRPRPI1001C(1).zip` | `e058414bea2fb4d0dcbe2e5c54914e81c5d528ccf2c86a6c4ad26cde75b732cd` |
| `GTRPRPI1001C.rom` | `9efad0c1cfb257c01efdf8eab09933fee7e5190411c3599fa195dd8df5bc3ff1` |

**[GTRPR07](https://dr.bee-link.cn/?dir=uploads/GTR/GTR9-395/BIOS/GTR9-Version2--RTL8127-Ethernet/GTR9-Version2-GTRPR07_Note-code-update-only-GTRPR0X-can-flash) · 16 April 2026 · ZIP 10.48 MB**

| File | SHA-256 |
| --- | --- |
| `GTRPR07_WinFlash.zip` | `d49c14d3e7f055a7041d1a3bb68dca620014071097a1c25220f24d813f93dc6d` |
| `GTRPR07_WinFlash/GTRPR07.rom` | `3aa361ed51ed9c480388406247d403cdb2179630ffe829cbfa3365f84553f610` |

**[GTRPR09](https://dr.bee-link.cn/?dir=uploads/GTR/GTR9-395/BIOS/GTR9-Version2--RTL8127-Ethernet/GTR9-Version2-GTRPR09--update-AGESA--update-only-GTRPR0X-can-flash) · 5 November 2026 · ZIP 12.2 MB · AGESA 1.0.0.2b**

| File | SHA-256 |
| --- | --- |
| `GTRPR09_WinFlash.zip` | `4b1eb1c92fba4a324b397ed1b2fa7bf2e65e587d396650a7a4e56a9fd6497bf5` |
| `GTRPR09_WinFlash/GTRPR09.rom` | `76fc981a8b9f590d9bdb0e6db6311f740e9c6a5b1c5b312d364e410bac799520` |

### Historical comparison with GTRPR05

The [original RTL8127 package](https://dr.bee-link.cn/?dir=uploads/GTR/GTR9-395/BIOS/GTR9-Version2--RTL8127-Ethernet/GTR9-Version2-GTRPR05_Note-Original-Version) has a ZIP modification date of 1 April 2026. The seven English form sets contain 202 forms and 1,819 inputs. Six sets match GTRPR07 after normalization, including the CBS default of Disabled for Global C-state Control and its visibility test. In AMD Overclocking, 05 suppresses SMT Control and Down Core Mode unless question `0xB7` equals `0xFF`. The 07 forms omit those two tests. The PDF’s three-image comparison uses 1001C as its baseline.

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `GTRPR05_WinFlash.zip` | 11,110,806 | `20bf10aed2830ec9d729af6c610d057e16ace815f40a30e3ddfc23e8bf16e550` |
| `GTRPR05_WinFlash/GTRPR05.rom` | 33,554,432 | `3ee2ad4cc08ed85cf37c35cf3c4c8c343653bd8c32a038d35d5f64ef436a1c4d` |

### Intel E610 packages

These four Version 1 packages each have 202 forms and 1,820 inputs in the selected sets. The additional input relative to 1001C is a second **Network Stack** question in Setup `0x2752`. The labels alone conceal a difference in storage and defaults.

| Image | Question | Variable store and offset | Standard default |
| --- | --- | --- | --- |
| 1001C | `0xA5` | `0x12` at `0x0` | Disabled |
| All four Intel images | `0xFFF5` | `0xF101` at `0x71` | Disabled |
| All four Intel images | `0xA6` | `0x12` at `0x0` | Enabled, always suppressed |

On Intel, the IPv4 PXE Support condition checks the hidden `0xA6`. This does not establish which network functions are available at startup. Check the visible settings, boot options and actual controller.

- GTRP108 and GTRP112 mark Global C-state Control Auto. GTRP108 marks Generic Button (ACPI0011) and WLAN D3Cold Enabled where 1001C marks Legacy Power Button (PNP0C0C) and Disabled.
- GTRP110 and GTRP110_test2 mark Global C-state Control Disabled with the same visibility test as GTRPR07. Their seven normalized form exports match each other. The ROMs have different digests.
- GTRP112 and 1001C differ only in Setup among the seven normalized exports. The packages belong to separate hardware branches.

**[GTRP108](https://dr.bee-link.cn/?dir=uploads/GTR/GTR9-395/BIOS/GTR9-Version1-Intel-E610-Ethernet-/-GTR9-Version1-P108-P110_WinFlash-/) · 16 September 2025**

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `GTRP108_WinFlash-more-VRAM-options.zip` | 10,926,945 | `75392ceb8fc1beaf042843c5683eb3c0db83b37ca3bacbd57014d721bae46ffe` |
| `GTRP108.rom` | 33,554,432 | `f45784abecabd014589530a9717f8d3893c01219acd0b4ce06b38b9ebd18ba2a` |

**[GTRP110](https://dr.bee-link.cn/?dir=uploads/GTR/GTR9-395/BIOS/GTR9-Version1-Intel-E610-Ethernet-/-GTR9-Version1-P108-P110_WinFlash-/) · 24 December 2025**

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `GTRP110_WinFlash.zip` | 11,148,067 | `a5b0c12661fff4d01a9b0a042abe58db9786d844feb9785d42604ef337d99838` |
| `GTRP110_WinFlash/GTRP110.rom` | 33,554,432 | `e07222b3cedb9f6bd54f2b7ede9f5f5d63f613396a80177ca29ef2d88a5f0073` |

**[GTRP110_test2](https://dr.bee-link.cn/?dir=uploads/GTR/GTR9-395/BIOS/GTR9-Version1-Intel-E610-Ethernet-/-GTR9-Version1-P110test_Note--Solve-E610-Lan-issue/) · 31 July 2026**

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `GTRP110_test2.zip` | 6,652,276 | `96b0f47a3ef43e301bc658f1f4a5b30328c18cb405a1708e8633ba8c9ffdbe45` |
| `GTRP110_test2.rom` | 33,554,432 | `53d1d2ebcbc603ed9f87d036001728ae967dd8d062d85f8f5c5decda83e445ec` |

**[GTRP112](https://dr.bee-link.cn/?dir=uploads/GTR/GTR9-395/BIOS/GTR9-Version1-Intel-E610-Ethernet-/GTR9-Version1-GTRP112_-Note-Solve-RDSEED-issue-only-GTRP1XX-can-flash/) · 10 June 2026**

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `GTRP112.zip` | 10,364,879 | `341f88b3ae1fa863a7a2f76ac5ef81e1804fc2e3b4ccf2e551701ae91560d9b5` |
| `GTRP112.rom` | 33,554,432 | `a53c0e60e9dc76baaf3d141fd29dda54b5044c879c2cad5cf1ab61443968a1b6` |

### Ryzen AI Max+ PRO 495 packages

Beelink’s [495 directory](https://dr.bee-link.cn/?dir=uploads/GTR/GTR9-495/) names **128G** for GTRP4003 and **192G** for GTRP5003 in the accompanying PDF filenames. Each package has 203 forms and 1,844 inputs in the selected sets. Both mark Global C-state Control Disabled without the 07 and 09 visibility test.

The only difference between these two sets of seven normalized exports is the default selection for **UMA Frame buffer Size** in CBS `0x702C`. Question `0x7031` requires `UMA_SPECIFIED` (question `0x702E` equal to 1). GTRP4003 marks `96G` (`0x18000`). GTRP5003 marks `160G` (`0x28000`). Both list eleven choices up to `192G`. A listed choice cannot establish a usable reservation, available RAM or package compatibility.

**[GTRP4003](https://dr.bee-link.cn/?dir=uploads/GTR/GTR9-495/) · 5 November 2026**

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `GTRP4003_WinFlash.zip` | 12,214,743 | `704e0ef12adfb707c17abb6157cddfe4c350056b2d52bd156474f257d1c2c71c` |
| `GTRP4003_WinFlash/GTRP4003.rom` | 33,554,432 | `c5976dc2a4b20540b4bf8b771ebbfe647eb243d8f95c27cf7b8603d07234fb18` |

**[GTRP5003](https://dr.bee-link.cn/?dir=uploads/GTR/GTR9-495/) · 5 November 2026**

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `GTRP5003_WinFlash.zip` | 12,214,777 | `532b0d1870b67454258dc2464d0f0c2c7c83de54329e1ba271ca624e51054f57` |
| `GTRP5003_WinFlash/GTRP5003.rom` | 33,554,432 | `f466bb575db91c890928b4a0715a59111faf2d90c14c1d294f1457c926f39c7f` |

### Driver evidence

[UEFIExtract A77](https://github.com/LongSoft/UEFITool/releases/tag/A77) identified 17 matching driver GUIDs for the 1.11.1 extraction. The later [UEFITool 0.40.0 release](https://github.com/LongSoft/UEFITool/releases/tag/0.40.0) improved AMD PSP directory detection. The older comparison still carries its original parser warnings. Each comparison used the extracted PE32 section body. [IFRExtractor-RS 1.6.1](https://github.com/LongSoft/IFRExtractor-RS/releases/tag/v1.6.1) decoded English forms with opcode bytes. Comparisons removed the tool header and line-leading instruction offsets and retained the actual opcodes and help text. The main RAID form uses package 0 with English string package 0. Both RAID executables were hashed.

A77 and 0.40.0 produced identical section bodies for all 166 matched instances across the ten ROMs. Of the 17 driver GUIDs used in the historical comparison, the four Intel images each lack the Realtek `CrbPxeUefiDriver` match. An independent decode of the binary form packages checked 171,624 opcodes across the 70 selected form sets, including 18,260 input declarations. These are counts across revisions, including repeats.

Between 1001C and 07, 13 of the 17 PE32 bodies match. Of the six principal non-RAID drivers, only PMF and DASH are identical. Between 1001C and 09, 10 of the 17 bodies match. Both RAID bodies are identical across all three images. Under A77, UEFIExtract reported AMD PSP directory and checksum warnings. These comparisons establish the selected form contents and payload identity only. Whole-image validity and firmware authenticity remain unverified.

The tables below compare the same eight drivers across all three images. Match the driver name and firmware revision before comparing digests.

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

## Verify the PDF

From the extracted folder, use Fish with GNU coreutils, qpdf and Poppler. The digest below applies to the 1.14.6 PDF in this archive.

```fish
printf '%s  %s\n' 373ab3b7185120f8ed9dd79aa0de33401471192d6ebda95f050c7cae22ba3ddb GTR9Pro_BIOS_Settings.pdf | sha256sum --check --strict -
qpdf --check GTR9Pro_BIOS_Settings.pdf
pdfinfo GTR9Pro_BIOS_Settings.pdf | grep -E '^(Title|Pages|Optimized|Tagged):'
```

The successful checks include the following lines. Tool versions may change the wording.

```text
GTR9Pro_BIOS_Settings.pdf: OK
checking GTR9Pro_BIOS_Settings.pdf
PDF Version: 1.7
File is not encrypted
File is linearized
No syntax or stream encoding errors found; the file may still contain
errors that qpdf cannot detect
Title:           Beelink GTR9 Pro | UEFI BIOS Setup Reference 1.14.6
Tagged:          yes
Pages:           100
Optimized:       yes
```

### Verification scope

- Local revision 1.14.6 builds on 1.14.5, 1.14.4 and the supplied 1.14.3 archive. Versions 1.14.1 and 1.14.2 were available only as changelog entries. The [1.14.0 repository snapshot](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/d8aed5cf553e49c7b742979f107043b0f0a1e875) supplied the baseline. The history check covered 51 commits, including the 1.10.3, 1.11.1, 1.11.3, 1.12.0 and 1.13.0 PDFs. The printed tier, options and default marks for all 918 rows agree with 1.11.1.
- Fresh Beelink downloads for 1001C, 07 and 09 matched the [archived extraction](https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/427d10061d1fd48dfbab573d04f07697d919a900/GTR9Pro_Audit.html) for all three ZIPs, three ROMs, 51 driver bodies and 69 normalized form exports. The 918 printed labels, types and option strings match the archived rows. The USB emulation row groups 32 conditional prompts labeled `N/A` in the raw forms. Matching digests cannot certify firmware authenticity or suitability.
- The 100 US Letter pages retain 209 bookmarks, 1,784 internal links and 55 web links. Checks included all 1,290 index destinations, 85 tagged tables, 12 figures and 26 lines of Fish. The PDF/UA-1 profile in veraPDF 1.30.4 passed 106 automated rules. Reader checks included Chromium, Firefox and Okular. Firefox exposed headings, table cells and links through AT-SPI. A muted Orca session generated link announcements. Firefox may tab across columns and announce a row header as a column header. Okular exposed navigation controls but little document content in the test session. Human screen-reader and print testing remain outstanding.
- The Fish builds reported 3.6.0, 4.0.2, 4.9.3 and 4.10.1. Simulations covered multiple devices, missing and unreadable files, unit masks, narrow terminals, quotes, duplicate options, kernel whitespace and the init separator. The Debian virtual machine could test syntax and error handling. It could not verify the saved settings, hardware inventory, cooling response, active drivers or workloads on the GTR9 Pro.

The checksum verifies the PDF against this README. Obtain the expected digest through a trusted channel if you need independent assurance.

## License and attribution

© 2026 Ryan Musante (`SPDX-License-Identifier: CC-BY-4.0`). Original documentation, editorial commentary and layout in this repository are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) ([legal code](https://creativecommons.org/licenses/by/4.0/legalcode.en), see [LICENSE](LICENSE) and Creative Commons guidance for [licensors](https://wiki.creativecommons.org/Considerations_for_licensors), [licensees](https://wiki.creativecommons.org/Considerations_for_licensees) and [trademark policies](https://creativecommons.org/policies/)).

Third-party firmware, setup strings, trademarks and other third-party materials retain their respective terms. No vendor endorsement or authorization to modify firmware is implied.

Historical extraction baselines are archived in the [1.10.3 snapshot](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/a2280178c53c4e3e66c9a5034155dea067689d99) and [1.11.1 records](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/427d10061d1fd48dfbab573d04f07697d919a900). See [CHANGELOG.md](CHANGELOG.md).

The PDF embeds TrueType subsets of `Liberation Sans` (`Bold`, `Regular`) and `Liberation Mono`, distributed under the [SIL Open Font License 1.1](https://openfontlicense.org/).
