# Canon EOS 5D Mark II / III: Firmware Execution, EDMAC Hijacking & Post-Sensor `.CR2` Injection

> **New here? Start with the Plain-English Visual Guide (Step by Step with Images):** [**Read the Web Page →**](https://mediatruth.github.io/Canon_CR2_Hack/how-cr2-injection-works.html) · [**Read on GitHub (`HOW_CR2_INJECTION_WORKS.md`)**](HOW_CR2_INJECTION_WORKS.md)

| Advisory Field | Specification |
| :--- | :--- |
| **Document ID** | `MT-ADV-CR2-001` |
| **Archival DOI (Zenodo / CERN)** | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25782893.svg)](https://doi.org/10.5281/zenodo.25782893) ([`10.5281/zenodo.25782893`](https://doi.org/10.5281/zenodo.25782893) all versions; `v1.1.0`: [`10.5281/zenodo.25782894`](https://doi.org/10.5281/zenodo.25782894)) |
| **Classification** | Proven Hardware Attack Surface & Digital Forensics Technical Advisory |
| **MITRE CWE Classification** | [`CWE-347`](https://cwe.mitre.org/data/definitions/347.html) (Improper Verification of Cryptographic Signature), [`CWE-1326`](https://cwe.mitre.org/data/definitions/1326.html) (Missing Immutable Root of Trust in Hardware), [`CWE-353`](https://cwe.mitre.org/data/definitions/353.html) (Missing Support for Integrity Check) |
| **CVSS v3.1 Base Vector** | `CVSS:3.1/AV:P/AC:L/PR:N/UI:N/S:C/C:N/I:H/A:N` — **5.3 (Medium)** *(Physical removable-media vector, Low complexity, High integrity impact, Changed scope affecting downstream `.CR2` verification systems)* |
| **CVE / CNA Coordination Status** | Unassigned (EOL hardware disclosure; formal vendor/CNA tracking applicable via **Canon Inc. PSIRT (CNA)** / **JPCERT/CC** Root CNA; see [`SECURITY.md`](SECURITY.md)) |
| **Target Hardware** | Canon EOS 5D Mark II (DIGIC 4 / DryOS, all official firmware versions `1.0.6`–`2.1.2`, including primary hacked firmware `1.1.0` through `2.1.2`) and related DIGIC architectures |
| **Archived Source Baseline** | [`Magic-Lantern-5DMII/`](Magic-Lantern-5DMII/) (`1,911` files: complete `unified` source tree + `FIR_Tools_Legacy/`) |
| **Compiled Reference Build** | [`edmac_hook_reference.c`](edmac_hook_reference.c) + [`.github/workflows/build.yml`](.github/workflows/build.yml) (ARM946E-S `gcc-arm-none-eabi` CI verified) |
| **Archived Forensic Samples** | [`Fake_CR2/`](Fake_CR2/) (`19` forged `.CR2` files; [`Fake_CR2/SHA256SUMS`](Fake_CR2/SHA256SUMS); archive `RAWS aerial skies japan.zip`, `438,296,984` bytes, `2023-12-08T13:17:48Z`, SHA-256 `988128c8c4546506bfa618035c20afa3863042d3ae6034cf3c9e58a95eacb179`) |
| **Disclosure Boundary** | Operational `AUTOEXEC.BIN` forgery binary and active detection offsets withheld under responsible disclosure ([`scope_non_weaponization_policy.md`](scope_non_weaponization_policy.md)) |

---

## Executive Summary & Evidence Baseline

This advisory documents an established hardware chain-of-custody vulnerability in Canon DIGIC 4 / DryOS imaging pipelines: **no cryptographic or hardware attestation boundary separates CMOS LVDS sensor readout (`0xC0400000`), physical SDRAM, `ObInteg` (`0xC0F0A000`), and the `JPCORE` lossless JPEG encoder (`0xC0E00000`).** Every execution primitive required to intercept and overwrite raw SDRAM buffers prior to native `.CR2` packaging has operated on physical Canon EOS 5D Mark II hardware in open-source software since 2009–2013.

1. **Established Hardware Primitives (Archived Source Code):**
   * **Unsigned cold-boot execution (`AUTOEXEC.BIN` at `0x00800000`):** [`Magic-Lantern-5DMII/src/boot-hack.c`](Magic-Lantern-5DMII/src/boot-hack.c) (`RELOCADDR`, `RESTARTSTART`, `ml_reserved_mem`, line 815), [`Magic-Lantern-5DMII/FIR_Tools_Legacy/dissect_fw.c`](Magic-Lantern-5DMII/FIR_Tools_Legacy/dissect_fw.c), [`Magic-Lantern-5DMII/FIR_Tools_Legacy/decrypt-block.c`](Magic-Lantern-5DMII/FIR_Tools_Legacy/decrypt-block.c).
   * **Read-only Flash ROM hooking (CP15 I-Cache locking over `ROM0` at `0xFF810000`):** [`Magic-Lantern-5DMII/src/cache_hacks.h`](Magic-Lantern-5DMII/src/cache_hacks.h) (`icache_lock()`, `dcache_lock()`, `dcache_unlock()`), [`Magic-Lantern-5DMII/platform/5D2.212/consts.h`](Magic-Lantern-5DMII/platform/5D2.212/consts.h).
   * **Direct raw SDRAM buffer access (`RAW_PHOTO_EDMAC` at `0xC0F04008`):** [`Magic-Lantern-5DMII/src/edmac.c`](Magic-Lantern-5DMII/src/edmac.c), [`Magic-Lantern-5DMII/src/raw.c`](Magic-Lantern-5DMII/src/raw.c), [`Magic-Lantern-5DMII/modules/dual_iso/dual_iso.c`](Magic-Lantern-5DMII/modules/dual_iso/dual_iso.c), [`edmac_hook_reference.c`](edmac_hook_reference.c).
   * **Complete archived source tree:** All `1,911` files of the Magic Lantern `unified` branch and `FIR_Tools_Legacy/` utilities are stored directly in [`Magic-Lantern-5DMII/`](Magic-Lantern-5DMII/).
2. **Archived Forged `.CR2` Dataset & Immutable Chain of Custody:**
   * `19` full-resolution Canon EOS 5D Mark II `.CR2` files (`IMG_1827.CR2`–`IMG_1834.CR2`, `IMG_1837.CR2`, `IMG_1839.CR2`, `IMG_1840.CR2`–`IMG_1845.CR2`, `IMG_1853.CR2`–`IMG_1855.CR2`; `22.8–24.7 MB` each) are archived in [`Fake_CR2/`](Fake_CR2/) with multi-algorithm hashes in [`Evidence.md`](Evidence.md#5-cryptographic-hashes-of-known-fake-cr2-files), [`Fake_CR2/Hashes_of_Known_CR2_Fakes.csv`](Fake_CR2/Hashes_of_Known_CR2_Fakes.csv), and [`Fake_CR2/SHA256SUMS`](Fake_CR2/SHA256SUMS).
   * **External source lock:** Originally distributed via `https://drive.google.com/file/d/1JT0KOI1yJEtZVzdQtVBHWzyKujFDlBrb/view` (`RAWS aerial skies japan.zip`, `438,296,984` bytes, Drive server `Last-Modified` `2023-12-08T13:17:48Z`, archive SHA-256 `988128c8c4546506bfa618035c20afa3863042d3ae6034cf3c9e58a95eacb179`, verified unchanged `2026-12-29T18:42:46Z`). Preserving this baseline detects silent Drive version swaps, re-zipping, selective omission, or post-hoc alteration claims.
3. **Sample Provenance Boundary (Controlled Public Disclosure):**
   * Per-file creation-path attribution (in-camera DIGIC 4 / EDMAC injection vs. off-camera `.CR2` container manipulation) for individual files in `Fake_CR2/` is **intentionally withheld from public disclosure** as part of the restricted forensic dossiers—**not** because the two paths are forensically indistinguishable, but to prevent adversaries from using per-file attribution to map or patch active detection criteria. On-camera hardware primitives are documented here; off-camera container manipulation is documented separately in [`MediaTruth/CR2-Editor`](https://github.com/MediaTruth/CR2-Editor). Full per-file attribution and supporting raw measurements are reserved for vetted forensic laboratories, investigative journalists, and law enforcement.
4. **Independent Verification & Controlled Access:**
   * **Publicly reproducible:** ARM946E-S cache-coherency compilation (`make && make disasm` via [`.github/workflows/build.yml`](.github/workflows/build.yml)), direct hash verification (`cd Fake_CR2 && sha256sum -c SHA256SUMS`), read-only sensor geometry inspection ([`read_only_cr2_geometry_optical_black_inspector.py`](read_only_cr2_geometry_optical_black_inspector.py)), working off-camera `.CR2` demonstrations ([`CR2Editor.web.app`](https://cr2editor.web.app) & [Magic Lantern QEMU emulator](https://foss.heptapod.net/magic-lantern/magic-lantern/-/tree/branch/qemu/contrib/qemu)), and supporting public case studies ([Multi-Domain Analysis](https://medium.com/@Fastlane90/forensic-analysis-multiple-scientific-proofs-of-insertion-fraud-in-jonas-images-ae7d6a068173), [`cr2-fraud`](https://mediatruth.github.io/cr2-fraud/), [`synthetic-deadzone-proof`](https://mediatruth.github.io/articles/synthetic-deadzone-proof.html) — secondary context, see map below).
   * **Restricted for vetted audit:** Operational `AUTOEXEC.BIN` forgery payloads, active detection signatures, internal offsets, and full per-file forensic dossiers are withheld from public release to prevent adversarial patching and are reserved for controlled verification by independent forensic laboratories, investigative journalists, and institutional auditors.


### Findings-to-Conclusion Map (Hierarchical Order of Evidentiary Weight)

Evidence is organized strictly from **Tier 1 (primary, decisive hardware/sensor invariants)** to **Tier 2 (internal structural corroboration)** to **Tier 3 (supporting visual physics and proven fabrication mechanisms)**. Each tier builds directly into the final conclusion so no single isolated metric carries the case alone:

| Priority Tier | Independent Domain | What Is Evaluated | Direct Link to Final Conclusion |
| :--- | :--- | :--- | :--- |
| **Tier 1 — Primary (Decisive)** | **1. Optical Black Regions** | Masked Optical Black sensor border readout compared against genuine Canon EOS 5D Mark II hardware baselines. | Directly rules out unmodified live sensor readout—even when container headers and previews appear valid. |
| **Tier 1 — Primary (Decisive)** | **2. Raw Sensor Data & 14-Bit Histograms** | Full 14-bit raw sensor structure, dynamic-range/bit-depth behavior, and histogram continuity under bright daylight/cloud exposure (`EV ~15`). | Directly rules out genuine 14-bit CMOS photon capture; non-physical raw-domain structure cannot be explained by normal optical exposure. |
| **Tier 1 — Primary (Decisive)** | **3. RGB Color-Channel Behavior** | Independent behavior and balance across Red, Green, and Blue Bayer planes relative to stock 5D Mark II controls. | Directly contradicts authentic optical color-filter-array exposure. |
| **Tier 2 — Internal Corroboration** | **4. EXIF & Internal Metadata** | Internal metadata structures beneath clean surface EXIF/MakerNote blocks. | Reveals internal inconsistencies incompatible with an untouched native capture sequence, invalidating the *"clean surface EXIF / zero editor strings"* defense. |
| **Tier 3 — Supporting Context & Mechanism** | **5. Image & Scene Physics (Supporting)** | Cross-frame visual geometry and parallax across sequential frames (separate from Tier 1 primary raw-domain findings). | Visually corroborates the raw-domain failures with scene-physics and parallax anomalies inconsistent with claimed continuous aerial capture. |
| **Tier 3 — Supporting Context & Mechanism** | **6. Proven Attack Surface & Working Mechanisms** | Archived Magic Lantern DIGIC 4 source (`1,911` files, all firmware `1.0.6`–`2.1.2`, incl. `1.1.0` & `2.1.2`; `CWE-347`, `CWE-1326`, `CWE-353`), CI-verified ARM946E-S build, plus working off-camera proofs (`CR2Editor.web.app` & Magic Lantern QEMU). | Eliminates the *"valid `.CR2` files cannot be fabricated"* objection by demonstrating working in-camera and off-camera pipelines that emit compliant `.CR2` containers without optical capture. |

**Final Conclusion (Connected Chain of Proof):** **Tier 1** independently proves that the raw pixel and Optical Black data did not originate from live optical sensor capture; **Tier 2** confirms internal metadata inconsistencies beneath clean surface headers; and **Tier 3** visually corroborates the anomalies while establishing the exact hardware and software mechanisms capable of producing compliant `.CR2` containers. Passing surface format checks (`.CR2` syntax, matching previews, clean surface EXIF, synthetic noise, or self-referenced PRNU—see [`WHAT_FABRICATORS_GOT_RIGHT.md`](WHAT_FABRICATORS_GOT_RIGHT.md)) cannot overturn converging failures across Tiers 1–3. Taken together, these findings conclusively establish that the archived `.CR2` files in `Fake_CR2/` are **not authentic optical captures**.

*(Full byte-level measurements, internal detection offsets, reproducible verification scripts, and unmodified stock-camera control comparisons are withheld from public disclosure to prevent anti-forensic patching and are reserved for vetted forensic laboratories, investigative journalists, and law enforcement.)*

### Separated Reference Links (In-Camera vs. Out-of-Camera Working Proofs vs. Supporting Studies)

| Category | Reference Links | Exact Scope (Keep Distinct) |
| :--- | :--- | :--- |
| **In-Camera Hardware Pipeline (This Repo)** | [`Magic-Lantern-5DMII/`](Magic-Lantern-5DMII/), [`edmac_hook_reference.c`](edmac_hook_reference.c), [`.github/workflows/build.yml`](.github/workflows/build.yml) | On-camera Canon EOS 5D Mark II DIGIC 4 / DryOS unsigned execution and raw buffer interception primitives. |
| **Out-of-Camera `.CR2` Creation (Working Proofs)** | [`CR2Editor.web.app`](https://cr2editor.web.app) ([`MediaTruth/CR2-Editor`](https://github.com/MediaTruth/CR2-Editor)); **Magic Lantern QEMU Emulator** ([archived `contrib/qemu/`](Magic-Lantern-5DMII/contrib/qemu/) & [upstream QEMU branch](https://foss.heptapod.net/magic-lantern/magic-lantern/-/tree/branch/qemu/contrib/qemu)) | Working off-camera proof of `.CR2` raw payload creation/editing (`CR2Editor.web.app`) and off-camera Canon DIGIC/DryOS firmware emulation (`QEMU`). |
| **Supporting Public Case Studies (Secondary Context)** | [Multi-Domain Insertion Fraud Analysis (Medium)](https://medium.com/@Fastlane90/forensic-analysis-multiple-scientific-proofs-of-insertion-fraud-in-jonas-images-ae7d6a068173); [`mediatruth.github.io/cr2-fraud/`](https://mediatruth.github.io/cr2-fraud/); [`mediatruth.github.io/articles/synthetic-deadzone-proof.html`](https://mediatruth.github.io/articles/synthetic-deadzone-proof.html) | Public supporting case studies—including large-scale histogram dead zones anomalous under bright `EV ~15` cloud illumination per CMOS physics. These are **secondary supporting indicators**, not the sole or primary basis of `MT-ADV-CR2-001`. |
---

## Evidentiary Impact, Risk Asymmetry & Formal Revision Criteria

### Operational Risk Domains (Forged RAW Media)

Camera RAW formats (`.CR2`) operate as high-trust evidentiary anchors across legal, journalistic, and institutional systems. Because format conformity and absence of plaintext editor strings are routinely mistaken for optical authenticity, unchallenged forged `.CR2` files create direct operational risk across five domains:

| Domain | Forged-RAW Threat Scenario | Failure Mode of Surface Dismissal |
| :--- | :--- | :--- |
| **Criminal Justice & Alibis** | Forged `.CR2` files placing an assault or violent-crime suspect at an alternate location/timestamp submitted as an "untouched camera alibi," or planted to frame an uninvolved party. | Default trust in `.CR2` containers flips the evidentiary burden onto victims and prosecutors, enabling guilty perpetrators to evade accountability. |
| **Civic & Political Integrity** | Forged "unmodified RAW" imagery paired with real-world background narratives released during elections, diplomatic events, or public crises. | High-trust format claims outpace manual verification and distort public decision-making at scale. |
| **Harassment, Extortion & Defamation** | Forged "original camera RAWs" fabricated to depict compromising scenes targeting private citizens, journalists, or whistleblowers. | Target individuals face severe reputational or coercive harm under the false authority of "uneditable RAW proof." |
| **Public Safety & Regulatory Fraud** | Falsified accident scenes, engineering/safety inspections, insurance documentation, or disaster records submitted to oversight bodies. | Institutional workflows relying on native RAW format integrity accept fabricated compliance or safety evidence. |
| **Asymmetry of Verification Error** | Independent forensic testing of disputed RAWs vs. reflexive dismissal of documented vulnerabilities. | If a warning is refuted by objective testing, no societal harm occurs and verified RAW trust is strengthened; if a real forgery is dismissed, deceptive imagery circulates unchecked behind a trusted format. |

### Standing of Findings & Formal Revision Criteria

The documented hardware attack surface and archived forensic records in this repository stand as published unless formally invalidated by objective, specific, and reproducible technical proof:

* **Hardware & Firmware Claims:** Invalidation requires formal technical authentication from **Canon Inc. engineering** (or an independently reproducible demonstration on stock Canon EOS 5D Mark II DIGIC 4 hardware) specifying *precisely which* documented register, execution primitive, or architectural claim is invalid and identifying the hardware mechanism that prevents it.
* **Archived `.CR2` Samples:** Invalidation requires reproducible laboratory testing performed strictly on the exact SHA-256-matched files in [`Fake_CR2/SHA256SUMS`](Fake_CR2/SHA256SUMS), specifying which individual finding is contested against independently authenticated stock Canon EOS 5D Mark II baselines.
* **Non-Qualifying Objections:** General dismissal, unsigned commentary, prompt-framed automated summaries, social-media consensus, or analyses executed on substituted/unverified files do not modify or invalidate documented findings. Without objective, specific refutation, the findings stand. Reviewers contesting any documented claim must follow the objective submission standard and verification criteria in [`OBJECTIVE_FEEDBACK.md`](OBJECTIVE_FEEDBACK.md) (`MT-STD-OF-001`).

---

## Repository Structure

- [`HOW_CR2_INJECTION_WORKS.md`](HOW_CR2_INJECTION_WORKS.md) — Plain-English visual guide.

- [`WHAT_FABRICATORS_GOT_RIGHT.md`](WHAT_FABRICATORS_GOT_RIGHT.md) (`MT-ADV-CA-001`)
- [`SECURITY.md`](SECURITY.md)
- [`CITATION.cff`](CITATION.cff)

- [`OBJECTIVE_FEEDBACK.md`](OBJECTIVE_FEEDBACK.md) — Objective Feedback & Technical Review Standard (`MT-STD-OF-001`).

* [`Readme.md`](Readme.md) — Complete technical briefing, memory map, EDMAC mechanics, and forensic analysis.
* [`Evidence.md`](Evidence.md) — Forensic evidence documentation and analysis.
* [`capability_proof_matrix.md`](capability_proof_matrix.md) — Primitive-by-primitive proof matrix mapping each stage to existing open-source Magic Lantern source files (`src/boot-hack.c`, `src/cache_hacks.h`, `src/edmac.c`, `src/raw.c`).
* [`scope_non_weaponization_policy.md`](scope_non_weaponization_policy.md) — Explicit scope boundary separating proven hardware capability from intentional non-publication of weaponized forgery payloads.
* [`edmac_hook_reference.c`](edmac_hook_reference.c) — Non-weaponized architectural reference for `RAW_PHOTO_EDMAC` MMIO registers and ARM946E-S CP15 D-Cache clean/drain.
* [`read_only_cr2_geometry_optical_black_inspector.py`](read_only_cr2_geometry_optical_black_inspector.py) — Read-only Python verification script for inspecting `.CR2` active vs. Optical Black (`OB_left` / `OB_top`) sensor geometry and black-floor calibration levels.
* [`Magic-Lantern-5DMII/`](Magic-Lantern-5DMII/) — Archived Magic Lantern `unified` branch source tree and `FIR_Tools_Legacy/` utilities documenting the on-camera execution primitives.
* [`Fake_CR2/`](Fake_CR2/) — Known forged `.CR2` forensic samples and hash lists (`Hashes_of_Known_CR2_Fakes.csv`, `Hashes_of_Known_CR2_Fakes.txt`).
* [`COUNTER_FORENSICS_AND_DISINFORMATION.md`](COUNTER_FORENSICS_AND_DISINFORMATION.md) — Threat taxonomy of five counter-forensic and coordinated disinformation interference categories (AI framing, marker poisoning, dataset pollution, circular refutations, social-platform suppression) plus a 4-point hash-pinned verification checklist.
* [`INDEX.md`](INDEX.md) — Structured index of repository documents, tools, and related MediaTruth research (consolidated reference in [`docs/reference.md`](docs/reference.md)).

---

## 1. Executive Threat Model: Breaking the Hardware Chain of Custody

In digital media authentication, journalism, and evidentiary forensics, Canon's native RAW format (`.CR2`) was historically treated as a hardware-attested digital negative. Investigators relied on the assumption that because Canon's DIGIC 4 ASIC and DryOS operating system were proprietary, any `.CR2` file containing valid SOF3 lossless JPEG Huffman tables, matching embedded JPEG previews, and authentic MakerNotes (serial number, internal sensor temperature, shutter count) had to originate from photons striking the camera's physical CMOS sensor.

Open-source reverse engineering of the **Canon EOS 5D Mark II (also applicable to Mark III)** (announced September 17, 2008; released November 2008; 21.1 MP full-frame CMOS sensor, single DIGIC 4 processor) dismantled that assumption. By mapping Canon's firmware update decryption (`.fir`), NVRAM boot flags, ARMv5TE instruction-cache locking, and Engine DMA Controller (EDMAC) registers, researchers demonstrated full arbitrary code execution in SDRAM. While Magic Lantern developed these hooks for legitimate cinema RAW video and Dual ISO capture, the exact same execution primitives intercept the capture pipeline *after* sensor readout—overwriting the physical SDRAM buffer with a fabricated Bayer mosaic so Canon's own hardware chips package it into a structurally authentic `.CR2` file.

> **Security Researcher Summary: Why File-Level Verification Fails**  
> The DIGIC 4 Image Signal Processor (ISP) has no cryptographic or hardware attestation linking the CMOS sensor's LVDS output to the SDRAM buffer read by `JPCORE`. Once custom firmware hooks DryOS capture tasks or EDMAC completion interrupts, any properly formatted 14-bit array written into that SDRAM buffer undergoes genuine hardware black-level clamping (`ObInteg`), lossless JPEG compression (`JPCORE`), and MakerNote tagging—producing an "original" `.CR2` without real optical capture.

> **Public-Awareness Overview — VFX/Photobashing Composites, Circular Narratives & AI Deception (See [Section 9](#9-social-engineering-layer-narrative-laundering-circular-authority--self-referential-prnu-loops)):**  
> Photorealistic composites built through **VFX compositing and photobashing**—blending real photographic plates, stock backgrounds, and synthetic layers—are routine in visual effects production. Fraud occurs when such VFX/photobashed images are repackaged into `.CR2` containers and paired with **narrative laundering** (retrofitting the image to real flights, locations, and eyewitness posts harvested from public forums such as Reddit or Flickr), **circular authority** (citing the unverified uploader as ground truth while they stop responding), and **circular PRNU testing** against unauthenticated reference images. Both AI verification systems and casual reviewers routinely fall for these circular provenance loops unless authentication is anchored in independent raw pixel-physics forensics.


---

## 2. Canon EOS 5D Mark II ( By extension Mark III and related models) Official Firmware Lineage & Target Baseline

Understanding the attack surface requires tracking Canon's official firmware releases for the EOS 5D Mark II. Crucially, **Firmware 1.1.0** (released June 2, 2009) was the very first Canon 5D Mark II firmware hacked to execute unsigned code—after Trammell Hudson decrypted 1.0.7/1.1.0 updates (using `dissect_fw3` and `fir_tool.py`) and demonstrated live RAM execution and string-patching (`-hud`) in May–July 2009. Every subsequent Canon release through **2.1.2** remains exploitable via the same BootROM/NVRAM bootflag and ARMv5TE cache-locking architecture.

| Firmware Ver. | Release Date | Changes & Reverse-Engineering Significance |
| :--- | :--- | :--- |
| **1.0.6** *(Factory)* | Nov 2008 | Initial shipping firmware on launch units (21.1 MP CMOS, DIGIC 4). |
| **1.0.7** | Jan 7, 2009 | Fixed "black dot" phenomenon right of point light sources and vertical banding noise in sRAW; first `.fir` updater decrypted with `dissect_fw3` to map DryOS entry points. |
| **1.1.0** *(FIRST HACKED)* | Jun 2, 2009 | **FIRST COMPROMISED 5D MARK II FIRMWARE:** Decrypted and repackaged via `fir_tool.py` by Trammell Hudson (May–July 2009) to achieve arbitrary RAM execution, ROM version-string patching (`-hud`), DryOS task injection, and early Magic Lantern 0.1.x builds. |
| **1.2.4** | Dec 17, 2009 | Added WFT-E4 II wireless transmitter support and fixed Bulb noise; Magic Lantern ported over via updated `ROM0` symbol tables. |
| **2.0.3 / 2.0.4** | Mar 16–19, 2010 | Added 24p (23.976 fps) cinema frame rate and manual audio levels (2.0.4 replaced 2.0.3 after 3 days); hacked for Magic Lantern unified builds. |
| **2.0.8 / 2.0.9** | Oct 2010 – May 2011 | Operational bug fixes (2.0.8) and UDMA CompactFlash card write-speed optimizations (2.0.9); targeted by interim Magic Lantern releases. |
| **2.1.1** | Nov 14, 2011 | Fixed continuous shooting / AEB lockup after one frame and Dutch menu text; ported to Magic Lantern. |
| **2.1.2** *(Final Target)* | Feb 29, 2012 | Final official Canon firmware (UDMA 7 CF card optimization). Standardized `ROM0` base (`0xFF810000`) used by 2013 RAW/EDMAC exploits and Dual ISO. |

---

## 3. Execution Chain, Cache Locking & Low-Level Memory Map

For a security researcher, the most critical aspect of the 5D Mark II platform is how unsigned ARMv5TE code achieves persistent execution without modifying internal Flash ROM, leaving zero persistent camera-body modifications after removing the CF card and zero plaintext editor/ASCII strings—which is why naive string and EXIF checks fail and independent deep-level forensic verification is required:

1. **Encrypted `.FIR` Loader & Bootflag Persistence:** Canon's official firmware updater menu executes signed/encrypted `.fir` binaries in SDRAM (loaded at `0x00800000`). Running a one-time setup binary (such as `ML-SETUP.FIR`) calls Canon's internal DryOS properties to set the NVRAM `BOOTDISK` flag and writes `EOS_DEVELOP` (offset `0x40`) and `BOOTDISK` (offset `0x44`) ASCII signatures into the CF card's FAT16/FAT32 boot sector.
2. **Cold-Boot Hijack via BootROM (`FROMUTIL`):** On every subsequent power-on, the immutable BootROM at `0xFFFF0000` checks NVRAM. Finding the bootflag active, it reads `AUTOEXEC.BIN` from the CF card root directory directly into SDRAM at `0x00800000` and branches to it before DryOS initializes camera subsystems.
3. **ARMv5TE (ARM946E-S) Cache-Locking Hooks (No Full MMU):** Because the DIGIC 4's ARM946E-S core lacks a full virtual-memory MMU and executes Canon's OS directly from read-only Flash ROM (`0xFF810000`), attackers cannot overwrite ROM instructions in place. Instead, bootstrap code uses ARM CP15 coprocessor instructions (`mcr p15, 0, ...`) to lock modified instruction lines inside the CPU's instruction cache (I-Cache) and configure protection region registers (`c5`/`c6 = 0x03333333` for full user/system R/W). When DryOS calls a hooked function address in ROM, the CPU hits the locked cache line and branches into attacker code in SDRAM.
4. **DryOS Task Hijacking & Inter-Processor IPC (MPU):** Once resident in SDRAM (above the DryOS BSS segment), the payload hooks `task_create` / task scheduling and spawns custom DryOS threads alongside Canon's native tasks (such as `CaptureTask`, `DevelopTask`, and `sound_dev_task`), while communicating with the secondary power/shutter microcontroller (MPU) over serial SIO registers.

### Figure 1: Cold-Boot Execution Chain & DIGIC 4 Physical Address Space

```mermaid
flowchart TB
    subgraph ColdBoot ["1. Cold-Boot Execution Chain (Zero Flash ROM Modification)"]
        direction LR
        A["Power On<br/>BootROM (FROMUTIL)<br/>0xFFFF0000"] -->|"Checks NVRAM BOOTDISK flag<br/>& CF Sector 0 Signatures"| B["Load AUTOEXEC.BIN<br/>from CF Root into SDRAM<br/>0x00800000"]
        B -->|"ARM946E-S CP15<br/>mcr p15, 0, ..."| C["Lock Patched Branch Lines<br/>in CPU I-Cache & Set<br/>MPU Regions (0x03333333)"]
        C -->|"DryOS Calls Hooked<br/>ROM0 Address"| D["I-Cache Hit Redirects<br/>Execution to Payload<br/>in Volatile SDRAM"]
    end

    subgraph MemMap ["2. DIGIC 4 Physical Memory & MMIO Architecture"]
        direction TB
        M1["0xFFFF0000 — BootROM (Immutable FROMUTIL)"]
        M2["0xFF810000 — ROM0 (Canon Firmware 1.0.6–2.1.2 incl. 1.1.0 & 2.1.2 / DryOS — Read-Only)"]
        M3["0xC0F37014 / 0xC0E00000 — RAW_TYPE & JPCORE (Lossless JPEG Engine)"]
        M4["0xC0F0A000 — ObInteg (Optical Black Integrator)"]
        M5["0xC0F04000–0xC0F04F00 — EDMAC Channel Bank (0xC0F04008 = RAW_PHOTO)"]
        M6["0xC0400000 — LVDS Sensor Interface (14-bit CMOS Input)"]
        M7["0xC0000000 — FlashIF Control Registers"]
        M8["0x00800000 — SDRAM Payload Base (AUTOEXEC.BIN + Raw Frame Buffer)"]
    end

    ColdBoot --> MemMap
```

---

## 4. EDMAC Internals & Hardware Register Mechanics (5D Mark II)

The 21.1 MP CMOS sensor outputs ~40 MB of 14-bit raw data per exposure over high-speed LVDS serial lanes (base `0xC0400000`). Because the ARMv5TE core cannot sustain multi-hundred-MB/s polling, Canon's DIGIC 4 ASIC uses an Engine DMA Controller (EDMAC) with dedicated hardware read/write channels to stream frames directly into physical SDRAM.

| Physical Address | Hardware Block | Security & Pipeline Function |
| :--- | :--- | :--- |
| `0xFFFF0000` / `0xFF810000` | **BootROM & ROM0 (DryOS)** | Immutable bootloader (`FROMUTIL`) and main Canon Firmware executable image (all versions `1.0.6`–`2.1.2`, including primary hacked firmware `1.1.0` through `2.1.2`). |
| `0x00800000` | **SDRAM Payload Base** | Load address for `.fir` updaters and `AUTOEXEC.BIN`; `.mo` modules reside above DryOS BSS. |
| `0xC0000000` | **FlashIF Control** | Flash ROM write-protect control registers (`+0x000` ROM1, `+0x004` BootROM, `+0x010` Key). |
| `0xC0400000` | **LVDS Sensor Interface** | High-speed differential receiver ingesting 14-bit pixel packets from CMOS sensor ADCs. |
| `0xC0F04000` – `0xC0F04F00` | **EDMAC Channel Bank** | DMA engines transferring raw frames to SDRAM. Channel `0xC0F04008` = `RAW_PHOTO_EDMAC`. |
| `0xC0F04xxx` (`+0x08` / `+0x10`) | **EDMAC Addr & Size Regs** | Holds target physical SDRAM destination pointer (relative to `0x00000000`) and transfer byte/row dimensions. |
| `0xC0F0A000` | **ObInteg (OB Integrator)** | Reads masked `OB_left` and `OB_top` borders (`+0x20` to `+0x54` result regs) to compute black-level clamp (~1024 ADU). |
| `0xC0F37014` / `0xC0E00000` | **RAW_TYPE & JPCORE** | Hardware RAW formatter and lossless JPEG encoder (SOF3 / LJ92) generating the `.CR2` bitstream. |

---

## 5. Attacker Execution Workflow: Post-Sensor SDRAM Buffer Injection

To inject a synthetic scene into a genuine Canon 5D Mark II `.CR2` container, an attacker executes a deterministic two-stage workflow combining offline sensor-boundary synthesis with an in-camera EDMAC overwrite before `JPCORE` encodes the buffer:

### Stage A: Offline Payload Synthesis (Matching Uncropped Silicon Geometry)
1. **Uncropped Sensor Frame Dimensions & Bit-Packing:** While the 5D Mark II outputs a `5616 x 3744` active image, the raw SDRAM readout buffer is wider and taller (`~5792 x 3804` pixels) to accommodate light-shielded Optical Black borders along the left edge (`OB_left`) and top edge (`OB_top`). The attacker formats the target image into a tightly packed 14-bit RGGB Bayer array matching the exact LVDS/EDMAC stride (7 bytes per 4 pixels in SDRAM).
2. **Donor Calibration Grafting:** To prevent `ObInteg` (`0xC0F0A000`) or forensic reviewers from flagging zeroed dark borders, the attacker extracts calibration vectors from a legitimate "donor" `.CR2` taken on the same camera:
   - Copying donor `OB_left` row clamping offsets and `OB_top` column fixed-pattern noise (FPN) into the borders and active area.
   - Matching $G_2 - G_1$ green-channel black-level offsets (~1024 ADU floor).
   - Applying the 8-column parallel ADC gain/offset signature.

### Stage B: In-Camera Execution & Cache Coherency Management
3. **Triggering Capture & Catching the EDMAC Completion Hook:** With the lens cap on (or facing any neutral backdrop), the attacker triggers a shutter release. The CMOS sensor clocks out over LVDS (`0xC0400000`), and `RAW_PHOTO_EDMAC` (`0xC0F04008`) writes the frame into SDRAM. The attacker's DryOS task hook intercepts the capture pipeline after EDMAC completion and before Canon's RAW-to-CR2 compression task invokes `JPCORE` (`0xC0E00000`).
4. **Pointer Dereference, SDRAM Overwrite & D-Cache Flush:** The payload reads the physical destination address directly from the EDMAC channel register, loads the staged raw binary (`FAKE_RAW.BIN`) from the CF card into SDRAM (or triggers a reverse EDMAC memory-to-memory transfer), and executes an ARM CP15 Data Cache clean/drain operation so physical SDRAM holds the overwritten bytes before `JPCORE`'s DMA engine reads them.
5. **Hardware-Signed `.CR2` Packaging:** Control returns to Canon's firmware. `JPCORE` compresses the injected SDRAM buffer using Canon's genuine hardware SOF3 / LJ92 lossless JPEG tables, generates matching embedded full-size and thumbnail previews, appends authentic MakerNotes (real camera serial number, shutter count, internal temperature, timestamp), and writes `IMG_XXXX.CR2` to the CF card.

### Figure 2: EDMAC Race-Window Interception & Uncropped Sensor Buffer Layout

```mermaid
flowchart LR
    subgraph Pipeline ["(A) Post-Sensor EDMAC SDRAM Interception Pipeline"]
        direction TB
        S1["1. Dummy Shutter Release<br/>CMOS Sensor -> LVDS (0xC0400000)"] --> S2["2. RAW_PHOTO_EDMAC (0xC0F04008)<br/>Streams Real Frame to SDRAM"]
        S2 --> S3["3. Capture Task Hooked After EDMAC<br/>Execution Paused Before JPCORE"]
        S3 --> S4["4. Overwrite Physical SDRAM Buffer<br/>with 14-bit Packed FAKE_RAW.BIN"]
        S4 --> S5["5. ARM CP15 D-Cache Clean/Drain<br/>Ensure Physical RAM Coherency"]
        S5 --> S6["6. Resume DryOS: ObInteg (0xC0F0A000)<br/>& JPCORE (0xC0E00000) Package .CR2"]
    end

    subgraph Geometry ["(B) Uncropped 5D Mark II SDRAM Buffer (~5792 × 3804 px)"]
        direction TB
        G1["Top Optical Black Border (OB_top: Rows 0–50)<br/>Masked Silicon — Column Fixed-Pattern Noise (FPN)"]
        G2["Left Optical Black (OB_left: Cols 0–167)<br/>Row Clamping (~1024 ADU)  |  Active 14-Bit RGGB Bayer Area (5616 × 3744 px)<br/>PRNU (1 + K) + Poisson Shot Noise + Hot Pixels + 8-Col ADC Offsets"]
        G1 --- G2
    end
```

> **Critical Operational Security Note for Investigators**  
> Zero persistent camera-body modifications after removing the CF card and zero plaintext editor/ASCII strings—which is why naive string and EXIF checks fail and independent deep-level forensic verification is required. Because `AUTOEXEC.BIN` executes from volatile SDRAM without altering Flash `ROM0` (`0xFF810000`), physical camera-body inspection and naive file-string scans miss the attack; independent deep-level forensic verification is required.

---

## 6. Forensic Detection: Defeating Hardware-Packaged Fakes

Because the DIGIC 4 ASIC genuinely packages the file, container-level checks (ExifTool structure, Huffman tables, MakerNote integrity, embedded JPEG preview matching) pass 100%. Security researchers turn to pixel-level physical invariants—however, as modeled in the adversarial bypass matrix below, a capable adversary can harvest real sensor data from legitimate "Donor" `.CR2` captures (same camera body, lens, ISO, and temperature) to graft authentic hardware signatures into a synthetic payload and defeat each detection method:

| Forensic Method | Real 5D Mark II Capture | Unmasked Injected `.CR2` | Adversarial Bypass Technique (How Detection Is Defeated) |
| :--- | :--- | :--- | :--- |
| **1. PRNU Spatial Correlation** | Unique multiplicative silicon sensitivity pattern (Photo-Response Non-Uniformity) present across every real exposure from that sensor. | Absent in raw injected frames—fails 2D normalized cross-correlation (NCC) against flat-field reference frames from that camera. | **Donor PRNU Residual Extraction & Grafting:** Attacker extracts the master PRNU fingerprint $K$ from 20–50 real "donor" flat-field `.CR2` frames taken on the target 5D Mark II and multiplies the synthetic Bayer array by $(1 + K)$ prior to SDRAM injection, forcing positive PCE/NCC correlation. |
| **2. Photon Transfer Curve (PTC)** | Shot noise variance scales strictly and linearly with mean signal brightness (Poisson photon arrival statistics) across all 4 Bayer planes. | Synthesized, re-mosaiced, or AI-generated buffers show flat, clipped, or non-linear noise variance across brightness bins. | **Donor-Calibrated Poisson Noise & Residual Grafting:** Attacker measures exact conversion gain ($\text{e}^-/\text{ADU}$) and read-noise variance from donor captures at the target ISO—or transplants intensity-matched high-frequency noise patches from donor frames—so noise variance scales realistically with pixel brightness $I$. |
| **3. Dark-Current & Hot Pixel Map** | Fixed $(X, Y)$ coordinates of thermally leaky ("hot") and dead photosites appear consistently across exposures at matching ISO/shutter/temp. | Missing from clean injected payloads—exposing the absence of physical silicon defects. | **Donor Dark-Frame Defect & OB Transplantation:** Attacker captures a real "donor" dark frame (lens cap on) at identical ISO, shutter speed, and CMOS temperature, then copies exact hot/dead pixel coordinates plus donor `OB_left` row clamping and `OB_top` column FPN directly into the payload. |
| **4. Optical & Bayer Cross-Talk** | Real lenses induce continuous point-spread functions (PSF), lateral chromatic aberration, and natural inter-channel Bayer leakage. | Re-mosaiced RGB images display unnatural Nyquist frequency cutoffs, missing lens vignetting, and artificial demosaic periodicity. | **Donor Lens Flat-Field & Sensor Channel Coupling:** Attacker extracts radial vignetting/falloff ($\cos^4\theta$) and chromatic response from a donor white-wall capture with the target lens, then couples donor $G_2 - G_1$ green-channel offsets and 8-column parallel ADC gain steps before subsampling into the 14-bit RGGB mosaic. |

> **Bottom-Line Security Reality: Full-Stack Sensor Spoofing**  
> When an adversary harvests real physical signatures from legitimate "Donor" `.CR2` captures on the target Canon EOS 5D Mark II (grafting donor PRNU residuals, donor-calibrated Poisson shot noise, donor dark-frame hot pixels, donor Optical Black / 8-column ADC offsets, and donor lens vignetting) and injects the resulting buffer via EDMAC SDRAM hijacking, both container forensics and standard pixel-level sensor checks fail to separate synthetic from genuine capture. High-stakes authentication cannot rely on a single RAW file in isolation—it requires cryptographic provenance at capture time (such as C2PA hardware-signed sensors) or external physical corroboration.

---

## 7. Step-by-Step Technical Walkthrough: Programs, ROMs & Memory Changes

An attacker combines a **custom-compiled Magic Lantern `AUTOEXEC.BIN` payload** (built from the open-source Magic Lantern C/ARM codebase) with **off-camera Python/C scripts** (using libraries like `numpy`, `rawpy`, and `scipy`) to prepare the raw sensor array.

### 7.1 Target Camera & ROM Baseline
* **Camera Body:** Canon EOS 5D Mark II (DIGIC 4 ASIC, ARMv5TE / ARM946E-S CPU, 21.1 MP full-frame CMOS sensor).
* **Official Canon ROM Target:** All Canon EOS 5D Mark II firmware versions (**`1.0.6`–`2.1.2`**), including **Firmware `1.1.0`** (`5D200110.FIR`, June 2009 — the primary/first hacked firmware) through **Firmware `2.1.2`** (`5D200212.FIR`, Feb 2012).
* **`ROM0` Base Address:** `0xFF810000` (read-only internal Flash ROM where Canon's DryOS operating system lives). **Nothing in `0xFF810000` is permanently overwritten.**

### 7.2 Off-Camera Preparation (Computer / Python Scripts)
Before touching the camera, the attacker builds a binary file (`FAKE_RAW.BIN`) on a PC that mimics the exact uncropped electrical readout of the 5D Mark II sensor:
1. **Re-Mosaic to 14-Bit Bayer:** Convert a fake/edited RGB image into a single grayscale 14-bit RGGB mosaic ($0\text{–}16,383\text{ ADU}$) matching the 5D Mark II's active area (`5616 × 3744` pixels).
2. **Pad Masked Borders (OB):** Expand the array to the full uncropped sensor readout dimensions (`~5792 × 3804` pixels) to include the light-shielded left (`OB_left`) and top (`OB_top`) optical black calibration borders.
3. **Graft Donor Sensor Physics:** Harvest a real "donor" `.CR2` (and dark/flat-field frames) from the same 5D Mark II body and copy into `FAKE_RAW.BIN`:
   * Donor `OB_left` row clamping offsets and `OB_top` column fixed-pattern noise.
   * Green-channel floor difference ($G_2 - G_1$, centered around the `~1024 ADU` black floor).
   * Donor PRNU sensor fingerprint $(1 + K)$, signal-scaled Poisson shot noise, and fixed hot/dead pixel coordinates.
4. **Bit-Pack & Stage on CF Card:** Pack the array into the exact 14-bit LVDS/EDMAC SDRAM layout and save `FAKE_RAW.BIN` onto the root of a CompactFlash card.

### 7.3 Getting Custom Code Execution on the Camera (`AUTOEXEC.BIN`)
1. **Compile Custom `AUTOEXEC.BIN`:** Using the open-source Magic Lantern build environment (`arm-none-eabi-gcc`), compile a custom `AUTOEXEC.BIN` binary that hooks the still-photo capture pipeline.
2. **Enable CF Bootflag (`ML-SETUP.FIR`):** Run an encrypted `.fir` installer via Canon's menu (`Menu -> Firmware Ver. -> Update`). This flips one bit in NVRAM (`BOOTDISK` flag) and writes the ASCII strings `EOS_DEVELOP` (at offset `0x40`) and `BOOTDISK` (at offset `0x44`) into the CF card's FAT16/FAT32 boot sector.
3. **Cold-Boot Load into RAM (`0x00800000`):** Every time the camera turns on, Canon's immutable BootROM (`FROMUTIL` at `0xFFFF0000`) checks the NVRAM flag, loads `AUTOEXEC.BIN` from the CF card into physical SDRAM at **`0x00800000`**, and executes it before DryOS starts.
4. **ARMv5TE Instruction-Cache Locking:** Because `ROM0` (`0xFF810000`) is read-only and the ARM946E-S lacks a full MMU, `AUTOEXEC.BIN` uses CP15 coprocessor instructions (`mcr p15, 0, ...`) to lock patched branch instructions inside the CPU's instruction cache (I-Cache) and sets memory protection registers (`c5`/`c6 = 0x03333333`). Whenever DryOS calls the hooked capture address in ROM, the CPU executes the locked cache line and jumps to the attacker's code in SDRAM.

### 7.4 The In-Camera Swap (What Changes in Memory During a Shot)
1. **Trigger Dummy Shot:** The attacker puts the lens cap on and presses the shutter button.
2. **Intercept `RAW_PHOTO_EDMAC` (`0xC0F04008`):** The CMOS sensor clocks out real dark pixels over LVDS (`0xC0400000`), and the Engine DMA Controller channel **`0xC0F04008`** writes them into a physical SDRAM buffer. The attacker's DryOS task hook pauses execution right after EDMAC completes and before Canon's compression task starts.
3. **Overwrite SDRAM Buffer & Flush D-Cache:**
   * The hook reads the target SDRAM destination address directly from the `0xC0F04008` EDMAC register.
   * It loads `FAKE_RAW.BIN` from the CF card directly over that physical SDRAM address, erasing the real sensor data.
   * It executes an ARM CP15 **Data Cache clean/drain** so physical SDRAM—not stale CPU cache—holds the fake pixels.
4. **Genuine Hardware `.CR2` Packaging (`JPCORE`):** The hook releases execution back to Canon's firmware. Canon's hardware chips read the overwritten SDRAM buffer and build the `.CR2` automatically:
   * **`ObInteg` (`0xC0F0A000`):** Reads the injected `OB_left`/`OB_top` borders and clamps black levels.
   * **`JPCORE` (`0xC0E00000`):** Compresses the fake pixels using Canon's real hardware lossless JPEG engine (SOF3 / LJ92).
   * **Firmware Metadata Writer:** Generates matching full-size and thumbnail JPEG previews, attaches real MakerNotes (camera serial number, shutter count, CMOS temperature, lens ID), and saves `IMG_XXXX.CR2` to the CF card.

### 7.5 Post-Capture State (Camera Body vs. Output `.CR2` Verification)
* Zero persistent camera-body modifications after removing the CF card and zero plaintext editor/ASCII strings—which is why naive string and EXIF checks fail and independent deep-level forensic verification is required. Because `AUTOEXEC.BIN` ran purely in volatile SDRAM and `ROM0` (`0xFF810000`) was never altered, removing or formatting the CompactFlash card leaves no persistent firmware modification on the camera body—while file-level authenticity requires independent deep-level forensic verification.

---

## 8. Research & Verification Toolchain

To reproduce the documented Canon EOS 5D Mark II raw pipeline architecture—from firmware unpacking and `AUTOEXEC.BIN` compilation to off-camera sensor-domain verification—four categories of tools and libraries are used:

### 8.1 ARM Cross-Compilation & Firmware Build Environment (Linux / macOS / WSL2)
* **ARM Bare-Metal Cross-Compiler (`arm-none-eabi-gcc`):** Specifically GCC 5.4.1 (`gcc-arm-none-eabi-5_4-2016q3`, the standard toolchain matched to Magic Lantern's `Makefile.user.default`) or GCC 4.8.x (`2013q4`), paired with `binutils-arm-none-eabi` and `libnewlib-arm-none-eabi` (`libc.a` / `libgcc.a` compiled with software floating-point `-msoft-float`).
* **32-Bit Runtime Compatibility Libraries (on 64-bit Ubuntu/Debian):** `libc6:i386`, `libncurses5:i386`, and `libstdc++6:i386` (required if running ARM's prebuilt `5_4-2016q3` 32-bit host binaries).
* **Build & Version Control Utilities:** `build-essential`, `make`, `git`, `mercurial` (`hg` for cloning the upstream Magic Lantern Heptapod/Bitbucket trees), `python3`, `python2` with `docutils<0.19` (used by Magic Lantern's build scripts to convert module READMEs into embedded C strings), `perl`, `zip`, `unzip`, and `bzip2`.
* **Emulation & Card Image Testing (Optional Pre-Hardware Validation):** `qemu-eos` (Magic Lantern's QEMU fork emulating DIGIC 4/5 hardware registers), `gdb-multiarch`, `mtools`, and `libguestfs-tools`.

### 8.2 Canon Firmware Unpacking & Reverse-Engineering Tools
* **Firmware Decryption & Repackaging Scripts:**
  * `dissect_fw3` — C utility for decrypting and unpacking Canon `.fir` update containers (such as `5D200107.FIR`, `5D200110.FIR`, and `5D200212.FIR`) into raw `ROM0` payloads.
  * `fir_tool.py` / `build_fir.py` — Python scripts from the Magic Lantern `tools/` directory for wrapping compiled payloads into valid Canon `.fir` headers and checksums to trigger the NVRAM `BOOTDISK` flag.
* **Static Disassembly & Symbol Mapping:**
  * **Ghidra** or **IDA Pro** — Configured for ARMv5TE little-endian architecture, loading `ROM0` at base `0xFF810000` and BootROM at `0xFFFF0000` to locate DryOS task hooks, `RAW_PHOTO_EDMAC` at `0xC0F04008`, `ObInteg` at `0xC0F0A000`, and `JPCORE` at `0xC0E00000`.
  * `arm-none-eabi-objdump` and `arm-none-eabi-nm` — Inspecting symbol offsets and verifying CP15 instruction-cache lock stubs.

### 8.3 Off-Camera Sensor-Domain Payload Synthesis (Python Stack)
To inspect or synthesize uncropped `5792 × 3804` sensor geometry, Optical Black (OB) borders, and donor sensor calibration vectors:
* **Core Python Environment (`Python 3.10+`):**
  * `numpy` — 14-bit `uint16` array slicing, RGGB Bayer mosaic re-indexing, `OB_left` (cols `0–167`) and `OB_top` (rows `0–50`) stride padding, $G_2 - G_1$ channel balancing, and 8-column parallel ADC offset injection.
  * `scipy` (`scipy.ndimage`, `scipy.signal`, `scipy.fft`) — 2D Wiener denoising for extracting master PRNU noise residuals ($K$) from donor flat-field frames, point-spread function (PSF) optical blur convolution, and radial $\cos^4\theta$ vignetting modeling.
  * `rawpy` (LibRaw Python bindings) — Unpacking legitimate donor `.CR2` captures, donor dark frames, and flat-field reference frames directly into unclipped raw sensor arrays without demosaicing.
  * `opencv-python` (`cv2`) or `Pillow` — Geometric alignment, resizing, and color-matrix inversion of the synthetic source image back to linear camera-native RGB before Bayer subsampling.
  * `struct` (Python standard library) — Packing raw `uint16` / 12-bit / 14-bit binary buffers into exact SDRAM byte-aligned strides (`PAYLOAD.BIN`).

### 8.4 Storage Preparation & Post-Injection Forensic Verification Tools
* **CompactFlash Card Boot Sector Utilities:**
  * `dd`, `mkfs.vfat`, or a hex editor (`HxD` / `xxd`) to verify or write the ASCII strings `EOS_DEVELOP` at offset `0x40` and `BOOTDISK` at offset `0x44` on a FAT16/FAT32-formatted UDMA CF card.
* **Container & Pixel-Physics Verification Suite (Testing the Output `.CR2`):**
  * **ExifTool** — Inspecting MakerNotes, SOF3 lossless JPEG compression tags, internal CMOS thermistor readings, and verifying structural parity with stock 5D Mark II `.CR2` files.
  * **RawDigger** — Inspecting active vs. masked Optical Black (`OB_left` / `OB_top`) histograms, per-channel black floors (`~1024 ADU`), and confirming absence of clipping or checkerboard artifacts.
  * `dcraw` (`dcraw -D -4 -T`) — Dumping raw unscaled sensor planes to 16-bit linear TIFFs for independent PRNU Normalized Cross-Correlation (NCC) and Photon Transfer Curve (PTC) verification.
  * [`redlamp`](https://github.com/pdcgomes/redlamp) — Checking horizontal row clamping and vertical column fixed-pattern noise residuals across the masked borders.
---

## 9. Social-Engineering Layer: Narrative Laundering, Circular Authority & Self-Referential PRNU Loops

Technical `.CR2` fabrication is increasingly paired with narrative-level deception designed to defeat both human reviewers and AI-assisted verification systems. Instead of relying solely on pixel-level spoofing, adversaries exploit **circular reasoning**—using unverified sources and real-world background stories to manufacture false corroboration.

### 9.1 Narrative Laundering (Retrofitting Fabricated Images to Real Stories)
* Adversaries harvest real, independently verifiable accounts from public forums and photo-sharing platforms (such as Reddit or Flickr)—including actual flights, locations, timestamps, weather conditions, and genuine user experiences.
* The fabricated image—often produced using standard **VFX compositing and photobashing** techniques (blending real photographic plates, stock skies/environments, and synthetic elements)—is then crafted *after the fact* to match those real-world details.
* When AI systems or reviewers cross-check the surrounding narrative (the flight record, location, or third-party eyewitness post), the background facts verify as real. Automated models and casual reviewers then conflate **contextual story consistency** with **image authenticity**, failing to recognize that the image was built to fit an existing story rather than captured during the event.

### 9.2 Circular Authority & Strategic Non-Response ("The Photographer Said So")
* When technical anomalies are raised, promoters either redirect scrutiny back to the real-world background story or invoke the disputed uploader as an unquestioned authority (e.g., *"the photographer confirmed it is authentic, so there is no reason to disbelieve them"*).
* After seeding the claim, the purported photographer stops responding or refuses independent verification, closing the loop and preventing further audit.
* **Why AI falls for it:** Language models weight coherent testimony and asserted authority heavily. Treating the exact unverified party whose claim is under investigation as the ground-truth authority for their own evidence is **circular reasoning**—the claim is used to validate itself.

### 9.3 Circular PRNU Validation (Unverified Reference Sets)
* The same circular-reasoning fallacy is exploited in forensic reporting: PRNU (Photo-Response Non-Uniformity) correlation is run on a disputed image against a set of **other unknown or unverified images** asserted to be from the same camera, without an independent chain of custody establishing that those reference images are authentic physical captures.
* A positive PRNU match against an unauthenticated reference set from the same untrusted pipeline proves at most *shared processing or shared template/donor-fingerprint injection*—never genuine optical capture. Both AI systems and non-specialist users routinely misread a high PRNU correlation score as independent proof when the reference set itself has never been independently authenticated.

### 9.4 Consensus-Prior Inversion, Public Safety & Social Trust
* **Why Automated Systems Side With Well-Made Counterfeits:** Automated verification systems and AI models optimize for prevalence and conformity to common patterns—not empirical truth. Counterfeit `.CR2` files are specifically engineered to resemble the ordinary, trusted case, whereas forensic detection findings are rare and technical. When a reviewer ranks consensus plausibility above empirical measurement—treating a trusted container format as proof of authenticity while dismissing documented anomalies—the burden of proof is inverted (analogous to trusting counterfeit gold because real gold is common, while doubting the assayer who tests the metal).
* **Public Safety & Security Responsibility:** Minimizing, explaining away, or dismissing documented firmware and RAW-processing vulnerabilities when real hardware primitives, archived source code, and forensic evidence are on the table is a **violation of public safety and security responsibility**. In vulnerability research, established exploit paths are acknowledged and mitigated—never downplayed to preserve comfortable assumptions. Refusing to recognize demonstrated manipulation vectors grants manipulators cover to run elaborate visual and narrative deceptions at scale, directly harming the social trust system across journalism, legal evidence, scientific integrity, and public institutions.

| Deception Vector | What Is Cited as "Proof" | Why It Is Circular / Invalid | Required Independent Control |
| :--- | :--- | :--- | :--- |
| **Narrative Laundering** | Real flight logs, locations, or third-party posts (e.g., Reddit, Flickr) matching the image's scene. | Proves the background event occurred—not that the image was optically captured at that event. | Separate story corroboration from raw pixel/sensor physics verification. |
| **Circular Authority** | Statements from the disputed uploader/photographer followed by non-response. | Uses the unverified subject of the audit as the authority validating their own claim. | Treat uploader testimony as an unverified claim, never as evidentiary proof. |
| **Circular PRNU Testing** | PRNU match against other unverified images claimed to come from the same camera. | An unauthenticated reference set from the same untrusted source can share injected or cloned noise patterns. | Require reference frames with an independent, physically verified chain of custody (or direct hardware capture under audit control). |

> **See also [`COUNTER_FORENSICS_AND_DISINFORMATION.md`](COUNTER_FORENSICS_AND_DISINFORMATION.md)** for the full 5-category counter-forensics & coordinated disinformation taxonomy and mandatory 4-point hash-pinned audit checklist.
>
> **Verification Standard:** Contextual narrative consistency, self-attestation by a disputed source, and PRNU matching against unverified reference sets do not satisfy evidentiary authentication criteria and cannot override independent raw-file forensics.
