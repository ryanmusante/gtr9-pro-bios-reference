# Beelink GTR9 Pro · UEFI BIOS Setup Reference

**[Open the 100-page reference](GTR9Pro_BIOS_Settings.pdf)** · [Find a setting](#find-a-setting) · [Before making changes](#before-changing-a-value) · [Verify the PDF](#verify-the-pdf) · [Changelog](CHANGELOG.md) · [License](LICENSE)

Version 1.14.0 · Revised 27 December 2026 · By Ryan Musante

The **918 settings** in this reference come from **GTRPRPI1001C**. Match your board and installed BIOS first. A compiled default can differ from both the value saved in Setup and the value in use after startup. Pages [78](GTR9Pro_BIOS_Settings.pdf#page=78) and [97](GTR9Pro_BIOS_Settings.pdf#page=97) compare GTRPR07 and GTRPR09. The package contains documentation only.

## Match the machine first

| Check | Reference machine | If yours differs |
| --- | --- | --- |
| Product and processor | [GTR9 Pro](https://www.bee-link.com/products/beelink-gtr9-pro-amd-ryzen-ai-max-395) with Ryzen AI Max+ 395 | The 495 uses a different processor. Check the exact model. |
| Board and Ethernet | v2.2 with Realtek RTL8127 | Version 1 uses Intel E610 (`GTRP1XX`, including `GTRP112` for `RDSEED` erratum [AMD-SB-7055](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7055.html) / `CVE-2025-62626`). Check [Beelink’s separate branches](https://dr.bee-link.cn/?dir=uploads/GTR/GTR9-395/BIOS). |
| Installed BIOS | GTRPRPI1001C | For 07 or 09, read the [firmware comparison](#firmware-comparison) before using a default. For another image, verify its own forms. |

On Linux, [page 98](GTR9Pro_BIOS_Settings.pdf#page=98) starts with read-only board, BIOS and Ethernet checks. If an identifier is missing or conflicts with the case label, confirm the serial number and permitted update path privately with [Beelink support](https://www.bee-link.com/pages/contact-us). Redact identifiers and boot arguments before sharing any output publicly.

In the [`lspci -Dnnk -d ::0200` output](https://man.archlinux.org/man/lspci.8), look for the built-in Ethernet controller’s vendor and device IDs. The [PCI ID list](https://raw.githubusercontent.com/pciutils/pciids/master/pci.ids) identifies `[10ec:8127]` as Realtek RTL8127 (bound by mainline `r8169` from Linux 6.16+, with suspend/shutdown fixes in 6.18 / 6.17.11 and MSI-X RSS in 7.4, or out-of-tree Realtek `r8127` DKMS — verify `D3hot` power transition and kernel compatibility) and `[8086:57b0]` as Intel E610-XT/E610-XT2 (bound by mainline `ixgbe` from Linux 6.14+). Other E610 variants have different IDs. An add-in adapter or loaded driver cannot identify the motherboard or certify firmware eligibility.

**Firmware compatibility.** [Beelink’s Q1 notes](https://www.bee-link.com/blogs/all/bios-update-summary-for-q1-2026) identify GTRPR05 for the new network controller in item 12 and restrict GTRPR07 to the GTRPR0X family in item 29. The GTRPR09 folder also specifies GTRPR0X, and its accompanying vendor PDF filename (`GTR9---GTRPR09--Upgrade-AGESA-to-1_0_0_2b-Use-USB-to-flash-BIOS-.pdf`) identifies **AGESA 1.0.0.2b** (Beelink’s latest official v2.2 release as of December 2026, while upstream Strix Halo firmware reaches AGESA `1.0.0.2e` / PMFW `10.100.16.0`). On v2.2 `GTRPRPI1001C`, an AMD CPM `$A26` `GpioGroupId 0x13` conflict with empty `$A13`/`$A15` reset tables can drop the secondary `RTL8127` port (`00:03.2`, alongside primary LAN1 on `00:02.1`) across warm resets until AC power is unplugged for 30 seconds ([page 54](GTR9Pro_BIOS_Settings.pdf#page=54)). In the Version 1 Intel E610 directory, `GTRP112` (10 June 2026) targets Zen 5 16/32-bit `RDSEED` erratum [AMD-SB-7055](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7055.html) (`CVE-2025-62626`) for `GTRP1XX` boards only. If your installed BIOS reads `GTRPRPI1001C`, ask Beelink to confirm the permitted path before treating it as a GTRPR0X starting version. The archived 1001C note names GTRPR05 and PI 1.0.0.1c, yet its heading includes 390 in the 395 directory. A matching Ethernet controller or newer ZIP date cannot establish that an image is safe to flash.

### Check the board in Fish

Run these read-only commands locally. Keep serial numbers and boot arguments private.

```fish
uname -r
grep -H . /sys/class/dmi/id/{product_name,board_name,board_version,bios_version,bios_date}
lspci -Dnnk -d ::0200
grep -m1 '^microcode' /proc/cpuinfo
```

Treat a missing board revision or a mismatch as a reason to stop. Beelink’s folder names use both `GTRPROX` and `GTRPR0X`. Confirm the exact update path with support.

## Find a setting

Download the PDF for offline use. Browse forms and form-set density on [pages 5–7](GTR9Pro_BIOS_Settings.pdf#page=5), hexadecimal form IDs on [pages 82–84](GTR9Pro_BIOS_Settings.pdf#page=82) or names on [pages 85–97](GTR9Pro_BIOS_Settings.pdf#page=85) (with GTRPR09 form differences on [page 97](GTR9Pro_BIOS_Settings.pdf#page=97)). Match the chapter and form ID together. The same prompt can appear under different parent controls.

| Task | Page |
| --- | --- |
| Read a row and compare 1.10.3 with the 7.312.0+rev.12 CachyOS suite | [p. 2](GTR9Pro_BIOS_Settings.pdf#page=2) |
| Contents | [p. 3](GTR9Pro_BIOS_Settings.pdf#page=3) |
| Check setting dependencies and the UEFI HII / IFR pipeline schematic | [p. 4](GTR9Pro_BIOS_Settings.pdf#page=4) |
| Find forms in catalog order and HII form-set row density (`Figure 0.2`) | [pp. 5–7](GTR9Pro_BIOS_Settings.pdf#page=5) |
| Compare CPU fan modes, PWM transfer curve and rear-jack `CLR CMOS` recovery | [pp. 10, 19](GTR9Pro_BIOS_Settings.pdf#page=10) |
| Check password and Secure Boot behavior | [p. 17](GTR9Pro_BIOS_Settings.pdf#page=17) |
| Check IOMMU and preboot DMA protection | [p. 30](GTR9Pro_BIOS_Settings.pdf#page=30) |
| Compare UMA / Linux `TTM` memory pools and `IOMMU PerfOpt` schematics | [pp. 31, 40](GTR9Pro_BIOS_Settings.pdf#page=31) |
| Configure AC power-loss recovery (`Ac Power Loss Options`) | [p. 33](GTR9Pro_BIOS_Settings.pdf#page=33) |
| Compare board power profiles | [p. 34](GTR9Pro_BIOS_Settings.pdf#page=34) |
| Review AMD PBS `GTRPR09` question-ID shifts and v2.2 CPM GPIO notes | [p. 54](GTR9Pro_BIOS_Settings.pdf#page=54) |
| Resolve conflicting help and values | [p. 66](GTR9Pro_BIOS_Settings.pdf#page=66) |
| Review `APTS` 16-state mirrors, PE32 driver evolution and dual-NVMe RAID risks | [pp. 71–76](GTR9Pro_BIOS_Settings.pdf#page=71) |
| Check driver menus and exclusions | [p. 77](GTR9Pro_BIOS_Settings.pdf#page=77) |
| Identify the three images and AGESA revisions | [p. 78](GTR9Pro_BIOS_Settings.pdf#page=78) |
| Open the hardware, firmware and Linux technical sources | [pp. 79–80](GTR9Pro_BIOS_Settings.pdf#page=79) |
| Look up glossary terms and compare the two fan startup defaults | [p. 81](GTR9Pro_BIOS_Settings.pdf#page=81) |
| Look up a hexadecimal form ID and the 7-form-set namespace map | [pp. 82–84](GTR9Pro_BIOS_Settings.pdf#page=82) |
| Look up a setting alphabetically | [p. 85](GTR9Pro_BIOS_Settings.pdf#page=85) |
| Read GTRPR09 changes | [p. 97](GTR9Pro_BIOS_Settings.pdf#page=97) |
| Run read-only Linux checks in Fish | [p. 98](GTR9Pro_BIOS_Settings.pdf#page=98) |
| Compare CPU idle readings and identify the selected suspend mode | [p. 99](GTR9Pro_BIOS_Settings.pdf#page=99) |
| Triage black-screen `CLR CMOS`, rejected bootloader, BitLocker and LUKS2 faults | [p. 100](GTR9Pro_BIOS_Settings.pdf#page=100) |

## Interpret the catalog

For the terminology in the [glossary on page 81](GTR9Pro_BIOS_Settings.pdf#page=81) and the specification links on [page 80](GTR9Pro_BIOS_Settings.pdf#page=80), see the [UEFI 2.11 contents](https://uefi.org/specs/UEFI/2.11/). Chapter 32 covers Secure Boot. Section 33.2.5 explains form sets, questions, options and defaults.

- Printed setting prompts and option strings preserve compiled firmware ASCII (`I2C`, `Ac Power Loss Options`), whereas editorial prose uses standard notation (`I²C`, `AC power-loss recovery`) without altering any UEFI HII identifier ([page 2](GTR9Pro_BIOS_Settings.pdf#page=2)).
- A **blue square (`■`)** marks the compiled `1001C` Standard Default. Saved NVRAM values, runtime slots and live hardware enumeration require local checks, while RTC date (`2025-01-01`) and time (`00:00:00`) defaults are templates ([page 8](GTR9Pro_BIOS_Settings.pdf#page=8)).
- **◆ CHANGE** marks a conditional Linux recommendation (`5` rows), **▲ TUNE** marks hardware-, workload- or policy-dependent controls (`361` rows), and **● KEEP** preserves a verified working baseline or documents a read-only firmware observation (`552` rows; [page 7](GTR9Pro_BIOS_Settings.pdf#page=7)).
- The 918 printed catalog entries comprise 552 KEEP, 361 TUNE and 5 CHANGE notes. Together, the 900 default-marked rows and 18 unmarked action or status rows summarize 984 raw IFR question declarations, including conditional copies; [page 78](GTR9Pro_BIOS_Settings.pdf#page=78) itemizes every unmarked field.
- Both form indexes cover 186 of 202 declared forms across seven selected English form-sets, leaving 16 zero-control container forms on [page 77](GTR9Pro_BIOS_Settings.pdf#page=77). The historical 1,010 count adds 90 mirrored PMF `APTS` entries ([page 71](GTR9Pro_BIOS_Settings.pdf#page=71)) plus repeated `0x211`/`0x320` RAID selectors.
- Printed catalog rows span six input types: 659 selections, 241 numeric fields, 14 text fields, two passwords, one date and one time. The [1.11.1 extraction](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/427d10061d1fd48dfbab573d04f07697d919a900) counts checkboxes separately as a seventh type, and [page 77](GTR9Pro_BIOS_Settings.pdf#page=77) explains excluded controls.

## Before changing a value

Check the parent mode, current value and recovery method first. The [fan control example](GTR9Pro_BIOS_Settings.pdf#page=81) shows why two identical prompts can have different defaults. After a restart, compare the active value with the original setting.

If a boot or disk setting is involved, [page 100](GTR9Pro_BIOS_Settings.pdf#page=100) explains which recovery method applies. A BitLocker key ID helps you [locate the matching recovery key](https://support.microsoft.com/en-us/windows/security/encryption/find-your-bitlocker-recovery-key). Knowing the ID alone cannot unlock the volume.

| Area | What to verify |
| --- | --- |
| Boot and disk access | Test an independent disk-unlock method and trusted recovery media first. [Clearing the TPM](https://learn.microsoft.com/en-us/windows/security/hardware-security/tpm/initialize-and-configure-ownership-of-the-tpm) removes protected keys, while [restoring factory Secure Boot keys](https://support.microsoft.com/en-us/servicing/os/secure-boot/2026/03/secure-boot-troubleshooting-guide) (KB5085046) drops `Windows UEFI CA 2023` trust (`SecureBootRecovery.efi`). On Linux LUKS2, enroll a recovery passphrase and [`systemd-pcrlock`](https://www.freedesktop.org/software/systemd/man/latest/systemd-cryptenroll.html) before altering PCR 7 ([page 100](GTR9Pro_BIOS_Settings.pdf#page=100)). |
| Storage | Preserve the installed independent non-RAID NVMe baseline ([page 76](GTR9Pro_BIOS_Settings.pdf#page=76)). Enabling [AMD NVMe RAID](https://drivers.amd.com/relnotes/amd%20raid%20user%20guide%20-%2053987_3.31%20apr%202024.pdf#page=95) (Publication 53987 Rev. 3.31) re-binds all connected NVMe drives and alters boot paths. Confirm `rcraid` boot-driver support, drive serial identities and a restorable offline backup; AMD lists only [RAID 0 and 1 on the 395](https://www.amd.com/en/support/downloads/drivers.html/processors/ryzen/ryzen-ai-max-series/amd-ryzen-ai-max-plus-395.html). |
| CPU fans and CMOS reset | In Automatic Mode, [Beelink](https://doc.bee-link.com.cn/books/gtr9-pro-bios/page/gtr9pro) recommends **Fan start PWM of at least 65 decimal** and illustrates 100, while 1001C has a 70 branch ([pages 10, 19](GTR9Pro_BIOS_Settings.pdf#page=19)). If tuning causes black-screen boot failure, unplug AC and hold the rear 3.5 mm jack `CLR CMOS` pinhole for 10 seconds. |
| Power and AC recovery | [AMD](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html) specifies 55 W default TDP (45–120 W cTDP); [Beelink](https://doc.bee-link.com.cn/books/gtr9-pro-bios/page/gtr9-pro-TFn) rates Balance at 120 W, Performance up to 140 W, and [AC power-loss recovery](https://doc.bee-link.com.cn/books/gtr9-pro-bios/page/gtr9-pro) under `Ac Power Loss Options` ([page 33](GTR9Pro_BIOS_Settings.pdf#page=33), without ErP Deep S5 cut-off). Field bounds never certify safe voltage, power, thermal or clock limits. |

**Read the units before comparing limits.** On [pages 34–35](GTR9Pro_BIOS_Settings.pdf#page=34), the system profile uses watts, the sustained power limit (SPL) and package power tracking (PPT) limits use milliwatts, and the slow PPT time constant uses seconds. Leave **SPL Control** and **PPT Control** on Auto unless Beelink has validated overrides for your unit (for the CachyOS workstation suite’s 85 W / 90 °C profile audit, see [`cachyos-tuning-audit`](https://github.com/ryanmusante/cachyos-tuning-audit) `7.312.0+rev.12`). The 1001C form marks a 90 °C threshold. AMD’s 100 °C maximum operating temperature is a separate processor specification. [AMD warns](https://docs.amd.com/r/en-US/68886-ryzen-master-user-guide/Warning) that operation outside specifications can damage hardware and corrupt data.

**Check the form before interpreting a code.** In System Configuration, both 28W and Auto use `0xF`. The [compiled default](GTR9Pro_BIOS_Settings.pdf#page=34) is 120W (`0x3`). Check the displayed profile and its parent ECO Mode. In the [firmware rollback controls](GTR9Pro_BIOS_Settings.pdf#page=39), SPL means security patch level. Changing those settings can permanently restrict the firmware revisions the CPU accepts.

### Read a manual timing without applying it

The two `Tcl Ctrl` selectors default to Auto. The manual CAS latency fields have different starting values.

| Form | Compiled manual value | Where to look |
| --- | --- | --- |
| AMD CBS | `0x8` (8) | [Selector on p. 23](GTR9Pro_BIOS_Settings.pdf#page=23) and [value on p. 24](GTR9Pro_BIOS_Settings.pdf#page=24) |
| AMD Overclocking | `0x16` (22) | [Selector and value on p. 56](GTR9Pro_BIOS_Settings.pdf#page=56) |

Leave both selectors on Auto to retain trained timing. Neither manual value establishes the active latency. See [AMD’s DRAM timing definitions](https://docs.amd.com/r/en-US/68886-ryzen-master-user-guide/DRAM-Timing-Configuration).

## Interpret the Linux checks

Run the final block on [page 98](GTR9Pro_BIOS_Settings.pdf#page=98) twice during the same boot. The worked example on [page 99](GTR9Pro_BIOS_Settings.pdf#page=99) uses a ten-second interval. Compare the same CPU, idle driver and state. CPU idle counters alone cannot establish whether the computer entered system suspend. For companion CachyOS provisioning, post-boot verification and telemetry on the GTR9 Pro, see [`ry-install`](https://github.com/ryanmusante/ry-install) (`7.312.0`), [`ry-verify`](https://github.com/ryanmusante/ry-verify) (`7.312.0`), [`cachyos-gtr9-iso`](https://github.com/ryanmusante/cachyos-gtr9-iso) (`7.312.0`), [`ry-dashboard`](https://github.com/ryanmusante/ry-dashboard) (`1.9.0`), [`cachyos-kvm-configuration`](https://github.com/ryanmusante/cachyos-kvm-configuration) (`7.3.0`) and [`gtr9-postboot-log-analysis`](https://github.com/ryanmusante/gtr9-postboot-log-analysis) (`7.42.0`).

- Compare DMI product, board, BIOS, microcode and PCI Ethernet IDs (`00:02.1` LAN1 and `00:03.2` LAN2 on v2.2; [page 54](GTR9Pro_BIOS_Settings.pdf#page=54)). A loaded driver (`r8169`, `r8127` DKMS or `ixgbe`) never certifies branch eligibility, and v2.2 `GTRPR09` hosts should inspect rear USB4 `~20 Gbps` throughput caps under external NVMe load.
- [AMDGPU sysfs counters](https://docs.kernel.org/gpu/amdgpu/driver-misc.html) expose `mem_info_{vram,vis_vram,gtt}_total` in bytes, while `ttm/parameters/pages_limit` caps dynamic 4 KiB pages (`GiB × 262,144`; [pages 31, 40](GTR9Pro_BIOS_Settings.pdf#page=40)). Summing VRAM and GTT overstates usable RAM; Linux `6.15+` deprecates `amdgpu.gttsize`, and Linux `7.0+` `amd-smi set --mem-carveout` requires VBIOS ATCS `0xA` plus IGP v2.3.
- For concurrent ROCm and XDNA 2 workloads, apply `amdgpu.cwsr_enable=0` only when hitting `ROCm#5590` `gfx1151` MES preemption hangs, and note `ROCm/TheRock#8709` (`MC28` Data Fabric MCE hangs during simultaneous `gfx1151` + `amdxdna` NPU load on PMFW `< 10.100.8.0` unless `FCLK` is pinned to its top DPM state; [page 59](GTR9Pro_BIOS_Settings.pdf#page=59)).
- [AMD’s RDNA 3.5 guide](https://rocm.docs.amd.com/en/latest/reference/system-optimization/rdna3-5.html) (ROCm 10.2.0) specifies Linux 6.18.4+ for `gfx1151` outside Ubuntu 24.04 HWE/OEM branches, covering prebuilt ROCm binaries alongside native packages in Arch Linux 2026.02.01, Fedora 43 and Ubuntu 26.04. On CachyOS, verify `uname -r`, `ttm/parameters/pages_limit`, the ROCm package source and runtime version independently.
- In [Linux sleep states](https://docs.kernel.org/admin-guide/pm/sleep-states.html), `deep` indicates ACPI S3 suspend-to-RAM support, whereas `[s2idle] deep` selects modern S0ix suspend-to-idle. Inspect [systemd sleep targets](https://www.freedesktop.org/software/systemd/man/latest/systemd.special.html) and PCIe ASPM policy alongside `/sys/power/mem_sleep`; a [masked systemd unit](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) blocks activation through that target path even when compiled ACPI firmware tables expose the hardware sleep state.
- For [CPU idle](https://docs.kernel.org/admin-guide/pm/cpuidle.html), `disable=1` blocks a state on the inspected logical CPU. In Linux 7.4, the kernel [increments `usage`](https://github.com/torvalds/linux/blob/v7.4/drivers/cpuidle/cpuidle.c#L313) when the driver reports successful entry, estimates cumulative residency in `time` (microseconds), and increments [`rejected`](https://github.com/torvalds/linux/blob/v7.4/drivers/cpuidle/cpuidle.c#L352) whenever hardware or governor constraints reject the requested idle state across a steady two-read sampling window.
- In the [IOMMU group sysfs ABI](https://github.com/torvalds/linux/blob/v7.4/Documentation/ABI/testing/sysfs-kernel-iommu_groups), `identity` bypasses DMA translation (with Linux 7.4+ and CachyOS `7.3.8+` `#1068` AMD `PerfOpt` bypassing `gfx1151` GPA-to-SPA walks while preserving IR/IW checks and keeping USB4 in `DMA-FQ`). Avoid `amd_iommu=off` (`amdxdna`, `s2idle` and USB4 hazard), and verify [VFIO](https://docs.kernel.org/driver-api/vfio.html) and [XDNA](https://docs.kernel.org/accel/amdxdna/amdnpu.html) separately.
- For the AMD PMF tables on [pages 68–71](GTR9Pro_BIOS_Settings.pdf#page=68), cross-check [PMF function numbers](https://github.com/torvalds/linux/blob/v7.4/drivers/platform/x86/amd/pmf/pmf.h), [ACPI heartbeat handling](https://github.com/torvalds/linux/blob/v7.4/drivers/platform/x86/amd/pmf/acpi.c) and [Static Power Slider profiles](https://github.com/torvalds/linux/blob/v7.4/drivers/platform/x86/amd/pmf/sps.c) against your running kernel (`amd_pmf` module). A compiled HII Setup field alone never proves that active board ACPI tables implement that specific runtime telemetry or slider function.

### Compare two CPU0 readings

Run this block on an otherwise steady system (tested with Fish 3.6+ through [Fish 4.10.1](https://fishshell.com/docs/current/language.html)). A missing path can mean that the kernel or driver does not expose the counter.

```fish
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
```

The pause is ten seconds. Reading the files adds a small amount of time. In the [worked example](GTR9Pro_BIOS_Settings.pdf#page=99), the observed interval is exactly ten seconds. The increase of 1,500,000 microseconds is 1.5 seconds, or 15% of that interval for the selected state on CPU0.

## Firmware comparison

The [1.11.1 records](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/427d10061d1fd48dfbab573d04f07697d919a900) document the firmware extraction. The 918 setting names, input types and option strings match the entries on the corresponding catalog pages. The six package and ROM digests and the 24 driver digest entries below match those records. The [archived extraction and row index](https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/427d10061d1fd48dfbab573d04f07697d919a900/GTR9Pro_Audit.html) provide the underlying comparison. Beelink may change its listings.

| Image | Global C-state Control | Other differences |
| --- | --- | --- |
| GTRPRPI1001C | Auto [0x3] | Reference for every printed option and default (note names `PI 1.0.0.1c`). |
| GTRPR07 | Disabled [0x0] | Adds a visibility test. The other six selected form-sets match 1001C after normalization. |
| GTRPR09 | Disabled [0x0] | Vendor PDF names **AGESA 1.0.0.2b**. Retains the GTRPR07 CBS condition. Revises hidden system fan and PBS button controls. Adds FIPS ROM and SoundWire controls. |

On 07 and 09, CBS suppresses Global C-state Control unless question 0x700B equals Display [0x2]. Its default is 0. Compare the running idle driver separately. The GTRPR09 FIPS ROM control warns of a permanent change. Leave it unchanged. The dates below are the ZIP modification dates shown by Beelink. They do not establish BIOS build dates.

### Vendor packages and ROMs

On 26 December 2026, the [RTL8127 directory](https://dr.bee-link.cn/?dir=uploads/GTR/GTR9-395/BIOS/GTR9-Version2--RTL8127-Ethernet/) listed GTRPR05 as the original version alongside the three packages compared below. Open the individual folder to read **Last change** for the ZIP. The folders showed 11 December 2026 while the ZIP files retained their earlier dates.

The GTRPR07 and GTRPR09 archive names contain `WinFlash`, but their accompanying PDF filenames mention USB. Confirm the procedure with Beelink for the installed BIOS and exact board before choosing an update method.

Each extracted ROM in the comparison was 33,554,432 bytes. The tables give the archive names and the ROM paths inside them. The URLs preserve Beelink’s folder spellings. The vendor labels rounded sizes in MB. The archived extraction records 10,419,356 bytes for 1001C, 10,990,217 for 07 and 12,790,893 for 09. The digests identify those copies. They cannot authenticate a firmware image.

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

### Driver evidence

[UEFIExtract A77](https://github.com/LongSoft/UEFITool/releases/tag/A77) identified 17 matching driver GUIDs for the 1.11.1 extraction (upstream [UEFITool 0.40.0](https://github.com/LongSoft/UEFITool/releases/tag/0.40.0), released 21 December 2026, supersedes A77/A78, drops `NE` from release filenames and resolves empty-volume AMD PSP directory parser warnings). Each comparison used the extracted PE32 section body. [IFRExtractor-RS 1.6.1](https://github.com/LongSoft/IFRExtractor-RS/releases/tag/v1.6.1) decoded English forms with opcode bytes. Comparisons removed the tool header and line-leading instruction offsets and retained the actual opcodes and help text. The main RAID form uses package 0 with English string package 0. Both RAID executables were hashed.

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

Run these commands in Fish from the folder containing the linearized PDF (`1.14.0`, ISO 14289-1 `PDF/UA-1`).

```fish
printf '%s  %s\n' 964c98b60ad78ae8db657487ead88865d3863c114996b8ee3167bc7afd565cc0 GTR9Pro_BIOS_Settings.pdf | sha256sum --check --strict -
qpdf --check GTR9Pro_BIOS_Settings.pdf
pdfinfo GTR9Pro_BIOS_Settings.pdf | grep -E '^(Title|Pages|Optimized|Tagged):'
```

Expected output:

```text
GTR9Pro_BIOS_Settings.pdf: OK
checking GTR9Pro_BIOS_Settings.pdf
PDF Version: 1.7
File is not encrypted
File is linearized
No syntax or stream encoding errors found; the file may still contain
errors that qpdf cannot detect
Title:           Beelink GTR9 Pro | UEFI BIOS Setup Reference 1.14.0
Tagged:          yes
Pages:           100
Optimized:       yes
```

Page 98 uses Fish, GNU utilities, pciutils, systemd and bootctl. The checksum verifies the PDF against this README. Obtain the expected digest through a trusted channel if you need independent assurance.

## License and attribution

© 2026 Ryan Musante (`SPDX-License-Identifier: CC-BY-4.0`). Original documentation, editorial commentary and layout in this repository are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) ([legal code](https://creativecommons.org/licenses/by/4.0/legalcode.en); see [LICENSE](LICENSE) and Creative Commons guidance for [licensors](https://wiki.creativecommons.org/Considerations_for_licensors), [licensees](https://wiki.creativecommons.org/Considerations_for_licensees) and [trademark policies](https://creativecommons.org/policies/)).

This license does not grant rights in third-party firmware, vendor-owned setup strings, trademarks or other third-party materials, which remain subject to their own applicable rights and terms. No vendor endorsement is implied, and this reference is documentation rather than an authorization to modify firmware. Historical extraction baselines are archived in the [1.10.3 snapshot](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/a2280178c53c4e3e66c9a5034155dea067689d99) and [1.11.1 records](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/427d10061d1fd48dfbab573d04f07697d919a900); all release changes are documented in [CHANGELOG.md](CHANGELOG.md). `GTR9Pro_BIOS_Settings.pdf` embeds static subsetted TrueType cuts of `Liberation Sans` (`Bold`, `Regular`) and `Liberation Mono`, distributed under the [SIL Open Font License 1.1](https://openfontlicense.org/).
