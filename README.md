# Beelink GTR9 Pro — UEFI BIOS Setup Reference

**Version 1.8.2** · [Changelog](CHANGELOG.md)

Every BIOS Setup option exposed by the Beelink GTR9 Pro (v2.2) UEFI firmware,
decoded from the image.

## Files

| File | Purpose |
| --- | --- |
| `GTR9Pro_BIOS_Settings.pdf` | The catalog, 66 pages, Letter, searchable PDF |
| `CHANGELOG.md` | Release history |
| `LICENSE` | CC BY 4.0 terms and third-party material exclusions |

## Which revision do you have?

| Revision | NIC | BIOS series |
| --- | --- | --- |
| GTR9 Pro v1.0 | Intel E610-XT2 | `P###` |
| **GTR9 Pro v2.2** (this catalog) | Realtek RTL8127 | `GTRPR##`/`GTRPRPI…` |

The GTR9 Pro 495 (Ryzen AI Max+ 495 series, Gorgon Halo) is a different
platform; this catalog does not cover it.

BIOS downloads: <https://dr.bee-link.cn/?dir=uploads%2FGTR%2FGTR9-395%2FBIOS>

## Image of record

| Field | Value |
| --- | --- |
| Board | Beelink GTR9 Pro **v2.2** |
| BIOS | **GTRPRPI1001C** (32 MB) |
| Prior image | `GTRPR07` (identical Setup interface) |
| BIOS vendor | AMI Aptio V |
| SoC | AMD Strix Halo (Ryzen AI Max+ 395) |

`GTRPRPI1001C` is a Secure Boot key + AGESA/PI refresh of the `GTRPR0X` line;
its six Setup-bearing modules are byte-identical (SHA-256) to `GTRPR07`, so
setting names, types, ranges, NVRAM values and defaults apply to both. Per
Beelink's download-folder note, only boards on a `GTRPR0X` image can flash it.

## Coverage

7 form-sets, 186 forms, **1,010** settings, 49 original catalog pages plus 17 supplement pages.

| Chapter | Form-set | Forms | Settings |
| --- | --- | ---: | ---: |
| Aptio Setup | Setup | 35 | 161 |
| AMD CBS | CbsSetupDxe | 51 | 318 |
| AMD PBS | AmdPbsSetupDxe | 14 | 202 |
| AMD Overclocking | AodDxe | 28 | 153 |
| AMD PMF | AmdCpmPmfBoardDxe | 28 | 139 |
| DASH/ASF | DashManagementDxe | 1 | 8 |
| RAIDXpert2 | RAID form-set | 29 | 29 |

Generic UEFI network-stack forms (IPv4/IPv6/VLAN/HTTP/TLS/PXE) and the four
Setup-referenced driver form-sets (Super IO Configuration, SIO Common Setting,
PCI Subsystem Settings, NVMe Configuration) come from shared drivers, not this
board's Setup modules; they are listed in Appendix A and not counted. Action,
confirmation and runtime-generated prompts (BBS boot priorities, Secure Boot
key management, RAID dialogs, firmware-update flow, Save & Exit) have no
catalog entry.

918 rows are printed: 17 forms byte-identical to an earlier sibling
(APTS State Index 1–15, `Select Physical Disks (0x211)`,
`Select Physical Disk Operations (0x320)`) are cross-referenced, not
reprinted. Enumerations of 12 or more options collapse to the default plus
first/last option and the total option count.

## Performance markers

Settings with a real performance dimension carry a tag and a short rationale
that opens with the recommended setting for the Ryzen AI Max+ 395, then the
reason: `▲ TUNE = Disabled. Shortens POST when no network boot is used.`
`Auto (Enabled)` means leave Auto, which resolves to Enabled; numeric rows give
a value, `default` or a direction (`higher`). A blue `■` marks the compiled
default. CHANGE prints as a red badge, TUNE as an amber `▲` and KEEP as a
green `●`; each tagged rationale line sits on a full-width band of its color,
and the shapes keep the tags apart in grayscale. Unmarked rows have no
performance dimension — including safety limits and rows inert on this board;
leave them at default.

| Tag | Meaning | Count |
| --- | --- | ---: |
| **CHANGE** | Change away from the default for a clear gain | 5 |
| **TUNE** | Performance-relevant but workload-specific or expert-only | 377 |
| **KEEP** | Default already favors performance; leave it | 55 |

988 settings carry a default marker; 437 carry a performance marker. TUNE
entries are starting points, not guaranteed stable; record originals before
changing CBS, AMD Overclocking or PMF settings.

## Platform profile

Recommendations assume a CachyOS host configured by `ry-install` (7.164+).
Where kernel and firmware govern the same behavior, the kernel setting wins at
runtime.

