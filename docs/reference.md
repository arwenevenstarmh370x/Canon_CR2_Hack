# Canon_CR2_Hack — Documentation & Dataset Index

> Defensive security and digital media forensics repository by MediaTruth documenting proven on-camera execution primitives on Canon EOS 5D Mark II (DIGIC 4 / DryOS) and related DIGIC cameras, plus pixel-physics verification tools, archived Magic Lantern reference source, and known forged `.CR2` forensic samples.

## Web Documentation & Consolidated Reference
- [Web Portal](https://mediatruth.github.io/Canon_CR2_Hack/)
- [Consolidated Reference (`docs/reference.md`)](https://mediatruth.github.io/Canon_CR2_Hack/reference.md) ([repo copy](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/docs/reference.md))
- [Sitemap (`sitemap.xml`)](https://mediatruth.github.io/Canon_CR2_Hack/sitemap.xml)

## Core Documentation
- [Readme.md](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/Readme.md): Complete technical briefing covering all Canon EOS 5D Mark II firmware versions (1.0.6–2.1.2, including primary hacked firmware 1.1.0 through 2.1.2), `AUTOEXEC.BIN` execution (`0x00800000`), ARMv5TE CP15 I-Cache locking over `ROM0` (`0xFF810000`), `RAW_PHOTO_EDMAC` (`0xC0F04008`), `ObInteg` (`0xC0F0A000`), `JPCORE` (`0xC0E00000`), pixel-physics forensics, and Section 9 on VFX/photobashing composites, narrative laundering, circular authority, and self-referential PRNU loops.
- [Evidence.md](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/Evidence.md): Empirical verification anchors, ARM946E-S disassembly verification, container vs. pixel-physics parity, and cryptographic hashes of known forged `.CR2` samples.
- [capability_proof_matrix.md](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/capability_proof_matrix.md): Pipeline stage proof matrix mapping proven hardware capabilities to open-source Magic Lantern files.
- [COUNTER_FORENSICS_AND_DISINFORMATION.md](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/COUNTER_FORENSICS_AND_DISINFORMATION.md) ([Web Page](https://mediatruth.github.io/Canon_CR2_Hack/counter-forensics-disinformation.html)): Threat taxonomy of anti-forensic interference, data pollution, AI framing manipulation, circular refutations, and platform suppression, plus a 4-point hash-pinned audit checklist.
- [OBJECTIVE_FEEDBACK.md](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/OBJECTIVE_FEEDBACK.md) ([web](https://mediatruth.github.io/Canon_CR2_Hack/objective-feedback.html)): Objective Feedback & Technical Review Standard (`MT-STD-OF-001`) — findings scope (`F-01`–`F-05`), custody anchors, primary citations, and formal submission template.
- [WHAT_FABRICATORS_GOT_RIGHT.md](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/WHAT_FABRICATORS_GOT_RIGHT.md) ([web](https://mediatruth.github.io/Canon_CR2_Hack/what-fabricators-got-right.html)): Technical advisory (`MT-ADV-CA-001`) documenting nine surface layers sophisticated `.CR2` fabrications replicate, why self-referenced PRNU and automated forensic dashboards fail against adversarial iteration, and why surface conformity does not prove optical authenticity.
- [SECURITY.md](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/SECURITY.md): Security policy, MITRE CWE (`CWE-347`, `CWE-1326`, `CWE-353`), CVSS v3.1 (`5.3 Medium`), and coordinated disclosure standard.
- [CITATION.cff](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/CITATION.cff): Standard Citation File Format metadata (`v1.1.0`) for scholarly citation and Zenodo DOI archiving.
- [scope_non_weaponization_policy.md](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/scope_non_weaponization_policy.md): Scope boundary separating defensive forensic documentation from non-publication of turnkey forgery payloads.

## Reference Code & Forensic Tools
- [edmac_hook_reference.c](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/edmac_hook_reference.c): Non-weaponized architectural reference for `RAW_PHOTO_EDMAC` MMIO inspection and ARM946E-S CP15 D-Cache clean/drain before `JPCORE` read.
- [read_only_cr2_geometry_optical_black_inspector.py](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/read_only_cr2_geometry_optical_black_inspector.py): Read-only Python script inspecting `.CR2` active vs. Optical Black (`OB_left` / `OB_top`) sensor geometry and black-floor calibration.
- [Magic-Lantern-5DMII/](https://github.com/MediaTruth/Canon_CR2_Hack/tree/main/Magic-Lantern-5DMII) ([README](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/Magic-Lantern-5DMII/README.md)): Archived Magic Lantern `unified` branch source tree (`src/boot-hack.c`, `src/cache_hacks.h`, `src/edmac.c`, `src/raw.c`, `platform/5D2.212/consts.h`) and legacy `.FIR` utilities (`FIR_Tools_Legacy/`).

## Forensic Reference Samples & Hashes
- [Fake_CR2/](https://github.com/MediaTruth/Canon_CR2_Hack/tree/main/Fake_CR2) ([README](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/Fake_CR2/README.md)): 19 known forged Canon EOS 5D Mark II `.CR2` reference samples (`IMG_1827.CR2`–`IMG_1855.CR2`) and cryptographic hash ledgers (`Hashes_of_Known_CR2_Fakes.csv`, `Hashes_of_Known_CR2_Fakes.txt`).

## Related MediaTruth Research & Repositories
- [MediaTruth Research Portal](https://mediatruth.github.io/) ([Index](https://mediatruth.github.io/INDEX.md))
- [CR2-Editor](https://github.com/MediaTruth/CR2-Editor)
- [CR2_Editor-_Scripts](https://github.com/MediaTruth/CR2_Editor-_Scripts)
- [Noise-Generator](https://github.com/MediaTruth/Noise-Generator)
- [CR2-Files](https://github.com/MediaTruth/CR2-Files)
- [All MediaTruth Repositories](https://github.com/MediaTruth)

---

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

---

# What Fabricators Got Right — And Why Surface Conformity Does Not Prove Authenticity

| Field | Specification |
| :--- | :--- |
| **Document ID** | `MT-ADV-CA-001` |
| **Scope** | Analysis of `.CR2` structural, metadata, noise, PRNU, and visual layers replicated in sophisticated RAW fabrications |
| **Parent Advisory** | [`MT-ADV-CR2-001`](Readme.md) (`Canon_CR2_Hack`) |
| **Related Standards** | [`MT-ADV-CF-001`](COUNTER_FORENSICS_AND_DISINFORMATION.md) (Counter-Forensic Threat Model); [`MT-STD-OF-001`](OBJECTIVE_FEEDBACK.md) (Objective Review Standard) |

**Scope:** Technical reference documenting each surface layer sophisticated `.CR2` fabrications replicate, the standard workflows and tools that produce those results, the technical gaps that remain, and why passing surface checks does not establish authentic optical capture.

> **Core Rule:** Replicating the container, IFDs, Bayer mosaic, compositing seams, noise masking, surface EXIF, static defects, plausible backstories, and inter-file PRNU establishes only **disciplined packaging and anti-forensic preparation**—never that real light from the claimed scene passed through the camera lens.

---

## 1. Layers Replicated by Fabricators — Mechanisms, Tools & Remaining Gaps

| Layer That Passes Surface Checks | How & Why It Passes | Tools / Methods That Enable It | Why Passing Does Not Prove Authenticity (and Remaining Gaps) |
| :--- | :--- | :--- | :--- |
| **1. Valid `.CR2` Container, Lossless RAW Encoding & Native Tool Compatibility** | Packaging a prepared raw buffer through a physical camera (or a compliant TIFF/`.CR2` wrapper) using native lossless-JPEG RAW encoding produces valid headers that open cleanly in **Canon DPP**, **Adobe Lightroom / ACR**, **RawDigger**, **`dcraw`**, and **`LibRaw`**. | **Magic Lantern** (in-camera packaging on a real Canon body), **Laurent Clévy's (`lclevy`) `libcraw2` / `.CR2` specification**, lossless-JPEG / `.CR2` encoders. | Parser compatibility verifies container syntax, not physical scene capture—and does not resolve underlying raw bit-depth or dynamic-range anomalies. |
| **2. Image Fitted Cleanly Across All IFDs (Matching Previews & Thumbnails)** | Canon `.CR2` files embed multiple images (full-resolution JPEG preview, thumbnail, small RGB preview, and RAW data). Feeding the prepared buffer into the camera pipeline—or regenerating every preview from the same master—makes every IFD align visually with the RAW payload. | **Magic Lantern** (native in-camera preview generation), **Canon DPP / raw converters**, **ExifTool**. | Visual agreement between preview and RAW only confirms that the preview was rendered from the same manipulated pixel data. |
| **3. Full Native Sensor Resolution (High-Resolution Output)** | Exporting genuine full-resolution uncompressed **16-bit TIFF** plates directly via **Canon DPP** (or rendering 3D elements and upscaling/compositing source plates to exact native camera pixel dimensions) produces a full-resolution master matching the target camera's exact sensor dimensions. | **Canon DPP** (full-resolution 16-bit TIFF RAW export & sizing), **Photoshop**, **Blender** (native-resolution renders). | Matching native sensor pixel count only confirms the master canvas was exported or sized to the camera's dimensions—not that the scene was optically captured at that resolution. |
| **4. Full-Resolution Bayer CFA Mosaic & No Composite Seam Marks** | Building and blending the composite globally in an image editor, exporting to an **uncompressed format (such as TIFF)** so no final blocky JPEG grid is baked in, and **reverse-Bayerizing** onto the camera's `2 × 2` color-filter layout eliminates obvious cutout halos, rectangular splice edges, clone stamps, and aligned JPEG grids before lossless `.CR2` encoding. | **Photoshop** (compositing, global tone/color blending, uncompressed **TIFF** export), **Python / NumPy / C reverse-Bayerization scripts**, **LibRaw / dcraw**. | A valid mosaic inside a 14-bit `.CR2` container confirms layout, not optical exposure. **Remaining anomalies:** upper-bit-depth / dynamic-range behavior and subtle color-channel (**Red/Green/Blue**) anomalies remain present. |
| **5. Luminosity-Correlated Noise Added to Mask Processing Traces** | Adding a full-frame, brightness-proportional noise layer on top of the reverse-Bayerized composite hides faint compositing, grading, and resampling traces while matching tested brightness-to-variance curves. | **Photoshop** (luminosity masks, `Blend If`, `Multiply` donor-grain layers), **calibrated Poisson–Gaussian raw sensor noise modeling & synthesis / camera noise approximators** (Foi et al., 2008; SNIC-like tooling), custom raw-noise scripts, or optical re-capture. | Statistical similarity on tested noise properties rules out crude uniform noise—not calibrated noise synthesis or re-capture—and does not erase underlying color-channel, dynamic-range, or Optical Black anomalies. |
| **6. Standard EXIF, Populated MakerNote Blocks & Zero Editor Strings** | Letting the camera write native metadata during in-camera packaging—or cloning and scrubbing genuine donor headers—produces standard EXIF and populated MakerNote blocks with zero `"Adobe"`, `"Photoshop"`, `"Lightroom"`, or `"ExifTool"` strings. | **Magic Lantern** (native in-camera metadata writing), **ExifTool** (cloning and stripping metadata). | Metadata is unauthenticated binary data; absence of an editor string only indicates a non-tagging workflow was used. **Remaining anomalies:** internal metadata inconsistencies remain present beneath clean surface EXIF. |
| **7. Hot Pixels & Sensor Dust Spots** | Fixed sensor defects (hot pixels) and dust spots sit at fixed `(x, y)` coordinates on a donor camera body. Hot-pixel maps can be extracted from donor dark frames, and sensor dust `(x, y, size)` coordinates are documented in Canon's Dust Delete Data structure and can be imported onto any composite before packaging. | **Donor dark/flat frames**, **Photoshop / Python overlays**, **Laurent Clévy (`lclevy` / `libcraw2`)** Canon `.CR2` Dust Delete Data documentation, **ExifTool**. | Static donor hot pixels and dust coordinates are importable overlays—not proof of live scene capture. |
| **8. Plausible Filenames, Timestamps & Matching Backstories** | Filenames (`IMG_XXXX.CR2`) and camera clocks are freely configurable. Accompanying dates, locations, weather, or eyewitness narratives can be paired from real-world events with fabricated imagery. | Standard camera/OS clock & file naming controls, public event/weather sourcing. | Narrative plausibility, timestamps, and file naming are decoupled from physical camera capture (and sequence/session gaps can still contradict claimed continuous shooting). |
| **9. Realistic Cloud Rendering & Photobashed Visual Blending** | Using **Blender** (volumetric cloud rendering from any arbitrary shape or outline) and **Photoshop** (turning sculpted/rendered clouds into layered cloud overlays placed on top of photobashed sky and landscape plates—a standard workflow that many photobashing and cloud-making artists routinely use to recreate clouds and scenery for VFX, movies, concept art, and matte painting), virtually any outline can be rendered into visually convincing clouds with seamless atmospheric blending. | **Blender** (shape/outline-to-volumetric cloud rendering), **Photoshop** (cloud layers, photobashing, global color grading & atmospheric haze blending). | Convincing individual clouds do not prove a real 3D physical scene—and the images fail on scene physics and parallax. **Supporting visual / scene-geometry anomalies (unverified-distance kinematic estimates, separate from primary technical findings):** across `IMG_1837`–`IMG_1841` (`174.17 s`), Mount Fuji turns **`18.8°`** (`±1°`, vs. `14.2°` at `850 km/h` cruise), which at the fitted coastline range (`166 → 154 km`) requires **`~1,110–1,140 km/h`** (`1,108–1,137 km/h`) groundspeed; background cloud parallax behind Fuji requires **`~3,000–3,350 km/h`** (`2,984–3,354 km/h`) if `20–30 km` behind Fuji, or **`~1,190–1,350 km/h`** (`1,185–1,348 km/h`) at blue-light haze midpoint distances (`59–79 km`), alongside visual concerns over surrounding base-mound alignment between `IMG_1840` and `IMG_1841`. *(Because true flight telemetry and cloud distances are unverified, scene kinematics are cited only as supporting visual anomalies rather than standalone proof.)* |

> **Optical Black Status (Did Not Pass):** Even where basic masked margins and nominal black-level pedestals appear present on a cursory check, **Optical Black was not replicated correctly**—masked Optical Black border consistency fails verification. Optical Black is excluded from the passed layers above.

---

## 2. Why PRNU Correlation Is Not Proof of Authenticity

- **Self-referenced PRNU creates a closed circular loop:** Extracting a fixed-pattern template from the questioned images themselves and measuring how strongly those same images match it proves only **internal consistency across the questioned set**. Without verified, independently captured authentic photos from physical custody of that exact camera body, there is **no proof** the pattern matches a genuine camera.
- **Pseudo-noise or a copied fixed pattern passes inter-file PRNU checks across diverse imagery:** Multiplying one consistent fixed-pattern map uniformly across a batch of different composites causes every file in the set to inter-correlate cleanly with every other file—regardless of how different the scenes, lighting, or focal lengths look—because the exact same 2D pattern was applied to all of them.
- **Why copied PRNU cannot be cleared without independent physical-custody controls:** Published forensic research (**Goljan, Fridrich & Chen**) documents how copied-PRNU attacks work and shows that reliably separating a copied fingerprint from genuine sensor capture requires an independent physical-custody archive of flat fields and authentic photos from the exact same body, with detection accuracy falling as more donor frames are averaged into the copied map.
- **Evidentiary boundary:** Passing an inter-file PRNU check shows only that a shared template or calibrated pseudo-PRNU layer was applied consistently across the questioned set—**not** that the files pass a real-camera authenticity test.

---

## 3. Published Technical Precedents Behind These Techniques

Each stage above is backed by publicly documented research or tooling:

| Component | Public Source | What It Shows |
| :--- | :--- | :--- |
| **In-camera memory-swap injection** | *Camera Obscura* (2021) | Built on Magic Lantern, researchers swapped the image held in camera memory so the camera outputs files carrying native metadata and previews. *(Abstract covers JPEG features rather than raw `.CR2` output or PRNU; demonstrates in-camera injection is real without itself proving how noise layers in any specific `.CR2` set were made.)* |
| **Canon `.CR2` & Dust Delete Data spec** | Laurent Clévy (`lclevy`, `libcraw2`) | Publicly documents Canon `.CR2` container layout, IFD/raw slicing, and embedded Dust Delete Data `(x, y, size)` sensor-dust coordinates. |
| **Canon 5D Mark II firmware access** | Magic Lantern (Trammell Hudson, 2009) | Open reverse-engineering of Canon's firmware began specifically on the Canon EOS 5D Mark II. |
| **Off-camera firmware emulation** | Magic Lantern QEMU guide | Shows Canon firmware components can be studied and partially emulated off-camera. |
| **Calibrated Poisson–Gaussian raw sensor noise modeling & synthesis** | Foi, Trimeche, Katkovnik & Egiazarian (*IEEE TIP*, 2008); modern camera noise approximators (SNIC-like tooling, 2025) | Establishes practical Poisson–Gaussian shot-plus-readout raw sensor noise modeling (public since 2008, directly implementable in Python/NumPy, MATLAB, or C with donor dark frames); later SNIC-like camera noise approximators formalize the same calibration-plus-dark-frame pipeline. |
| **Copied PRNU attacks & detection** | Goljan, Fridrich & Chen (Binghamton Univ.) | Documents how copied-PRNU attacks work and the strict reference requirements needed to detect them. |

---

## 4. Why Passed Checks Cannot Outvote Broken Invariants — And Disclosure Policy

Authentication is **asymmetric**:
- **Authentic capture** requires every physical, sensor, exposure, and internal hardware invariant to hold simultaneously.
- **Non-authenticity** is proven when independent physical or hardware invariants break—regardless of how cleanly the container, previews, Bayer grid, noise masking, surface EXIF, dust/hot pixels, backstories, or inter-file PRNU were prepared.

Passing every surface layer in Section 1 does not resolve clear non-passing areas—such as **Optical Black border inconsistencies**, **color-channel (Red/Green/Blue) and upper-bit-depth / dynamic-range anomalies**, **internal metadata inconsistencies**, and **supporting visual / scene-kinematic anomalies** (`~1,110–1,140 km/h` for Fuji's `18.8°` turn; `~3,000–3,350 km/h` background cloud parallax if `20–30 km` behind Fuji, or `~1,190–1,350 km/h` at blue-light haze distances `59–79 km`, subject to unverified flight/cloud distances)—and does not address the primary forensic findings.

### Why Automated Forensic Tools Alone Fail Against Adversarial Iteration

Standard off-the-shelf forensic tools suffer from a structural disadvantage: **adversaries run their own output through the same public detectors** (EXIF validators, ELA, JPEG block-grid scans, copy-move checks, PRNU scripts, and basic noise curves) and iterate until every automated dashboard passes. Because those tools inspect narrow local statistics in isolation, they routinely miss macro-level visual, lighting, parallax, and scene-continuity contradictions that human eyes catch immediately—which is why disciplined human visual inspection and non-standard cross-invariant hardware verification are both required, and why disclosing exact detection markers publicly hands adversaries a checklist to patch.

> **Primary Forensic Findings (Restricted Disclosure):** Primary technical findings—including full byte-level evidence, reproducible verification scripts, and unmodified hardware-control comparisons—are intentionally withheld from public release to prevent anti-forensic patching. **Full primary findings are available upon verified journalist or law enforcement request.**

---

# Objective Feedback & Technical Review Standard

| Field | Specification |
| :--- | :--- |
| **Document ID** | `MT-STD-OF-001` |
| **Purpose** | Define objective, reproducible submission criteria for peer review, technical errata, or formal refutation of findings in `Canon_CR2_Hack` (`MT-ADV-CR2-001`) |
| **Open-Review Policy** | Substantive, verifiable technical feedback is welcomed and logged transparently when it meets the evidentiary standards below. |
| **Standing Rule** | Without objective, specific, and reproducible technical refutation, documented findings stand as published. |

---

## 1. Documented Findings Scope (`F-01` – `F-05`)

Any technical review or challenge must identify which specific finding below is contested:

| Finding ID | Documented Finding | Archived Reference & Custody Anchor | Primary Citations |
| :--- | :--- | :--- | :--- |
| **F-01** | **Unsigned Cold-Boot Execution (`AUTOEXEC.BIN`)** | [`Magic-Lantern-5DMII/`](Magic-Lantern-5DMII/) (`1,911` archived files, all official Canon EOS 5D Mark II firmware versions `1.0.6`–`2.1.2`, including primary hacked firmware `1.1.0` through `2.1.2`) | Upstream Magic Lantern project (Trammell Hudson / Magic Lantern developers; URLs archived in [`Magic-Lantern-5DMII/README.md`](Magic-Lantern-5DMII/README.md)) |
| **F-02** | **Runtime Hooking Without Flash Modification** | [`Magic-Lantern-5DMII/`](Magic-Lantern-5DMII/) (`unified` source baseline) | Upstream Magic Lantern `unified` branch |
| **F-03** | **Raw Buffer Access Prior to Native `.CR2` Encoding** | [`Magic-Lantern-5DMII/`](Magic-Lantern-5DMII/); [`edmac_hook_reference.c`](edmac_hook_reference.c); [`.github/workflows/build.yml`](.github/workflows/build.yml) | CI-verified reference build ([`Evidence.md`](Evidence.md)); Magic Lantern `unified` branch |
| **F-04** | **Archived Forged `.CR2` Dataset & Immutable External Chain of Custody** | [`Fake_CR2/`](Fake_CR2/) (`19` `.CR2` files, [`Fake_CR2/SHA256SUMS`](Fake_CR2/SHA256SUMS)); source archive `RAWS aerial skies japan.zip` (`438,296,984` bytes, `2023-12-08T13:17:48Z`, SHA-256 `988128c8c4546506bfa618035c20afa3863042d3ae6034cf3c9e58a95eacb179`) | [`Evidence.md`](Evidence.md#5-cryptographic-hashes-of-known-fake-cr2-files); multi-domain convergence ([`MT-ADV-CR2-001`](Readme.md#findings-to-conclusion-map-hierarchical-order-of-evidentiary-weight)); supporting public studies ([Multi-Domain Analysis](https://medium.com/@Fastlane90/forensic-analysis-multiple-scientific-proofs-of-insertion-fraud-in-jonas-images-ae7d6a068173), [cr2-fraud](https://mediatruth.github.io/cr2-fraud/), [synthetic-deadzone-proof](https://mediatruth.github.io/articles/synthetic-deadzone-proof.html)) |
| **F-05** | **Absence of Hardware Chain of Custody & Counter-Forensic Threat Model** | [`Readme.md`](Readme.md); [`COUNTER_FORENSICS_AND_DISINFORMATION.md`](COUNTER_FORENSICS_AND_DISINFORMATION.md); [`scope_non_weaponization_policy.md`](scope_non_weaponization_policy.md) | [`MT-ADV-CR2-001`](Readme.md); [`MT-ADV-CF-001`](COUNTER_FORENSICS_AND_DISINFORMATION.md) |

---

## 2. Requirements for Qualifying Objective Feedback

To contest, refine, or request revision of any finding (`F-01`–`F-05`), the submitting party must supply **all six** elements below:

1. **Exact Finding Contested:** Name the specific Finding ID (`F-01`–`F-05`) and exact target scope (repository file or exact `.CR2` filename paired with its **SHA-256 digest** from [`Fake_CR2/SHA256SUMS`](Fake_CR2/SHA256SUMS)).
2. **Authenticating Authority:**
   * **Hardware & firmware claims (`F-01`–`F-03`, `F-05`):** Formal technical authentication from **Canon Inc. engineering / product security**, or an independently reproducible demonstration on stock Canon EOS 5D Mark II hardware by a credentialed embedded-security or imaging laboratory—explicitly specifying *which* documented finding is invalid and why.
   * **Archived `.CR2` sample claims (`F-04`):** Accredited digital forensics laboratory, peer-reviewed imaging-forensics researcher, or institutional auditor testing the exact SHA-256-matched files against an independently authenticated stock Canon EOS 5D Mark II baseline.
3. **How the Proof Was Found (Reproducible Method):** Complete deterministic reproduction steps, including exact software tools and version numbers, exact commands, unmodified raw outputs, and verifiable provenance of any stock-camera control set.
4. **Exact Technical Values:** Concrete technical values supplied by the reviewer to prove the claimed discrepancy—including any relevant firmware version, hardware specification, register/address reference, software output, or numerical raw-file measurements.
5. **Primary Citations:** Verifiable primary sources (official Canon documentation, upstream firmware/source commits, peer-reviewed literature, or reproducible laboratory datasets). Circular social-media links and automated chatbot summaries do not qualify.
6. **Compliance with Verification Protocol (`VP-01`–`VP-04`):** Confirmed SHA-256 parity with `Fake_CR2/SHA256SUMS`, independent physical custody of any baseline control set, and separation of raw measurements from external narratives ([`COUNTER_FORENSICS_AND_DISINFORMATION.md`](COUNTER_FORENSICS_AND_DISINFORMATION.md)).

---

## 3. Objective Feedback Submission Template

| Field | Required Entry (Supplied by Reviewer) |
| :--- | :--- |
| **Finding ID Contested** | `F-01` / `F-02` / `F-03` / `F-04` / `F-05` |
| **Authenticating Authority** | Canon Inc. engineering / Accredited forensic laboratory / Credentialed researcher |
| **Target File & Exact SHA-256** | Exact filename + SHA-256 matching `Fake_CR2/SHA256SUMS` (or exact repo file + commit SHA) |
| **Software & Version Numbers** | Exact tools and version numbers used to obtain the proof |
| **How the Proof Was Found** | Deterministic steps, commands, and control-set custody |
| **Exact Technical Values** | Specific measured values, firmware/hardware specifications, or technical references proving the discrepancy |
| **Primary Citations** | Official manufacturer documentation, upstream source references, or peer-reviewed publications |

---

## 4. Non-Qualifying Feedback & Resolution Policy

The following do **not** constitute objective technical refutation and will not alter published findings:
* General skepticism or unsupported claims that documented capabilities are "theoretical" without addressing the archived source code (`1,911` files) and CI-verified build.
* Prompt-framed automated chatbot summaries or unsigned commentary executed without primary raw-file verification.
* Analyses performed on files whose SHA-256 digests do not match [`Fake_CR2/SHA256SUMS`](Fake_CR2/SHA256SUMS), or comparisons against unverified/source-supplied control sets.
* Demands for public disclosure of operational payloads or restricted detection harnesses ([`scope_non_weaponization_policy.md`](scope_non_weaponization_policy.md)).

All qualifying objective submissions that establish a verifiable technical error or provide formal Canon Inc. engineering authentication against a specific claim will be independently verified, logged with exact attribution and root cause, and reflected in a versioned update to `MT-ADV-CR2-001`.

---

# Technical Advisory: Counter-Forensic & Disinformation Threat Model

| Field | Specification |
| :--- | :--- |
| **Document ID** | `MT-ADV-CF-001` |
| **Scope** | Adversarial counter-forensics and information-space interference targeting RAW image authentication |
| **Target Artifact Class** | Canon `.CR2` RAW containers and associated verification datasets |
| **Hash-Pinned Reference** | [`Fake_CR2/SHA256SUMS`](Fake_CR2/SHA256SUMS) (`19` samples; archive `RAWS aerial skies japan.zip`, `438,296,984` bytes, SHA-256 `988128c8c4546506bfa618035c20afa3863042d3ae6034cf3c9e58a95eacb179`) |

## 1. Threat Classification Matrix (`CF-01` – `CF-05`)

Adversarial efforts to defend forged RAW imagery typically combine file-level anti-forensics with coordinated information-space interference. Five operational categories are cataloged below:

| ID | Category | Operational Techniques | Verification Control |
| :--- | :--- | :--- | :--- |
| **CF-01** | **Automated Framing & Retrieval Bias** | Pre-loading automated tools with skeptical premises prior to file inspection; presenting unverified generated summaries as expert forensic reviews; flooding search indexes with repetitive counter-narratives; asserting untested benign explanations as fact. | Weight only reproducible measurements executed on hash-verified primary binaries; exclude ungrounded generated commentary from evidentiary review. |
| **CF-02** | **Technical Anti-Forensics & Marker Poisoning** | Monitoring public forensic write-ups to patch artifacts out of subsequent fabrications; re-saving or stripping containers to erase traces; injecting known anomaly patterns into genuine photographs to degrade indicator specificity. | Maintain active detection harnesses and internal offsets under controlled access; anchor all assessments to immutable archive hashes (`Fake_CR2/SHA256SUMS`). |
| **CF-03** | **Dataset & Control-Set Contamination** | Uploading fabricated files labeled as genuine captures into public corpora; circulating altered copies under identical filenames (`IMG_XXXX.CR2`) to obscure canonical provenance. | Require independent physical camera custody for control sets; bind all sample references to cryptographic SHA-256 digests rather than filenames. |
| **CF-04** | **Circular & Adversarial Refutation** | Publishing counter-analyses executed on substituted files or modified parameters; cross-citing coordinated posts to simulate consensus; attacking peripheral details while omitting primary measurements; portraying non-disclosure of restricted harnesses as lack of evidence. | Audit claimed refutations for exact SHA-256 parity with `Fake_CR2/SHA256SUMS` and direct evaluation of primary architectural and empirical claims. |
| **CF-05** | **Platform & Procedural Suppression** | Applying stigma labels ("UFO", "conspiracy") to technical forensics; coordinated downvoting, mass reporting, and moderation campaigns; sock-puppet consensus; context-stripped screenshots; abusive copyright or policy takedowns. | Isolate physical and cryptographic verification from social-platform engagement metrics, moderation status, and reputational labels. |

## 2. Independent Verification Protocol (`VP-01` – `VP-04`)

| Step | Verification Requirement | Reference Anchor |
| :--- | :--- | :--- |
| **VP-01** | Confirm exact cryptographic identity of any sample under examination. | [`Fake_CR2/SHA256SUMS`](Fake_CR2/SHA256SUMS); `RAWS aerial skies japan.zip` (`438,296,984` bytes, `2023-12-08T13:17:48Z`) |
| **VP-02** | Validate any camera baseline or PRNU reference set through independent physical custody. | Exclude unauthenticated public uploads or source-supplied reference sets. |
| **VP-03** | Evaluate raw sensor and container measurements independently of external narratives or automated summaries. | [`Evidence.md`](Evidence.md), [`read_only_cr2_geometry_optical_black_inspector.py`](read_only_cr2_geometry_optical_black_inspector.py) |
| **VP-04** | Treat withheld detection internals as anti-evasion security controls; engage controlled verification where institutional audit is required. | [`scope_non_weaponization_policy.md`](scope_non_weaponization_policy.md) |

## 3. Standing of Findings & Formal Revision Criteria

Documented architectural vulnerabilities and archived forensic findings in this repository stand as published unless formally invalidated by objective, specific, and independently reproducible technical evidence:

1. **Manufacturer Authentication (Hardware & Firmware Claims):** Revising or invalidating the documented DIGIC 4 / DryOS hardware pipeline findings requires formal technical authentication from **Canon Inc. engineering** (or an independently reproducible hardware demonstration on stock Canon EOS 5D Mark II silicon) specifying *precisely which* documented register, execution primitive, or architectural claim is invalid and demonstrating the hardware boundary that prevents it.
2. **Hash-Pinned Forensic Refutation (Archived Samples):** Contesting findings on archived `.CR2` samples requires reproducible laboratory measurements performed strictly on the exact SHA-256-matched binaries in [`Fake_CR2/SHA256SUMS`](Fake_CR2/SHA256SUMS), specifying which individual finding is contested against independently authenticated stock-camera baselines.
3. **Non-Qualifying Objections:** General skepticism, unsigned commentary, prompt-framed automated summaries, social-platform consensus, or tests run on substituted/unverified files do not satisfy technical refutation criteria. Without objective, specific refutation, the findings stand.

---

# Security Policy & Coordinated Disclosure (`MT-ADV-CR2-001`)

## Scope & Classification
This repository documents a hardware and firmware chain-of-custody vulnerability class affecting Canon EOS 5D Mark II (DIGIC 4 / DryOS, all official firmware versions `1.0.6`–`2.1.2`, including primary hacked firmware `1.1.0` through `2.1.2`) and related DIGIC pipelines:

- **MITRE CWE:** [`CWE-347`](https://cwe.mitre.org/data/definitions/347.html) (Improper Verification of Cryptographic Signature), [`CWE-1326`](https://cwe.mitre.org/data/definitions/1326.html) (Missing Immutable Root of Trust in Hardware), [`CWE-353`](https://cwe.mitre.org/data/definitions/353.html) (Missing Support for Integrity Check)
- **CVSS v3.1 Base Vector:** `CVSS:3.1/AV:P/AC:L/PR:N/UI:N/S:C/C:N/I:H/A:N` (**5.3 Medium**)
- **Primary Advisory:** [`Readme.md`](Readme.md) (`MT-ADV-CR2-001`)
- **Review Standard:** [`OBJECTIVE_FEEDBACK.md`](OBJECTIVE_FEEDBACK.md) (`MT-STD-OF-001`)

## Responsible Disclosure & Non-Weaponization
- Operational `AUTOEXEC.BIN` forgery binaries, active forensic detection signatures, internal offsets, and per-file forensic dossiers are withheld from public release ([`scope_non_weaponization_policy.md`](scope_non_weaponization_policy.md)).
- Publicly archived artifacts are limited to historical upstream open-source code (`Magic-Lantern-5DMII/`), a non-weaponized ARM946E-S reference build (`edmac_hook_reference.c`), read-only inspection utilities, and immutable SHA-256 chain-of-custody records (`Fake_CR2/SHA256SUMS`).

## Vendor Authentication, Peer Review & Controlled Verification
- **Manufacturer Authentication (Canon Inc. PSIRT / Engineering):** Formal engineering statements contesting any specific documented finding (`F-01`–`F-05`) are reviewed and logged transparently under [`OBJECTIVE_FEEDBACK.md`](OBJECTIVE_FEEDBACK.md).
- **Independent Forensic Laboratories, Journalists & Institutional Auditors:** Controlled verification requests and qualifying objective feedback submissions must conform to the criteria in [`OBJECTIVE_FEEDBACK.md`](OBJECTIVE_FEEDBACK.md) and [`COUNTER_FORENSICS_AND_DISINFORMATION.md`](COUNTER_FORENSICS_AND_DISINFORMATION.md).

---

# Capability Proof Matrix: Canon EOS 5D Mark II (DIGIC 4 / All Firmware Versions 1.0.6–2.1.2, Including Primary Hacked 1.1.0 & 2.1.2), Canon EOS 5D Mark III & Related DIGIC Cameras

This matrix separates **proven hardware capabilities** (working in open-source code on real Canon EOS 5D Mark II, III hardware since 2009 from **payload packaging** (which requires no new vulnerability).

| Pipeline Stage | Hardware Status | Public Open-Source Reference | Gap to External `.CR2` Injection |
| :--- | :--- | :--- | :--- |
| **1. Unsigned Code Execution (`AUTOEXEC.BIN`)** | **Proven on Hardware (2009–present)** | Trammell Hudson (`.fir` decryption / `fir_tool.py`); Magic Lantern `src/boot-hack.c` | None. Executes arbitrary ARMv5TE code at `0x00800000` on every cold boot. |
| **2. Read-Only ROM Hooking (CP15 I-Cache Locking)** | **Proven on Hardware (2009–present)** | Magic Lantern `src/cache_hacks.h` / `platform/5D2.212/consts.h` (`ROM0` at `0xFF810000`) | None. Redirects DryOS task execution to volatile SDRAM with zero Flash ROM edits. |
| **3. Raw SDRAM Buffer Access (`EDMAC`)** | **Proven on Hardware (2013–present)** | Magic Lantern `src/edmac.c`, `src/raw.c` (`RAW_PHOTO_EDMAC` at `0xC0F04008`) | None. Magic Lantern already reads and modifies raw buffers in SDRAM (Dual ISO, RAW video, Silent Pictures) before encoding. |
| **4. External Buffer Overwrite & `JPCORE` Packaging** | **Proven Primitive (No Public Turnkey App)** | DIGIC 4 hardware pipeline: `ObInteg` (`0xC0F0A000`) → `JPCORE` (`0xC0E00000`) | Private payload only: task-level sync + exact 14-bit bit-packed `FAKE_RAW.BIN` write + CP15 D-Cache drain. **No new exploit required.** |

## Empirical Forged `.CR2` Artifacts & Companion Validation

Omitting a push-button on-camera `AUTOEXEC.BIN` forgery binary does **not** mean `.CR2` forgery is unverified or purely theoretical:

| Verification Artifact | Location | What It Independently Demonstrates |
| :--- | :--- | :--- |
| **Complete Magic Lantern Source Tree (1,911 Files)** | [`Magic-Lantern-5DMII/`](Magic-Lantern-5DMII/) (`unified` branch + `FIR_Tools_Legacy/`) | Complete, inspectable C/ARM assembly source code for every on-camera execution primitive (`boot-hack.c`, `cache_hacks.h`, `edmac.c`, `raw.c`, `dual_iso.c`, `platform/5D2.212/consts.h`, `dissect_fw.c`, `decrypt-block.c`) archived directly in this repository. |
| **19 Archived Forged `.CR2` Samples** | [`Fake_CR2/`](Fake_CR2/) (`IMG_1827.CR2`–`IMG_1855.CR2`) + [`Evidence.md`](Evidence.md) hashes | Actual full-resolution forged Canon EOS 5D Mark II `.CR2` files available for direct download and independent verification via `ExifTool`, `RawDigger`, `dcraw`, and [`read_only_cr2_geometry_optical_black_inspector.py`](read_only_cr2_geometry_optical_black_inspector.py). |
| **Separate Off-Camera Container Research** | [`MediaTruth/CR2-Editor`](https://github.com/MediaTruth/CR2-Editor) | Distinct off-camera `.CR2` container workflow documented separately; per-file creation mechanisms for the 19 archived `Fake_CR2/` samples are not publicly attributed. |
| **Multi-Domain Non-Authenticity & Supporting Case Studies** | [`Readme.md`](Readme.md#findings-to-conclusion-map-hierarchical-order-of-evidentiary-weight), [Multi-Domain Analysis (Medium)](https://medium.com/@Fastlane90/forensic-analysis-multiple-scientific-proofs-of-insertion-fraud-in-jonas-images-ae7d6a068173), [`cr2-fraud`](https://mediatruth.github.io/cr2-fraud/), [`synthetic-deadzone-proof`](https://mediatruth.github.io/articles/synthetic-deadzone-proof.html) | Converging anomalies across raw sensor data, 14-bit histograms (incl. bright `EV ~15` large dead zones as secondary context), RGB channels, Optical Black, internal EXIF/metadata, and scene physics; primary byte-level dossiers reserved for vetted audit. |
| **Out-of-Camera `.CR2` Creation (Working Proofs)** | [`CR2Editor.web.app`](https://cr2editor.web.app) ([`MediaTruth/CR2-Editor`](https://github.com/MediaTruth/CR2-Editor)) & **Magic Lantern QEMU Emulator** ([`contrib/qemu/`](Magic-Lantern-5DMII/contrib/qemu/), [upstream](https://foss.heptapod.net/magic-lantern/magic-lantern/-/tree/branch/qemu/contrib/qemu)) | Live working off-camera `.CR2` payload editor and Canon DIGIC/DryOS firmware emulator—kept strictly separate from on-camera hardware primitives. |

---

# Scope & Non-Weaponization Policy

This repository is a **defensive security and media-forensics briefing**.

## What This Repository Establishes
* The Canon EOS 5D Mark II (DIGIC 4) has **no cryptographic hardware boundary** between its CMOS sensor LVDS interface (`0xC0400000`), physical SDRAM, and the `JPCORE` lossless JPEG encoder (`0xC0E00000`).
* Every execution primitive required to intercept and overwrite the raw SDRAM buffer prior to `.CR2` packaging has been **proven and operational in open-source software on real hardware since 2009–2013**.

## Intentional Non-Goal
* This repository **intentionally omits** a turnkey `AUTOEXEC.BIN` injector or automated `.CR2` forgery script.
* In security engineering, omitting a weaponized push-button tool is a **responsible publication boundary**—not evidence that the hardware capability is speculative or "theoretical."

## What *Is* Included for Independent Forensic Verification
* **Complete Magic Lantern 5D Mark II Source Code (1,911 Files):** The entire Magic Lantern `unified` source tree and `FIR_Tools_Legacy/` firmware utilities are archived directly in [`Magic-Lantern-5DMII/`](Magic-Lantern-5DMII/) for independent code review.
* **19 Completed Forged `.CR2` Samples:** Full-resolution forged Canon EOS 5D Mark II `.CR2` files (`IMG_1827.CR2`–`IMG_1855.CR2`) are archived directly in [`Fake_CR2/`](Fake_CR2/) together with multi-algorithm cryptographic hashes in [`Evidence.md`](Evidence.md) and [`Fake_CR2/Hashes_of_Known_CR2_Fakes.csv`](Fake_CR2/Hashes_of_Known_CR2_Fakes.csv) so any reviewer can verify them independently.
* **Multi-Domain Convergence, Working Off-Camera Proofs & Supporting Studies:** Non-authenticity of the archived `.CR2` samples is established by converging anomalies across raw sensor data, 14-bit histograms, RGB channels, Optical Black, internal EXIF/metadata, and scene physics ([`Readme.md`](Readme.md#findings-to-conclusion-map-hierarchical-order-of-evidentiary-weight)); full byte-level harnesses remain restricted to prevent adversarial patching. Supporting public case studies—including [Multi-Domain Insertion Analysis (Medium)](https://medium.com/@Fastlane90/forensic-analysis-multiple-scientific-proofs-of-insertion-fraud-in-jonas-images-ae7d6a068173), [`mediatruth.github.io/cr2-fraud/`](https://mediatruth.github.io/cr2-fraud/), and [`mediatruth.github.io/articles/synthetic-deadzone-proof.html`](https://mediatruth.github.io/articles/synthetic-deadzone-proof.html) (secondary supporting indicator under bright `EV ~15` CMOS physics)—provide public context rather than the sole evidentiary basis. Separate out-of-camera `.CR2` creation is demonstrated via [`CR2Editor.web.app`](https://cr2editor.web.app) ([`MediaTruth/CR2-Editor`](https://github.com/MediaTruth/CR2-Editor)) and the Magic Lantern QEMU emulator ([`contrib/qemu/`](Magic-Lantern-5DMII/contrib/qemu/), [upstream](https://foss.heptapod.net/magic-lantern/magic-lantern/-/tree/branch/qemu/contrib/qemu)). Zero persistent camera-body modifications after removing the CF card and zero plaintext editor/ASCII strings—which is why naive string and EXIF checks fail and independent deep-level forensic verification is required.
* **Read-Only Verification Script:** [`read_only_cr2_geometry_optical_black_inspector.py`](read_only_cr2_geometry_optical_black_inspector.py) enables direct inspection of active vs. Optical Black (`OB_left` / `OB_top`) geometry on any `.CR2` file.

---

# Empirical Evidence & Verification Anchors (Canon EOS 5D Mark II)

| Field | Specification |
| :--- | :--- |
| **Document ID** | `MT-EVD-CR2-001` |
| **Scope** | Source-code anchors, ARM946E-S disassembly verification, external archive chain-of-custody lock, and immutable multi-algorithm hashes (`19` `.CR2` files) |
| **Evidentiary Context** | Unchallenged forged `.CR2` files compromise criminal alibis (e.g., violent-crime/assault defense or framing), civic/political integrity, harassment/defamation protection, and public-safety/regulatory records; independent forensic verification is required whenever RAW authenticity is contested. |
| **Revision Standard** | Documented findings stand unless formally invalidated by **Canon Inc. engineering** (identifying the specific invalid architectural claim) or by reproducible laboratory measurements on the exact SHA-256-matched binaries in `Fake_CR2/SHA256SUMS`. |

## 1. Upstream Magic Lantern Source Anchors (2009–2013)

Every primitive required for post-sensor SDRAM interception already exists in public Magic Lantern code across all Canon EOS 5D Mark II firmware versions (`1.0.6`–`2.1.2`, including primary hacked firmware `1.1.0` through final `2.1.2` / `5D2.212`, `ROM0` base `0xFF810000`):

| Pipeline Primitive | Upstream Source File | Demonstrated Capability on Real Hardware | 
| ----- | ----- | ----- | 
| **Cold-boot unsigned execution** | `Magic-Lantern-5DMII/src/boot-hack.c` (`RELOCADDR`, `RESTARTSTART`, `ml_reserved_mem`, line 815) | Loads and relocates `AUTOEXEC.BIN` from CF root into reserved SDRAM (`0x00800000`) via `FROMUTIL` (`0xFFFF0000`) and NVRAM `BOOTDISK` flag | 
| **ROM0 I-Cache locking hooks** | `Magic-Lantern-5DMII/src/cache_hacks.h` (`icache_lock()`, `dcache_lock()`, `dcache_unlock()`, lines 314–459) | Locks patched ARMv5TE branch lines in CP15 I-Cache over read-only Flash ROM (`0xFF810000`) | 
| **Raw EDMAC register access** | `src/edmac.c` | Reads/writes DIGIC 4 EDMAC channel registers (`0xC0F04000`–`0xC0F04F00`, including `RAW_PHOTO_EDMAC` at `0xC0F04008`) | 
| **Direct raw buffer modification** | `src/raw.c` & `modules/dual_iso/dual_iso.c` | Modifies 14-bit raw sensor buffers in SDRAM prior to file output | 
| **Firmware 2.1.2 address map** | `platform/5D2.212/consts.h` | Standardized hardware register and task offsets for Canon FW `2.1.2` (`5D200212.FIR`) | 

## 2. Compiled ARM946E-S Object Verification

Running `make && make disasm` with `arm-none-eabi-gcc -mcpu=arm946e-s -msoft-float -O2 -c` produces the following CP15 cache-coherency instructions inside `arm946_dcache_clean_and_drain`:

```
00000000 <arm946_dcache_clean_and_drain>:
   0:   ee17f07a    mrc     15, 0, pc, cr7, cr10, {3}   ; Test and clean D-cache line
   4:   1afffffd    bne     0 <arm946_dcache_clean_and_drain>
   8:   e3a00000    mov     r0, #0
   c:   ee070f9a    mcr     15, 0, r0, cr7, cr10, {4}   ; Drain write buffer
  10:   e12fff1e    bx      lr

```

These instructions ensure physical SDRAM holds the CPU-written buffer bytes before `JPCORE` (`0xC0E00000`) reads them via DMA.

## 3. Target Firmware Baseline

* **Official Firmware Packages:** All Canon EOS 5D Mark II firmware versions (`1.0.6`–`2.1.2`), including **v1.1.0** (`5D200110.FIR`, June 2, 2009 — the primary/first hacked firmware) through **v2.1.2** (`5D200212.FIR`, Feb 29, 2012)

* **ROM0 Load Base:** `0xFF810000` (unmodified on disk; all hooks execute in volatile SDRAM)

* **SDRAM Payload Base:** `0x00800000` (`AUTOEXEC.BIN`)

* **CF Boot Sector Offsets:** `0x40` (`EOS_DEVELOP`), `0x44` (`BOOTDISK`)

## 4. Container vs. Pixel-Physics Verification Parity

| Verification Layer | Tool / Check | Genuine 5D Mark II `.CR2` | Hardware-Packaged Overwritten `.CR2` | 
| ----- | ----- | ----- | ----- | 
| **Container & Huffman** | `ExifTool` / `SOF3` | Valid LJ92 lossless JPEG tables | **Passes** — encoded by real `JPCORE` (`0xC0E00000`) | 
| **MakerNotes & Thermistor** | `ExifTool` | Real serial, shutter count, CMOS temp | **Passes** — populated by real DryOS firmware | 
| **Embedded JPEG Preview** | `ExifTool` | Matches raw frame | **Passes** — rendered from SDRAM buffer by DIGIC 4 | 
| **Optical Black Borders** | `RawDigger` (`OB_left`/`OB_top`) | \~1024 ADU floor + row/col FPN | **Passes** when donor OB borders are preserved | 

## 5. Cryptographic Hashes of Known Fake `.CR2` Files

* **Total Files:** `19` unique `.CR2` files archived in `Fake_CR2/` (`IMG_1827.CR2` – `IMG_1855.CR2`)

* **Generated (UTC):** `2026-12-24T18:24:35Z`

* **Companion Dataset:** `Hashes_of_Known_CR2_Fakes.csv` (full multi-algorithm table)

* **Standard Checksum Manifest:** `Fake_CR2/SHA256SUMS` (`cd Fake_CR2 && sha256sum -c SHA256SUMS`)

### Original External Distribution Archive (`RAWS aerial skies japan.zip`) & Chain-of-Custody Lock

* **Canonical URL:** https://drive.google.com/file/d/1JT0KOI1yJEtZVzdQtVBHWzyKujFDlBrb/view <img width="1587" height="877" alt="image" src="https://github.com/user-attachments/assets/8d5ce056-9382-4f00-9993-f8ee9fff6f9a" />

* **Drive File ID:** `1JT0KOI1yJEtZVzdQtVBHWzyKujFDlBrb`
* **HTTP `Content-Disposition` Filename:** `RAWS aerial skies japan.zip`
* **Content Type:** `application/octet-stream` (compressed `.zip` archive; `Accept-Ranges: bytes`)
* **Exact Byte Length (`Content-Length`):** `438,296,984` bytes
* **Drive Server `Last-Modified` (UTC):** `Fri, 08 Dec 2023 13:17:48 GMT` (`2023-12-08T13:17:48Z`)
* **Live Verification Timestamp (UTC):** `2026-12-29T18:42:46Z` (live HTTP `Range: bytes=438292888-438296983` verified bit-for-bit identical to local archive ZIP Central Directory tail)

**Full Archive Cryptographic Hashes (`438,296,984` bytes):**
* **MD5:** `157aa728b67c64d2617805d6bd3fa41f`
* **SHA-1:** `4b1f13a1d864bb73dda0d4c8ee60f96095c5bc02`
* **SHA-256:** `988128c8c4546506bfa618035c20afa3863042d3ae6034cf3c9e58a95eacb179`
* **SHA-512:** `13b535c3e8257551b455fbb6b0a6bd550240716cd00ceaca83197b45b0b2b624ef2d675228a0179d45fde32ea80af8a5043c065503dad553082c5d25e1b31e36`
* **SHA3-256:** `570c21acc419dfdcf8c2db8be97047de97b08466c169e90f7bf2f4e4c55ee6ec`
* **BLAKE2b:** `33a7aa2621a8510fd3c3d0528eafb4c67a717c971be055a0d210f01c040b0b3db940be5fb78c53af2e1a9c641d6a918df9055ef51240b8bc13acd2fc057b0c7b`
* **CRC32:** `456b6898`
* **Live ZIP Central Directory Tail SHA-256 (last `4,096` bytes):** `99492b30c74db7880e41e2f9a9efcaddf564b1eb03f0d191f470ce1b503a6ea7`

**Internal ZIP Central Directory Summary:**
* **Entry Count:** `19` flat `.CR2` entries at archive root (`IMG_1827.CR2`–`IMG_1834.CR2`, `IMG_1837.CR2`, `IMG_1839.CR2`, `IMG_1840.CR2`–`IMG_1845.CR2`, `IMG_1853.CR2`–`IMG_1855.CR2`); every filename, exact uncompressed byte length, and CRC32 matches `Fake_CR2/` `19/19`.
* **Container Attributes:** No enclosing folder, no `__MACOSX` directory, empty ZIP comment (`b''`), `DEFLATE` (`method=8`), `create_system=0` (`MS-DOS/Windows`), ZIP version `20/20`, `extra_len=0`.
* **Internal DOS Entry Timestamps:** `2012-01-25 07:49:00` through `2012-01-25 09:03:14` (2-second DOS granularity).

### Why Preserving This Chain of Custody Matters (Post-Hoc Alteration Risks)

Once disputed RAW files face forensic scrutiny, externally controlled cloud links cannot be treated as immutable evidence. Without locking the exact archive byte length, server `Last-Modified` timestamp, ZIP Central Directory structure, and multi-algorithm hashes alongside archived binary copies, an adversary or file owner can alter the evidentiary record after the fact through five well-known paths:

1. **Silent In-Place Drive Version Swap ("Manage Versions"):** Cloud storage platforms allow a file owner to upload a modified `RAWS aerial skies japan.zip` as a new version under the **exact same URL and File ID** (`1JT0KOI1yJEtZVzdQtVBHWzyKujFDlBrb`), keeping the filename identical while replacing, scrubbing, or removing specific `.CR2` files inside. Any such replacement immediately breaks the server `Last-Modified` timestamp (`2023-12-08T13:17:48Z`), exact `438,296,984`-byte length, 4 KB ZIP tail SHA-256 (`99492b30...`), and full archive SHA-256 (`988128c8...`).
2. **Re-Zipping with Backdated Timestamps:** An actor can modify one or more `.CR2` files, backdate local file timestamps to `2012-01-25`, and re-zip them to visually mimic the original archive. Even a single altered bit changes the internal entry CRC32, compressed stream size, total archive byte length, ZIP Central Directory tail hash, archive SHA-256, and Google Drive's non-forgeable server `Last-Modified` header.
3. **Selective Omission, Unsharing, or Replacement Link:** The owner can revoke public sharing, delete `1JT0KOI1yJEtZVzdQtVBHWzyKujFDlBrb`, or circulate a new link containing a smaller subset (dropping the most anomalous frames) or substituted files. Preserving all `19` binaries in `Fake_CR2/` with the original File ID, `19`-entry inventory, and `Fake_CR2/SHA256SUMS` prevents silent erasure of the original set.
4. **Post-Hoc Anti-Forensic Re-Generation / Scrubbing:** If disputed files are re-processed or re-generated to patch detected anomalies and re-released as the "original captures," their SHA-256 digests will fail to match both the `2023-12-08` archive hash and `Fake_CR2/SHA256SUMS`—exposing post-hoc alteration immediately.
5. **Attribution Reversal ("Altered After Download"):** Without a locked external archive baseline, promoters can claim researchers modified the `.CR2` files after downloading them. Recording the live Drive archive SHA-256 (`988128c8...`), `438,296,984`-byte size, and `2023-12-08T13:17:48Z` `Last-Modified` timestamp allows any independent auditor to download `1JT0KOI1yJEtZVzdQtVBHWzyKujFDlBrb` directly from Google Drive and confirm bit-for-bit identity against `Fake_CR2/SHA256SUMS`.

Full multi-algorithm hashes (MD5, SHA-1, SHA-224, SHA-256, SHA-384, SHA-512, SHA3, BLAKE2, CRC32) for all 19 archived `.CR2` samples (`IMG_1827.CR2`–`IMG_1855.CR2`) are published in `Evidence.md`, `Fake_CR2/SHA256SUMS`, `Fake_CR2/Hashes_of_Known_CR2_Fakes.csv`, and `Fake_CR2/Hashes_of_Known_CR2_Fakes.txt`.

---

# Magic Lantern (Canon EOS 5D Mark II) — Reference Source & In-Camera `.CR2` Fabrication Pipeline

This directory archives the Magic Lantern `unified` source tree alongside legacy firmware unpacking utilities in [`FIR_Tools_Legacy/`](FIR_Tools_Legacy/). In the context of this repository (see [`../Readme.md`](../Readme.md), [`../capability_proof_matrix.md`](../capability_proof_matrix.md), and [`../edmac_hook_reference.c`](../edmac_hook_reference.c)), these open-source components document the exact on-camera execution primitives that make **in-camera fabricated `.CR2` generation** possible on Canon EOS 5D Mark II (DIGIC 4 / DryOS) hardware.

## How These Primitives Enable In-Camera Fabricated `.CR2` Generation

Magic Lantern runs as an independent ARMv5TE program loaded from the CompactFlash card alongside Canon's official DryOS firmware. While originally created for legitimate photography and cinema enhancements (such as Dual ISO, RAW video, and Silent Pictures), the same four hardware-level primitives remove any cryptographic chain of custody between the CMOS sensor and the written `.CR2` file:

1. **Firmware Unpacking & Unsigned Code Execution (`AUTOEXEC.BIN`)**  
   Legacy `.FIR` reverse-engineering utilities (`dissect_fw.c`, `decrypt-block.c`, `pack-fir.c`, and `fir_tool.py`) enabled unpacking Canon firmware updates and packing valid `.FIR` installers to set the camera's NVRAM `BOOTDISK` flag. Once enabled, [`src/boot-hack.c`](src/boot-hack.c) boots arbitrary unsigned ARMv5TE code (`AUTOEXEC.BIN`) into SDRAM at `0x00800000` on every cold start.

2. **Read-Only ROM Hooking (`CP15` I-Cache Locking)**  
   Using [`src/cache_hacks.h`](src/cache_hacks.h) and model-specific addresses in [`platform/5D2.212/consts.h`](platform/5D2.212/consts.h), execution over read-only Flash `ROM0` (`0xFF810000`) can be redirected into volatile SDRAM hooks without modifying persistent firmware ROM.

3. **Raw SDRAM Buffer Interception (`EDMAC`)**  
   [`src/edmac.c`](src/edmac.c) and [`src/raw.c`](src/raw.c) provide direct read/write access to the raw capture buffers managed by `RAW_PHOTO_EDMAC` (`0xC0F04008`), allowing code running in DryOS task context to inspect or replace the 14-bit raw Bayer frame stored in physical SDRAM after CMOS LVDS (`0xC0400000`) readout.

4. **Native `JPCORE` Packaging into a Structurally Valid `.CR2`**  
   No hardware boundary or cryptographic signature protects SDRAM between `RAW_PHOTO_EDMAC` completion, `ObInteg` (`0xC0F0A000`), and the `JPCORE` lossless JPEG encoder (`0xC0E00000`). When an external 14-bit Bayer payload is written into the raw SDRAM buffer and flushed via an ARM946E-S CP15 D-Cache clean and write-buffer drain, Canon's own `JPCORE` ASIC and DryOS writer package the fabricated image into a `.CR2` container with authentic camera MakerNotes, SOF3 lossless JPEG compression, and matching embedded previews.

> **Scope Notice:** This directory is provided strictly as a defensive security and media-forensics reference (see [`../scope_non_weaponization_policy.md`](../scope_non_weaponization_policy.md)). No turnkey `.CR2` forgery payload is included.

## References

- **`fir_tool.py` discussion (`ml-devel`):** https://groups.google.com/g/ml-devel/c/efCBcqAh-uM
- **`dissect_fw.c`** ([local copy](FIR_Tools_Legacy/dissect_fw.c)): https://foss.heptapod.net/magic-lantern/magic-lantern/-/blob/branch/default/dissect_fw.c
- **`decrypt-block.c`** ([local copy](FIR_Tools_Legacy/decrypt-block.c)): https://foss.heptapod.net/magic-lantern/magic-lantern/-/blob/branch/default/decrypt-block.c
- **`pack-fir.c`:** https://foss.heptapod.net/magic-lantern/magic-lantern/-/blob/branch/default/pack-fir.c
- **`src/boot-hack.c`** ([local copy](src/boot-hack.c)): https://foss.heptapod.net/magic-lantern/magic-lantern/-/blob/branch/unified/src/boot-hack.c

---

# Fake_CR2 — Known Forged Canon `.CR2` Forensic Reference Dataset

This directory contains 19 known forged Canon EOS 5D Mark II `.CR2` RAW reference samples (`IMG_1827.CR2`–`IMG_1834.CR2`, `IMG_1837.CR2`, `IMG_1839.CR2`, `IMG_1840.CR2`–`IMG_1845.CR2`, `IMG_1853.CR2`–`IMG_1855.CR2`) archived for defensive digital media forensics and reproducibility testing.

## Documented Provenance

The 19 `.CR2` files in this directory (`IMG_1827.CR2`–`IMG_1855.CR2`) are documented non-authentic Canon EOS 5D Mark II `.CR2` reference samples preserved with immutable multi-algorithm cryptographic hashes for independent forensic verification. Zero persistent camera-body modifications after removing the CF card and zero plaintext editor/ASCII strings—which is why naive string and EXIF checks fail and independent deep-level forensic verification is required.

**Public attribution boundary (controlled disclosure):** Per-file creation-path attribution (in-camera DIGIC 4 / EDMAC injection vs. off-camera `.CR2` container manipulation) is **intentionally withheld from public disclosure** as part of the restricted forensic dossiers—**not** because the two paths are forensically indistinguishable, but to prevent adversaries from using per-file attribution to map or patch active detection criteria. On-camera hardware primitives are documented in this repository; off-camera container manipulation is documented separately in [`MediaTruth/CR2-Editor`](https://github.com/MediaTruth/CR2-Editor). Full per-file attribution and supporting raw measurements are reserved for vetted forensic laboratories, investigative journalists, and law enforcement.

## Original External Distribution Reference (Chain of Custody)

* **Canonical URL:** https://drive.google.com/file/d/1JT0KOI1yJEtZVzdQtVBHWzyKujFDlBrb/view
* **Drive File ID:** `1JT0KOI1yJEtZVzdQtVBHWzyKujFDlBrb`
* **HTTP `Content-Disposition` Filename:** `RAWS aerial skies japan.zip`
* **Content Type:** `application/octet-stream` (compressed `.zip` archive; `Accept-Ranges: bytes`)
* **Exact Byte Length (`Content-Length`):** `438,296,984` bytes
* **Drive Server `Last-Modified` (UTC):** `Fri, 08 Dec 2023 13:17:48 GMT` (`2023-12-08T13:17:48Z`)
* **Live Verification Timestamp (UTC):** `2026-12-29T18:42:46Z` (live HTTP `Range: bytes=438292888-438296983` verified bit-for-bit identical to local archive ZIP Central Directory tail)

**Full Archive Cryptographic Hashes (`438,296,984` bytes):**
* **MD5:** `157aa728b67c64d2617805d6bd3fa41f`
* **SHA-1:** `4b1f13a1d864bb73dda0d4c8ee60f96095c5bc02`
* **SHA-256:** `988128c8c4546506bfa618035c20afa3863042d3ae6034cf3c9e58a95eacb179`
* **SHA-512:** `13b535c3e8257551b455fbb6b0a6bd550240716cd00ceaca83197b45b0b2b624ef2d675228a0179d45fde32ea80af8a5043c065503dad553082c5d25e1b31e36`
* **SHA3-256:** `570c21acc419dfdcf8c2db8be97047de97b08466c169e90f7bf2f4e4c55ee6ec`
* **BLAKE2b:** `33a7aa2621a8510fd3c3d0528eafb4c67a717c971be055a0d210f01c040b0b3db940be5fb78c53af2e1a9c641d6a918df9055ef51240b8bc13acd2fc057b0c7b`
* **CRC32:** `456b6898`
* **Live ZIP Central Directory Tail SHA-256 (last `4,096` bytes):** `99492b30c74db7880e41e2f9a9efcaddf564b1eb03f0d191f470ce1b503a6ea7`

**Internal ZIP Central Directory Summary:**
* **Entry Count:** `19` flat `.CR2` entries at archive root (`IMG_1827.CR2`–`IMG_1834.CR2`, `IMG_1837.CR2`, `IMG_1839.CR2`, `IMG_1840.CR2`–`IMG_1845.CR2`, `IMG_1853.CR2`–`IMG_1855.CR2`); every filename, exact uncompressed byte length, and CRC32 matches `Fake_CR2/` `19/19`.
* **Container Attributes:** No enclosing folder, no `__MACOSX` directory, empty ZIP comment (`b''`), `DEFLATE` (`method=8`), `create_system=0` (`MS-DOS/Windows`), ZIP version `20/20`, `extra_len=0`.
* **Internal DOS Entry Timestamps:** `2012-01-25 07:49:00` through `2012-01-25 09:03:14` (2-second DOS granularity).

### Why Preserving This Chain of Custody Matters (Post-Hoc Alteration Risks)

Once disputed RAW files face forensic scrutiny, externally controlled cloud links cannot be treated as immutable evidence. Without locking the exact archive byte length, server `Last-Modified` timestamp, ZIP Central Directory structure, and multi-algorithm hashes alongside archived binary copies, an adversary or file owner can alter the evidentiary record after the fact through five well-known paths:

1. **Silent In-Place Drive Version Swap ("Manage Versions"):** Cloud storage platforms allow a file owner to upload a modified `RAWS aerial skies japan.zip` as a new version under the **exact same URL and File ID** (`1JT0KOI1yJEtZVzdQtVBHWzyKujFDlBrb`), keeping the filename identical while replacing, scrubbing, or removing specific `.CR2` files inside. Any such replacement immediately breaks the server `Last-Modified` timestamp (`2023-12-08T13:17:48Z`), exact `438,296,984`-byte length, 4 KB ZIP tail SHA-256 (`99492b30...`), and full archive SHA-256 (`988128c8...`).
2. **Re-Zipping with Backdated Timestamps:** An actor can modify one or more `.CR2` files, backdate local file timestamps to `2012-01-25`, and re-zip them to visually mimic the original archive. Even a single altered bit changes the internal entry CRC32, compressed stream size, total archive byte length, ZIP Central Directory tail hash, archive SHA-256, and Google Drive's non-forgeable server `Last-Modified` header.
3. **Selective Omission, Unsharing, or Replacement Link:** The owner can revoke public sharing, delete `1JT0KOI1yJEtZVzdQtVBHWzyKujFDlBrb`, or circulate a new link containing a smaller subset (dropping the most anomalous frames) or substituted files. Preserving all `19` binaries in `Fake_CR2/` with the original File ID, `19`-entry inventory, and `Fake_CR2/SHA256SUMS` prevents silent erasure of the original set.
4. **Post-Hoc Anti-Forensic Re-Generation / Scrubbing:** If disputed files are re-processed or re-generated to patch detected anomalies and re-released as the "original captures," their SHA-256 digests will fail to match both the `2023-12-08` archive hash and `Fake_CR2/SHA256SUMS`—exposing post-hoc alteration immediately.
5. **Attribution Reversal ("Altered After Download"):** Without a locked external archive baseline, promoters can claim researchers modified the `.CR2` files after downloading them. Recording the live Drive archive SHA-256 (`988128c8...`), `438,296,984`-byte size, and `2023-12-08T13:17:48Z` `Last-Modified` timestamp allows any independent auditor to download `1JT0KOI1yJEtZVzdQtVBHWzyKujFDlBrb` directly from Google Drive and confirm bit-for-bit identity against `Fake_CR2/SHA256SUMS`.

Verify all `19` archived `.CR2` files in one command:

```bash
cd Fake_CR2 && sha256sum -c SHA256SUMS
```

## Files in This Directory

- **Cryptographic Hash Ledgers:**
  - [`SHA256SUMS`](SHA256SUMS) — Standard `sha256sum -c` verification manifest for all 19 `.CR2` files.
  - [`Hashes_of_Known_CR2_Fakes.csv`](Hashes_of_Known_CR2_Fakes.csv) — Machine-readable CSV containing multi-algorithm hashes (MD5, SHA-1, SHA-224, SHA-256, SHA-384, SHA-512, SHA3-224/256/384/512, BLAKE2b, BLAKE2s, CRC32), byte sizes, and UTC timestamps.
  - [`Hashes_of_Known_CR2_Fakes.txt`](Hashes_of_Known_CR2_Fakes.txt) — Plain-text multi-algorithm hash ledger.
- **Forensic `.CR2` Samples (19 files):**
  - `IMG_1827.CR2`, `IMG_1828.CR2`, `IMG_1829.CR2`, `IMG_1830.CR2`, `IMG_1831.CR2`, `IMG_1832.CR2`, `IMG_1833.CR2`, `IMG_1834.CR2`
  - `IMG_1837.CR2`, `IMG_1839.CR2`
  - `IMG_1840.CR2`, `IMG_1841.CR2`, `IMG_1842.CR2`, `IMG_1843.CR2`, `IMG_1844.CR2`, `IMG_1845.CR2`
  - `IMG_1853.CR2`, `IMG_1854.CR2`, `IMG_1855.CR2`

## Related Documentation & Tools

- [Full Technical Briefing (`../Readme.md`)](../Readme.md)
- [Empirical Evidence & Hash Verification (`../Evidence.md`)](../Evidence.md)
- [Read-Only CR2 Geometry & Optical Black Inspector (`../read_only_cr2_geometry_optical_black_inspector.py`)](../read_only_cr2_geometry_optical_black_inspector.py)
- [Scope & Non-Weaponization Policy (`../scope_non_weaponization_policy.md`)](../scope_non_weaponization_policy.md)

---

# How a Fake "Original Camera RAW" Photo Is Built — Step by Step

*Why a Canon `.CR2` file that opens cleanly in Lightroom, carries real camera settings, and matches clouds from a video still does not prove a real photograph was ever taken.*

Most people assume a camera **RAW file** (like Canon's `.CR2`) is tamper-proof. If it lists genuine camera settings, shows matching preview thumbnails, and has no `"Photoshop"` tag anywhere, it feels like open-and-shut proof that light from that scene entered the camera lens.

It isn't. A convincing `.CR2` photo can be built completely backward on a computer—starting from an existing video and public photos online—and then saved through a real Canon camera so the file looks completely authentic on the surface.

![Four-panel visual summary showing Photoshop creation, handoff, custom firmware injection into a Canon camera, and resulting .CR2 file](docs/images/cr2-injection-workflow-overview.jpg)
*The whole trick in four panels: build the image on a computer, pass it onto a memory card, slip it into a real camera running custom software, and let the camera save a normal-looking `.CR2` file.*

---

## Step 1: Start With the Video & Pull Out the Cloud Shapes

The process does not begin on an airplane—it begins with the video you want the fake photo to "match." You take the cloud shapes directly from the video frame and trace their outlines so the finished photo will line up with the footage later.

![Side-by-side illustration showing cloud outlines traced on the source video frame and snipped onto a transparent Photoshop canvas](docs/images/source-video-cloud-snip.jpg)
*Left: bright cloud shapes traced directly on the source video frame. Right: the snipped cloud cutouts lifted onto a transparent canvas, ready to be sculpted and blended in Photoshop.*

---

## Step 2: How the Clouds Blend Seamlessly (Real Textures & Luminosity Blending)

In Photoshop, the snipped cloud shapes are filled with **real photographic cloud textures** (or 3D volumetric cloud renders in tools like Blender) and mixed with surrounding real clouds using **feathered layer masks** (soft edges that fade gradually over dozens of pixels) and **split `Blend If` luminosity sliders** (which keep bright cloud centers solid while letting wispy outer edges melt smoothly into the sky). Because every transition fades smoothly by brightness, the sculpted clouds merge seamlessly with the surrounding clouds and sky.

---

## Step 3: Layer Onto Real Flickr Background Photos & Seal the Image With Layered Noise

Next, real aerial photos of Mount Fuji, blue skies, and horizons are gathered from public collections—like [this public Flickr Mount Fuji set](https://www.flickr.com/photos/hyougushi/6909908039/in/faves-78154589@N06/). The blended cloud layer is placed on top using **luminosity-proportional blending** (`Blend If` / luminosity masks), color-matched to the haze with Curves, and finished with subtle sky light wrap.

To bind every layer into a single photographic texture, multiple layers of **luminosity-proportional camera noise** are stacked over the composite—first matching the grain of each cloud layer to the Flickr background (via neutral 50% gray `Overlay` / `Soft Light` grain layers controlled by luminosity masks and lightly softened to mimic sensor grain), followed by a **final unified full-frame noise pass** across the entire uncompressed image. That final noise layer seals every transition into one continuous grain field before the image goes to the camera.

| Flickr Reference Plate 1 | Flickr Reference Plate 2 |
| :---: | :---: |
| ![Public Flickr aerial photograph of Mount Fuji over an airplane wing](docs/images/flickr-fuji-plate-1.jpg) | ![Wide aerial photograph of Mount Fuji and surrounding cloud deck from an airplane wing](docs/images/flickr-fuji-plate-2.jpg) |

*Public aerial Mount Fuji photos from the [Flickr reference set](https://www.flickr.com/photos/hyougushi/6909908039/in/faves-78154589@N06/).*

---

## Step 4: Save the Fake Through a Real Canon 5D Mark II Running Magic Lantern

Now comes the step that fools casual inspections. On a **Canon EOS 5D Mark II** (across all official firmware versions, including the primary hacked version `1.1.0` through `2.1.2`), free software called [Magic Lantern](Magic-Lantern-5DMII/) can run temporarily straight off a memory card—without permanently changing the camera.

The finished computer images are formatted to match the camera and copied onto the memory card. Each time the shutter button is pressed, the custom software swaps out what the camera just saw with the next staged fake right before the camera saves. Canon's own untouched hardware then packs it into a normal `.CR2` file with real lens settings, timestamps, and preview thumbnails—and zero `"Photoshop"` tag anywhere. One power-on can produce an entire sequence of fake photos, and removing the memory card leaves the camera completely clean.

![Five-step diagram showing Canon 5D Mark II, Magic Lantern, Photoshop composite, memory injection, and .CR2 output](docs/images/cr2-injection-pipeline-diagram.jpg)
*How the camera turns the computer-made composite into a normal-looking Canon `.CR2` file.*

*Peer-reviewed forensic research—including Baracchi et al., [Camera Obscura: Exploiting in-camera processing for image counter forensics](https://doi.org/10.1016/j.fsidi.2021.301213) (*Forensic Science International: Digital Investigation*, 2021)—independently demonstrated using Magic Lantern to swap edited images inside a Canon camera so native camera hardware saves them with genuine-looking metadata and previews. Even without a physical camera, working computer tools like [`CR2Editor.web.app`](https://cr2editor.web.app) can also pack edited Photoshop images directly into valid Canon `.CR2` files.*

---

## Step 5: The Result — A "Real-Looking" `.CR2` That Never Happened

What comes out looks indistinguishable to the naked eye from a genuine photograph shot out of an airplane window—and opens normally in Lightroom, Photoshop, and Canon software—even though light from that scene never passed through the lens.

![Finished fabricated aerial sky, clouds, and mountain .CR2 photo](docs/images/cr2-sample-aerial-clouds.jpg)
*The finished look: realistic clouds, Mount Fuji in the haze, and a structurally valid Canon `.CR2` file—assembled without photographing the scene.*

---

## So How Do Experts Still Catch It?

A crisp counterfeit bill can pass a quick glance, yet still fail a real inspection. Real sunlight hitting a real camera sensor leaves subtle physical fingerprints across the file that computer-made pictures struggle to fake all at once:

* **Hidden sensor edges & raw light data:** The invisible borders of the sensor and the raw brightness patterns do not match real daylight hitting a Canon 5D Mark II sensor (see [*Forensic Authentication of RAW Imagery Using Optical Black and CMOS Sensor Noise Analysis*](https://zenodo.org/records/18460983), Zenodo).
* **Color layers (Red, Green, Blue):** Looking beneath the surface image reveals color-channel behavior that does not match a genuine outdoor capture.
* **Hidden file details:** Underneath the clean surface camera settings, deeper internal details show mismatches that do not occur in an untouched series of real photos.
* **Real-world flight & scene physics:** Comparing Mount Fuji and the surrounding clouds across sequential photos reveals perspective and speed mismatches that contradict a real flight.

> **The Takeaway:** A valid Canon `.CR2` file, clean camera settings, and clouds that match a video only prove the file was built and packaged carefully—**never** that the photograph is real.

---

## Explore the Full Evidence & Source Files

* [*Forensic Authentication of RAW Imagery Using Optical Black and CMOS Sensor Noise Analysis* (Zenodo, DOI: `10.5281/zenodo.18460983`)](https://zenodo.org/records/18460983)
* [Peer-Reviewed Precedent: *Camera Obscura* (Baracchi et al., 2021, *Forensic Science International: Digital Investigation*)](https://doi.org/10.1016/j.fsidi.2021.301213)
* [MediaTruth Repository Archive (Zenodo DOI: `10.5281/zenodo.25782893`)](https://doi.org/10.5281/zenodo.25782893)
* [Full Technical Report & Evidence Map (`Readme.md`)](Readme.md)
* [Why Sophisticated Fakes Pass Surface Checks (`WHAT_FABRICATORS_GOT_RIGHT.md`)](WHAT_FABRICATORS_GOT_RIGHT.md)
* [Archived Magic Lantern Source Code (1,911 files)](Magic-Lantern-5DMII/)
* [Archived Sample `.CR2` Files & Verification Hashes](Fake_CR2/)
* [Independent Review & Feedback Standard (`OBJECTIVE_FEEDBACK.md`)](OBJECTIVE_FEEDBACK.md)