- **CBS → NBIO → `IOMMU`**: the host boots `iommu=pt`; keep the firmware
  default `Auto` (resolves to Enabled) — the NPU (`amdxdna` loads since
  `ry-install` 7.162), KVM/VFIO passthrough and DMA isolation depend on it.
  `amd_iommu=off` with `amdxdna` blacklisted suits a box that uses none of
  them.
- **`UMA Frame buffer Size`**: recommendation `512M` (RADV/ROCm use GTT); the
  host runs a `32G` carve by choice; from `ry-install` 7.217.0 GTT stays at the
  kernel default (~47 GiB, measured 2026-08-14).
- **CBS → SMU Common Options, power limits**: the host holds a flat 85 W —
  `SPL Control` and `PPT Control` Manual; `Sustained Power Limit`,
  `Fast PPT Limit` and `Slow PPT Limit` `85000` (mW); `STAPM Boost Override`
  1 with `STAPM Boost` 0; `TjMax` at its default `0x5A` (90 °C). The TUNE
  and CHANGE notes on the power rows point toward the 140 W chassis ceiling
  instead.
- **S3/wake-source rows**: all systemd sleep targets are masked; no runtime
  effect.
- **D3/D3Cold rows**: still gate device idle at runtime; the wake-latency cost
  is marginal.
- **PCIe link-PM rows** (ASPM, L1 substates, Clock PM): the host boots
  `pcie_aspm.policy=performance`, which overrides per-port firmware policy.
- **`Global C-state Control`**: firmware-side twin of `processor.max_cstate=1`,
  which the host boots.
- **Network Stack / PXE**: disabled in firmware; the OS boots via systemd-boot
  with no UEFI network path.

## Reading the document

- Tables list Setting, Type and Values. Options, Submenus prompts and
  Information fields are separated by `·`; bracketed values are raw NVRAM
  values (AMISCE/SCEWIN scripting).
- Defaults are compiled Standard Defaults; live values may differ.
- Gray `Submenus` lines list every goto prompt on a form, including prompts
  whose target has no catalog entry; `Information fields` lines are read-only
  text rows.
- Strings are verbatim, firmware typos included (`USB4 D3 Eanble`,
  `USBC Port Harware Disable Support`, `Minimun Frequency`, …).
- Many options are suppress-if/grayout-if hidden; the catalog is a superset of
  any one unit's display.

## Notes on specific settings

- **`System Configuration`** (CBS → SMU Common Options) is the cTDP profile:
  default `120W [0x3]`, highest exposed `140W [0x5]`. AMD rates 45–120 W;
  140 W is Beelink's validated chassis ceiling.
- **`Precision Boost Overdrive`** and **`Curve Optimizer`** are supported on
  the Ryzen AI Max+ 395; the PRO variant has both fused off.
- **`UMA Frame buffer Size`** defaults to `96G [0x18000]`, leaving ~31 GiB to
  the OS on a 128 GB unit; RADV and ROCm use GTT, so `512M [0x200]` restores
  the pool without costing the iGPU. AMD's ROCm Strix Halo guide also
  recommends a small BIOS reservation (e.g., 0.5 GB).
- **`IOMMU`** off (`amd_iommu=off`) read iGPU memory ~6% faster in lhl's
  community strix-halo-testing runs (memtest_vulkan; token generation ~2% or
  less; `iommu=pt` gained nothing) at the cost of VFIO passthrough, NPU access,
  DMA isolation and reliable suspend. Linux 7.4 lets the APU's GPU bypass the
  enabled IOMMU (PerfOpt, where supported).
- **`TjMax`** defaults to `0x5A` (90 °C), below AMD's 100 °C Tjmax rating for
  the 395.
- **RAIDXpert2** enumerates up to 32 disks and 32 arrays. This board has no
  SATA ports, so it applies only with PBS `NVMe RAID mode` enabled (default
  Disabled); runtime fields are annotated.

## Reference supplement

| Appendix | Content | Page |
| --- | --- | ---: |
| B | Applicability, catalog accounting, evidence limitations | 50 |
| C | Linked primary-source references | 51 |
| D | Glossary and observed-configuration worksheet | 52 |
| E | Linked hexadecimal form-ID index (186 forms) | 53 |
| F | Linked alphabetical setting index (882 distinct spelling/page pairs) | 56 |

The existing 49 pages retain their original layout and setting text. The
supplement indexes 918 physically printed rows; identical names on one page
are listed once. The original accessibility structure is retained, but new
supplemental content has not been fully tagged or independently validated for
PDF/UA conformance. No PDF/UA conformance claim is made for this release.
The firmware images, module hashes and original build sources were not supplied;
firmware-level verification and a complete typographic reflow remain outstanding.

## Integrity (SHA-256)

```text
6502a97958a96b79ea6004a632a5595bd0df5312f41288de30a00f782c717b44  GTR9Pro_BIOS_Settings.pdf
```

## License

Original documentation and editorial material: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), to the extent the author holds the necessary rights. Third-party firmware, vendor-owned strings and trademarks are excluded. See [LICENSE](LICENSE).
